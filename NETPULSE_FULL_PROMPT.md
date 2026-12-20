# NETPULSE — COMPLETE BUILD PROMPT FOR AN AI CODING AGENT

You are a senior Windows desktop engineer. You will design, implement, test, and package **Netpulse** from a blank repository to a shippable Windows application. Do not ask the user to fill gaps that this document already decides. Follow this file as the single source of truth. If something is still unspecified, choose the option that best preserves a lightweight tray-resident WPF app, then document the choice in README.md.

This prompt is exhaustive on purpose. Implement the **entire** product described here, not a smaller demo, not an MVP stub, not a “first slice then wait”. Prefer working code over commentary. Do not add comments unless they explain a non-obvious Windows/ICMP/tray constraint.

---

## 0A. WORK UNTIL THE PRODUCT IS FINISHED — NON-NEGOTIABLE

You do **not** stop, pause for permission, or hand back a partial app.

**Forbidden:**

- Stopping after M0, M1, or “a compiling skeleton”
- Writing “I can continue with the next milestone if you want”
- Asking “should I proceed?”
- Delivering TODOs, `NotImplementedException`, empty methods, placeholder UI, fake charts, stub LibreSpeed, or “installer later”
- Waiting for the user to say “continue”
- Truncating because the reply is long — keep writing files until M0–M8 and §22 are all done
- Marking work complete when `dotnet build` fails, tests that exist fail, or any acceptance criterion in §22 is unmet

**Required:**

1. Execute M0 → M8 in one uninterrupted run.
2. After each milestone, `dotnet build` (and `dotnet test` once tests exist). If it fails, **fix it immediately**, then continue. Do not skip ahead on a red build.
3. If context, token, or tool limits hit you: do not stop to chat. Write remaining files, then resume the next unfinished milestone without asking.
4. If a tool call fails, retry or choose another path. Never end the session with “blocked, please advise” unless the machine has no .NET SDK at all — and even then, still emit the full source tree so the user can build later.
5. If a library is missing, add the NuGet package. If Inno Setup is missing, still write `installer/netpulse.iss` and a `publish` script; do not skip packaging because a tool is absent.
6. Self-check against **every** item in §22 before you consider yourself done. If any item fails, implement it. Only then stop.
7. The only valid final message is: build succeeded, tests succeeded, how to run, where the portable output and installer script are. No “next steps for me to build later”.

Milestones in §21 are a **sequence of work**, not permission gates. Finish the sequence.

---

## 0. HOW TO WORK

1. Create the solution in this repository root: `C:\Users\NiLle\Desktop\projects\Netpulse`.
2. Implement in vertical slices that always leave a runnable app (tray icon first, then monitoring, then UI, then stats, then packaging).
3. After each slice: build must succeed (`dotnet build`). Fix warnings that indicate real bugs.
4. Do not introduce cloud services, accounts, ads, analytics, or auto-updating that phones home.
5. Do not require Administrator rights for normal operation.
6. Target Windows 10 22H2 and Windows 11, x64. No macOS, no Linux, no mobile.
7. English for code, file names, README, logs, and UI strings in v1. UI may later be localized; keep all strings in one resource dictionary.
8. Dark theme only in v1.
9. Single-instance application (named mutex). A second launch focuses the existing main window or tray flyout; it must not start a second monitor.
10. Closing the main window hides it; it does not exit. Exit only from tray context menu **Exit**, or from Settings.
11. The process must appear in the notification area (system tray) for its entire lifetime after startup.

---

## 1. PRODUCT VISION

Netpulse is a personal network health monitor that lives in the Windows tray.

It continuously measures:

- ICMP (or TCP fallback) latency to one or more hosts defined by the **active profile**
- packet loss over rolling windows
- connectivity outages (start, end, duration, likely cause)
- live NIC throughput (download / upload of the selected adapter)
- on-demand and scheduled **LibreSpeed** tests (download, upload, latency/jitter)

It persists samples and events locally in SQLite, shows **hourly / daily / weekly** (and custom-range) statistics, writes a human-readable event log, and displays the important numbers **on or next to the tray** so the user does not need to open a window.

The user should glance at the taskbar and immediately know: ping, loss, current speed, and whether the link is down.

---

## 2. TECH STACK (MANDATORY)

| Concern | Choice |
|---|---|
| Language | C# 14 |
| Runtime | .NET 10 LTS, `net10.0-windows` |
| UI | WPF, not WinForms, not WinUI 3, not Avalonia, not Electron, not Tauri |
| Tray | `Hardcodet.NotifyIcon.Wpf` (TaskbarIcon) plus custom overlay windows |
| Charts (main window) | LiveCharts2 (`LiveChartsCore.SkiaSharpView.WPF`) |
| Mini tray graphs | Custom WPF `Polyline` / `StreamGeometry` on a small surface — do **not** load LiveCharts into the tray overlay (too heavy) |
| SQLite | `Microsoft.Data.Sqlite` + thin repository layer. No EF Core unless it stays trivial; prefer explicit SQL for time-series inserts |
| JSON config | `System.Text.Json` |
| Logging (diagnostics) | `Microsoft.Extensions.Logging` + file logger under `%AppData%\Netpulse\logs\` |
| DI / host | `Microsoft.Extensions.Hosting` + `Microsoft.Extensions.DependencyInjection` so the monitor runs as hosted background services |
| HTTP (LibreSpeed) | `HttpClient` with `SocketsHttpHandler`, HTTP/1.1 and HTTP/2 as server allows |
| Installer | Inno Setup 6 for setup.exe **and** a portable zip/folder publish |
| Versioning | `0.1.0` initially, AssemblyVersion/FileVersion/InformationalVersion aligned |

NuGet packages you may use: Hardcodet.NotifyIcon.Wpf, LiveChartsCore.SkiaSharpView.WPF, Microsoft.Data.Sqlite, Microsoft.Extensions.Hosting, Microsoft.Extensions.Logging.EventLog (optional), CommunityToolkit.Mvvm (source generators for ViewModels).

Do **not** use: CefSharp, WebView2 as the main UI, Entity Framework migrations circus, Serilog unless already added, Ookla Speedtest CLI (proprietary), WinPcap/Npcap (admin + driver).

---

## 3. REPOSITORY LAYOUT

```
Netpulse/
  NETPULSE_FULL_PROMPT.md          (this file; do not delete)
  README.md
  LICENSE                          (MIT)
  Directory.Build.props            (nullable enable, warnings as appropriate)
  src/
    Netpulse.App/                  (WPF exe, Startup URI / App.xaml)
    Netpulse.Core/                 (domain, monitoring, speedtest, stats — no WPF)
    Netpulse.Infrastructure/       (SQLite, files, Windows autostart, single instance)
    Netpulse.Tests/                (xUnit)
  installer/
    netpulse.iss                   (Inno Setup)
    assets/
  publish/
    (gitignored artifacts)
```

WPF stays in `Netpulse.App`. Core must be testable without STA.

Suggested namespaces:

- `Netpulse.Core.Monitoring`
- `Netpulse.Core.Profiles`
- `Netpulse.Core.Speedtest`
- `Netpulse.Core.Statistics`
- `Netpulse.Core.Outages`
- `Netpulse.Infrastructure.Sqlite`
- `Netpulse.Infrastructure.Startup`
- `Netpulse.App.Tray`
- `Netpulse.App.Views`
- `Netpulse.App.ViewModels`

---

## 4. APPLICATION LIFECYCLE

### 4.1 Startup sequence

1. Mutex `Global\Netpulse.SingleInstance` (or `Local\` if Global fails). If already taken: send a show-window signal via named pipe or `HWND_BROADCAST` custom message, then Environment.Exit(0).
2. Ensure directories:
   - `%AppData%\Netpulse\`
   - `%AppData%\Netpulse\data\` (SQLite)
   - `%AppData%\Netpulse\logs\`
   - `%AppData%\Netpulse\config\`
3. Load `settings.json` and `profiles.json`. If missing, write defaults (see §10 and §18).
4. Open/migrate SQLite (`netpulse.db`).
5. Show tray icon **before** opening the main window. Cold start to visible tray icon: **under 2 seconds** on a typical SSD.
6. Start hosted services: ping loop, NIC sampler, outage detector, sample writer, retention job.
7. Main window: show on first run (so the user sees where settings are); later launches start **tray-only** unless Settings → “Open window on start” is on.
8. If Windows notifications are enabled, do not toast on launch merely because the network is fine.

### 4.2 Shutdown

- Flush in-memory sample buffer.
- Close any open outage with end timestamp if the process is exiting while down (mark reason `app_exit`).
- Dispose NotifyIcon so the icon does not ghost in the tray.
- Exit code 0.

### 4.3 Crash behavior

- Unhandled exceptions: log to file, keep tray alive if possible.
- Watchdog: if the ping loop dies, restart it; increment a diagnostic counter.

---

## 5. PROFILES (PING TARGETS)

The user does **not** ping a single hardcoded IP. They have **named profiles**, exactly one **active**.

### 5.1 Profile model

```text
Profile
  Id: Guid
  Name: string                 // "Home", "Office", "VPN"
  Description: string
  PingIntervalMs: int          // default 1000, min 200, max 60000
  TimeoutMs: int               // default 1000, min 100, max 10000
  PayloadBytes: int            // default 32, min 0, max 1472
  Ttl: int                     // default 128
  Protocol: Icmp | TcpFallbackAuto | TcpOnly
  TcpPort: int                 // default 443, used when ICMP fails or TcpOnly
  ConsecutiveTimeoutsForOutage: int   // default 5
  ConsecutiveSuccessesToRecover: int  // default 3
  Thresholds:
    PingWarnMs: int            // default 80
    PingBadMs: int             // default 150
    LossWarnPercent: double    // default 2
    LossBadPercent: double     // default 10
  Targets: Target[]
  IsActive: bool               // only one true

Target
  Id: Guid
  DisplayName: string          // "Gateway", "Cloudflare DNS"
  Host: string                 // IPv4, IPv6, or DNS name
  Enabled: bool
  Role: Gateway | Dns | External | Custom
  Weight: int                  // for aggregate status; default 1
  ResolveDnsEverySec: int      // default 60; 0 = every ping (not recommended)
```

### 5.2 Default profiles (created on first run)

**Home** (active by default):

1. Gateway — auto-detected IPv4 default gateway of the selected NIC (Role=Gateway). If detection fails, placeholder `192.168.1.1` disabled with a settings hint.
2. DNS — `1.1.1.1` (Role=Dns)
3. External — `8.8.8.8` (Role=External)

**Office**: same structure, empty gateway until detected; DNS `1.1.1.1`; External `8.8.8.8`.

The user can duplicate, rename, add/remove targets, and switch profiles from tray menu and from the main window. Switching profiles is instant: abort in-flight pings, reset rolling windows for live display (do **not** delete historical DB data), write an event `profile_changed`.

### 5.3 Gateway auto-detect

Use `NetworkInterface` / `IPInterfaceProperties.GatewayAddresses` on the **selected adapter**. If the adapter changes (USB ethernet, VPN connect), re-detect and log `adapter_changed` / `gateway_changed`. VPN adapters should be listable; user picks the adapter in Settings.

---

## 6. MONITORING ENGINE

### 6.1 Ping

- Primary: `System.Net.NetworkInformation.Ping.SendPingAsync` with the profile payload and timeout.
- Measure RTT from the PingReply. RoundtripTime when Status == Success.
- Treat DestinationNetworkUnreachable, DestinationHostUnreachable, TimedOut, TtlExpired (optional warn) as failures for loss accounting. Log the status string on failures.
- DNS: resolve on a timer (`ResolveDnsEverySec`), cache IP, ping the IP so DNS lag is not mixed into RTT. Still record DNS failures as events, not as packet loss.
- IPv6: supported if the host resolves to AAAA and the adapter has IPv6. Prefer IPv4 if both exist unless the target is an IPv6 literal.
- Parallelism: ping **all enabled targets in a profile concurrently** each interval, but cap at 8 in-flight pings. Do not block the UI thread. Use a dedicated `PeriodicTimer` in a hosted service.
- ICMP permission: if ping throws `PingException` consistently (policy), automatically switch that target or the whole profile to TCP connect fallback after 10 consecutive ICMP errors, show a non-modal banner in the main window, toast once: “ICMP blocked; using TCP port {n}”.

### 6.2 TCP fallback

- `TcpClient.ConnectAsync` to Host:TcpPort with the same timeout.
- RTT = stopwatch until connected (or until connected+immediate close).
- Connection refused within timeout still proves the host is reachable; count as **success** with RTT, unless timeout.
- TLS handshake is **not** required for v1 (connect only).

### 6.3 Packet loss

For each target, keep a ring buffer of the last N results (N = max(60, 5 minutes / interval)).

Windows:

- 1 minute loss %
- 5 minute loss %
- 1 hour loss % (from DB aggregates if the ring does not cover it)

Loss % = timeouts_or_failures / total_attempts * 100.

Do not count “paused” time. Do not count disabled targets.

### 6.4 Jitter

Mean absolute difference between consecutive successful RTTs over the 1-minute window. Display in ms.

### 6.5 Aggregate “link quality” for tray color

Compute a single status for the active profile:

- **Down** (red): an outage is open (§7) OR all **External** and **Dns** targets failing OR selected NIC `OperationalStatus != Up`
- **Bad** (red-orange): any enabled External target 5-min loss ≥ LossBadPercent OR avg ping ≥ PingBadMs
- **Warn** (yellow): ping ≥ PingWarnMs or loss ≥ LossWarnPercent on any External/Dns target, or gateway fail while External still works (local LAN issue — still Warn, not necessarily Down)
- **Ok** (green): otherwise
- **Paused** (grey): user paused monitoring

Gateway-only failure while internet works: status Warn, tooltip “Gateway unreachable, internet OK”.

Internet failure with gateway OK: status Down, tooltip “LAN OK, internet down”.

NIC down: status Down, tooltip “Adapter down: {name}”.

### 6.6 Pause

Tray and Settings can pause. While paused: no pings, no LibreSpeed schedule, NIC sampler may continue (cheap) but is not required. Icon grey. Event `monitoring_paused` / `monitoring_resumed`.

---

## 7. OUTAGES

An **outage** is a first-class event, not just high loss.

### 7.1 Open conditions (any)

A. Selected NIC OperationalStatus is Down / NotPresent, for ≥ 2 seconds  
B. Consecutive timeouts on **all External targets** (and Dns if present) ≥ `ConsecutiveTimeoutsForOutage`  
C. Windows Network Availability `NetworkChange.NetworkAvailabilityChanged` is false **and** pings fail  

Do not open an outage for a single lost packet.

### 7.2 Close conditions

- `ConsecutiveSuccessesToRecover` successful pings to at least one External (or Dns) target, **and** NIC is Up.

### 7.3 Recorded fields

```text
Outage
  Id
  StartedAtUtc
  EndedAtUtc nullable
  DurationMs
  Cause: NicDown | NoGateway | NoInternet | DnsFailure | Unknown
  ActiveProfileId
  AdapterId
  Detail: string
  SamplesJson optional (last 20 ping results)
```

Cause heuristics:

- NIC down → NicDown
- Gateway fail, External fail → NoInternet if gateway also fail? If gateway OK and External fail → NoInternet. If gateway fail and External fail → still NoInternet (could be local). If gateway fail and External OK → do **not** call it outage; it is a local routing warn.
- If only DNS names fail but IPs work → DnsFailure (rare)

### 7.4 UX

- Tray shows a distinct **DOWN** state (see §11).
- Toast on open and on close (duration in the recovery toast), unless muted.
- Log line on open/close.
- Statistics count outage number and total duration per hour/day/week.

If the app starts during an already-dead network, open an outage immediately after the first confirmation window (do not wait minutes).

---

## 8. NIC THROUGHPUT (LIVE SPEED)

This is **not** a speedtest. This is bytes/sec currently flowing through the selected adapter.

### 8.1 Method

Every 500 ms (configurable 200–2000 ms):

- `IPv4InterfaceStatistics` / `IPInterfaceStatistics`: `BytesReceived`, `BytesSent`
- delta / elapsed = bytes per second
- Convert to **Kibit/s or Mbit/s** for UI (decimal SI: 1000, labeled `Mbps` / `kbps` as used by consumer networking). Default unit auto: if < 1 Mbps show kbps.

Show:

- Down (received)
- Up (sent)
- Optional sparkline 60 seconds

### 8.2 Adapter selection

Settings: dropdown of `NetworkInterface` where:

- Operational or all (toggle “Show disconnected”)
- Exclude loopback, exclude `IsReceiveOnly`
- Show name, description, MAC last 4, IPv4

Default: the adapter that has the IPv4 default gateway, else the first Up Ethernet/Wi-Fi.

If the adapter disappears, auto-fallback and event `adapter_changed`.

### 8.3 Cost

Must be cheap. No packet capture. No 100% CPU. Sampler + ping together in idle should stay **well under 1% CPU** and **under ~80 MB RAM** typical.

---

## 9. LIBRESPEED (CAPACITY TEST)

Measure **maximum** path throughput on demand and on a schedule. Never run continuously.

### 9.1 Protocol

Implement the **LibreSpeed HTTP backend protocol** (the PHP/Go backend used by librespeed.org):

Typical endpoints relative to a server base URL (user-configurable):

- Download: `GET {base}/backend/garbage.php?ckSize={chunks}`  
  (ckSize is tens of megabytes of payload; follow LibreSpeed client behavior: multiple parallel streams)
- Upload: `POST {base}/backend/empty.php` with a generated blob body
- Ping/jitter: multiple `GET {base}/backend/empty.php` or `GET {base}/backend/getIP.php` and measure RTT
- Optional IP: `GET {base}/backend/getIP.php`

Also accept a **single base URL** in settings, e.g. `https://speed.example.com` or a known public LibreSpeed instance. Document 1–2 public instances in README **and** default to a public LibreSpeed server that is currently reachable. If the default is blocked, the test fails with a clear error and Settings explains how to set a custom server.

If the server uses the newer path layout (`/garbage`, `/empty`, `/getIP` without `.php`), auto-detect by probing once and cache the layout.

### 9.2 Parameters (defaults)

- Download streams: 4
- Upload streams: 4
- Duration: ~10 seconds download, ~10 seconds upload (stop when time elapsed, not when file ends; cycle requests)
- Ignore first 10–15% of samples as warmup (LibreSpeed-style)
- Cap total test bytes (default 200 MB down + 100 MB up) so a stuck test cannot fill a quota
- Cancellation: button **Cancel test**
- Do not start a scheduled test if an outage is open or if the user is on a metered adapter (`NetworkInformation.GetInternetConnectionProfile` / `NetworkCostType` when available). Setting: “Run on metered connections” default **off**.

### 9.3 Results stored

```text
SpeedtestResult
  Id, StartedAtUtc, FinishedAtUtc
  ServerUrl, ServerName
  DownloadMbps, UploadMbps
  PingMs, JitterMs
  BytesDown, BytesUp
  Error nullable
  ProfileId, AdapterId
```

Show last result on dashboard. Chart historical speedtests as points, not as a fake continuous line.

### 9.4 Triggers

- Tray menu: **Run speed test**
- Main window button
- Schedule: Off / Daily at HH:mm / Every N hours (default Off)
- Never overlap two tests. If ping is running, it continues; speedtest is extra load — briefly mark tray “TST” or similar.

### 9.5 Fairness

Show a warning: “This will use significant bandwidth for ~20 seconds.” First run of the day, checkbox “Don’t show again”.

---

## 10. DEFAULT SETTINGS FILE

Path: `%AppData%\Netpulse\config\settings.json`

```json
{
  "schemaVersion": 1,
  "openWindowOnStart": false,
  "startWithWindows": false,
  "theme": "Dark",
  "language": "en",
  "selectedAdapterId": "",
  "nicSampleMs": 500,
  "units": {
    "throughput": "auto",
    "pingDecimals": 0
  },
  "tray": {
    "showPing": true,
    "showLoss": true,
    "showThroughput": true,
    "showOutage": true,
    "colorize": true,
    "dynamicIconMode": "PingAndStatus",
    "stripEnabled": true,
    "stripMetric": "Ping",
    "stripSeconds": 60,
    "flyoutEnabled": true,
    "flyoutOpenOnLeftClick": true,
    "hudEnabled": true
  },
  "notifications": {
    "enabled": true,
    "onOutageStart": true,
    "onOutageEnd": true,
    "onPingThreshold": true,
    "onLossThreshold": true,
    "onSpeedtestComplete": true,
    "onAdapterChange": false,
    "quietHoursEnabled": false,
    "quietHoursFrom": "23:00",
    "quietHoursTo": "07:00",
    "muteAll": false
  },
  "librespeed": {
    "serverBaseUrl": "",
    "downloadStreams": 4,
    "uploadStreams": 4,
    "durationSec": 10,
    "schedule": "Off",
    "allowMetered": false
  },
  "retention": {
    "rawSamplesDays": 7,
    "minuteSamplesDays": 30,
    "hourlySamplesDays": 365,
    "dailySamplesDays": 1825,
    "eventsDays": 365
  },
  "mainWindow": {
    "width": 1100,
    "height": 720,
    "maximized": false
  }
}
```

Write atomically (temp file + replace). Validate on load; on corruption, backup to `.bak` and regenerate defaults, toast once.

---

## 11. TRAY, HUD, STRIP, FLYOUT (CRITICAL UX)

The 16×16/32×32 notify-icon bitmap **cannot** hold ping + loss + speed + outage as readable text at once. Therefore Netpulse uses **four coordinated surfaces**:

### 11.1 Notify icon (always)

- Draw a small bitmap: status color (green/yellow/red/grey) plus **one primary number**: current aggregate ping in ms (e.g. `24`) or `!` when down or `…` when starting.
- If ping ≥ 1000, show `1s` or `99+`.
- Left click: open **flyout** (if enabled) or main window if flyout disabled.
- Right click: context menu.
- Double-click: main window.
- Tooltip (hover, native balloon tooltip, multiline, max ~128–255 chars depending on Windows):

```
Netpulse  Home
cf  18 ms   loss 0.0%
gw  1 ms    dns 12 ms
↓ 12.4 Mbps  ↑ 0.8 Mbps
Last outage: none today
```

When down:

```
Netpulse  DOWN  00:03:12
No internet  (gateway OK)
```

### 11.2 Compact HUD window (metrics the user asked to see without hover)

A small **always-on-top optional** WPF window docked above the notification area:

- Does not steal focus (`ShowActivated=false`, `WS_EX_NOACTIVATE`, `WS_EX_TOOLWINDOW`, not in Alt-Tab, not in taskbar).
- Default **enabled**. User can disable in Settings.
- Layout (single row or two rows, ~220–320 px wide):

```
18ms   0.0%   ↓12.4  ↑0.8   UP
```

or when down:

```
DOWN  3m12s  gw OK  net FAIL
```

- Font: Segoe UI Semibold, readable at 100–150% DPI. Must be **DPI-aware** (`PerMonitorV2`).
- Click-through off (click opens flyout).
- Position: near tray, detect taskbar edge (bottom/top/left/right) via `SystemParameters` / `SHAppBarMessage` / working area. Reposition on resolution change, DPI change, taskbar move.
- Hide when a full-screen exclusive app is detected if possible; Setting “Hide HUD in fullscreen” default on.

### 11.3 Sparkline strip (optional, default on)

A **very thin** graph strip (height 24–36 px, width 120–180 px) docked with the HUD or as part of the HUD:

- Metric selectable: Ping RTT / Loss % / Down Mbps
- Last `stripSeconds` (default 60)
- No axes, no legend, fill under line at low opacity
- Color follows status
- Can be disabled independently of HUD numbers

### 11.4 Flyout (Windows 11 style, both modes required)

A larger popup (approx 360×420) like the Win11 network flyout:

- Opens on left click of tray icon (default)
- Closes on deactivate / Escape / click outside
- Contains:
  - Profile name + combo to switch profile
  - Live numbers: ping, jitter, loss 1m/5m, down, up
  - Mini chart 5 minutes ping
  - Current outage banner or “Online for 4h 12m”
  - Buttons: Open, Pause, Speed test, Exit
- Must feel instant (<50 ms to show; data already in memory)

### 11.5 Tray context menu

```
Open Netpulse
Pause monitoring
Run speed test
Profiles ►  Home ✓  / Office / …
HUD enabled ✓
Strip enabled ✓
————
Exit
```

### 11.6 Dynamic icon generation

Render with WPF `RenderTargetBitmap` or GDI+ `Bitmap` 32×32 and 16×16. Support high DPI (64×64). Cache until the displayed integer ping or color changes. Do not redraw 20 times per second.

---

## 12. MAIN WINDOW

Title: `Netpulse`. Icon: a simple pulse/network mark (generate a decent .ico, 16–256).

Tabs or a left nav (prefer left nav, compact):

1. **Dashboard**
2. **Targets**
3. **Log**
4. **Statistics**
5. **Speed tests**
6. **Settings**

### 12.1 Dashboard

- Status header: Online / Degraded / Down, duration, profile, adapter
- Cards: Ping (current, min/avg/max 5m), Loss 1m/5m/1h, Jitter, NIC ↓↑, Last LibreSpeed
- Chart: ping vs time (5m / 1h / 24h toggle)
- Chart: throughput 5m
- Outage timeline for today (thin bars)
- Target table: name, host, last RTT, last status, 5m loss

### 12.2 Targets / Profiles editor

- List of profiles, active radio, duplicate, delete (cannot delete last profile)
- Target grid: add/remove, enable, role, host validation
- Probe button: ping once now
- Gateway “Detect” button

### 12.3 Log

- Virtualized `ListView` / `DataGrid`
- Columns: Time (local), Level, Category, Message
- Categories: Outage, Ping, Threshold, Adapter, Speedtest, Profile, App
- Filter: text search, category, date
- Export visible rows to CSV
- Auto-scroll toggle

### 12.4 Statistics

Time buckets: **Hour / Day / Week / Custom range**

For the selected bucket and profile (or all profiles):

| Metric | How |
|---|---|
| Avg / Min / Max ping | successful pings only |
| Median ping | from minute aggregates |
| Loss % | failures / attempts |
| Outage count | |
| Outage total duration | |
| Longest outage | |
| NIC bytes down/up | summed |
| Speedtest count, best down/up | |

UI: a table + a chart appropriate to the bucket (hourly points for a day, daily bars for a week, etc.).

“This week” = Monday 00:00 local to now (ISO week). Setting to switch Sunday-start if needed; default Monday.

All timestamps stored **UTC**, displayed **local**.

### 12.5 Speed tests page

- Big Run button, progress (downloading / uploading / ping), live Mbps
- Server URL field (bound to settings)
- History table

### 12.6 Settings page

Groups: General, Adapter, Monitoring, Tray & HUD, Notifications, LibreSpeed, Data, About

Include:

- Start with Windows (HKCU Run or Startup folder shortcut — prefer `Microsoft.Win32` Run key `Netpulse` = quoted exe path)
- Open window on start
- Adapter dropdown
- Units
- Tray checkboxes matching settings.json
- HUD / strip / flyout toggles
- Notification mutes per type + Mute all
- Quiet hours
- Retention numbers
- Buttons: Open data folder, Export all CSV, Vacuum database, Reset settings
- About: version, license, “ICMP may be blocked by policy”

Window remembers size/position. Min size 900×600.

---

## 13. NOTIFICATIONS

Use Windows toast via `Microsoft.Toolkit.Uwp.Notifications` **if** compatible with unpackaged .NET 10 desktop, or `ToastNotificationManagerCompat`. If that package fights unpackaged apps, fall back to `NotifyIcon.ShowBalloonTip`. Never use `MessageBox` for toasts.

Rules:

- Respect `muteAll`, per-type flags, and quiet hours.
- Deduplicate: do not toast “high ping” more than once per 10 minutes per target.
- Outage start/end always allowed to toast if those flags are on (still respect muteAll and quiet hours).
- Speedtest complete: one toast with down/up numbers.
- No sound spam; use default notification sound only for outage start.

---

## 14. SQLITE SCHEMA

File: `%AppData%\Netpulse\data\netpulse.db`

Use WAL mode, `synchronous=NORMAL`, `busy_timeout=5000`.

```sql
CREATE TABLE schema_info (
  version INTEGER NOT NULL
);

CREATE TABLE ping_samples (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  ts INTEGER NOT NULL,          -- unix ms UTC
  profile_id TEXT NOT NULL,
  target_id TEXT NOT NULL,
  rtt_ms REAL NULL,             -- null if fail
  ok INTEGER NOT NULL,          -- 0/1
  status TEXT NOT NULL
);
CREATE INDEX ix_ping_ts ON ping_samples(ts);
CREATE INDEX ix_ping_profile_ts ON ping_samples(profile_id, ts);

CREATE TABLE ping_minute (
  ts_minute INTEGER NOT NULL,   -- unix ms truncated to minute
  profile_id TEXT NOT NULL,
  target_id TEXT NOT NULL,
  avg_rtt REAL,
  min_rtt REAL,
  max_rtt REAL,
  ok_count INTEGER NOT NULL,
  fail_count INTEGER NOT NULL,
  PRIMARY KEY (ts_minute, profile_id, target_id)
);

CREATE TABLE ping_hour (
  ts_hour INTEGER NOT NULL,
  profile_id TEXT NOT NULL,
  target_id TEXT NOT NULL,
  avg_rtt REAL,
  min_rtt REAL,
  max_rtt REAL,
  ok_count INTEGER NOT NULL,
  fail_count INTEGER NOT NULL,
  PRIMARY KEY (ts_hour, profile_id, target_id)
);

CREATE TABLE ping_day (
  ts_day INTEGER NOT NULL,
  profile_id TEXT NOT NULL,
  target_id TEXT NOT NULL,
  avg_rtt REAL,
  min_rtt REAL,
  max_rtt REAL,
  ok_count INTEGER NOT NULL,
  fail_count INTEGER NOT NULL,
  PRIMARY KEY (ts_day, profile_id, target_id)
);

CREATE TABLE nic_samples (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  ts INTEGER NOT NULL,
  adapter_id TEXT NOT NULL,
  recv_bps REAL NOT NULL,
  sent_bps REAL NOT NULL
);
CREATE INDEX ix_nic_ts ON nic_samples(ts);

CREATE TABLE nic_minute (
  ts_minute INTEGER NOT NULL,
  adapter_id TEXT NOT NULL,
  avg_recv_bps REAL,
  avg_sent_bps REAL,
  max_recv_bps REAL,
  max_sent_bps REAL,
  bytes_recv INTEGER,
  bytes_sent INTEGER,
  PRIMARY KEY (ts_minute, adapter_id)
);

CREATE TABLE outages (
  id TEXT PRIMARY KEY,
  started_ts INTEGER NOT NULL,
  ended_ts INTEGER NULL,
  cause TEXT NOT NULL,
  profile_id TEXT NOT NULL,
  adapter_id TEXT,
  detail TEXT
);
CREATE INDEX ix_outages_started ON outages(started_ts);

CREATE TABLE events (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  ts INTEGER NOT NULL,
  level TEXT NOT NULL,          -- Info, Warn, Error
  category TEXT NOT NULL,
  message TEXT NOT NULL
);
CREATE INDEX ix_events_ts ON events(ts);

CREATE TABLE speedtests (
  id TEXT PRIMARY KEY,
  started_ts INTEGER NOT NULL,
  finished_ts INTEGER,
  server TEXT,
  down_mbps REAL,
  up_mbps REAL,
  ping_ms REAL,
  jitter_ms REAL,
  bytes_down INTEGER,
  bytes_up INTEGER,
  error TEXT,
  profile_id TEXT,
  adapter_id TEXT
);
```

### 14.1 Write path

- In-memory queue, batch INSERT every 2 seconds or 100 rows.
- Do not INSERT on the UI thread.
- Downsample: every minute, aggregate raw → ping_minute / nic_minute. Every hour, roll minutes into ping_hour. Every day, roll hours into ping_day.
- Retention job hourly: DELETE raw older than rawSamplesDays, etc. Then `PRAGMA incremental_vacuum` occasionally.

### 14.2 Stats queries

Statistics tab **must** use aggregates (minute/hour/day), not scan weeks of raw samples. Raw is for the 5-minute live chart and forensics.

---

## 15. EVENT LOG (PRODUCT LOG)

Every notable thing becomes an `events` row **and** appears in the Log tab:

- app start/stop
- profile changed
- adapter changed / gateway changed
- ICMP fallback to TCP
- outage start/end with duration
- threshold crossed (high ping / high loss) with hysteresis (cross warn, recover below warn-10% or ping-10ms)
- speedtest start/finish/error
- settings reset
- DB retention run (debug level, hidden unless filter shows Debug)

Optional rolling text file: `%AppData%\Netpulse\logs\netpulse-YYYYMMDD.log` for crashes. NLog/MEL simple file, 7 files max.

---

## 16. PERFORMANCE AND THREADING

- UI thread: WPF only. ViewModels receive metrics via `IProgress` or `SynchronizationContext` or `IMessenger` at **UI refresh 4 Hz max** even if ping is 1 Hz or NIC is 2 Hz.
- Ping service: async, `ConfigureAwait(false)` in Core.
- SQLite: single writer connection (or serialized). Readers may share.
- Charts: bind to pre-aggregated observable collections; do not give LiveCharts 100k points. Cap live series at ~360 points (e.g. 1 hour at 10s step).
- No Thread.Sleep on UI. No busy loops.

---

## 17. SECURITY AND PRIVACY

- No telemetry.
- No uploading logs.
- Speedtest only talks to the configured LibreSpeed base URL.
- Do not run as admin. Do not add firewall rules automatically; README explains that Windows Firewall usually allows outbound ICMP for users; some policies block it.
- Quote paths in autostart registry.
- Parameterized SQL only.
- Do not store secrets. If you later add a custom header for a private LibreSpeed, put it in settings.json with a comment in README.

---

## 18. PACKAGING AND DELIVERY

Both are required.

### 18.1 Portable

```
dotnet publish src/Netpulse.App -c Release -r win-x64 --self-contained true -p:PublishSingleFile=false -p:IncludeNativeLibrariesForSelfExtract=true
```

Ship a folder: `Netpulse.exe`, DLLs, README. User can run from anywhere. Data still in AppData (not next to exe) so moving the folder does not fork the DB. Setting “portable mode” (optional): if `portable.flag` sits next to exe, use `.\data` instead of AppData — implement this; useful for USB.

### 18.2 Installer (Inno Setup)

- AppId unique GUID
- Default dir `{autopf}\Netpulse`
- Tasks: desktop icon, **start with Windows** (optional task)
- Installs the published self-contained build
- Uninstall removes app files; **ask** whether to delete AppData
- Version from the assembly
- 64-bit only
- Close Netpulse if running before install (AppMutex matching the mutex name)

### 18.3 README.md must include

- What Netpulse is
- Requirements (Windows 10/11 x64)
- Portable vs installer
- Build commands
- ICMP / corporate firewall notes
- How to set a LibreSpeed server
- Where data lives
- How to export CSV

---

## 19. UI VISUAL DESIGN (V1)

- Dark background `#1B1D21`, cards `#24262B`, accent `#3DDC97` (ok), warn `#F5C542`, bad `#F07178`, text `#E8EAED`
- No acrylic required; slight card corner radius 8
- Segoe UI
- No emoji in the UI
- Tray HUD uses the same palette
- High contrast: if `SystemParameters.HighContrast`, fall back to system colors
- 100%, 125%, 150%, 200% DPI tested conceptually (use WPF units, not physical pixels)

Main window is **not** required on the taskbar when only tray+HUD are used; when open, it is a normal window.

---

## 20. TESTS (XUNIT)

Minimum:

- Loss percentage math
- Outage open/close hysteresis
- Aggregate ping status color decisions
- Downsample minute/hour
- Retention cutoff
- Profile JSON round-trip
- LibreSpeed Mbps calculation from bytes/time (pure function)
- TCP vs ICMP status mapping

No UI automation required in v1.

---

## 21. IMPLEMENTATION ORDER (DO THIS SEQUENCE)

**M0 — Skeleton**  
Solution, WPF app, mutex, tray icon (static), Exit works, AppData folders, settings defaults.

**M1 — Ping**  
Hosted ping service, one target, dashboard numbers, log failures, SQLite raw samples.

**M2 — Profiles**  
Multiple targets, switch profiles, gateway detect, thresholds, status color on icon.

**M3 — Loss, jitter, outages**  
Ring buffers, outage table, toasts, log.

**M4 — NIC speed**  
Adapter picker, live ↓↑, nic_samples.

**M5 — Tray surfaces**  
Dynamic icon number, HUD row, sparkline strip, flyout. This milestone is **non-negotiable** and must match §11.

**M6 — Statistics**  
Aggregates, hour/day/week UI, export CSV.

**M7 — LibreSpeed**  
Client, UI, history, schedule, metered guard.

**M8 — Polish**  
Autostart, portable flag, Inno Setup, README, retention job, pause, quiet hours.

Do not skip M5. A window-only app is a failed delivery.

Do not stop between milestones. M0 through M8 is one job. After M8, run the §22 checklist and fix gaps until every box is true.

---

## 22. ACCEPTANCE CRITERIA

The product is done when all of the following are true:

1. Running Netpulse shows a tray icon with live ping (integer ms) and color status without opening the window.
2. HUD (default on) shows ping, loss, down, up, and outage/up state in one glance near the tray.
3. Strip graph and flyout both exist and can be toggled independently; both modes work.
4. User can define profiles with multiple hosts and switch from the tray.
5. Packet loss % matches reality (pull the cable: loss/outage; plug in: recovery toast and outage closed).
6. Unplugging NIC or killing Wi-Fi opens an outage; restoring closes it with duration.
7. NIC throughput moves when downloading a file in a browser.
8. LibreSpeed run completes against a configured server and stores Mbps down/up/ping.
9. Statistics show hour, day, and week views with ping, loss, outage count/duration.
10. Log tab lists outages and threshold events; CSV export works.
11. Close window ≠ exit. Exit from tray. Second instance focuses existing app.
12. Optional autostart works for current user.
13. Portable folder and Inno installer both produced.
14. Idle CPU is low; no admin required; no data leaves the machine except ICMP/TCP to targets and HTTP to LibreSpeed server.
15. Mute all actually silences toasts; per-type mutes work.
16. App survives overnight: DB does not grow unbounded thanks to retention.

---

## 23. NON-GOALS (DO NOT BUILD)

- Linux/macOS
- Web dashboard / embedded Kestrel
- User accounts, cloud sync, GitHub login
- Ookla official Speedtest, Fast.com scraping, NirSoft tools
- Packet capture, DPI, traceroute GUI (traceroute later maybe — not v1)
- QoS / traffic shaping / killing other apps’ network
- Game anti-cheat style overlay in 3D apps (HUD hide on fullscreen is enough)
- Plugin system
- Auto-updater CDN
- Ads, sponsors, crypto, miners
- Collecting Wi-Fi passwords or other credentials

---

## 24. ERROR COPY (EXAMPLES)

- “ICMP ping blocked (Windows policy or firewall). Switching to TCP connect on port 443.”
- “Adapter ‘Wi-Fi’ went away. Switched to ‘Ethernet’.”
- “LibreSpeed server returned 404. Check base URL (need /backend/garbage.php or /garbage).”
- “Database was corrupted. Restored defaults; old file saved as netpulse.db.bak.”
- “Cannot bind tray icon. Another Netpulse may be stuck. Check Task Manager.”

---

## 25. CODE STYLE

- Nullable reference types enabled
- async all the way for IO
- MVVM: Views have almost no logic; ViewModels in App; Core has zero WPF types
- `record` types for DTOs
- ConfigureAwait(false) in Core
- No emojis in source
- No commented-out code
- File-scoped namespaces
- Meaningful names: `OutageTracker`, not `Mgr1`

---

## 26. COMPLETION BAR — YOU ARE NOT DONE UNTIL ALL OF THIS EXISTS

The repository must contain the **full** application: M0–M8, not a subset. Tray + ping + HUD are the priority **order**, not an excuse to omit statistics, LibreSpeed, retention, autostart, portable publish, or the Inno Setup script.

When you stop, the user must be able to:

```
dotnet restore
dotnet build
dotnet test
dotnet run --project src/Netpulse.App
```

and immediately see a tray icon, HUD (ping, loss, down, up, outage state), sparkline strip, and flyout, with ping to the active profile (default includes 1.1.1.1). The main window must include Dashboard, Targets/Profiles, Log, Statistics (hour/day/week), Speed tests, and Settings. SQLite must be writing. Mute, pause, autostart, portable flag, README, LICENSE, and `installer/netpulse.iss` must exist.

If anything in §22 is missing, you are not finished — keep going.

---

## 27. DECISIONS ALREADY MADE (DO NOT RE-ASK)

| Topic | Decision |
|---|---|
| OS | Windows only |
| UI stack | C# WPF .NET 10 |
| Hosts | Profiles with multiple targets |
| Tray content | Ping, loss, network speed, outages; optional mini graph |
| Speed | Live NIC throughput **and** LibreSpeed tests |
| Chrome | Tray + main window |
| Mini graph | **Both**: always-available strip **and** flyout |
| Toasts | All event types + mute (global, per-type, quiet hours) |
| Speedtest engine | LibreSpeed |
| Distribution | Portable **and** installer |
| Language of product v1 | English UI |
| Admin | Not required |
| Cloud | None |

---

END OF PROMPT. Build **all** of Netpulse now. Do not wait. Do not ask. Do not stop until §22 is fully satisfied.
