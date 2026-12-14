# VComHub

**English** | [한국어](#한국어)

VComHub is a Windows tray application that **shares one physical COM port with several virtual COM ports** and **bridges UDP network traffic to virtual COM ports (UDP to VCOM)**.

- **Physical COM Relay**: Each serial program opens its own virtual COM port (for example `COM11`, `COM12`), and VComHub relays the data between them and the real device — all programs see what the device sends, and whatever any of them writes goes to the device.
- **UDP Virtual COM (Remote Serial over UDP)**: A serial program opens a virtual COM port (for example `COM20`), and VComHub transparently converts data to and from UDP datagrams over the network. This allows serial applications on different PCs or network-connected devices (e.g. ESP32, Arduino, industrial controllers) to communicate without physical serial cables.

```
1. Physical COM sharing:
              ┌── COM11  ← program A
  COM6 ◄──►  VComHub ─┤
 (device)             └── COM12  ← program B

2. UDP Virtual COM (Remote Serial over UDP):
                            ┌── COM20  ← serial program
  UDP :5001 ◄──►  VComHub ─┤
 (network)                  └── Peers: 192.168.1.30:5001, ...
```

- One executable. No installer: the driver package is embedded in the exe.
- Several physical ports at once (for example `COM6 → COM11, COM12` and `COM7 → COM13`).
- **UDP Virtual COM ports**: bridge UDP datagrams to a virtual COM port (binds a unique local UDP port, sends to multiple remote `IP:port` peers, supports receive-only mode).
- Transparent relay: baud rate, line control, timeouts and modem lines requested by a program on a virtual COM are handled cleanly.
- Tray icon that blinks on RX (red) and TX (blue); a small Setup window instead of editing text files.

## Requirements

- Windows 11, 64-bit (x64). Developed and tested on Windows 11 x64; other versions and ARM64 have not been verified.
- Administrator rights (the program asks for them when it starts): creating virtual COM ports and installing the driver need them.
- Nothing else to install: the C++ runtime is linked into the exe, so the Visual C++ Redistributable is **not** needed.

## Quick start

### 1. Initial Setup (First Run)

1. Run `vcomhub-<version>.exe` (for example `vcomhub-0.6.20.exe`) and accept the Windows administrator prompt. A tray icon appears (check the hidden-icons arrow `^` of the taskbar if you do not see it).
2. On the **first run** the program creates two files **in the same folder as the exe**: `vcomhub.ini` (settings) and `VComHub_len.json` (translations). A balloon tells you so. Keep the exe in a folder you can write to.
3. Right-click (or click) the tray icon → **Install driver...** → read the dialog → **Yes**. This is needed once per PC (see [About the driver](#about-the-driver-and-security)).

### 2. Mode A: Physical COM Sharing

1. Tray icon → **Setup...** → select your physical COM port (for example `COM6`) → **Add virtual COM...** → type a number (`11` becomes `COM11`) → press Enter. Add as many as you need, then press **Apply**.
2. Tray icon → **Start**. In your serial programs, open the virtual ports (`COM11`, `COM12`) instead of `COM6`.

> Close any programs that use the physical port first: while VComHub is running it owns the physical COM port exclusively.

### 3. Mode B: UDP Virtual COM (Remote Serial over UDP)

1. Tray icon → **Setup...** → select **UDP VCOM profiles** → **Add UDP VCOM...**.
2. In the dialog:
   - **Virtual COM name**: enter a free port name (for example `COM20`).
   - **Local UDP port**: enter a port to listen on this PC (for example `5001`).
   - **Remote IP:UDP port**: enter the destination `IP:port` (for example `192.168.1.30:5001`). Multiple peers can be comma-separated. Leave empty for receive-only mode.
   - **Serial settings**: defaults to `115200 8 N 1` (accepted for serial program compatibility).
3. Click **Create and start**.
4. In your serial program (e.g. PuTTY, Tera Term, Python), open `COM20`. Serial writes are sent as UDP packets to the remote peer, and incoming UDP packets on port `5001` appear as incoming serial data.

From now on the program starts relaying by itself whenever it is launched (`AutoStart`). The program does not start with Windows by itself: because it needs administrator rights, a shortcut in the Startup folder does not work. If you want that, create a task in Task Scheduler (trigger "At log on", "Run with highest privileges") that runs the exe.

## Tray icon and menu

![Tray icon states](images/tray-icons.png)

*Illustration of the tray icon states (same colors as the program). Hover over the icon to see the version and the number of bytes received (RX, red) and sent (TX, blue).*

| Icon | Meaning |
|---|---|
| Gray circles with a red X | The driver is not installed |
| Gray circles | Ready, not started |
| Dark red / dark blue | Running, no traffic |
| Bright red circle with a white dot | Data is being **received** from the physical COM (RX) |
| Bright blue circle with a white dot | Data is being **sent** to the physical COM (TX) |

![Tray menu](images/tray-menu-en.png)

| Menu item | What it does |
|---|---|
| **Start** / **Restart** | Reads `vcomhub.ini`, checks it, creates the virtual COM ports and starts relaying. While running it becomes **Restart** (it re-reads the ini); it reads **Restart (settings changed)** when the saved mappings differ from what is running. |
| **Stop** | Stops relaying and deletes the virtual COM ports. If a program still has a virtual COM open, the program waits up to `StopTimeoutMs` and then tells you which ports are in use — close them and Stop again. |
| **Setup...** | Opens the settings window (below). |
| **Install driver...** / **Uninstall driver...** | Only shown when relevant. Uninstall is available while stopped. |
| **Exit** | Stops relaying, then quits. |

## Setup window

![Setup window](images/setup-en.png)

Open it from the tray menu (**Setup...**). It reads `vcomhub.ini` **when it opens** — changes made to the ini file while the window is open are ignored, so do not edit both at the same time.

- **Debug** – show the Debug CLI console at the next launch.
- **AutoStart** – start relaying automatically when the program starts (applies from the next launch).
- **Language** – choose the UI language from the languages found in `VComHub_len.json`; applies immediately and is saved to `[Hub] Language`.
- **Port mapping** – the COM ports of Device Manager (VComHub's own virtual ports are not listed as physical ports). A physical COM with virtual COMs under it is a mapping.
  - Select a physical COM → **Add virtual COM...** or double-click it, then type the number.
  - Select a virtual COM → **Change number...** or double-click it; **Delete** removes it. **Delete all mappings** removes every virtual COM of a physical COM.
  - Keyboard: `Insert` add, `F2` change, `Delete` delete.
  - `(not mapped)` = no virtual COM yet. `(not in the system)` = the ini lists a port that is not currently present (device unplugged).
- **UDP VCOM profiles** – manage UDP-backed virtual COM ports in the tree:
  - Select **UDP VCOM profiles** → **Add UDP VCOM...** (or press `Insert`) to create a new profile.
  - Select an existing UDP VCOM → **Edit UDP VCOM...** (or double-click) to change its virtual COM name, local UDP port, remote peers, and serial settings. The same button edits the link when you select a peer line under a physical COM's virtual COM (**Edit UDP link...**).
  - **Connect two UDP VCOMs on this PC** by dragging one onto the other (both get each other's `127.0.0.1:<port>` as a peer). Drag a UDP VCOM onto a physical COM or its virtual COM to share that physical COM over UDP. Select a peer line → **Remove peer** to disconnect.
  - Select a UDP VCOM → **Delete** (or press `Delete`) to remove it.
  - Each profile displays its local listening port and configured remote peers as child items in the tree. With no peers, it operates in receive-only mode.
- Buttons
  - **Apply** – saves to `vcomhub.ini` **and applies it to the running program** (it restarts the relay if the mappings changed). No question is asked.
  - **Save** – saves to the ini and closes. If you saved changes while running, a balloon reminds you to use **Restart** from the tray menu. If there are no changes but a restart is pending, it asks whether to apply now.
  - **Cancel** – closes without saving (asks first if there are unapplied changes).
- The status text under the buttons says whether a **Restart is needed** (the saved mappings differ from the running ones).

## UDP Virtual COM (UDP to VCOM)

VComHub allows you to create **UDP-backed virtual COM ports**. A serial program interacts with the virtual COM port (e.g. `COM20`) using standard Windows serial APIs, while VComHub transparently relays data to and from UDP datagrams over the network.

```
+-------------------------------------------------------------+
|                     Local Computer                          |
|                                                             |
|  [ Serial Application ] (PuTTY, Python, industrial software)|
|           ▲                                                 |
|           │ Read / Write (COM20)                            |
|           ▼                                                 |
|  [ Virtual COM Driver ] (VComHub Device)                    |
|           ▲                                                 |
|           │ Buffer (256 KiB TX Queue, 5 ms / 1200 B MTU)    |
|           ▼                                                 |
|  [ VComHub UDP Engine ]                                     |
|     ▲                 │                                     |
|  RX │                 │ TX (Fan-out)                        |
|     │                 ▼                                     |
|  LocalPort 5001   Remote Peers:                             |
+-----▲-----------------│-------------------------------------+
      │                 │
 (UDP Datagrams)        ├──────────────► Peer 1: 192.168.1.30:5001
      │                 │
      └─────────────────┴──────────────► Peer 2: 192.168.1.40:5001
```

### Key Capabilities & Use Cases

- **PC-to-PC Serial Tunneling**: Run serial communications between applications on two different PCs over Ethernet or Wi-Fi without any physical null-modem or USB-to-serial cables.
- **Embedded & IoT Devices**: Communicate with microcontrollers (ESP32, Arduino, Raspberry Pi) or Ethernet-to-serial converters that send/receive raw UDP datagrams. Legacy serial software on Windows can communicate with them as if connected to a real COM port.
- **Multi-Peer Fan-Out**: When the serial program writes data, VComHub transmits the datagrams to **all** configured remote `IP:port` destinations simultaneously.
- **Receive-Only Mode**: Leaving the remote peer list empty configures the virtual COM port as receive-only. It listens on the local UDP port and passes any incoming datagrams to the serial application without transmitting outbound packets.
- **Serial API Compatibility**: Serial applications often configure line parameters (Baud rate, data bits, parity, stop bits). VComHub accepts these settings (defaulting to `115200 8 N 1`) so software does not fail. Since UDP carries raw byte payloads, these parameters do not alter UDP network transport.

### Configuration Methods

There are three ways to configure UDP virtual COM ports:

1. **Setup Window (`Setup...`)**:
   Under the **UDP VCOM profiles** group in the tree, click **Add UDP VCOM...** (or press `Insert`). Enter the virtual COM name (e.g. `COM20`), local UDP port (e.g. `5001`, or `auto`), and remote peers (e.g. `192.168.1.30:5001`, comma-separated). Select a UDP VCOM and click **Edit UDP VCOM...** (or double-click it) to change it, or press `Delete` to remove it.
2. **Configuration File (`vcomhub.ini`)**:
   Define ports under `[Udp]` and their parameters under `[Udp.<COM>]` (see [`vcomhub.ini` reference](#vcomhubini-reference) below).
3. **Debug CLI**:
   Use `udp add <COM> <localPort> [peerIP:port,...] [baud dataBits parity stopBits]`, `udp set ...`, `udp remove <COM>`, and `udp list`.

### Step-by-Step Example: Connecting Two PCs over UDP

Suppose you want Program A on PC 1 to talk to Program B on PC 2 over your local network:

| Setting | PC 1 (IP: `192.168.1.10`) | PC 2 (IP: `192.168.1.20`) |
|---|---|---|
| Virtual COM Port | `COM20` | `COM20` |
| Local UDP Port | `5001` | `5001` |
| Remote Peer(s) | `192.168.1.20:5001` | `192.168.1.10:5001` |
| Serial Settings | `115200 8 N 1` | `115200 8 N 1` |

1. On **PC 1**: Create `COM20`, local port `5001`, peer `192.168.1.20:5001`. Start VComHub.
2. On **PC 2**: Create `COM20`, local port `5001`, peer `192.168.1.10:5001`. Start VComHub.
3. Open `COM20` in PuTTY or your application on both PCs. Any data typed on PC 1 appears instantly on PC 2, and vice versa.

### Firewall & Network Requirements

- **Inbound UDP Traffic**: VComHub must be allowed to receive inbound UDP traffic on the configured local port. On startup, VComHub prompts to add an inbound Windows Firewall rule if UDP VCOM profiles are detected. You can also allow the port manually in Windows Defender Firewall.
- **Routing & Subnets**: When communicating across routers, VLANs, or the Internet, configure port forwarding (NAT) on intermediate routers or connect via VPN.

## `vcomhub.ini` reference

The file is next to the exe. You can edit it with Setup or by hand (Notepad). Lines starting with `#` (or `;`) are comments; the file created on the first run has help and a sample mapping in `#` comments.

```ini
[Hub]
Debug=false
AutoStart=true
TrayBlink=true
StopTimeoutMs=3000
Language=en

[Mappings]
PhysicalPorts=COM6,COM7

[Physical.COM6]
VirtualPorts=COM11,COM12

[Physical.COM7]
VirtualPorts=COM13

[Udp]
# Comma-separated list of UDP virtual COM port names
Ports=COM20,COM21

[Udp.COM20]
# Local UDP port to bind on this PC (1-65535, must be unique per profile)
LocalPort=5001
# Remote destinations in IP:port format. Separate multiple peers with '|'. Leave empty for receive-only.
Peers=192.168.1.30:5001|192.168.1.40:5001
# Virtual serial parameters for COM program compatibility (defaults: 115200 8 N 1)
BaudRate=115200
DataBits=8
Parity=N
StopBits=1

[Udp.COM21]
LocalPort=5002
Peers=
BaudRate=9600
DataBits=8
Parity=N
StopBits=1
```

| Key | Default | Meaning |
|---|---|---|
| `[Hub] Debug` | `false` | `true` opens a console with the [Debug CLI](#debug-cli) at the next launch. |
| `[Hub] LogLevel` | `off` | `off`, `error`, `warn`, `info` or `debug`. When not `off`, each run writes a `YYYYMMDD_HHMMSS.log` file to the `log` folder next to the exe (no data bytes), and crashes are captured there with a dump (`.dmp`). A log that does not end with `VComHub exiting normally` means the process did not exit cleanly. Turn it on only when you need to investigate; changing it in Setup applies immediately. |
| `[Hub] AutoStart` | `true` | Start relaying when the program launches. If it fails (for example the device is not ready yet) it does **not** retry — use **Start**. |
| `[Hub] TrayBlink` | `true` | Blink the tray icon on RX/TX. |
| `[Hub] StopTimeoutMs` | `3000` | How long Stop waits for programs to close a virtual COM (0–60000 ms). |
| `[Hub] Language` | `en` | `en` or `ko` (see [Language](#language)). Anything else means `en`. |
| `[Mappings] PhysicalPorts` | – | Comma-separated physical COM ports to relay. Empty means nothing to relay. |
| `[Physical.<COM>] VirtualPorts` | – | Comma-separated virtual COM ports for that physical COM. One section per entry of `PhysicalPorts`. |
| `[Udp] Ports` | – | Comma-separated UDP-backed virtual COM names (e.g. `COM20,COM21`). |
| `[Udp.<COM>] LocalPort` | – | UDP port to bind on this PC (1–65535). Every UDP VCOM must use a different local port. |
| `[Udp.<COM>] Peers` | empty | Remote IPv4 address and UDP port destinations (`IP:port`). Separate multiple entries with `|` in the ini; leave empty for receive-only. The Setup dialog accepts a comma-separated list. |
| `[Udp.<COM>] BaudRate`, `DataBits`, `Parity`, `StopBits` | `115200`, `8`, `N`, `1` | Serial settings accepted from COM programs for compatibility. UDP carries datagrams, so these values do not affect network transport. |

Rules (Start refuses to run and tells you what is wrong otherwise):

- Every physical COM in `PhysicalPorts` must exist in Device Manager when you Start.
- Virtual COM names must be **`COM<number>`** (for example `COM11`). Windows may rename other names, so they are rejected.
- A virtual COM name may be used only once, must not be the name of a physical COM, and must not be a COM port that already exists on the PC (another device, another program's virtual port). VComHub never renames to avoid a clash — choose a free number.
- A virtual COM belongs to exactly one physical COM or one UDP profile.
- For physical COM mappings, serial settings are **not** in the ini: the program that opens a virtual COM sets them, and they are forwarded to the physical COM (identical requests are skipped; the last request wins). UDP VCOM serial compatibility settings are stored under `[Udp.<COM>]` and do not affect UDP transport.
- UDP VCOM names must be unique across physical and UDP mappings, and UDP local port numbers must not be duplicated. The chosen local UDP port must also be available (not bound by another application) when Start runs.
- Remote peers in `[Udp.<COM>] Peers` must be in `IPv4:port` format (for example `192.168.1.30:5001`). In the ini, separate multiple peers with `|`. Leave empty for receive-only mode.

To apply a manual edit: **Restart** from the tray menu while running, or **Start** when stopped.

## How the relay behaves

- **Physical COM Relay**: Data received from the physical COM is copied to **every open** virtual COM of that group. Data written to any virtual COM goes to the physical COM in arrival order. Other groups are never affected. If the physical COM fails or is unplugged, requests of that group finish with an error and the other groups keep working. After reconnecting the device, use **Restart**.
- **UDP VCOM Relay**: A UDP VCOM receives datagrams sent to its configured local port and immediately pushes their bytes to the virtual COM receive queue (up to 64 KiB). Any packet arriving on the local port is accepted. Data written by the serial program to the virtual COM is queued (up to 256 KiB) and packaged into datagrams of up to 1200 bytes (or flushed after 5 ms idle) and sent asynchronously to every configured peer. UDP does not guarantee delivery or ordering. UDP VCOMs are independent of physical COM device arrival/removal events.
- A virtual COM can be opened by **one program at a time**. A program that does not read its virtual COM has a 64 KiB receive queue; when it overflows that program gets an overrun error and nothing else is affected.
- Starting a second copy of the program does nothing (only one instance runs).

## Language

The program speaks **English** by default. Set `Language=ko` in `vcomhub.ini` for Korean, or pick the language in the **Language** drop-down of the Setup window (it applies immediately, no restart). The texts live in `VComHub_len.json` (next to the exe, recreated on first run if missing); the drop-down lists every top-level key of that file:

```json
{ "en": { "Already stopped.": "Already stopped." },
  "ko": { "Already stopped.": "이미 중지 상태입니다." } }
```

To add a language, copy the `ko` section under a new name (for example `"ja"`), translate the **values** (keep the keys and the `{0}`, `{1}` placeholders), and pick it in Setup (or set `Language=ja`). Missing texts fall back to English; a missing or broken `VComHub_len.json` means English. Command names of the Debug CLI always stay English.

## Debug CLI

Set `Debug=true` (or start the exe with `--debug`) to get a console where you can type commands. Responses follow the selected language; command names are always English. Type `help` for the full list.

| Command | Meaning |
|---|---|
| `status` | Running state, traffic, mappings |
| `start`, `stop`, `exit` | Same as the tray menu |
| `mapping show` | Mappings in the ini (and whether a Restart is needed) |
| `mapping add <physical> <virtual\|number>` | Add a virtual COM, saved to the ini immediately |
| `mapping rename <virtual> <new\|number>` | Change a virtual COM name |
| `mapping remove <virtual\|physical>` | Remove a virtual COM, or all mappings of a physical COM |
| `mapping option debug\|autostart on\|off` | Change `Debug` / `AutoStart` |
| `config validate` | Check the ini and the system without starting |
| `devices list` | COM ports of the PC |
| `udp list` | List UDP VCOM profiles |
| `udp add <COM> <localPort> [peerIP:port,...]` / `udp set ...` / `udp remove <COM>` | Manage UDP VCOM profiles; new profiles default to serial settings `115200 8 N 1`. |
| `driver status`, `driver install`, `driver uninstall [purge]` | Driver package (no confirmation asked here; `purge` also deletes the ini) |
| `selftest [echo]` | Self check of the relay (`echo` needs a device that answers on the physical COM) |
| `setup` | Open the Setup window |
| `version` | Version |

Command line options: `--ini <path>` use another ini (nothing is created automatically for an explicit path), `--debug` force the console, `--language-file <path>` use another `VComHub_len.json`. `--sim` / `--sim-driver` run without real hardware / driver (for testing).

## About the driver and security

VComHub needs a small Windows driver to create the virtual COM ports. The driver is **signed with a self-signed certificate** (`CN=VComHub Driver Signing, O=c0z0c`), not with a commercial code-signing certificate. To let Windows load it, **Install driver...** registers that certificate in this PC's **Trusted Root Certification Authorities** and **Trusted Publishers** stores and adds the driver package to the Windows driver store. The dialog shows the certificate name and fingerprint and asks for confirmation; nothing is changed if you answer No.

- Trusting a certificate is a security decision. Install it only if you trust where you got the exe, and compare the SHA256 in `VERSION.txt` with the file.
- **Uninstall driver...** (tray menu, while stopped) removes the virtual COM ports, the driver package and the certificate. Tick *Also delete the configuration file* to remove `vcomhub.ini` too. The exe itself is not deleted — delete it by hand.
- Verified on a Windows 11 x64 PC. Installation on other PCs, with Secure Boot / stricter driver policies, and on ARM64 has **not** been verified.

## Troubleshooting

| Symptom | What to do |
|---|---|
| Start fails with "driver is not registered" | Install the driver (tray menu → Install driver...). |
| Start fails with configuration errors | The message lists each problem (missing physical COM, name clash, name not `COM<number>`). Fix it in Setup and Start again. Try `config validate` in the Debug CLI. |
| "Physical COM not found" after a reboot | USB serial adapters can appear after VComHub starts. AutoStart does not retry: plug the adapter in and use **Start**. |
| Stop reports virtual COM ports in use | Close the serial programs that opened `COM11`, `COM12` ..., then Stop again. |
| A serial program cannot open the physical COM | VComHub owns it while running. Open a virtual COM instead, or Stop. |
| Start fails with duplicate UDP local port or bind error | Change the `LocalPort` in Setup or `vcomhub.ini`. Each UDP VCOM must use a unique local port (1–65535), and no other program on the PC may be using that port. |
| Start fails with invalid peer format | Enter both IPv4 address and UDP port separated by a colon, for example `192.168.1.30:5001`. IP without a port is rejected. |
| UDP VCOM reports error 1167 | Use VComHub 0.6.20 or newer. The log (off by default; set `LogLevel=info` or `debug` when you need it) records UDP socket and COM open status in the `log` folder next to the exe. |
| UDP data is not received | Allow inbound UDP on the VCOM's configured local port in Windows Firewall and any network firewalls between the peers. VComHub prompts to add an inbound rule on startup if UDP VCOM profiles are detected, or you can allow it manually. |
| No tray icon | Look in the hidden icons (`^`). Only one instance runs; a second start does nothing. |
| The settings window or messages are in the wrong language | Set `Language=` in `vcomhub.ini` (`en` or `ko`), or use the **Language** drop-down in Setup. It applies immediately. |

## Files

| File | Purpose |
|---|---|
| `vcomhub-<version>.exe` | The program (driver package embedded). The file name does not matter to the program. |
| `vcomhub.ini` | Settings (created next to the exe on first run) |
| `VComHub_len.json` | Translations (created next to the exe on first run) |
| `vcomhub-<version>.sbom.json` | Software Bill of Materials (CycloneDX 1.5) of that exe: embedded driver package and certificate with hashes, imported Windows DLLs, the statically linked Microsoft C/C++ runtime, build information. VComHub uses no third-party libraries. |
| `VERSION.txt` | Version, source commit, build time and SHA256 of the exe |
| `log\` | Log files and crash dumps (created only while `LogLevel` is not `off`; old files are pruned automatically) |

Release builds put `vcomhub-<version>.exe` and its `.sbom.json` in the `release` folder of the release repository.

## Version history

Version numbers follow major.minor.patch.build, where the build number is the source commit count. Releases up to 0.7.33 used major.minor.build. Newest first. Builds that were not published (0.6.12 – 0.6.17, 0.7.30, 0.7.32, 0.8.7.45 – 0.8.7.48) are included in the next published release.

### 0.8.10.52 (2026-12-14)

- **I/O stabilization.** Only one operation at a time is sent to the physical COM, and unnecessary status queries are reduced. This prevents some USB-serial drivers from stalling when several virtual COMs share one physical COM.
- **Better diagnostics.** The diagnostic information shows the control calls sent to the physical COM. Data relay is unchanged.

### 0.8.9.51 (2026-12-11)

- **Better diagnostics for long runs.** The log now summarizes traffic every 10 seconds for each physical COM and each open virtual COM, and records errors reported by the serial driver. This shows when, and in which layer (hub, serial driver, device, program), processing started to differ. Relay behavior is unchanged.

### 0.8.8.50 (2026-12-10)

- **Receive path reworked.** Received data is passed on as soon as it arrives, and a slow or stalled virtual COM can no longer hold up reading from the physical COM.

### 0.8.7.49 (2026-12-10)

Includes the unpublished builds 0.8.7.45 – 0.8.7.48.

- **Remote diagnostics.** The state of the running program can be read (read-only) from outside, even when its tray window is busy. A snapshot of the state is also saved automatically before Stop, Exit and a rebuild of the relay, so the evidence is not lost when you restart. The log records more events (never the data), including which program opened a virtual COM. The driver package is updated: reinstall the driver once to get that information.
- **Setup saves changes immediately.** They reach the running relay with the Apply button (or the next Start/Restart), and the window tells you while saved changes are not applied yet. When a virtual COM is in use, the program keeps retrying in the background and tells you when the change is done.
- **Adding a virtual COM while running** no longer disturbs the existing ones, and a slow driver can no longer stall the relay.

### 0.8.6.43 (2026-11-26)

- **Upgrade failure guidance.** When an update cannot be installed automatically (for example the program folder is not writable, the release has no downloadable file with a checksum, or the download fails the size/type/checksum check), the message says why and gives the release page address so you can download it manually. The running program is left unchanged.

### 0.8.5.41 (2026-11-26)

- **Stabilization.**
- **Clearer update errors.** When GitHub refuses an update check or download, the message now matches the cause (request limit reached with the time to retry, release not found, request refused, GitHub temporarily unavailable) instead of only showing the HTTP status.

### 0.8.4.39 (2026-11-26)

- **Tray menu no longer hidden.** The tray icon menu is shown on top of other topmost windows (such as the taskbar) and is kept inside the work area.

### 0.8.3.38 (2026-11-26)

- **Virtual COM reuse on Apply.** Unchanged mappings are no longer disconnected, and programs keep their virtual COM open even when a mapping changes. A virtual COM still in use no longer makes Apply fail.
- Setup updates the physical COM list when a USB serial adapter is plugged in or removed.

### 0.8.2.36 (2026-11-24)

- **Stabilization.**
- Start now works even when there are no mappings (nothing is relayed until you add one in Setup and press Apply). Removing every mapping in Setup and applying no longer fails with an error.

### 0.8.1.35 (2026-11-20)

- Added features for debugging.

### 0.7.33 (2026-11-03)

- **Language selection** in Setup, applied instantly without a restart.
- **Translation file renamed** to VComHub_len.json; custom languages added to the old file must be migrated. Korean now uses the standard code "ko"; existing "kr" settings remain supported.
- **Run at Windows startup** now uses a Task Scheduler task with highest privileges, replacing the Startup shortcut. Legacy entries are cleaned up automatically.

### 0.7.31 (2026-10-23)

- **Run at Windows startup** option added to Setup.

### 0.7.29 (2026-10-23)

- **Update check and self-update**: The tray menu checks for new releases over HTTPS, asks for confirmation before downloading, and verifies the download (checksum, size, file type) before replacing the application.
- **Automatic monthly check** available as an option, off by default.

### 0.7.28 (2026-10-23)

- **Drag-and-drop UDP linking**: Connect UDP virtual COM ports by dragging them together. Supports one-to-many and many-to-many topologies; loopback-only links are not exposed to the network.
- **Physical COM sharing over UDP**: Relay a physical device to registered UDP peers and back. Only registered peers are accepted.

### 0.6.21 (2026-10-23)

- Maintenance build of the UDP virtual COM feature, published the same day as 0.7.28 (no separate user-visible change was recorded).

### 0.6.20 (2026-10-21)

- **UDP virtual COM ports**: Create COM ports backed by UDP, with multiple destinations or receive-only mode, managed in Setup.
- Fixed UDP virtual COM ports being marked as disconnected by physical device events. Expanded diagnostics for port-open requests.
- The first-run configuration file now includes inline help and a sample.

### 0.6.18 (2026-10-15)

- **Hang prevention**: Stop and Exit always complete. Exit escalates in stages; if a forced close was needed, the next launch reports it together with a record of what to check.
- **Device loss recovery**: Unplugged physical COM ports are reported in the tray and reconnect automatically when the device returns, including USB drivers that keep reporting success after removal. Other ports are unaffected.
- **Start with missing devices**: Mappings for absent physical COM ports are skipped and connected automatically once the device appears.
- Clearer handling of overlapping operations and of a first run without mappings.

### 0.6.11 (2026-10-08)

- About dialog showing version, build time, developer and homepage.
- Version is generated automatically from the source commit count; Debug builds are marked.

### 0.6.10 (2026-10-08)

- Single executable with embedded driver package and automatic elevation to administrator.
- Multiple physical COM ports, each with multiple virtual COM ports; transparent relay of baud rate, line control, timeouts and modem signals.
- Tray icon with RX/TX activity indicators and a byte-count tooltip.
- Setup window, automatic start, English/Korean interface and Debug CLI. A software bill of materials is published with each build. Fixed Setup button layout.

## Contact

c0z0c@hotmail.com

---

<a id="한국어"></a>

# VComHub (한국어)

[English](#vcomhub) | **한국어**

VComHub 는 **하나의 실제 COM 포트를 여러 가상 COM 포트로 나눠 쓰게 해 주는 물리 COM 중계** 기능과 **UDP 네트워크 통신을 가상 COM 포트로 연결해 주는 UDP 가상 COM(UDP to VCOM)** 기능을 제공하는 Windows 트레이 프로그램입니다.

- **물리 COM 중계**: 시리얼 프로그램마다 각자의 가상 COM(예: `COM11`, `COM12`)을 열면, VComHub 가 실제 장치와 데이터를 중계합니다. 모든 프로그램이 장치가 보낸 데이터를 받고, 어느 프로그램이 쓰든 장치로 전달됩니다.
- **UDP 가상 COM (원격 시리얼 over UDP)**: 시리얼 프로그램이 가상 COM(예: `COM20`)을 열면, VComHub 가 네트워크의 UDP 데이터그램과 시리얼 데이터를 상호 변환하여 투명하게 전달합니다. 물리 시리얼 케이블 없이도 네트워크(LAN/Wi-Fi)를 통해 서로 다른 PC 간 시리얼 통신을 하거나 UDP 기반 임베디드/IoT 장비(ESP32, Arduino, 산업용 컨트롤러 등)와 통신할 수 있습니다.

```
1. 실제 COM 포트 공유:
              ┌── COM11  ← 프로그램 A
  COM6 ◄──►  VComHub ─┤
 (장치)               └── COM12  ← 프로그램 B

2. UDP 가상 COM (원격 시리얼 over UDP):
                            ┌── COM20  ← 시리얼 프로그램
  UDP :5001 ◄──►  VComHub ─┤
 (네트워크)                 └── 원격 피어: 192.168.1.30:5001, ...
```

- exe 하나로 동작합니다. 설치 프로그램이 없고 드라이버 패키지는 exe 안에 들어 있습니다.
- 여러 실제 포트를 동시에 처리합니다 (예: `COM6 → COM11, COM12`, `COM7 → COM13`).
- **UDP 가상 COM 포트 지원**: UDP 데이터그램을 가상 COM 포트로 브리지(고유 로컬 UDP 포트 바인딩, 여러 원격 `IP:포트` 피어로의 동시 전송, 수신 전용 모드 지원).
- 투명 중계: 가상 COM 에서 프로그램이 요청한 보드레이트, 라인 제어, 타임아웃, 모뎀 신호가 오류 없이 처리됩니다.
- RX(빨강)/TX(파랑)로 깜빡이는 트레이 아이콘, 텍스트 파일 대신 쓰는 작은 설정(Setup) 창.

## 요구 사항

- Windows 11 64비트(x64). Windows 11 x64 에서 개발하고 확인했습니다. 다른 버전과 ARM64 는 확인하지 못했습니다.
- 관리자 권한(실행할 때 Windows 가 물어봅니다): 가상 COM 생성과 드라이버 설치에 필요합니다.
- 따로 설치할 것은 없습니다. C++ 런타임이 exe 안에 들어 있어(정적 링크) Visual C++ 재배포 가능 패키지가 **필요 없습니다**.

## 빠른 시작

### 1. 최초 설정 (첫 실행 시)

1. `vcomhub-<버전>.exe`(예: `vcomhub-0.6.20.exe`)를 실행하고 관리자 확인 창을 승인합니다. 트레이 아이콘이 생깁니다(안 보이면 작업 표시줄의 숨겨진 아이콘 `^` 를 확인하세요).
2. **처음 실행**하면 exe 와 **같은 폴더**에 `vcomhub.ini`(설정)와 `VComHub_len.json`(번역)을 만들고 풍선으로 알려 줍니다. 쓸 수 있는 폴더에 두세요.
3. 트레이 아이콘 → **드라이버 설치...**(영어 모드는 *Install driver...*) → 내용을 읽고 **예**. PC 당 한 번만 하면 됩니다([드라이버와 보안](#드라이버와-보안) 참고).

### 2. 방식 A: 실제 물리 COM 포트 다중 가상화

1. 트레이 아이콘 → **설정...** → 실제 COM(예: `COM6`) 선택 → **가상 COM 추가...** → 번호 입력(`11` 은 `COM11`) → Enter. 필요한 만큼 추가하고 **적용**을 누릅니다.
2. 트레이 아이콘 → **시작**. 시리얼 프로그램에서는 `COM6` 대신 가상 포트(`COM11`, `COM12`)를 엽니다.

> 실제 포트를 쓰던 프로그램은 먼저 닫으세요. VComHub 가 실행 중이면 실제 COM 을 단독으로 엽니다.

### 3. 방식 B: UDP 가상 COM (원격 시리얼 over UDP)

1. 트레이 아이콘 → **설정...** → **UDP VCOM profiles** 선택 → **Add UDP VCOM...**.
2. 대화상자에서 다음 항목을 입력합니다:
   - **가상 COM 이름**: 비어 있는 가상 포트 이름 입력 (예: `COM20`).
   - **로컬 UDP 포트**: 이 PC에서 수신 대기할 UDP 포트 입력 (예: `5001`).
   - **원격 IP:UDP 포트**: 데이터를 보낼 상대방의 `IP:포트` 입력 (예: `192.168.1.30:5001`). 여러 피어는 쉼표로 구분하며, 비워 두면 수신 전용으로 동작합니다.
   - **시리얼 설정**: 기본값 `115200 8 N 1` (시리얼 프로그램과의 호환을 위해 제공).
3. **만들고 시작**(또는 저장 후 적용)을 누릅니다.
4. 시리얼 프로그램(PuTTY, Tera Term, Python 등)에서 `COM20`을 엽니다. 프로그램에서 쓴 데이터는 상대방 피어로 UDP 전송되며, 로컬 포트 `5001`로 들어오는 UDP 패킷은 시리얼 수신 데이터로 전달됩니다.

이후에는 프로그램을 실행하면 자동으로 중계를 시작합니다(`AutoStart`). Windows 로그인 때 자동으로 실행하려면 관리자 권한 때문에 시작 프로그램 폴더 바로가기로는 안 되고, "가장 높은 권한으로 실행"을 켠 작업 스케줄러가 필요합니다.

## 트레이 아이콘과 메뉴

![트레이 아이콘 상태](images/tray-icons.png)

*트레이 아이콘 상태 그림(프로그램과 같은 색으로 그린 예시). 아이콘에 마우스를 올리면 버전과 받은(RX, 빨강)/보낸(TX, 파랑) 누적 바이트가 보입니다.*

| 아이콘 | 의미 |
|---|---|
| 회색 원 + 빨간 X | 드라이버가 설치되지 않음 |
| 회색 원 | 준비됨, 시작 전 |
| 어두운 빨강/파랑 | 실행 중, 통신 없음 |
| 흰 점이 있는 밝은 빨강 | 실제 COM 에서 데이터 **수신(RX)** 중 |
| 흰 점이 있는 밝은 파랑 | 실제 COM 으로 데이터 **송신(TX)** 중 |

![트레이 메뉴](images/tray-menu-kr.png)

| 메뉴 | 동작 |
|---|---|
| **시작** / **다시 시작** | `vcomhub.ini` 를 읽고 검사한 뒤 가상 COM 을 만들고 중계를 시작합니다. 실행 중에는 **다시 시작**(ini 를 다시 읽음)이 되고, 저장된 매핑이 실행 중인 것과 다르면 **다시 시작 (설정 변경됨)** 으로 표시됩니다. |
| **중지** | 중계를 멈추고 가상 COM 을 지웁니다. 프로그램이 가상 COM 을 열고 있으면 `StopTimeoutMs` 까지 기다린 뒤 사용 중인 포트를 알려 줍니다. 그 프로그램을 닫고 다시 중지하세요. |
| **설정...** | 설정 창을 엽니다(아래). |
| **드라이버 설치...** / **드라이버 제거...** | 상황에 맞는 것만 보입니다. 제거는 중지 상태에서만 가능합니다. |
| **종료** | 중계를 멈춘 뒤 종료합니다. |

## 설정(Setup) 창

![설정 창](images/setup-kr.png)

트레이 메뉴의 **설정...** 으로 엽니다. `vcomhub.ini` 는 **창을 열 때 한 번만** 읽습니다. 창이 열려 있는 동안 ini 파일을 직접 고친 것은 무시되니, 둘을 동시에 고치지 마세요.

- **Debug** – 다음 실행부터 Debug CLI 콘솔을 보입니다.
- **AutoStart** – 프로그램을 시작할 때 자동으로 중계를 시작합니다(다음 실행부터 적용).
- **Language** – `VComHub_len.json` 에 있는 언어 중에서 화면 언어를 고릅니다. 바로 적용되고 `[Hub] Language` 에 저장됩니다.
- **포트 매핑** – 장치관리자의 COM 포트 목록입니다(VComHub 가 만든 가상 COM 은 실제 포트로 나오지 않습니다). 실제 COM 아래에 가상 COM 이 있는 것이 매핑입니다.
  - 실제 COM 선택 → **가상 COM 추가...** 또는 더블클릭 → 번호 입력.
  - 가상 COM 선택 → **번호 변경...** 또는 더블클릭, **삭제**. **매핑 전체 삭제**는 그 실제 COM 의 가상 COM 을 모두 지웁니다.
  - 키보드: `Insert` 추가, `F2` 변경, `Delete` 삭제.
  - `(매핑 없음)` = 아직 가상 COM 이 없음. `(시스템에 없음)` = ini 에는 있지만 지금 PC 에 없는 포트(장치를 뽑은 경우).
- **UDP VCOM 프로파일** — 트리의 UDP VCOM 그룹에서 UDP 방식 가상 COM 포트를 관리합니다:
  - **UDP VCOM profiles** 선택 → **Add UDP VCOM...**(또는 `Insert`)으로 새 프로파일을 만듭니다.
  - UDP VCOM 선택 → **UDP VCOM 편집...**(또는 더블클릭)으로 가상 COM 이름, 로컬 UDP 포트, 원격 피어 목록, 시리얼 호환 설정을 수정합니다. 실제 COM 의 가상 COM 아래 연결(peer) 줄을 선택하면 같은 버튼이 **UDP 연결 편집...** 이 됩니다.
  - **같은 PC 의 UDP VCOM 두 개 연결**: 한 UDP VCOM 을 다른 UDP VCOM 위로 끌어 놓습니다(서로의 `127.0.0.1:<포트>` 가 상대 피어로 들어갑니다). UDP VCOM 을 실제 COM 이나 그 가상 COM 위로 끌어 놓으면 그 실제 COM 을 UDP 로 공유합니다. 연결(peer) 줄 선택 → **연결 대상 제거**로 해제합니다.
  - 가상 COM 선택 → **삭제**(또는 `Delete`)로 프로파일을 삭제합니다.
  - 각 프로파일 아래에 로컬 수신 포트와 원격 피어가 표시됩니다. 피어 목록이 비어 있으면 수신 전용으로 동작합니다.
- 버튼
  - **적용** – `vcomhub.ini` 에 저장하고 **실행 중인 프로그램에도 반영**합니다(매핑이 바뀌었으면 중계를 다시 시작). 묻지 않습니다.
  - **저장** – ini 에만 저장하고 닫습니다. 실행 중에 변경을 저장하면 트레이 풍선으로 **다시 시작**이 필요하다고 알려 줍니다. 변경이 없는데 다시 시작이 필요한 상태면 지금 적용할지 묻습니다.
  - **취소** – 저장하지 않고 닫습니다(적용하지 않은 변경이 있으면 먼저 묻습니다).
- 버튼 아래 상태 문구에 **다시 시작이 필요한지**(저장된 매핑이 실행 중인 것과 다른지) 나옵니다.

## UDP 가상 COM (UDP to VCOM)

VComHub는 **UDP 기반 가상 COM 포트**를 생성하는 기능을 제공합니다. 일반 시리얼 응용 프로그램은 표준 Windows 시리얼 API를 통해 가상 COM 포트(예: `COM20`)를 열어 통신하고, VComHub는 내부에서 시리얼 데이터와 네트워크의 UDP 데이터그램을 투명하게 상호 중계합니다.

```
+-------------------------------------------------------------+
|                          로컬 PC                            |
|                                                             |
|  [ 시리얼 응용 프로그램 ] (PuTTY, Python, 산업용 통신 도구) |
|           ▲                                                 |
|           │ 읽기 / 쓰기 (COM20)                             |
|           ▼                                                 |
|  [ 가상 COM 드라이버 ] (VComHub 가상 장치)                  |
|           ▲                                                 |
|           │ 내부 버퍼 (256 KiB 송신 큐, 5 ms / 1200 B MTU)  |
|           ▼                                                 |
|  [ VComHub UDP 엔진 ]                                       |
|     ▲                 │                                     |
|  수신│                 │ 송신 (팬아웃)                       |
|     │                 ▼                                     |
|  로컬 포트 5001   원격 피어 (Peers):                        |
+-----▲-----------------│-------------------------------------+
      │                 │
 (UDP 데이터그램)       ├──────────────► 피어 1: 192.168.1.30:5001
      │                 │
      └─────────────────┴──────────────► 피어 2: 192.168.1.40:5001
```

### 주요 기능 및 활용 분야

- **PC 간 원격 시리얼 통신**: 물리 RS-232/USB 시리얼 케이블 연결 없이도 LAN 또는 Wi-Fi 네트워크를 통해 서로 다른 PC에 있는 시리얼 프로그램끼리 데이터를 주고받을 수 있습니다.
- **임베디드 및 IoT 장비 연동**: UDP 데이터그램을 전송하는 마이크로컨트롤러(ESP32, Arduino, Raspberry Pi)나 산업용 시리얼-이더넷 컨버터와 Windows의 레거시 시리얼 프로그램을 손쉽게 연결할 수 있습니다.
- **다중 피어 동시 송신 (팬아웃)**: 시리얼 프로그램이 가상 COM에 데이터를 쓰면 등록된 **모든** 원격 `IP:포트` 피어로 동일한 UDP 패킷을 동시에 전송합니다.
- **수신 전용 모드**: 원격 피어 목록을 비워 두면 수신 전용 포트로 동작합니다. 지정된 로컬 UDP 포트로 들어오는 패킷을 받아 시리얼 프로그램으로 전달하며 외부로 패킷을 전송하지 않습니다.
- **시리얼 속성 호환성**: 시리얼 프로그램이 호출하는 보드레이트, 데이터 비트, 패리티, 스톱 비트 등의 시리얼 포트 속성 변경 API를 오류 없이 수락·보관합니다(기본값: `115200 8 N 1`). UDP는 순수 바이트 페이로드를 전달하므로 네트워크 전송 자체에는 시리얼 물리 계층 타이밍이 적용되지 않습니다.

### 설정 방법 3가지

UDP 가상 COM 포트는 다음과 같은 방법으로 구성할 수 있습니다:

1. **설정 창 (`Setup...`)**:
   트리 목록의 **UDP VCOM profiles** 그룹에서 **Add UDP VCOM...**(또는 `Insert` 키)을 누릅니다. 가상 COM 이름(예: `COM20`), 로컬 UDP 포트(예: `5001`, 또는 `auto`), 원격 피어(예: `192.168.1.30:5001`, 쉼표 구분)를 입력합니다. UDP VCOM 을 선택하고 **UDP VCOM 편집...**(또는 더블클릭)으로 수정하고, `Delete`로 삭제합니다.
2. **설정 파일 (`vcomhub.ini`) 직접 편집**:
   `[Udp]` 섹션과 포트별 `[Udp.<COM>]` 섹션을 정의합니다(아래 [`vcomhub.ini` 설명](#vcomhubini-설명) 참고).
3. **Debug CLI 명령**:
   `udp add <COM> <localPort> [peerIP:port,...] [baud dataBits parity stopBits]`, `udp set ...`, `udp remove <COM>`, `udp list` 명령을 사용합니다.

### 2대 PC 간 연결 설정 예시

PC 1의 프로그램 A와 PC 2의 프로그램 B를 네트워크로 연결하는 구성 예시입니다:

| 설정 항목 | PC 1 (IP: `192.168.1.10`) | PC 2 (IP: `192.168.1.20`) |
|---|---|---|
| 가상 COM 포트 | `COM20` | `COM20` |
| 로컬 UDP 포트 | `5001` | `5001` |
| 원격 피어 (`IP:포트`) | `192.168.1.20:5001` | `192.168.1.10:5001` |
| 시리얼 설정 | `115200 8 N 1` | `115200 8 N 1` |

1. **PC 1**: `COM20`, 로컬 포트 `5001`, 원격 피어 `192.168.1.20:5001` 생성 후 시작.
2. **PC 2**: `COM20`, 로컬 포트 `5001`, 원격 피어 `192.168.1.10:5001` 생성 후 시작.
3. 양쪽 PC에서 터미널 프로그램(PuTTY 등)으로 `COM20`을 열면 한쪽에서 타이핑한 데이터가 다른 쪽에 즉시 표시됩니다.

### 방화벽 및 네트워크 요구 사항

- **인바운드 UDP 허용**: VComHub가 지정된 로컬 포트에서 UDP 데이터를 수신하려면 Windows 방화벽에서 인바운드가 허용되어야 합니다. UDP VCOM이 설정되어 있으면 실행 시 VComHub가 방화벽 인바운드 규칙 추가 여부를 묻는 대화상자를 띄우며, 수동으로 Windows Defender 방화벽에서 포트를 허용할 수도 있습니다.
- **라우터 및 서브넷**: 서로 다른 서브넷이나 인터넷 환경에서는 중간 공유기/방화벽의 포트 포워딩(NAT) 또는 VPN 구성이 필요합니다.

## `vcomhub.ini` 설명

exe 옆에 있습니다. 설정 창이나 메모장으로 고칠 수 있습니다. `#`(또는 `;`)로 시작하는 줄은 주석입니다. 처음 실행할 때 만든 파일에는 `#` 주석으로 도움말과 매핑 샘플이 들어 있습니다.

```ini
[Hub]
Debug=false
AutoStart=true
TrayBlink=true
StopTimeoutMs=3000
Language=ko

[Mappings]
PhysicalPorts=COM6,COM7

[Physical.COM6]
VirtualPorts=COM11,COM12

[Physical.COM7]
VirtualPorts=COM13

[Udp]
# UDP 방식 가상 COM 이름 목록 (쉼표 구분)
Ports=COM20,COM21

[Udp.COM20]
# 이 PC에서 바인딩할 고유 로컬 UDP 포트 (1-65535, 프로파일마다 고유해야 함)
LocalPort=5001
# 원격 목적지 IP:포트 목록. ini에서는 '|'로 구분하며, 비워 두면 수신 전용입니다.
Peers=192.168.1.30:5001|192.168.1.40:5001
# 시리얼 프로그램 호환용 가상 시리얼 속성 (기본값: 115200 8 N 1)
BaudRate=115200
DataBits=8
Parity=N
StopBits=1

[Udp.COM21]
LocalPort=5002
Peers=
BaudRate=9600
DataBits=8
Parity=N
StopBits=1
```

| 키 | 기본값 | 의미 |
|---|---|---|
| `[Hub] Debug` | `false` | `true` 이면 다음 실행부터 [Debug CLI](#debug-cli-1) 콘솔이 열립니다. |
| `[Hub] AutoStart` | `true` | 프로그램 시작 시 자동으로 중계를 시작합니다. 실패하면(예: 장치가 아직 준비되지 않음) **재시도하지 않으니** **시작**을 누르세요. |
| `[Hub] TrayBlink` | `true` | RX/TX 로 트레이 아이콘을 깜빡입니다. |
| `[Hub] StopTimeoutMs` | `3000` | 중지할 때 프로그램이 가상 COM 을 닫을 때까지 기다리는 시간(0~60000 ms). |
| `[Hub] Language` | `en` | `en` 또는 `ko`([언어](#언어) 참고). 다른 값은 `en` 으로 봅니다. |
| `[Mappings] PhysicalPorts` | – | 중계할 실제 COM 을 쉼표로 나열합니다. 비어 있으면 중계할 것이 없습니다. |
| `[Physical.<COM>] VirtualPorts` | – | 그 실제 COM 의 가상 COM 을 쉼표로 나열합니다. `PhysicalPorts` 의 항목마다 섹션이 하나씩 필요합니다. |
| `[Udp] Ports` | – | UDP 방식 가상 COM 이름을 쉼표로 나열합니다 (예: `COM20,COM21`). |
| `[Udp.<COM>] LocalPort` | – | 이 PC에서 바인딩할 UDP 포트(1–65535). UDP VCOM마다 서로 다른 고유 포트를 사용해야 합니다. |
| `[Udp.<COM>] Peers` | 비어 있음 | 원격 IPv4 주소와 UDP 포트(`IP:포트`)입니다. ini에서는 여러 항목을 `|`로 구분하고, 설정 창에서는 쉼표로 구분합니다. 비어 있으면 수신 전용입니다. |
| `[Udp.<COM>] BaudRate`, `DataBits`, `Parity`, `StopBits` | `115200`, `8`, `N`, `1` | COM 프로그램과의 호환을 위해 받는 가상 시리얼 설정입니다. UDP 전송에는 영향을 주지 않습니다. |

규칙(어기면 시작하지 않고 무엇이 문제인지 알려 줍니다):

- `PhysicalPorts` 의 실제 COM 은 시작할 때 장치관리자에 있어야 합니다.
- 가상 COM 이름은 **`COM<번호>`**(예: `COM11`) 형식이어야 합니다. 다른 이름은 Windows 가 바꿀 수 있어 거부합니다.
- 가상 COM 이름은 한 번만 쓸 수 있고, 실제 COM 이름과 같으면 안 되며, 이미 PC 에 있는 COM 포트(다른 장치, 다른 프로그램의 가상 포트)와 겹치면 안 됩니다. 충돌을 피해 자동으로 이름을 바꾸지 않으니 비어 있는 번호를 고르세요.
- 가상 COM 하나는 실제 COM 하나 또는 UDP 프로파일 하나에만 속합니다.
- 실제 COM 매핑의 시리얼 설정(보드레이트, 패리티 등)은 ini 에 없습니다. 가상 COM 을 여는 프로그램이 정하고, 그 요청이 실제 COM 에 전달됩니다(같은 요청은 건너뛰고, 마지막 요청이 적용됩니다). UDP VCOM의 호환 설정은 `[Udp.<COM>]`에 저장되지만 UDP 전송에는 영향을 주지 않습니다.
- UDP VCOM 이름은 실제 COM 매핑을 포함해 중복될 수 없고, UDP 로컬 포트도 서로 달라야 합니다. 시작할 때 해당 UDP 포트를 다른 프로그램이 사용하고 있지 않아야 합니다.
- `[Udp.<COM>] Peers` 의 원격 주소는 반드시 `IPv4:포트` 형식(예: `192.168.1.30:5001`)이어야 합니다. ini에서는 여러 피어를 `|`로 구분하며, 비워 두면 수신 전용 모드로 동작합니다.

직접 고친 내용을 적용하려면 실행 중에는 트레이 메뉴 **다시 시작**, 중지 상태에서는 **시작**을 누르세요.

## 중계 동작

- **물리 COM 중계**: 실제 COM 에서 받은 데이터는 그 그룹의 **열려 있는 모든** 가상 COM 에 복사됩니다. 어느 가상 COM 에서 쓴 데이터든 도착한 순서대로 실제 COM 으로 나갑니다. 다른 그룹에는 영향이 없습니다. 실제 COM 이 오류가 나거나 뽑히면 그 그룹의 요청이 오류로 끝나고 다른 그룹은 계속 동작합니다. 장치를 다시 연결한 뒤 **다시 시작**하세요.
- **UDP VCOM 중계**: UDP VCOM은 지정된 로컬 포트로 수신된 UDP 데이터그램의 바이트를 즉시 열려 있는 시리얼 프로그램의 수신 큐(최대 64 KiB)로 전달합니다. 어느 IP에서 온 패킷이든 해당 로컬 포트의 패킷을 수락합니다. 시리얼 프로그램이 쓴 데이터는 송신 큐(최대 256 KiB)에 모여 최대 1200바이트(MTU 단편화 방지) 또는 5 ms 유휴 시간 후 설정된 모든 원격 피어(`IP:포트`)로 비동기 동시 전송(팬아웃)됩니다. 피어가 없으면 수신 전용으로 동작합니다. UDP는 전달이나 순서를 보장하지 않으며, 물리 COM 장치 연결/분리 이벤트와 독립적으로 동작합니다.
- 가상 COM 은 **한 번에 한 프로그램**만 열 수 있습니다. 가상 COM 을 읽지 않는 프로그램은 64 KiB 수신 큐가 넘치면 그 프로그램만 오버런 오류를 받고 다른 곳에는 영향이 없습니다.
- 프로그램을 두 번 실행해도 아무 일도 일어나지 않습니다(하나만 실행됩니다).

## 언어

기본은 **영어**입니다. 한국어로 쓰려면 `vcomhub.ini` 에 `Language=ko` 를 적거나 설정 창의 **Language** 드롭다운에서 고릅니다(재시작 없이 바로 적용). 문구는 exe 옆의 `VComHub_len.json` 에 있고(드롭다운에는 이 파일의 최상위 키가 모두 나옵니다), 없으면 첫 실행에 다시 만듭니다.

새 언어를 추가하려면 `ko` 섹션을 새 이름(예: `"ja"`)으로 복사해 **값**을 번역하고(키와 `{0}`, `{1}` 자리표시자는 그대로 둠) 설정 창에서 고르거나 `Language=ja` 로 지정합니다. 번역이 없는 문구는 영어로 나오고, `VComHub_len.json` 이 없거나 깨졌으면 영어로 동작합니다. Debug CLI 의 명령 이름은 항상 영어입니다.

## Debug CLI

<a id="debug-cli-1"></a>

`Debug=true`(또는 exe 를 `--debug` 로 실행)이면 명령을 입력할 수 있는 콘솔이 열립니다. 응답은 선택한 언어로 나오고 명령 이름은 항상 영어입니다. 전체 목록은 `help` 로 봅니다.

| 명령 | 의미 |
|---|---|
| `status` | 실행 상태, 트래픽, 매핑 |
| `start`, `stop`, `exit` | 트레이 메뉴와 같음 |
| `mapping show` | ini 의 매핑(다시 시작이 필요한지 포함) |
| `mapping add <물리> <가상\|번호>` | 가상 COM 추가, 즉시 ini 에 저장 |
| `mapping rename <가상> <새이름\|번호>` | 가상 COM 이름 변경 |
| `mapping remove <가상\|물리>` | 가상 COM 삭제, 또는 실제 COM 의 매핑 전체 삭제 |
| `mapping option debug\|autostart on\|off` | `Debug` / `AutoStart` 변경 |
| `config validate` | 시작하지 않고 ini 와 시스템을 검사 |
| `devices list` | PC 의 COM 포트 |
| `udp list` | UDP VCOM 설정 목록 |
| `udp add <COM> <localPort> [peerIP:port,...]` / `udp set ...` / `udp remove <COM>` | UDP VCOM 추가·수정·삭제. 새 설정은 `115200 8 N 1` 을 기본으로 사용합니다. |
| `driver status`, `driver install`, `driver uninstall [purge]` | 드라이버 패키지(여기서는 확인을 묻지 않음, `purge` 는 ini 도 삭제) |
| `selftest [echo]` | 중계 자가 점검(`echo` 는 실제 COM 에 응답하는 장치 필요) |
| `setup` | 설정 창 열기 |
| `version` | 버전 |

명령줄 옵션: `--ini <경로>` 다른 ini 사용(직접 지정한 경로는 자동으로 만들지 않음), `--debug` 콘솔 강제, `--language-file <경로>` 다른 `VComHub_len.json` 사용. `--sim` / `--sim-driver` 는 실제 장치/드라이버 없이 실행(테스트용).

## 드라이버와 보안

가상 COM 을 만들려면 작은 Windows 드라이버가 필요합니다. 이 드라이버는 상용 코드 서명 인증서가 아니라 **자체 서명 인증서**(`CN=VComHub Driver Signing, O=c0z0c`)로 서명되어 있습니다. Windows 가 드라이버를 로드하도록 **드라이버 설치...** 는 이 인증서를 PC 의 **신뢰할 수 있는 루트 인증 기관**과 **신뢰할 수 있는 게시자** 저장소에 등록하고 드라이버 패키지를 Windows 드라이버 저장소에 추가합니다. 확인 창에 인증서 이름과 지문이 나오고, **아니요**를 누르면 아무것도 바꾸지 않습니다.

- 인증서를 신뢰하는 것은 보안 결정입니다. exe 를 받은 곳을 신뢰할 때만 설치하고, `VERSION.txt` 의 SHA256 과 파일을 비교하세요.
- **드라이버 제거...**(트레이 메뉴, 중지 상태에서) 는 가상 COM, 드라이버 패키지, 인증서를 모두 제거합니다. *설정 파일도 삭제*를 체크하면 `vcomhub.ini` 도 지웁니다. exe 자체는 지우지 않으니 직접 삭제하세요.
- Windows 11 x64 PC 에서 확인했습니다. 다른 PC, Secure Boot 등 더 엄격한 드라이버 정책 환경, ARM64 에서의 설치는 **확인하지 못했습니다**.

## 문제 해결

| 증상 | 해결 |
|---|---|
| 시작할 때 "드라이버가 등록되어 있지 않습니다" | 드라이버를 설치하세요(트레이 메뉴 → 드라이버 설치...). |
| 설정 오류로 시작하지 못함 | 메시지에 문제가 하나씩 나옵니다(없는 실제 COM, 이름 충돌, `COM<번호>` 아님). 설정 창에서 고치고 다시 시작하세요. Debug CLI 의 `config validate` 도 써 보세요. |
| 재부팅 후 "물리 COM 이 시스템에 없습니다" | USB 시리얼 어댑터가 VComHub 보다 늦게 나타날 수 있습니다. AutoStart 는 재시도하지 않으니 어댑터가 잡힌 뒤 **시작**을 누르세요. |
| 중지할 때 가상 COM 이 사용 중이라고 나옴 | `COM11`, `COM12` ... 를 연 시리얼 프로그램을 닫고 다시 중지하세요. |
| 시리얼 프로그램이 실제 COM 을 열지 못함 | 실행 중에는 VComHub 가 단독으로 엽니다. 가상 COM 을 열거나 중지하세요. |
| UDP 로컬 포트 중복 또는 바인드 오류로 시작 실패 | 설정 창이나 `vcomhub.ini`에서 `LocalPort`를 변경하세요. 각 UDP VCOM마다 고유한 로컬 포트(1–65535)를 사용해야 하며, PC의 다른 프로그램이 해당 포트를 점유하고 있지 않아야 합니다. |
| 원격 주소(Peer) 형식 오류로 시작 실패 | 콜론으로 구분된 IPv4 주소와 UDP 포트를 모두 입력해야 합니다(예: `192.168.1.30:5001`). 포트가 누락된 IP 단독 입력은 거부됩니다. |
| UDP VCOM 을 열 때 오류 1167 | VComHub 0.6.20 이상을 사용하세요. 로그(기본 꺼짐, 필요하면 `LogLevel=info` 또는 `debug`)가 exe 옆 `log` 폴더에 UDP 소켓과 COM 열기 상태를 기록합니다. |
| UDP 데이터가 수신되지 않음 | Windows 방화벽 및 피어 간 네트워크 방화벽에서 UDP VCOM의 로컬 포트 인바운드를 허용했는지 확인하세요. UDP VCOM이 설정되어 있으면 실행 시 VComHub가 방화벽 인바운드 규칙 추가 여부를 묻거나, 수동으로 규칙을 허용할 수 있습니다. |
| 트레이 아이콘이 안 보임 | 숨겨진 아이콘(`^`)을 확인하세요. 프로그램은 하나만 실행되며 두 번째 실행은 아무 일도 하지 않습니다. |
| 화면이나 메시지 언어가 다름 | `vcomhub.ini` 의 `Language=`(`en` 또는 `ko`)를 고치거나 설정 창의 **Language** 드롭다운에서 고르세요. 바로 적용됩니다. |

## 파일

| 파일 | 용도 |
|---|---|
| `vcomhub-<버전>.exe` | 프로그램(드라이버 패키지 내장). 파일 이름은 프로그램 동작과 무관합니다. |
| `vcomhub.ini` | 설정(처음 실행할 때 exe 옆에 생성) |
| `VComHub_len.json` | 번역(처음 실행할 때 exe 옆에 생성) |
| `vcomhub-<버전>.sbom.json` | 그 exe 의 소프트웨어 자재 명세서(SBOM, CycloneDX 1.5): 내장 드라이버 패키지와 인증서(해시 포함), 가져오는 Windows DLL, 정적으로 링크된 Microsoft C/C++ 런타임, 빌드 정보. VComHub 는 서드파티 라이브러리를 쓰지 않습니다. |
| `VERSION.txt` | 버전, 소스 커밋, 빌드 시각, exe 의 SHA256 |

Release 빌드는 `vcomhub-<버전>.exe` 와 `.sbom.json` 을 배포 저장소의 `release` 폴더에 넣습니다.

## 버전 기록

버전은 major.minor.patch.build 형식이며, build 는 소스 저장소의 커밋 수입니다. 0.7.33 까지는 major.minor.build 형식이었습니다. 최신 버전이 위에 있습니다. 배포하지 않은 빌드(0.6.12 ~ 0.6.17, 0.7.30, 0.7.32, 0.8.7.45 ~ 0.8.7.48)의 변경은 다음 배포 버전에 포함되어 있습니다.

### 0.8.10.52 (2026-12-14)

- **입출력 안정화.** 물리 COM 에는 한 번에 한 가지 동작만 전달하고, 불필요한 상태 조회를 줄였습니다. 여러 가상 COM 이 하나의 물리 COM 을 공유할 때 일부 USB 시리얼 드라이버가 멈추는 문제를 방지합니다.
- **진단 강화.** 물리 COM 으로 전달한 제어 호출을 진단 정보에서 확인할 수 있습니다. 데이터 중계 방식은 변경되지 않습니다.

### 0.8.9.51 (2026-12-11)

- **장시간 사용 진단 강화.** 물리 COM 과 열린 가상 COM 별 통신 현황을 10초마다 로그에 요약하고, 시리얼 드라이버가 알려 주는 오류도 기록합니다. 언제부터 어느 계층(허브, 시리얼 드라이버, 장치, 프로그램)에서 처리가 달라졌는지 가릴 수 있습니다. 중계 동작은 바뀌지 않습니다.

### 0.8.8.50 (2026-12-10)

- **수신 경로 정리.** 받은 데이터를 도착 즉시 넘기고, 느리거나 멈춘 가상 COM 이 물리 COM 읽기를 붙잡지 못합니다.

### 0.8.7.49 (2026-12-10)

배포하지 않은 0.8.7.45 ~ 0.8.7.48 빌드의 변경을 포함합니다.

- **원격 진단.** 실행 중인 프로그램의 상태를 밖에서 읽기 전용으로 볼 수 있으며, 트레이 창이 바빠도 응답합니다. 중지, 종료, 중계를 다시 만들기 직전에는 상태를 자동으로 저장해 두어 재시작해도 증거가 사라지지 않습니다. 로그에는 더 많은 사건(데이터 내용 제외)이 남고, 가상 COM 을 연 프로그램도 기록됩니다. 드라이버 패키지가 갱신되었으니 이 정보를 보려면 드라이버를 한 번 다시 설치하세요.
- **설정 창이 변경을 바로 저장합니다.** 실행 중인 중계에는 적용 버튼(또는 다음 시작/다시 시작)으로 반영되며, 저장했지만 아직 적용하지 않은 동안은 창에 알려 줍니다. 가상 COM 이 사용 중이면 백그라운드에서 계속 다시 시도하고 끝나면 알려 줍니다.
- **실행 중 가상 COM 추가** 가 기존 가상 COM 을 건드리지 않고, 느린 드라이버가 중계를 멈추지 못합니다.

### 0.8.6.43 (2026-11-26)

- **업그레이드 실패 안내.** 업데이트를 자동으로 설치할 수 없을 때(예: 프로그램 폴더에 쓸 수 없음, 릴리스에 체크섬이 있는 받을 파일이 없음, 받은 파일이 크기/형식/체크섬 검사를 통과하지 못함) 원인과 함께 릴리스 페이지 주소를 알려 주어 직접 받을 수 있게 했습니다. 실행 중인 프로그램은 바뀌지 않습니다.

### 0.8.5.41 (2026-11-26)

- **안정화.**
- **업데이트 오류 안내 개선.** GitHub가 업데이트 확인이나 다운로드를 거절하면 HTTP 상태만 보이지 않고 원인(요청 횟수 제한과 다시 시도할 시각, 릴리스를 찾을 수 없음, 요청 거절, GitHub 일시 장애)에 맞는 안내를 보입니다.

### 0.8.4.39 (2026-11-26)

- **트레이 메뉴 가림 수정.** 트레이 아이콘 메뉴를 작업 표시줄 등 다른 최상위(topmost) 창 위에 표시하고, 작업 영역 안에 놓이도록 했습니다.

### 0.8.3.38 (2026-11-26)

- **적용 시 가상 COM 재활용.** 바뀌지 않은 매핑은 끊지 않고, 매핑이 바뀌어도 프로그램은 가상 COM 을 연 채로 유지합니다. 사용 중인 가상 COM 이 있어도 적용이 실패하지 않습니다.
- Setup 에서 USB 시리얼을 꽂거나 뽑으면 물리 COM 목록이 갱신됩니다.

### 0.8.2.36 (2026-11-24)

- **안정화.**
- 매핑이 하나도 없어도 시작할 수 있습니다(Setup 에서 매핑을 추가하고 적용하기 전까지는 중계하지 않습니다). Setup 에서 매핑을 모두 지우고 적용해도 오류가 나지 않습니다.

### 0.8.1.35 (2026-11-20)

- 디버깅을 위한 기능 추가

### 0.7.33 (2026-11-03)

- **설정 창에서 언어 선택**: 재시작 없이 즉시 적용됩니다.
- **번역 파일 이름 변경**: VComHub_len.json 으로 변경했습니다. 예전 파일에 직접 추가한 언어는 옮겨야 합니다. 한국어 코드는 표준인 ko 로 변경했으며 기존 kr 설정도 계속 동작합니다.
- **Windows 시작 시 실행**: 시작 프로그램 바로가기 대신 최고 권한의 작업 스케줄러 작업으로 등록합니다. 기존 항목은 자동으로 정리됩니다.

### 0.7.31 (2026-10-23)

- 설정 창에 **Windows 시작 시 실행** 옵션을 추가했습니다.

### 0.7.29 (2026-10-23)

- **새 버전 확인과 자체 업데이트**: 트레이 메뉴에서 HTTPS 로 최신 릴리스를 확인하고, 받기 전에 확인을 요청하며, 받은 파일을 검증(체크섬, 크기, 파일 형식)한 뒤 교체합니다.
- **월 1회 자동 확인** 옵션을 추가했습니다(기본 꺼짐).

### 0.7.28 (2026-10-23)

- **드래그로 UDP 연결**: UDP 가상 COM 을 끌어다 놓아 서로 연결합니다. 1:N, N:N 구성을 지원하며 loopback 전용 연결은 네트워크에 노출되지 않습니다.
- **실제 COM 의 UDP 공유**: 실제 장치의 데이터를 등록된 UDP 피어와 주고받습니다. 등록된 피어의 데이터만 받습니다.

### 0.6.21 (2026-10-23)

- UDP 가상 COM 기능의 유지보수 빌드입니다. 0.7.28 과 같은 날 배포했으며 사용자에게 보이는 별도 변경은 기록되어 있지 않습니다.

### 0.6.20 (2026-10-21)

- **UDP 가상 COM 포트**: UDP 기반 COM 포트를 만들 수 있습니다. 여러 목적지 전송과 수신 전용을 지원하며 설정 창에서 관리합니다.
- 물리 장치 이벤트로 UDP 가상 COM 이 연결 끊김으로 표시되던 문제를 수정하고, 포트 열기 요청 진단을 보강했습니다.
- 첫 실행 시 만드는 설정 파일에 도움말과 샘플을 포함했습니다.

### 0.6.18 (2026-10-15)

- **행(hang) 방지**: 중지와 종료는 항상 완료됩니다. 종료는 단계적으로 강해지며, 강제로 닫은 경우 다음 실행 때 안내하고 확인할 내용을 기록합니다.
- **장치 분리 복구**: 실제 COM 분리를 트레이로 알리고 장치가 돌아오면 자동으로 재연결합니다. 분리 후에도 성공을 반환하는 USB 드라이버를 포함하며, 다른 포트는 영향을 받지 않습니다.
- **장치 없이 시작**: 없는 실제 COM 의 매핑은 건너뛰고, 장치가 나타나면 자동으로 연결합니다.
- 작업이 겹치는 경우와 매핑이 없는 첫 실행에 대한 안내를 개선했습니다.

### 0.6.11 (2026-10-08)

- 버전, 빌드 시각, 개발자, 홈페이지를 보여 주는 정보 창을 추가했습니다.
- 버전을 커밋 수로 자동 생성하며 Debug 빌드는 별도로 표시합니다.

### 0.6.10 (2026-10-08)

- 드라이버 패키지를 내장한 단일 exe 와 관리자 권한 자동 요청.
- 여러 실제 COM 과 각각의 여러 가상 COM 지원. 보드레이트, 라인 제어, 타임아웃, 모뎀 신호를 투명하게 중계.
- RX/TX 점멸 트레이 아이콘과 누적 바이트 툴팁.
- 설정 창, 자동 시작, 영어/한국어 UI, Debug CLI. 빌드마다 소프트웨어 자재 명세서 배포. 설정 창 버튼 배치 수정.
