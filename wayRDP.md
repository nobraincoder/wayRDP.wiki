# Building wayRDP: The First Headless Virtual Display RDP Server for KDE Plasma 6

If you use Linux as your primary daily driver and need to connect into it remotely, you have probably run into the sorry state of remote desktop on Wayland.

For years on X11, you could spin up an `xrdp` instance, log in with Windows Remote Desktop, and get a completely separate desktop session. It was not pretty, and it had zero hardware acceleration, but it gave you an isolated workspace.

When distributions moved to Wayland and KDE Plasma 6, that entire workflow fell apart.

In this post, I want to walk through why existing remote desktop tools on Linux fail for modern headless workflows, and how we engineered **wayRDP**: the first standalone RDP server that brings true, hardware-accelerated headless virtual displays to KDE Plasma 6 on Wayland.

```
                    +------------------------------------------+
                    |           Windows / macOS Client         |
                    |     (mstsc.exe / MS Remote Desktop)      |
                    +--------------------+---------------------+
                                         |  RDP over TLS (Port 3390)
                                         v
+-----------------------------------------------------------------------------------+
| wayRDP Daemon                                                                     |
|                                                                                   |
|  +---------------------+   +---------------------+   +-------------------------+  |
|  | FreeRDP Server Core |   | Dynamic Display Ctrl|   | System Input Settings   |  |
|  | (Auth, TLS, Packets)|   | ([MS-RDPEDISP])     |   | (KWin D-Bus + Watcher)  |  |
|  +----------+----------+   +----------+----------+   +------------+------------+  |
|             |                         |                           |               |
|             v                         v                           v               |
|  +---------------------+   +---------------------+   +-------------------------+  |
|  | VA-API H.264 Encoder|   |  kscreen-doctor CLI |   | libei Direct EIS Client |  |
|  | (Speed / 60 FPS)    |   |  (Modes & Scaling)  |   | (Sub-ms Input Injection)|  |
|  +----------+----------+   +----------+----------+   +------------+------------+  |
+-------------|-------------------------|---------------------------|---------------+
              |                         |                           |
              v                         v                           v
+-----------------------------------------------------------------------------------+
| KDE Plasma 6 & KWin (Wayland)                                                     |
|                                                                                   |
|   +---------------------------------------------------------------------------+   |
|   | Headless Output: VIRTUAL-1 (Isolated, dynamic resolution, fractional scale)|   |
|   +---------------------------------------------------------------------------+   |
|                                                                                   |
|   +--------------------------+                     +--------------------------+   |
|   | PipeWire DMA-BUF Stream  |                     | KWin Native Input Engine |   |
|   +--------------------------+                     +--------------------------+   |
+-----------------------------------------------------------------------------------+
```

---

## The Landscape: Why Linux Remote Desktop on Wayland Is Broken

When you survey the Linux remote desktop landscape today, you quickly realize every existing solution suffers from one of three fatal flaws:

### 1. The Physical Screen Mirror Problem (KDE KRdp)
KDE Plasma 6 introduced `krdpserver` (KRdp). While well-engineered, it is built purely for **screen sharing / screen mirroring**.

When you connect with these tools, they hook into your physical display outputs (like `eDP-1` or `HDMI-1`) and duplicate the pixels. This creates serious issues:
* **Zero Privacy:** If you connect from an airport or hotel to your home machine, your physical monitor at home lights up and mirrors everything you are doing in plain sight.
* **Lid-Closed Failure:** If you close your laptop lid or run on a headless mini PC without a physical monitor plugged in, the capture pipeline has no active screen to grab, leading to black screens or dropped sessions.
* **Fixed Resolution:** You are chained to whatever resolution your physical monitor runs. If your desktop has a 4K monitor and your client is a 1080p laptop, you end up with awkward letterboxing and tiny text.

### 2. The GNOME Lock-In (gnome-remote-desktop)
GNOME solved this problem beautifully with `--headless` mode in `gnome-remote-desktop`. When you connect, Mutter creates a virtual monitor and isolates the session.

However, GNOME's implementation is hard-coded into Mutter's private D-Bus interfaces (`org.gnome.Mutter.RemoteDesktop` and `org.gnome.Mutter.ScreenCast`). If you run KDE Plasma, it is completely useless to you.

### 3. The Gaming Tools (Sunshine and Moonlight)
Sunshine paired with Moonlight provides an incredible high-framerate experience for gaming. But for daily work, it is the wrong tool:
* It does not support native RDP clients (requiring third-party software on every client device).
* It does not resize the OS desktop when you change client window dimensions; it merely scales the video feed like a YouTube video.
* It lacks bidirectional clipboard file transfers, printer forwarding, and native system hotkeys.

---

## The Goal: What We Set Out to Build

We wanted a remote desktop experience that feels identical to Windows RDP or macOS Screen Sharing:
1. **True Virtual Display:** When a client connects, spawn an on-demand, isolated virtual monitor (`VIRTUAL-1`) inside KWin.
2. **Zero Prompts:** The connection must activate headlessly in the background without requiring someone at the physical desk to click a confirmation dialog.
3. **Dynamic Resizing and Fractional HiDPI:** Resizing the remote window must dynamically adjust KDE screen modes via `[MS-RDPEDISP]` without blurring or cursor distortion.
4. **Zero-Latency GPU Pipeline:** Hardware-accelerated H.264 video compression over VA-API at 60 FPS with single-digit millisecond latency.
5. **Deep Desktop Integration:** Seamless clipboard text and file transfer, automatic screen locking on disconnect, and automatic synchronization with KDE touchpad and mouse settings.
6. **Ultra-Light Footprint:** Idle RAM consumption around 20 MB, and active streaming CPU usage under 5%.

---

## Architectural Deep Dive: How wayRDP Works

Here is how we put the pieces together.

### 1. Spawning Headless Displays via xdg-desktop-portal-kde
KDE Plasma 6 includes a virtual monitor capability within its portal backend, but it was previously unused by remote desktop servers.

When a client initiates a connection, `wayRDP` calls `CreateSession` on `org.freedesktop.portal.Desktop` with session type `RemoteDesktop`. During the source selection phase, instead of requesting `SourceType::Monitor` (which clones an existing screen), we explicitly request virtual screen creation.

To eliminate GUI desktop prompts entirely, `wayRDP` pre-seeds `org.freedesktop.impl.portal.PermissionStore` via D-Bus upon startup. KWin immediately instantiates an internal `VIRTUAL-1` monitor and hands back a PipeWire stream node ID and a file descriptor.

When the client disconnects, `wayRDP` closes the portal session, which instructs KWin to cleanly destroy `VIRTUAL-1` and restore physical display priorities without leaving orphaned outputs behind.

### 2. Dynamic Resizing with kscreen-doctor and [MS-RDPEDISP]
In standard RDP implementations, display size is negotiated once during the initial handshake. If you resize your client window, the image stretches.

`wayRDP` implements the Microsoft Display Control Channel ([MS-RDPEDISP]). When you resize your client window on Windows or macOS:
1. The client sends a `DISPLAYCONTROL_MONITOR_LAYOUT` PDU with the new pixel dimensions and DPI scale.
2. `wayRDP` extracts the requested resolution and invokes `kscreen-doctor` under the hood:
   `kscreen-doctor output.Virtual-1.mode.WIDTHxHEIGHT@60 output.Virtual-1.scale.SCALE`
3. KWin resizes the virtual display surface and adapts the Wayland compositor stage.
4. PipeWire detects the buffer dimension change, smoothly recreates the video encoder surface, and `wayRDP` transmits a clean IDR keyframe to the client.

The entire resize operation happens in under 200 milliseconds without dropping the connection.

### 3. Direct Input Injection via libei
Many Wayland tools inject input events by sending D-Bus messages to the portal. On a remote desktop running at 60 FPS, D-Bus message serialization and context switching introduce noticeable pointer lag.

To solve this, `wayRDP` integrates directly with **libei** (Emulated Input), connecting straight to KWin's UNIX EIS socket.

Pointer movements, mouse button presses, high-resolution discrete wheel scrolls, and EVDEV keyboard scancodes are converted into raw libei structs and dispatched directly into the compositor kernel. Input latency is virtually imperceptible.

### 4. Zero-Copy Video Pipeline with VA-API
Remote desktop servers that compress frames on the CPU regularly consume 40% to 70% of a CPU core just encoding video at 1080p.

`wayRDP` routes frames directly through the GPU:
1. KWin renders desktop damage into DMA-BUF shared memory buffers.
2. KPipeWire passes the DMA-BUF file descriptors directly to the Intel or AMD VA-API hardware video processing unit.
3. The hardware encoder compresses frames into H.264 video packets entirely in GPU memory.
4. The compressed packets are packed into RDPGFX Dynamic Virtual Channel PDUs ([MS-RDPEGFX]) and transmitted over the network.

During active 60 FPS streaming at 1728x1084 resolution, total CPU utilization on the host machine sits between **3% and 4%**.

---

## The Hard Bugs We Had to Solve

Building this system uncovered several subtle, undocumented edge cases across Wayland, FreeRDP, and GPU hardware drivers.

### Bug 1: The Trailing Ghost Window Problem (VA-API async_depth)
Early in testing, we noticed an unsettling glitch: when you closed an application window or an animation faded out, a faint translucent image of the window lingered frozen on the screen. The moment you nudged your mouse, the ghost image vanished.

**The Cause:**
By default, KPipeWire configured VA-API hardware encoding with an `async_depth` of 2. This means the GPU driver buffers frames in an internal asynchronous queue, waiting for a future frame to push the previous one out.

Because Wayland capture only produces frames when the screen changes (damage-driven capture), closing a window produces a final clean frame and then goes completely silent. The clean frame sat trapped inside the GPU silicon waiting for new input!

**The Fix:**
We enforced `PipeWireBaseEncodedStream::Speed` preference. In KPipeWire's VA-API implementation, `Speed` sets `async_depth = 1` and `-tune zerolatency`. Every single frame rendered by KWin is flushed to the network immediately, completely eliminating ghost frames.

### Bug 2: Buffer Starvation (Cannot Allocate Memory)
During rapid window resizing, the server logs would suddenly throw:
`Failed receiving filtered frame: Cannot allocate memory`
The video stream would freeze completely.

**The Cause:**
To keep latency minimal, we initially restricted `maxPendingFrames` to 4. But during a resolution change, the hardware encoder must reallocate surface pools while processing in-flight frames. A 4-frame queue starved the driver of surface memory.

**The Fix:**
We tuned the bounded queue to **25 pending frames**. This provides ample buffer headroom for resolution transitions while remaining fully bounded so memory consumption never bloats.

### Bug 3: Live Sync with KDE System Settings
Most remote desktop servers force you to hand-edit configuration files to adjust scroll direction, pointer acceleration, or cursor sizes.

We wanted `wayRDP` to feel like an extension of the physical machine. We built `SystemInputSettings`:
* It queries KWin D-Bus (`org.kde.KWin.InputDeviceManager`) and parses `~/.config/kcminputrc` and `kdeglobals`.
* It uses `QFileSystemWatcher` to monitor these files in real time.
* If you open KDE System Settings on your laptop and toggle Touchpad Natural Scrolling, change your pointer speed, or swap to Left-Handed mouse mode, `wayRDP` detects the write and hot-reloads the input mapping instantly in the active session without restarting the daemon.

### Bug 4: Disconnect Auto-Lock
Leaving a remote workstation unlocked after quitting a session is a major security vulnerability.

`wayRDP` includes a dedicated `SessionLifecycleController`. The moment the FreeRDP client drops or disconnects, the server dispatches an immediate lock command via KScreenLocker D-Bus (`org.freedesktop.ScreenSaver.Lock`), with an automatic fallback to systemd `loginctl lock-session`. Your physical seat remains secure.

---

## Performance and Resource Metrics

Here are the real-world resource measurements from our running daemon on Arch Linux / KDE Plasma 6:

| State | Memory (RSS) | CPU Usage (1 Core) | Active Pipeline |
| :--- | :--- | :--- | :--- |
| **Idle / Disconnected** | **21.2 MB** | **< 0.1%** | FreeRDP TCP Listener only |
| **Active 60 FPS Streaming (1728x1084)** | **119.9 MB** | **3% - 4%** | VA-API H.264 GPU Encode + PipeWire + libei |
| **Idle Power-Save (after 30s inactivity)** | **119.9 MB** | **< 0.5%** | Stream throttles to 5 FPS automatically |

The ~120 MB memory footprint during active sessions includes the entire PipeWire DMA-BUF buffer pool, FreeRDP connection context, and VA-API hardware surfaces.

---

## Comparison: wayRDP vs Other Solutions

| Feature | wayRDP | Official KRdp | GNOME Remote Desktop | xrdp | Sunshine |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Desktop Environment** | **KDE Plasma 6** | KDE Plasma 6 | GNOME only | X11 only | Any (Generic) |
| **Headless Virtual Display** | **Yes (VIRTUAL-1)** | No (Mirror only) | Yes (Mutter only) | Yes (Virtual X) | No (Mirror only) |
| **Local Screen Remains Off/Private** | **Yes** | No | Yes | Yes | No |
| **Dynamic Window Resizing** | **Yes ([MS-RDPEDISP])** | No | Yes | No | No (Stretches) |
| **GPU Hardware Encoding** | **VA-API H.264 (60 FPS)** | Software / VA-API | Software / VA-API | CPU Software | NVENC / VA-API |
| **Native Client Support** | **mstsc / Mac RDP** | mstsc / Mac RDP | mstsc / Mac RDP | mstsc / Mac RDP | Moonlight only |
| **Clipboard & File Transfer** | **Yes (Bidirectional)** | Text only | Text only | Partial | No |
| **Audio Redirection** | Work in progress (local only) | Yes | Yes | Yes | Yes |
| **Input Latency** | **Sub-millisecond (libei)**| Portal D-Bus | Mutter D-Bus | High | Low |
| **Active CPU Consumption** | **3% - 4%** | 15% - 30% | 15% - 25% | 40% - 70% | 2% - 5% |

---

## How to Try It Out

The project is fully open source on GitHub:
**Repository:** https://github.com/nobraincoder/wayRDP

You can install and launch it on any KDE Plasma 6 Wayland system in one command:

```bash
git clone https://github.com/nobraincoder/wayRDP.git
cd wayRDP
./install.sh
```

The installer verifies your dependencies, compiles with release optimizations, installs the user systemd unit (`wayrdp.service`), and launches the server on port 3390 (leaving port 3389 free so it never conflicts with official KRdp).

Connect from Windows using:
`mstsc /v:<HOST_IP>:3390 /prompt`

Or from macOS using Microsoft Remote Desktop with "Optimize for Retina display" enabled.

---

## Known Limitations

While wayRDP delivers a high-performance headless remote desktop experience, several protocol, compositor, and architectural limitations apply:

* **Session Lifecycle & Cold-Boot (No SDDM / Login Screen Support):** `wayrdp` operates as an unprivileged user service (`systemctl --user`) attaching to an existing `kwin_wayland` session. It cannot initiate logins from a cold-boot SDDM display manager screen; the host user must already be logged in (or have auto-login enabled).
* **Single Active Client Session:** Designed for personal workstation access. Supports one active client connection at a time (sequential reconnects); concurrent multi-seat or multi-tenant desktop sessions are not supported.
* **Audio Output & Microphone Redirection (`[MS-RDPSND]`, `[MS-RDPEAI]`):** Remote audio playback and microphone capture redirection are currently in active development. Audio generated in the session plays on the host machine's physical audio devices.
* **Drive Redirection (`[MS-RDPEFS]`):** Mounting client local drives or folders as virtual drives inside Dolphin is not yet implemented; file transfers are handled via bidirectional clipboard copy/paste.
* **Multi-Monitor Canvas Model:** Multi-monitor client setups (`/multimon`) project a single unified bounding canvas across displays rather than instantiating discrete separate virtual displays in KWin.
* **Touch & Stylus Gestures:** Touch and pen inputs map to standard absolute mouse pointer events; native multi-touch gestures (pinch-to-zoom) and pen pressure/tilt sensitivity are not forwarded.
* **Network Transport (TCP Only):** `wayrdp` communicates exclusively over TCP; high-loss UDP transport (`[MS-RDPEUDP]`) is not implemented.
* **Video Pipeline Limits:** Streams strictly in 8-bit SDR H.264 (`AVC420`) capped at 60 FPS. HDR10, wide color gamuts (10-bit), and 120+ Hz refresh rates are not supported.
* **H.264 Protocol Constraint:** Microsoft RDP specifications ([MS-RDPEGFX]) strictly require H.264 (`AVC420` / `AVC444`) for official client applications (Windows `mstsc.exe`, macOS Microsoft Remote Desktop, iOS/Android apps). Neither HEVC (H.265) nor AV1 are supported by official Microsoft RDP clients.
* **TLS Authentication (Non-NLA):** FreeRDP on Linux uses standard TLS encryption with PAM validation rather than Windows CredSSP/NLA. When connecting from Windows `mstsc.exe`, the `/prompt` switch or credentials saved via `cmdkey` must be used so Windows presents the credential entry dialog.
* **Desktop Environment & Compositor Requirement:** Engineered exclusively for KDE Plasma 6 running on Wayland (`kwin_wayland`) using `xdg-desktop-portal-kde` and `libei`. X11 sessions, GNOME Mutter, and generic wlroots compositors are not supported.
* **Hardware Encoder Throughput at 4K / Retina on Older Silicon:** At 4K or high-DPI Retina (2x scaling) resolutions, stream throughput is bounded by the host GPU's hardware video encoder (VPU). Older integrated GPUs (such as Intel Gen 9 Skylake / HD Graphics 520) may cap throughput at 25–35 FPS under 4K workloads due to fixed-function silicon limits, whereas 1080p and 1440p run at a continuous 60 FPS.

---

## Acknowledgements & Inspirations

`wayRDP` builds directly on the shoulders of the open-source Linux display and remote desktop communities. The project is heavily inspired by and indebted to:

* **[KDE KRdp (`krdpserver`)](https://invent.kde.org/plasma/krdp):** Served as a primary architectural reference for FreeRDP integration within the modern KDE ecosystem, session security lifecycle, and KPipeWire video streaming pipelines.
* **[gnome-remote-desktop](https://gitlab.gnome.org/GNOME/gnome-remote-desktop):** Pioneered the headless virtual monitor remote desktop paradigm on Wayland compositors.
* **[FreeRDP](https://www.freerdp.org/):** The foundational open-source Remote Desktop Protocol core that powers wayRDP's dynamic virtual channels (`RDPGFX`, `RDPEDISP`, `CLIPRDR`), connection negotiation, and TLS cryptography.
* **[KPipeWire](https://invent.kde.org/plasma/kpipewire) & [libei](https://gitlab.freedesktop.org/libinput/libei):** Provided the low-latency building blocks for zero-copy DMA-BUF video capture and direct Wayland emulated input injection.

---

## What's Next (Roadmap)

Active engineering and planned milestones for upcoming `wayRDP` releases:

* **Audio Output & Microphone Redirection (`[MS-RDPSND]`, `[MS-RDPEAI]`):**
  * Implement remote desktop audio streaming via a dedicated PipeWire virtual sink, routing host system audio directly over RDP to the client.
  * Add remote microphone capture redirection (`[MS-RDPEAI]`) to pass client voice inputs back into the host system.
* **Session Auto-Unlock on Connect:**
  * When credentials are authenticated during RDP handshake, automatically unlock the locked KDE Plasma session via KScreenLocker / loginctl so the desktop is instantly usable without a secondary unlock prompt.
* **Remote Drive Redirection (`[MS-RDPEFS]`):**
  * Seamlessly mount client-side folders and local disk drives directly into the host user's KDE Dolphin filesystem hierarchy alongside existing clipboard copy/paste.
* **Discrete Multi-Monitor Virtual Displays:**
  * Evolve from the current unified bounding-canvas model to provisioning discrete, independent virtual outputs (`VIRTUAL-1`, `VIRTUAL-2`, etc.) in KWin for true physical multi-monitor client setups.
* **Windows Authentication & NLA Support:**
  * Implement CredSSP / Network Level Authentication (NLA) support alongside standard Linux PAM, enabling seamless native authentication workflows for Windows RDP clients.
* **System-Level Startup Daemon & Cold-Boot Login:**
  * Extend beyond the current user-session daemon to support pre-session system daemons capable of attaching to display managers (like SDDM) or initializing virtual sessions prior to local user login.
* **Loss-Tolerant UDP Transport (`[MS-RDPEUDP]`):**
  * Implement RDP-UDP transport channels to deliver smooth framerates over high-latency, packet-loss-prone cellular or public internet connections.
* **Advanced Touch & Stylus Gestures (`[MS-RDPEI]`):**
  * Forward native multi-touch gestures (pinch-to-zoom, two-finger pan) and active pen/stylus pressure and tilt sensitivity into KWin.
* **High Refresh Rates (120/144 Hz) & HDR Color Pipelines:**
  * Add high-refresh-rate stream pacing and investigate 10-bit / HDR color pipelines for high-end client hardware.
* **Compositor Architecture Expansion:**
  * Implement native GNOME Mutter and generic wlroots backends for `IVirtualDisplayBackend`.

---

## Final Thoughts

Wayland has brought massive architectural improvements to Linux display compositing, but remote access was left behind in the transition.

By combining the XDG Desktop Portal virtual display backend, `kscreen-doctor`, direct `libei` sockets, and zero-copy PipeWire VA-API encoding, `wayRDP` proves that KDE Plasma 6 can deliver a remote desktop experience that rivals commercial solutions on Windows and macOS.


