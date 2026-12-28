# 02 — Competitor & Baseline Research: Task Managers and System Monitors

| Field | Value |
| --- | --- |
| Status | Research draft for swarm integration — no product code, build, test, or local execution performed |
| Product | **Task Manager RS** — standalone native Windows 11 Task Manager, English UI |
| Platform | Windows 11 22H2+ · Win32 + `windows-rs` + Direct2D/DirectWrite · desktop only |
| Parity reference | Installed Windows Task Manager **10.0.26100.7462** on Windows 11 **build 26100** (24H2) [L1] |
| Evidence rule | `[n]` = full URL in **§10 Sources**; `[L1]`/`[L2]` = local project files. Statements marked **[Unverified]** are not proven by the cited public source or the captured reference. **Analysis/recommendation** labels are ours, not competitor claims. |

> **Research boundary:** This document is a planning input only. It records public documentation, public source/licensing pages, and the project's read-only audit. It does not claim a rendered UI, passing test, or verified API behavior. The reference Task Manager's other tabs were not captured because the installed app runs elevated/protected; only the Processes page was available in the audit [L1].

---

## 0. Executive summary

1. **The parity target is the Windows 11 22H2+ redesign, measured on 24H2 build 26100.7462.** That build is the 9 December 2025 KB5072033 servicing level for the 24H2/25H2 line (OS build 26100.7462) [9][L1]. It already includes the March 2025 CPU-metric standardization and optional `CPU Utility` column [9][10], but it predates the May 2026 NPU/Isolation columns added in builds 26100.8524/26200.8524 [11]. Parity should therefore be measured against 26100.7462; NPU and Isolation should be forward-compatible additions gated by OS build/hardware.
2. **Windows 11 Task Manager is a shell, not just a table.** Its 22H2 redesign added a left navigation pane, a per-page command bar, theme matching, Efficiency mode, and a Settings page [4][13][L1]. By 23H2 it had process filtering, independent theme settings, and an Efficiency-mode confirmation opt-out [5][15]. The shell, search, command bar, shortcuts, and Settings persistence are part of parity — not polish.
3. **Efficiency mode has exact OS semantics.** Microsoft documents it as lowering the process base priority to low and applying EcoQoS; it is not suspend and not termination [18][19][20]. It applies to a single process, is unavailable for core Windows processes, shows a leaf icon, and can be applied from Processes or Details [12][13][18]. A parity implementation must reproduce both the effect and the state presentation.
4. **The reference build uses revised CPU accounting.** KB5053656 (March 2025) and KB5072033 (December 2025) state that Processes, Performance, and Users now use standard CPU metrics consistent with industry tools, with the old Processes value preserved as optional `CPU Utility` on Details [9][10]. The exact formula is not published in those pages — **[Unverified]**, must be measured against the reference.
5. **Process Explorer is the deep-inspection benchmark, not the mainstream UX benchmark.** It contributes process tree, lower handle/DLL pane, Find Window's Process, column sets, signature/security detail, System Information graphs, and optional VirusTotal lookup [23][26][29][30][31][34]. It is proprietary freeware [24][25] and, when elevated, uses a kernel driver (`PROCEXP152.SYS`) that security researchers have documented as abused in BYOVD attacks [32][33]. We should borrow inspection ideas, not the driver model.
6. **System Informer is the feature-breadth benchmark — and the brief's GPL premise needs correction.** Current System Informer is **MIT-licensed**, not GPL: the repository switched from GPL-3.0 to MIT in commit `c6e44b2` on 14 June 2022 [38][39][94]. The predecessor **Process Hacker 2.x** was GPLv3 with a linking exception [45]. System Informer's optional signed kernel driver (`KSystemInformer.sys`) and plugin DLLs are the main reasons not to copy its architecture [40][41][46].
7. **Linux monitors contribute focused interaction patterns, not a visual target.** htop teaches keyboard-first filtering, tagging, follow, pause, and tree toggles [48]; btop teaches presets, pause/follow banners, process detail, and mouse/keyboard parity [50]; GNOME System Monitor teaches a clear “End Process” vs “Force Stop” distinction and open-files/memory-map inspection [53][54][55]; Mission Center teaches app grouping, service details, a minified summary view, and hardware-accelerated graphs [59][60][62][63]. All four are GPL-2.0+/GPL-3.0+ or Apache-2.0, so ideas only — no code/assets.
8. **macOS Activity Monitor contributes health-first signals and diagnostics.** Memory Pressure, Energy Impact, Dock live graphs, grouping presets, Sample Process (3 s), Spindump, and System Diagnostics are the standout ideas [66][67][68][69][73][74][75][76]. Its 5-second default refresh is slower than Task Manager's normal cadence, and its macOS-specific energy metrics do not map one-to-one to Windows [69][75].
9. **What to adopt:** the Windows shell and command bar; exact Efficiency mode; process tree and grouping; search/filter; saved per-tab columns; a searchable column chooser; a safe “graceful vs force” action model; a persistent status/freshness line; pause/follow; diagnostic drawers for dumps and wait chains; tray/mini graph; and resilient settings.
10. **What to avoid:** kernel drivers and background services; plugin DLL loading; default-on malware hash uploads; dense expert-only defaults; non-native GTK/TUI/macOS styling; hidden destructive actions; and copying any proprietary or GPL code, icons, strings, themes, or screenshots. Clean-room behavioral parity is the rule (§8).

---

## 1. Windows 11 Task Manager — official feature and UX baseline

### 1.1 Observed build and evidence status

- **Source of truth:** `Taskmgr.exe` file version **10.0.26100.7462**, Windows 11 Home Single Language **10.0.26100**, build **26100** (24H2), 64-bit, `en-US`; captured 2026-12-28 in dark theme [L1].
- **Build mapping:** Microsoft's KB5072033 (9 December 2025) lists OS builds **26200.7462 and 26100.7462** for Windows 11 25H2/24H2 [9]. The 26100 line is the 24H2 reference used by the project audit [L1].
- **Screenshot coverage:** only the **Processes** page was captured (974×875 crop), because the installed Task Manager runs elevated/protected and shell automation was denied by UIPI [L1]. Other page layouts and command-bar contents below are documented from public sources and flagged where they are third-party or **[Unverified]** for this exact build.
- **Why the build matters:** the 26100.7462 servicing level includes the CPU metric change from KB5053656 (March 2025) and KB5072033 (December 2025) [9][10], live kernel dump support (available since July 2023, build 22621.1992+) [3], and the 23H2-era filtering/theme/efficiency-dialog changes [5][15]. It does **not** include the NPU/Isolation columns announced for builds 26100.8524/26200.8524 in May 2026 [11].

### 1.2 Shell, navigation, and visual language

**Observed in the reference Processes capture [L1]:**

- Left sidebar with **Processes, Performance, App history, Startup apps, Users, Details, Services**, and **Settings** pinned at the bottom.
- Centered top search field with placeholder **“Type a name, publisher, or PID to search”**.
- Page header **“Processes”** followed by command bar **Run new task**, **End task**, **Efficiency mode**, and an ellipsis overflow.
- Table columns: **Name, Status, CPU, Memory, Disk, Network**; aggregate totals appear above the column names; resource cells have heatmap tint; grouped rows use chevrons; **Brave Browser (15)** shows a green leaf (Efficiency mode) and **Phone Link (3)** shows a pause glyph (suspended).
- No traditional menu bar is visible; the command bar and overflow replace it in the redesigned shell. Third-party 22H2 coverage says the old File/Options/View menu bar was split among the command bar, a Processes overflow menu, and the Settings page [84].
- Rows are compact (about 25 px in the crop, visual estimate), numeric columns are right-aligned, and the app is in dark theme [L1].

**Publicly documented:**

- Windows 11 22H2 added “a new command bar … to each page,” automatic matching of the system-wide theme, Efficiency mode, and an updated UX [4]. The redesign was first flighted in Insider build 22557 with a hamburger-style navigation bar, new Settings page, command bar, dark theme, and Efficiency mode [13].
- **Run new task** was made available on all pages in build 22579 [17]; the official 22H2 Learn summary and the April 2022 Insider webcast describe it as the common command on every page [4][13].
- Build 25247 added an independent Task Manager theme choice regardless of the Windows theme, themed in-app dialogs (except “Run new task” and Properties at that time), process filtering, and the Efficiency-mode dialog opt-out [15]. Windows 11 23H2's official “what's new” lists **process filtering, theme settings, and the ability to opt out of Efficiency-mode notification** [5].
- **Mica and rounded corners:** The 22H2 redesign is widely reported by hands-on coverage to use Mica and rounded corners [78][84]. Microsoft's own 22H2 “what's new” page says only “updated the user experience” and theme matching [4], and the official design guidance describes Mica for long-lived window/title-bar surfaces and system-rounded window corners [21][22]. **Status:** rounded corners are visible in the captured window; Mica is **reported but not proven** by the reference screenshot or Microsoft's Task Manager release notes — **[Unverified]**.
- **Compact view:** third-party 22H2 coverage says the old compact “Fewer details” mode was removed [78][84]. Microsoft's general Task Manager troubleshooting article still describes a condensed first-open view with “More details” [2]. Treat this as version-dependent; the observed 26100.7462 capture shows the full shell [L1].
- **Heatmap accent:** third-party coverage says heatmap colors follow the Windows accent color, falling back to blue when contrast is poor [78]. The reference capture shows accent-tinted cells, but the exact token mapping was not measured [L1].

**Design takeaway for Task Manager RS:** parity means matching the **eight-destination shell, command bar, search placement, grouped table, aggregate headers, status glyphs, and theme behavior** — not cloning Microsoft's bitmap assets. Use Microsoft's Win32 design guidance for Mica/rounded corners where appropriate [21][22], while keeping the content canvas opaque and legible.

### 1.3 Pages and what each must do

| Page | What it shows | Key columns / actions | Sources |
| --- | --- | --- | --- |
| **Processes** | Apps, background processes, and Windows processes; grouped process tree with aggregate resource use | Default: Name, Status, CPU, Memory, Disk, Network. Optional: Type, Publisher, PID, Process Name, Command Line, GPU, GPU Engine, Power usage, Power usage trend, and (post-baseline) NPU/Isolation. Actions: Run new task, End task, Efficiency mode, Restart (eligible apps such as Explorer), Resource values, Create dump file, Go to details, Open file location, Search online, Properties, Switch to, Provide feedback | [1][L1][77][80][82][83] |
| **Performance** | Live hardware overview: CPU, Memory, Disk, Ethernet/Wi-Fi, GPU; separate resource views and graphs | CPU: utilization, speed, processes, threads, handles, uptime, cores/logical processors, virtualization, caches; graph modes for overall/logical processors/NUMA, kernel times, graph summary. Memory: in use, available, committed, cached, paged/non-paged pool, composition graph, RAM speed/slots/form factor/hardware reserved. Disk: active time, average response time, read/write speed, capacity, type, system disk/page file. Network: send/receive, adapter, SSID, connection type, IPv4/IPv6, signal strength, network details. GPU: utilization by engine, dedicated/shared memory, driver, DirectX version. Link to Resource Monitor | [11][79][81][82][83] |
| **App history** | Per-app cumulative resource usage over time; Store apps by default, all processes when “Show history for all processes” is enabled | CPU time, network, metered network, tile updates; optional non-metered network, downloads, uploads. Delete usage history. Open/switch to selected app | [77][82][83] |
| **Startup apps** | Apps registered to launch at sign-in, with measured startup impact and enable/disable control | Name, Publisher, Status, Startup impact; optional Startup type, Disk I/O at startup, CPU at startup, Running now, Disabled time, Command line. Actions: Enable/Disable, Properties, Open file location, Search online. Official impact definitions: None = disabled; Not Measured = enabled but no data; Low = CPU <300 ms and disk <292 KB; Medium = CPU <1 s and >300 ms, or disk <3 MB and >292 KB; High = CPU >1 s or disk >3 MB | [1][6][77][80] |
| **Users** | Signed-in user sessions with aggregate resource use and expandable per-user processes | User, Status, CPU, Memory, Disk, Network, GPU/GPU engine; optional ID, Session, Client Name. Actions: Expand, Connect, Disconnect, Sign off, Send message, Switch user account, Manage user account. Disconnect keeps apps running; Sign off ends the session and can lose unsaved work | [1][77][80][82][83] |
| **Details** | Flat list of every process (apps and background) with advanced per-process data | Default includes Name, PID, Status, User name, CPU, Memory (active private working set), Architecture, Description. Optional columns include Package name, Session ID, Job object ID, CPU time, CPU Utility, Cycle, Working set/peak/delta, private/shared working set, commit size, paged/non-paged pool, page faults, base priority, handles, threads, user/GDI objects, I/O, GPU/GPU engine, dedicated/shared GPU memory, UAC virtualization, and post-baseline NPU/Isolation. Actions: End task, End process tree, Set priority, Set affinity, Analyze wait chain, UAC virtualization, Create dump file, Go to service(s), Open file location, Search online, Properties | [2][80][82][83][85][9][11] |
| **Services** | Installed Windows services with process ID, description, status, and group | Actions: Start, Stop, Restart, Open Services, Go to details, Search online. Task Manager does not expose service startup type; use the Services console for that | [1][79][80][83] |
| **Settings** | Task Manager preferences, not system settings | Appearance; General: default start page, real-time update speed, window management, other options; Advanced: live kernel memory dump options; Reset all settings to default; Feedback | [1][3][15][80][84][86] |

> **Build-specific note:** The NPU/NPU Engine/NPU memory and Isolation columns in the Details row are **not** part of the 26100.7462 baseline; they were announced for builds 26100.8524/26200.8524 in May 2026 [11]. The `CPU Utility` column **is** in the baseline's servicing lineage [9][10].

### 1.4 Command bar and context menus

**Official baseline**

- Each page has a command bar for common page actions; **Run new task** is available on every page [4][13][17].
- The Processes command bar in the reference capture is observed as **Run new task / End task / Efficiency mode / …** [L1]; third-party 22H2 coverage describes the same four controls, with the overflow holding view actions [78].
- **Access keys** are shown when Alt is pressed; `Alt+N`, `Alt+E`, and `Alt+V` are documented for Run new task, End task, and Efficiency mode [14].

**Page and context actions (third-party and docs; exact set may vary by build)**

| Surface | Actions to provide for parity | Sources |
| --- | --- | --- |
| Processes | Run new task; End task (or Restart for eligible processes such as Windows Explorer); Efficiency mode; overflow view controls (Group by type, Expand all, Collapse all, status values). Right-click: Expand/Collapse, Switch to/Bring to front, Minimize/Maximize (window rows), Restart (eligible), End task, Resource values → Memory/Disk/Network → Values or Percents, Create dump file, Go to details, Open file location, Search online, Properties, Provide feedback | [L1][77][78][80][81][82][83] |
| Performance | Run new task; graph context actions: Change graph to (overall / logical processors / NUMA / multiple engines), Show kernel times, Graph summary view, View network details, Copy, View → other resources, Open Resource Monitor | [79][81][82][83] |
| App history | Run new task; open/switch to selected app; Delete usage history; column selection | [77][82][83] |
| Startup apps | Run new task; Enable/Disable selected app; Properties; overflow: Open file location, Search online; column selection | [77][80] |
| Users | Run new task; Disconnect; manage user accounts; overflow; context: Expand, Connect, Disconnect, Sign off, Send message, Switch user account, Manage user account | [77][82][83] |
| Details | Run new task; End task; context: End process tree, Set priority (Realtime/High/Above normal/Normal/Below normal/Low), Set affinity, Analyze wait chain, UAC virtualization, Create dump file, Go to service(s), Open file location, Search online, Properties; column chooser / Select columns | [2][80][82][83][85] |
| Services | Run new task; Start/Stop/Restart; overflow; context: Open Services, Go to details, Search online | [79][80][83] |
| Settings | Appearance; default start page; update speed; window management; other options; live kernel dump options; reset defaults; feedback | [1][3][15][80][84][86] |

**Important safety semantics**

- **End task** on an app row is the mainstream “close this app” action; **End process tree** on Details explicitly kills the process and its descendants [80][83]. These must not look interchangeable.
- **Restart** is offered for eligible processes such as Windows Explorer and replaces End task in the command bar when selected; it is a restart, not a kill-and-leave-dead [77][78][83].
- **Sign off** terminates a user session and can lose unsaved work; **Disconnect** leaves the session and apps running [80][82][83]. Confirmations must explain this difference.
- **Create dump file** for a user-mode process writes to `%LOCALAPPDATA%\Temp`; **Create live kernel memory dump file** is offered on the System process, requires administrator rights, and writes to `%LOCALAPPDATA%\Microsoft\Windows\TaskManager\LiveKernelDumps` [3]. A completion dialog shows the path and **Open File Location** [3].

### 1.5 Search and filtering

- Build 25247 introduced the filter: match **binary name, PID, or publisher name**; the algorithm matches all possible matches and shows them on the current page; the filter remains applied when switching pages; `Alt+F` focuses the filter box [15].
- Build 25272 added `Ctrl+F` focus and an explicit “no matching results” state, and fixed publisher matching, service filtering, and new processes slipping into a filtered list [16].
- A later Beta build notes that pressing the down arrow from the search box moves keyboard focus into the results [89].
- The observed 26100.7462 placeholder is **“Type a name, publisher, or PID to search”** [L1].
- **Not documented / [Unverified]:** a result count, filter chips, token syntax (`pid:`, `publisher:`), fuzzy matching, or per-page saved filters. These are additive opportunities, not parity requirements.

### 1.6 Keyboard shortcuts

**Documented by Microsoft or Windows Insider posts**

| Shortcut | Action | Source |
| --- | --- | --- |
| `Ctrl+Shift+Esc` | Open Task Manager directly | [7][8] |
| `Ctrl+Alt+Del` | Open security screen, from which Task Manager can be chosen | [7] |
| `Alt+N` | Run new task | [14] |
| `Alt+E` | End task | [14] |
| `Alt+V` | Toggle Efficiency mode | [14] |
| `Alt` (tap) | Show access-key letters on command-bar buttons | [14] |
| `Delete` | End the selected process | [14] |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Cycle pages forward/backward | [14] |
| `Alt+F` | Focus the filter box (build 25247) | [15] |
| `Ctrl+F` | Focus the search box (build 25272 and later) | [16] |
| Down arrow from search | Move focus into results | [89] |
| `Alt+underlined letter` | Invoke a menu/command access key | [7] |
| `F10` / `Shift+F10` | Activate menu bar / open context menu | [7] |
| `Alt+F4` | Close the active window | [7] |

**Third-party / build-dependent**

- `Ctrl+PageUp` / `Ctrl+PageDown` cycle pages [88].
- Holding `Ctrl` temporarily freezes the live Processes view [77].
- `Alt+A` toggles Always on top from the Settings page [90].
- **[Unverified]:** whether every shortcut works identically in 26100.7462 when focus is inside the table, search box, or a dialog. This must be validated in the RDP UI pass.

### 1.7 Efficiency mode — exact behavior to reproduce

| Aspect | Required behavior | Sources |
| --- | --- | --- |
| Mechanism | Lower the process base priority to **low** and set QoS to **EcoQoS**. Microsoft's API guidance maps EcoQoS to `SetProcessInformation(ProcessPowerThrottling)` with `PROCESS_POWER_THROTTLING_EXECUTION_SPEED`; the DevBlog states Efficiency mode reduces base priority to low and applies EcoQoS | [18][19][20] |
| Scope | Applied to an **individual process**, not an entire process group. Expand a grouped app and apply to a child; core Windows processes and unsupported groups show the action greyed out | [12][13][18] |
| Entry points | Processes command bar, right-click, and Details tab (same behavior works in Details per Microsoft's DevBlog) | [13][18] |
| Confirmation | First application prompts; user can check **Don't ask me again**; the setting page can also opt out of the prompt | [12][15] |
| Status icon | Green **leaf** in the Status column; the parent app shows a leaf when a child process is in Efficiency mode. A **pause** glyph marks a suspended process | [12][13][18] |
| Self-applied state | Apps such as Edge and Chrome can enter a similar low-priority/power-efficient state themselves; Task Manager shows the leaf even when the user did not apply it | [18] |
| Clearing | Toggling the action off removes the leaf; third-party coverage reports restarting the app clears Efficiency mode | [12][77] |
| Claimed benefit | Microsoft's 2022 DevBlog reports 14%–76% responsiveness improvement (up to ~4×) in its tested contended-CPU scenarios; this is a vendor benchmark, not a guarantee | [18] |

**Assessment:** Efficiency mode is the single most parity-sensitive action. A simple `SuspendProcess` or a priority-only toggle is not parity: the UI must reflect both base-priority and EcoQoS state, show leaves for self-applied processes, and disable the action with an explanation where Windows would grey it out [12][18].

### 1.8 Settings and persistence

**Settings page (documented or observed)**

- **Appearance:** Use system setting / Light / Dark. Build 25247 introduced an independent Task Manager theme; 23H2 lists “theme settings” as an official enhancement [5][15][80]. The launch 22H2 release followed the system theme automatically [4].
- **General — Default start page:** choose the page opened on launch [1][80].
- **General — Real time update speed:** High, Normal, Low, Paused [80][84]. Third-party sources give High = 2 updates/s, Normal = 1/s, Low = every 4 s, Paused = frozen [82][84]. **The exact intervals are [Unverified]** against 26100.7462.
- **Window management:** Always on top, Minimize on use, Hide when minimized [80][84]. “Minimize on use” minimizes Task Manager after using Switch to; “Hide when minimized” leaves a notification-area icon and removes the taskbar button [80][82].
- **Other options:** Show full account name, Show history for all processes, Ask me before applying Efficiency mode [80][84][15].
- **Advanced:** live kernel memory dump options — abort if memory pressure (default), capture hypervisor pages, include nonessential hypervisor pages, capture user pages; restore dump defaults [3][80].
- **Reset all settings to default** with confirmation; Feedback [80][86].

**Persistence — unofficial but important**

- Community reports place the settings file at `%LOCALAPPDATA%\Microsoft\Windows\TaskManager\settings.json`, written when Task Manager closes, containing window size/position, column state, `AlwaysOnTop`, `HideWhenMin`, `ShowFullAccountName`, and similar values [86][87][88][90]. Microsoft's public docs reviewed here do not specify this schema — **[Unverified] / unofficial**.
- A Microsoft Q&A thread reports Task Manager crashing on startup because of a malformed `settings.json`; deleting the file restored launch [35]. This is a user-reported incident, not an official bug statement, but it is a concrete reliability warning.
- **Recommendation:** Task Manager RS should use its own versioned JSON under `%LOCALAPPDATA%\TaskManagerRS\settings.json`, validate on read, write atomically, keep a last-known-good backup, and fall back to defaults with a non-blocking notice. Do not read or write Windows Task Manager's undocumented settings file.

### 1.9 Version-dependent behaviors to gate

| Behavior | Baseline 26100.7462? | Evidence | Planning implication |
| --- | --- | --- | --- |
| 22H2 shell, command bar, theme matching, Efficiency mode | Yes | [4][13] | P0 parity |
| Process filtering (`Alt+F`, later `Ctrl+F`) | Yes | [5][15][16] | P0 parity |
| Independent theme setting + Efficiency prompt opt-out | Yes | [5][15] | P0 parity |
| Standard CPU metrics + optional `CPU Utility` on Details | Yes | [9][10] | P0 parity; exact formula **[Unverified]** |
| Live kernel memory dump | Yes (since July 2023, 22621.1992+) | [3] | P0 parity; elevation required |
| NPU, NPU Engine, NPU memory, GPU neural engines, Isolation | **No** — added in builds 26100.8524/26200.8524 (May 2026) | [11] | P1 forward-compatible optional columns gated by build + hardware; not required for 26100.7462 parity |
| `CPU Utility` old metric | Yes | [9][10] | Include hidden by default on Details |

### 1.10 P0 parity checklist for Task Manager RS

- [ ] Eight destinations in the same order, Settings pinned bottom; collapsible navigation; centered search; per-page command bar and overflow [1][4][13][L1].
- [ ] Processes: Apps / Background processes / Windows processes grouping, expandable process groups, aggregate resource totals in headers, heatmap, leaf/pause/not-responding status presentation, compact rows [1][L1][77][78].
- [ ] Processes columns: Name, Status, CPU, Memory, Disk, Network by default; optional Type, Publisher, PID, Process Name, Command Line, GPU, GPU Engine, Power usage, Power usage trend; Resource values (Values/Percents) [77][80][L1].
- [ ] Processes actions: Run new task, End task, Efficiency mode, Restart for eligible processes, Create dump file, Go to details, Open file location, Search online, Properties, Switch to/Bring to front [77][78][81][83].
- [ ] Performance: CPU, Memory, Disk, Ethernet/Wi-Fi, GPU views with graphs, live stat blocks, graph modes (overall/logical processors/NUMA, kernel times, GPU engines), graph summary, network details, Copy, Open Resource Monitor [79][81][82][83].
- [ ] App history: CPU time, network, metered network; optional columns; Show history for all processes; Delete usage history [77][82][83].
- [ ] Startup apps: impact categories and thresholds, enable/disable, Properties, location, online search, optional columns [6][77][80].
- [ ] Users: sessions, aggregate resource columns, expandable processes, Disconnect vs Sign off, Connect, Send message, Switch/Manage account [77][80][82][83].
- [ ] Details: flat all-process table, default + optional columns, searchable Select columns dialog, drag reorder, CPU Utility, Set priority, Set affinity, UAC virtualization, End process tree, Analyze wait chain, Create dump file, Go to service(s) [2][80][82][83][85][9].
- [ ] Services: name, PID, description, status, group; Start/Stop/Restart; Open Services; Go to details; no fake startup-type editing [1][79][80][83].
- [ ] Settings: appearance, default start page, update speed (High/Normal/Low/Paused), window management, show full account name, show history for all processes, Efficiency prompt opt-out, live kernel dump options, reset, feedback [1][3][15][80][84][86].
- [ ] Search: name/PID/publisher; persists across pages; no-results message; `Ctrl+F`/`Alt+F`; down-arrow to results [15][16][89].
- [ ] Shortcuts: `Ctrl+Shift+Esc`; `Alt+N/E/V`; access keys on Alt; `Delete`; `Ctrl+Tab`/`Ctrl+Shift+Tab`; context-menu key/`Shift+F10`; `Alt+F4` [7][14][16].
- [ ] Efficiency mode: low base priority + EcoQoS, leaf/pause icons, disabled reasons, prompt + “Don't ask me again” [12][13][18][19][20].
- [ ] Dumps: user-mode dump path/dialog; live kernel dump options, admin requirement, memory-pressure abort, completion dialog with Open File Location [3].
- [ ] Wait chain: Details, running process only, “running normally” message, tree with checkboxes and End process [2].
- [ ] Dark/light theme, high contrast, DPI scaling, keyboard/UIA accessibility, and no-admin-by-default behavior.
- [ ] Build gating: `CPU Utility` present; NPU/Isolation hidden unless OS build/hardware supports them [9][11].

---

## 2. Sysinternals Process Explorer

### 2.1 Snapshot and positioning

- Current public page: **Process Explorer v17.22**, published 9 December 2026, 4.2 MB, runs on **Windows 11 and higher** / Windows Server 2019 and higher [23]. The v17.22 update “adds GPU usage details” [28].
- Positioning: “advanced process, DLL and handle viewing utility” and a Task Manager replacement for experts [23][26]. It is **portable**: download and run `procexp.exe` [23].
- Core model: two sub-windows — the top window lists active processes and owning accounts; the bottom window switches between **handle mode** (handles opened by the selected process) and **DLL mode** (loaded DLLs and memory-mapped files); search finds which processes hold a handle or have loaded a DLL [23].

### 2.2 Feature set

| Area | What Process Explorer offers | Sources |
| --- | --- | --- |
| Process tree & ownership | Process tree, owning account, parent/child relationships, autostart location column/property, restart services, process properties | [23][31] |
| Inspection panes | Lower handle/DLL pane; process Properties with Performance, Threads, TCP/IP, Security, Environment, Strings and more; v17.0 added a multipane view with a threads pane and faster startup; v17.2 added a memory map explorer and Devices page to System Information | [23][26][27][31][93] |
| Performance | System Information graphs for CPU, Memory, I/O and GPU; per-process CPU/private bytes/I/O graphs; tray icons; tooltips for historical points; heat maps on process CPU/private bytes/working set/GPU; GPU monitoring since v15; v17.22 adds GPU usage details | [26][28][29][30][31] |
| Security / triage | Verified signer and security/integrity details; VirusTotal column and lookup; optional submit-unknown-executables setting | [31][34] |
| Recent additions | v17.2 (Oct 2026): process Efficiency mode support, persistent process activity history, live kernel memory dump creation, memory map explorer, Devices page, NPU monitoring. v17.21: startup speed + CSV export in search dialog | [27] |
| Find window | “Find Window's Process” crosshair target identifies the process behind a window | [31] |
| Columns | Large column catalog with Select Columns; older documentation describes saved **column sets** (save/load/organize) | [23][31][93] |

### 2.3 UI density

Process Explorer is intentionally **expert-first**: a dense two-pane tree/table with dozens of optional columns, color-coded rows, lower-pane details, menu/toolbar commands, tray graphs, and a separate System Information window [23][26][31]. It is efficient for diagnosis but visually and cognitively heavy for the mainstream “my PC is slow” user. **Assessment:** use its information architecture for an optional advanced surface (Properties/Details pane, column sets, System Information), not as the default shell.

### 2.4 Kernel driver caveat

- Community answers and security research describe `PROCEXP152.SYS` as the Process Explorer kernel driver installed/loaded when Process Explorer runs elevated; it enables privileged operations such as closing protected process handles [32][33]. Microsoft's public Process Explorer download page does not document this driver [23] — treat the operational detail as community/third-party sourced.
- Sophos documented attackers abusing an older Process Explorer driver (version 16.32) in the AuKill EDR-killer campaign [33]. Current releases ship a newer signed driver, but the episode shows the risk of any kernel component.
- **Recommendation:** Task Manager RS must not install a kernel driver. It can achieve parity-level inspection with user-mode APIs, ETW/PDH, and an elevated helper only for specific operations.

### 2.5 Licensing

- Process Explorer is **proprietary freeware**, not open source. The Sysinternals license permits installation/use on any number of devices, but prohibits working around technical limitations, reverse engineering/decompiling/disassembling (except where law expressly permits), redistribution, rental/leasing/lending, and commercial hosting [24].
- The Sysinternals Licensing FAQ says no distribution licenses are offered and **no source code is licensed or reusable** [25].
- **Implication:** behavior and interaction ideas may inform the spec; no code, icons, strings, dialogs, or help content may be copied.

### 2.6 Borrow / avoid

**Borrow:** process tree with owning account; lower details pane or Properties dialog; Find Window's Process; searchable column chooser and column sets; System Information/tray graphs with historical tooltips; signature/verified-signer detail; CSV/TSV copy; “Replace Task Manager” is a user-facing power feature but is a global, machine-wide option — defer or skip [31][93].

**Avoid:** kernel driver; VirusTotal/hash submission by default (privacy/network); dense default layout; symbolic-heavy UI; “close handle” destructive power actions in the mainstream shell.

---

## 3. System Informer (formerly Process Hacker)

### 3.1 Snapshot and licensing correction

- **Current name:** System Informer; brought to you by Winsider Seminars & Solutions, Inc.; originally created in 2008 by Wen Jia Liu as an open-source alternative to Task Manager and Process Explorer [44]. The rename to System Informer, new icons/UI, ARM64 support, a new kernel driver, and an experimental dark theme appear in release **3.2.25011.2103** (14 May 2025) [41]. Current release reviewed: **4.0.26241.138** (29 August 2026) [41].
- **License correction:** the research brief's “GPL licensing” is **outdated**. The current repository's `LICENSE.txt` is **MIT** (Copyright © 2022 Winsider Seminars & Solutions, Inc.) [38], and commit `c6e44b2feaaa0eb50d8d5fbd2f3db3fa4c176dbb` (“Update copyright and license (#1256)”) changed the license on **14 June 2022** [39]. The predecessor **Process Hacker 2.x** was distributed under **GNU GPL v3** with a dynamic-linking exception [45].
- **Bundled dependencies:** System Informer's `COPYRIGHT.txt` lists separately licensed components (e.g., Mini-XML LGPL, PCRE BSD, MD5 GPLv2, SHA LGPL, natural-order comparison code) [43]. “MIT” is the project license, not a blanket license over every bundled component.
- **Implication:** MIT is permissive, but the clean-room rule still applies: no code/assets copied; treat the bundled components separately if any code were ever considered (it should not be).

### 3.2 Architecture

- **Language/UI:** C; native Windows GUI; current README requires Windows 10 or higher, 32-bit or 64-bit; small, portable, no installation required [37].
- **Layered design (per official repo structure and third-party architecture analysis):**
  1. Windows NT kernel and native APIs;
  2. `phnt` — a large collection of native NT API headers;
  3. `phlib` — core user-mode library (native wrappers, objects, threading, GUI helpers);
  4. System Informer application, tools, and plugins;
  5. optional **KSystemInformer** signed kernel driver [46].
- **Plugins:** DLL modules in `plugins/`; ExtendedTools, WindowExplorer, ToolStatus, HardwareDevices, NetworkTools, DotNetTools, OnlineChecks, etc.; 4.0 adds JSON settings and per-tab layout persistence [41][46].
- **Settings:** portable mode can store settings beside the executable; 4.0 moves to a JSON settings store and ships a schema for editors [37][41].

> The layer diagram and plugin details above come partly from DeepWiki's generated architecture analysis [46], not Microsoft documentation. Treat as **[Third-party analysis]** and verify against source only if implementation detail is ever needed. We do not need it for parity.

### 3.3 Feature set

| Area | What System Informer offers | Sources |
| --- | --- | --- |
| Overview | Detailed system activity with highlighting; graphs/statistics; `Ctrl+I` System Information; hover tooltips; double-click a graph point to inspect the process at that time, even if it exited | [36] |
| Processes | Process tree with aggregate-aware sorting, independent root/child sorts, Collapse/Expand All; environment editor; Users tab (4.0); Run As with per-launch privileges and AppContainer | [37][41] |
| Handles/DLLs | `Ctrl+F` find handle or DLL; close-handle action (with data-loss warning); module/memory views; memory strings search | [36][41] |
| Network/disk/GPU | Network connections, disk activity/statistics, GPU usage/graphs; ExtendedTools adds per-adapter/per-node GPU columns and disk rates; 4.0 adds GPU/NPU committed memory columns | [36][41] |
| Stacks/services | Kernel-mode, WOW64, and .NET stack traces; services/drivers create/edit/control; multi-select start/pause | [36][37][41] |
| Security/reputation | Security properties, token/privilege detail, verified callers; Hybrid Analysis (OnlineChecks) opt-in reputation with optional unknown-file submission; Process Monitor (driver-backed) | [41] |
| UI | Light/dark themes, modern icons, per-monitor DPI, native Win32 controls, tray mini-info, highlighting, advanced settings editor | [36][41] |

### 3.4 Kernel driver caveat

- **What it is:** `KSystemInformer.sys`, a signed kernel-mode driver with a user-mode companion (`ksi.dll`), optional but used for deeper access, real-time informers, process/thread context tracking, object protection, and faster queries [40][41][46]. Maintainers describe benefits such as ALPC port details, WSLv1 pico-process association, thread I/O counters, and extended image-mapping visibility [42].
- **Security model:** driver access is restricted to verified callers based on signing, privilege, and process state; loading unsigned modules/plugins restricts access to the driver; tampering causes the driver to deny access [40]. This is a thoughtful hardening design, but it also means the app carries a kernel attack surface and a signature/trust chain.
- **Admin dependency:** community/architecture analyses report that loading/using the driver requires elevation [46]; the portable release unloads the driver on exit [41]. ExtendedTools disk/network information is documented as requiring administrative rights [37][91].
- **Assessment:** System Informer shows how far a kernel driver can take a process tool, and also why a mainstream Windows replacement should not ship one. Task Manager RS should remain user-mode, request UAC only for a specific action, and never install a service or driver.

### 3.5 Borrow / avoid

**Borrow:** activity highlighting; process-tree aggregation and collapse-all; rich column catalog; service control; System Information with historical point inspection; Users tab; per-monitor DPI/dark theme discipline; opt-in reputation model (only if ever added, and never by default).

**Avoid:** kernel driver; DLL plugin loading; driver-backed Process Monitor; huge expert surface in the primary shell; handle-closing actions; automatic malware submission; undocumented native API dependency where documented Win32/ETW/PDH suffices.

---

## 4. Linux monitors: htop, btop, GNOME System Monitor, Mission Center

### 4.1 htop

**Layout and interaction**

- Text-mode ncurses process viewer; cross-platform (Linux, BSDs, macOS, Solaris) [47]. It scrolls vertically/horizontally, supports a mouse, shows command lines, offers a tree view, allows multi-select, and performs kill/renice without typing PIDs [48].
- Screen structure: header meters (CPU segments, memory/swap, etc.), process table, and a function-key bar. `F1` help, `F2` setup, `F3` incremental search, `F4` incremental filter, `F5` tree, `F6` sort field, `F7`/`F8` nice, `F9` kill/signal, `F10` quit [48].
- Additional keys: `Space` tag, `c` tag process + children, `U` untag all, `F` follow, `Z` pause/resume updates, `u` user filter, `a` affinity, `H`/`K` hide threads/kernel threads, `p` full paths, `I` invert sort, `+`/`-`/`*` expand/collapse tree [48].
- Search/filter syntax: case-insensitive fixed strings, multiple terms separated by `|`, `!term` excludes; filter and search history stored under XDG state [48].
- Config: `~/.config/htop/htoprc`; overwritten on clean exit, but **changes are lost if the process is killed by a signal** [48].

**License:** GPLv2+ [48].

**Borrow:** function-bar discoverability (mapped to a command bar/menu with visible shortcuts); incremental search/filter with simple OR/exclude syntax; multi-select/tag for bulk actions; follow selected process; pause with a clear banner; tree toggle; sort-field highlight; per-process detail and open-files/backtrace-style inspection. **Improve:** persist settings immediately/atomically rather than only on clean exit.

**Avoid:** terminal aesthetic; requiring memorized F-keys; tiny targets; single-key destructive actions without confirmation.

### 4.2 btop

**Layout and interaction**

- C++ terminal resource monitor for CPU, memory, disks, network, and processes; continuation of bashtop/bpytop [50].
- “Game-inspired” menu system; full mouse support; process list scrolling; fast up/down selection; detailed stats for selected process; filter; sort switching; tree view; send any signal; pause process list; UI menu for all config options; auto-scaling network graph; disk I/O; battery meter; selectable graph symbols; custom presets; themes [50].
- Config options reveal layout thinking: `presets` (up to 9 box layouts), `shown_boxes`, `update_ms` (recommended ≥2000 ms), `proc_sorting` (`cpu lazy` vs `cpu direct`), `proc_tree`, `proc_aggregate`, `proc_tree_auto_collapse`, `proc_follow_detailed`, `keep_dead_proc_usage`, `proc_cpu_graphs`, `mem_graphs`, `net_auto`, `show_battery`, `rounded_corners`, `vim_keys` [50].
- GPU monitoring was added across v1.3/v1.4 for Linux (NVIDIA/AMD/Intel) and macOS Apple Silicon GPUs, with build-time support required [50].

**License:** Apache-2.0 [50].

**Borrow:** presets and remembered layouts; pause/follow banners with explicit state; selected-process detail; auto-scaling graphs; mouse + keyboard parity; configurable update interval; optional tree auto-collapse for large browsers; “follow selected process” when sorting changes. **Avoid:** terminal-only presentation and information overload from many boxes.

### 4.3 GNOME System Monitor

**Layout and interaction**

- GNOME process viewer and system monitor; tabs **Processes**, **Resources**, **File Systems** [52][58].
- Process list: icons, tree view for process dependencies, hide-processes support, kill/renice (root-required actions), search, sort, configurable columns, preferences [52][53][92].
- **End Process vs Force Stop:** “End Process” tries to let the process exit cleanly and save files; if it does not close after a few seconds, right-click → **Force Stop** closes it immediately and can lose unsaved work [54]. This is the clearest UX wording in the reviewed products.
- **Search for Open Files:** System Monitor → Search for Open Files → enter a filename/partial path → list processes accessing it [55].
- **Resources:** CPU History with per-processor graphs and selectable colors/stacked-area display; memory/swap; network [52][57][58]. Update interval is configurable per tab (Processes/Resources/File Systems), with a warning that shorter intervals make System Monitor itself use more CPU [56].
- Process properties include memory maps and open files [52][55].

**License:** GPL-2.0 [53].

**Borrow:** “End” vs “Force Stop” explanation; open-files search; memory map/open-files inspection; simple Resources overview with per-core charts; update-interval warning. **Avoid:** minimal feature set for parity (no first-class services/startup/GPU in the reviewed docs), GTK visual language.

### 4.4 Mission Center

**Layout and interaction**

- Rust + GTK4 + libadwaita application for Linux; GPL-3.0-or-later [59][60][61][62].
- **Performance** pages: CPU (per-thread usage, frequency, temperature, power), Memory (RAM/swap/zRAM), Disks (activity, transfer rates, partitions/space), Network (throughput, addresses, Wi-Fi), GPU (usage, video engines, VRAM, power via NVTOP), Fans, Battery [59][60].
- **Apps** page: per-device resource usage for each running app/process, OS signals (stop/force stop/suspend/continue/etc.), details dialog; **tree view** nests child processes under parents and can be disabled in Preferences → Apps & Services [60][63].
- **Services** page: per-service usage, status filter, start/stop/restart, details (state, associated process, user, logs) [59][60].
- **Minified summary view** for simple monitoring; hardware-accelerated rendering for graphs to reduce CPU use [60][61].
- Explicit limitation: as a libadwaita app it **does not follow system-defined stylesheets/themes** [60].

**Borrow:** performance navigation plus per-app tree; aggregate app rows; service details; minified summary mode; hardware-accelerated graphs; per-thread/per-engine depth; explicit tree-view preference. **Avoid:** libadwaita look on Windows; GPL code reuse; Linux-specific zRAM/fan/battery pages in the Windows parity shell.

---

## 5. macOS Activity Monitor

### 5.1 Panes and layout

- In-box macOS app; User Guide panes: **CPU, Memory, Energy, Disk, Network, Cache**; **GPU History** is a separate window (`Window > GPU History`), not a main pane [64][66][67][69][70][71][72].
- **Cache** appears only when Content Caching is enabled in System Settings → General → Sharing [72].
- Live Dock icons can show CPU, network, or disk activity; CPU Usage and CPU History are separate windows [66][70][71].
- Default refresh is **every 5 seconds**, configurable via `View > Update Frequency`; Apple warns more frequent updates can affect performance [65][75].

### 5.2 Process list and columns

- Sort by column, reverse order, search by name, double-click for process info, show/hide columns via `View > Columns` [65].
- Grouping presets: All Processes; **All Processes, Hierarchically**; My Processes; System Processes; Other User Processes; Active; Inactive; GPU Processes; Windowed Processes; Selected Processes; Applications in last 12 hours; Processes, by GPU [65].
- **Quit** asks the app to exit safely; **Force Quit** terminates immediately and can lose data; unresponsive processes show `(Not Responding)` and appear red [74].

### 5.3 Resource panes

| Pane | Signals | Sources |
| --- | --- | --- |
| CPU | System / User / Idle percentages; CPU Usage and CPU History windows; Dock CPU graph | [66] |
| GPU | GPU History window; Afterburner History for Afterburner cards | [67] |
| Memory | **Memory Pressure** graph; Physical Memory; Memory Used; App Memory; Wired Memory; Compressed; Cached Files; Swap Used; VM Compressed per process. Apple's support page explains green/yellow/red pressure states | [68][76] |
| Energy | Energy Impact (relative, lower is better); 12 hr Power (laptops); App Nap; Graphics Card; Preventing Sleep; User; battery charge/time details | [69] |
| Disk | Reads/writes and data read/written; Dock disk graph | [70] |
| Network | Packets in/out, packets/sec, data received/sent, data/sec; choose Packets or Data graph; Dock network graph | [71] |
| Cache | Content-cache served/from-cache/dropped/origin/parents/peers/children/clients/uploaded and Maximum Cache Pressure | [72] |

### 5.4 Diagnostics

The Activity Monitor toolbar diagnostics menu offers: **Sample Process** creates a report on the selected process over **3 seconds**; **Spindump** creates a report for unresponsive apps terminated with Force Quit; **System Diagnostics** builds a report from system logs; **Spotlight Diagnostics** builds a report from running processes [73].

### 5.5 Borrow / avoid

**Borrow:** plain-language health signals (Memory Pressure is more actionable than free-MB alone); a Windows analog of Energy Impact (power usage/trend already exists in Task Manager's optional columns); Sample Process/Spindump-style diagnostics with a clear duration and save/share flow; Dock/tray live graphs; grouping presets; View > Columns; Quit vs Force Quit wording [65][68][69][73][74].

**Avoid:** macOS-specific energy metrics as direct Windows promises; 5-second default for parity (Windows Normal is faster, per third-party intervals [82][84]); copying Apple UI/assets; treating GPU History as a full GPU pane.

---

## 6. Comparison matrix

**Legend:** ● = native/full or first-class in reviewed docs · ◐ = partial, limited, add-on, or narrower scope · ○ = not found in the reviewed official feature documentation (may exist as plugin/older/undocumented behavior; not verified) · ? = insufficient evidence.

> Matrix cells are based on the cited official docs/feature lists. “○” means absence from those sources, not a claim that the feature is impossible. Source numbers in the last column map to §10.

### 6.1 Monitoring and control

| Capability | Win11 TM | ProcExp | SysInf | htop | btop | GNOME SM | Mission Ctr | Activity Mon | Sources |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Process list with per-process CPU/memory | ● | ● | ● | ● | ● | ● | ● | ● | [1][2][23][36][48][50][52][60][65] |
| Process tree / app grouping | ◐ app groups | ● | ● | ● | ● | ● | ● | ● | [1][23][31][36][48][50][53][60][63][65][77] |
| Live resource graphs | ● | ● | ● | ◐ meters | ● | ● | ● | ● | [31][36][48][50][52][57][58][59][60][64][79][82] |
| Per-core / per-engine detail | ● | ● | ● | ● | ● | ● | ● | ○ not documented | [48][50][57][59][60][82][83][36][31][66] |
| GPU monitoring | ● | ● | ● | ○ | ● | ○ | ● | ◐ GPU History | [11][28][29][36][41][48][50][52][58][59][60][67][83] |
| Disk throughput / activity | ● | ● | ● | ◐ per-process I/O | ● | ◐ | ● | ● | [36][48][50][52][53][58][59][60][70][83][31] |
| Network throughput / connections | ● | ◐ per-process TCP/IP | ● | ○ | ● | ● | ● | ● | [23][31][36][48][50][52][58][59][60][71][83] |
| Services management | ● | ◐ | ● | ○ | ○ | ○ | ● | ○ | [1][29][31][36][37][59][60][79] |
| Startup apps / autostart | ● | ◐ view only | ◐ Startup Tasks dialog | ○ | ○ | ○ | ○ | ○ | [1][6][31][41][77][80] |
| Per-user session management | ● | ○ | ● | ○ | ○ | ○ | ○ | ○ | [1][41][83] |
| Persistent per-app / process history | ● App history | ◐ process activity history | ○ | ○ | ○ | ○ | ○ | ○ | [27][82][83] |
| Priority / Efficiency / renice | ● | ● | ● | ● | ◐ signals | ● | ◐ signals | ◐ quit only | [18][27][31][41][48][50][53][54][60][74][80] |
| CPU affinity | ● | ● | ● | ● | ○ | ● | ○ | ○ | [31][41][48][83][92] |
| Handles / DLLs / open files | ○ handles count only | ● | ● | ◐ open files | ○ | ◐ open files / maps | ○ | ○ | [2][23][36][48][55][80] |
| Dumps and hang diagnostics | ● | ● | ◐ stacks/strings | ◐ strace/backtrace | ○ | ○ | ○ | ● | [2][3][27][31][36][41][48][73] |
| Reputation / malware lookup | ○ online search only | ● VirusTotal | ● Hybrid Analysis | ○ | ○ | ○ | ○ | ○ | [34][41][81] |
| NPU visibility | ◐ post-baseline | ◐ v17.2 | ◐ 4.0 columns | ○ | ○ | ○ | ○ | ○ | [11][27][41] |

### 6.2 UX, platform, and licensing

| Capability | Win11 TM | ProcExp | SysInf | htop | btop | GNOME SM | Mission Ctr | Activity Mon | Sources |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Native OS look and theme | ● Win11 shell | ● Win32 | ● Win32 | ○ TUI | ○ TUI | ● GTK/libadwaita | ◐ libadwaita, not system stylesheets | ● macOS | [4][26][36][41][47][50][53][60][64][78] |
| Search / filter | ● | ● | ● | ● | ● | ● | ● | ● | [15][16][23][36][48][50][52][60][65] |
| Keyboard-first workflow | ◐ documented shortcuts | ◐ | ◐ | ● | ● | ◐ | ◐ | ◐ | [14][15][16][31][36][48][50][52][60][65] |
| Discoverable command surface | ● command bar | ◐ menu/toolbar | ◐ menu/toolbar | ◐ F-key bar | ● menu system | ◐ header/menu | ◐ header/actions | ◐ toolbar/menu | [4][13][23][31][36][48][50][52][59][65] |
| Saved column layouts / sets | ● per-tab columns | ● column sets | ● per-tab layout | ● htoprc | ● config/presets | ◐ prefs | ◐ prefs | ◐ columns only | [41][48][50][52][60][65][80][85][86][93] |
| Portable / no install | ● in-box | ● | ● | ● | ● | ◐ package | ◐ AppImage/Flatpak | ● in-box | [8][23][37][47][50][52][59][64] |
| Plugin / extension ecosystem | ○ | ○ | ● DLL plugins | ○ | ○ | ○ | ○ | ○ | [37][41] |
| Kernel driver / elevated service | ○ none | ◐ `PROCEXP152.SYS` when elevated | ◐ optional signed KSystemInformer | ○ | ○ | ○ | ○ | ○ | [2][3][32][33][40][42][46] |
| License | Proprietary in-box | Proprietary freeware | **MIT** (Process Hacker 2.x: GPLv3) | GPLv2+ | Apache-2.0 | GPL-2.0 | GPL-3.0+ | Proprietary in-box | [24][25][38][39][45][48][50][53][60][64] |

**Reading the matrix**

- Windows Task Manager is the only product that combines **session management, startup apps, services, app history, Efficiency mode, live kernel dumps, and the Windows shell** in one first-party package. That breadth is the parity bar.
- Process Explorer and System Informer dominate **diagnostic depth** (handles/DLLs, stacks, memory, GPU/NPU, reputation), but both rely on expert density and optional/conditional kernel components [23][31][36][40][41][46].
- Linux monitors win on **keyboard ergonomics and focused interaction patterns**, not on Windows feature breadth [48][50][54][60].
- Activity Monitor is the best model for **health signals and diagnostics**, not for Windows process management [68][69][73].

---

## 7. What Task Manager RS should adopt, avoid, and improve

### 7.1 Adopt — prioritized

| Priority | Adoption | Why / source |
| --- | --- | --- |
| **P0 parity** | Windows 11 shell: left nav, centered search, per-page command bar + overflow, Settings pinned, dark/light + theme setting, rounded corners, calm native surfaces | [4][5][13][15][21][22][L1] |
| **P0 parity** | Exact Efficiency mode semantics and status glyphs; disabled reasons; prompt opt-out | [12][13][18][19][20] |
| **P0 parity** | Processes grouping, aggregate headers, heatmap, Resource values, process actions, Restart for Explorer, Create dump file | [1][77][78][80][L1] |
| **P0 parity** | Performance graphs and stat blocks; graph modes; summary view; network details; Resource Monitor link | [79][81][82][83] |
| **P0 parity** | App history, Startup apps, Users sessions, Details columns/actions, Services control | [1][6][2][77][79][80][82][83] |
| **P0 parity** | Search/filter by name/PID/publisher across pages; `Ctrl+F`/`Alt+F`; no-results state; keyboard navigation | [15][16][89] |
| **P0 parity** | Dumps, wait chain, Settings (update speed, default page, window management, reset, live kernel dump options) | [2][3][80][84][86] |
| **P1 additive** | Details-pane/Properties with process details (path, command line, publisher, signature, services, handles/modules, threads, TCP endpoints, environment) | Inspired by [23][27][31][L2] |
| **P1 additive** | Searchable column chooser + saved column sets + copy rows as TSV/CSV | Inspired by [31][93][27] |
| **P1 additive** | Find Window's Process target; tray/mini graph; pause/follow selected process; grouping presets | [31][48][50][65][67][70] |
| **P1 additive** | Plain-language health hints (memory pressure-style summary, power usage/trend explanation); process sampling/diagnostic report | Inspired by [69][73][76] |
| **P1 additive** | Optional service details (state, PID, associated process, description) and Startup impact thresholds tooltip | [6][59][60] |
| **P2 later** | Forward-compatible NPU/Isolation columns gated by OS build/hardware; opt-in reputation check with hash-only/no-upload default | [11][27][34][41] |

### 7.2 Avoid — and why

| Avoid | Reason | Source |
| --- | --- | --- |
| Kernel driver / background service | Expands attack surface, needs admin, complicates signing/updates, and is unnecessary for Task Manager parity; Process Explorer's driver has been abused in BYOVD attacks and System Informer's driver is a major trust boundary | [32][33][40][42][46] |
| Plugin DLL loading | Third-party code in a system tool creates trust/security/support problems; not required for parity | [37][41] |
| Default-on VirusTotal/Hybrid Analysis upload | Privacy/network implications; hash lookup and unknown-file upload are distinct, and upload should never be implicit | [34][41] |
| Dense expert-first default | Process Explorer/System Informer are powerful but overwhelming for mainstream users; keep depth on demand | [23][31][36][41] |
| GTK/libadwaita, TUI, or macOS styling | Breaks Windows expectations; Mission Center explicitly does not follow system stylesheets | [47][50][60][64] |
| Hidden or cutesy destructive actions | End task, End process tree, Sign off, Restart, live kernel dump can lose data; must be explicit, confirmed, and scoped | [3][54][74][80][82][83] |
| Kernel-dump or handle-closing power features in the main flow | High-risk actions should be absent or deeply secondary; parity only needs the documented Task Manager actions | [3][36][40] |
| Unverified custom metrics | CPU, memory, disk, GPU, and network definitions must match Task Manager's semantics; KB5053656 shows Microsoft changed CPU accounting | [9][10] |
| Copying code/assets/strings/icons/themes | Licensing/IP risk; see §8 | [24][25][38][43][48][50][53][60] |

### 7.3 Concrete UX opportunities while keeping full parity

> These are **additive** ideas. Each preserves the P0 behavior above; none should change the meaning of a parity action.

1. **A 24 px status/freshness line (proposed in [L2]) that makes pause and staleness visible.** htop and btop make pause explicit; Task Manager's `Paused` update speed and hold-Ctrl freeze are easy to miss [48][50][77][84]. Show `Live · 1 s`, `Paused`, `Filtered (N)`, and last-update time; make it clickable to resume. **Why:** prevents users acting on stale data.
2. **Explain every disabled action in place.** Efficiency mode greys out for core Windows processes/unsupported groups [12][18]. Instead of silence, show a tooltip/flyout: “Unavailable: Windows protects this process” or “Apply to a child process instead.” Extend the same pattern to Access denied, protected processes, and service actions.
3. **Keep plain filter parity, add optional tokens.** Baseline: name/PID/publisher substring, persists across pages, no-results message [15][16]. Additive: `pid:1234`, `publisher:Contoso`, `status:suspended`, `cpu:>10`, with a help popover. Do not break plain text. Show a result count and a clear “Clear filter” affordance.
4. **Selection should survive refresh, with an optional “Follow.”** htop's follow mode keeps a moving process selected [48]; btop and Process Explorer also emphasize stable selection/tree behavior [27][50]. Preserve selection by PID; if the row moves, keep it visible when Follow is on; never let live sorting silently change which process an action will target.
5. **Pause as a first-class snapshot.** Add a visible Pause/Resume control (in addition to Settings → Paused and hold-Ctrl) with a banner and dimmed live indicators. The user can inspect the frozen state, then resume without losing scroll/selection. Inspired by htop `Z`, btop pause, and the Task Manager paused setting [48][50][77][84].
6. **Make the Details column chooser searchable and groupable.** The Details tab has dozens of columns and uses a separate Select columns dialog [80][85]. Add search, “show only active,” groups (Memory, CPU, I/O, GPU, NPU, Security, Identity), and saved column sets like Process Explorer [93]. Keep header right-click parity.
7. **Offer a read-only Details/Properties pane (`Ctrl+I`), not a modal maze.** Dock at wide widths, overlay below; show identity, path, publisher/signature, command line, parent, services, and quick links to Details/Services/Open file location. This mirrors Process Explorer's lower pane/properties and System Informer's deep overview [23][31][36] while keeping the default table clean.
8. **A diagnostics drawer with explicit progress and output path.** For Create dump file, show target, type (user-mode vs live kernel), destination path, progress, Cancel where safe, and Open File Location on completion [3]. For Analyze wait chain, render the tree with checkboxes and an End process button, and state “running normally” clearly [2]. Activity Monitor's Sample Process/Spindump show the value of a clear, time-boxed diagnostic [73].
9. **Use “End task” vs “End process tree” vs “Force stop” with plain-language consequences.** Adopt GNOME's clean/force distinction in confirmation copy where Windows semantics permit [54], and Activity Monitor's red “Not Responding” emphasis [74]. For Sign off vs Disconnect, state “Apps keep running” vs “All apps close; unsaved work may be lost” [80][82][83].
10. **Tray and mini-graph modes for continuous monitoring.** Task Manager's `Hide when minimized` already keeps a tray icon; Process Explorer has tray graphs; Activity Monitor has Dock CPU/network/disk icons; Mission Center has a minified summary [31][60][66][70][80]. Add an optional tray CPU/memory sparkline and a compact always-on-top summary (using the existing Performance graph summary view as the baseline [81]).
11. **Grouping presets and app-tree clarity.** Offer All processes / Apps / Background / Windows processes, plus “My processes” and “Hierarchical” if useful; indent child rows and draw guides; show aggregate totals with a clear “includes children” cue. Inspired by Activity Monitor's View presets and System Informer's aggregate-aware tree [41][65][L2].
12. **Settings that cannot brick the app.** Versioned JSON, schema validation, atomic write, last-known-good backup, and recovery prompt if parsing fails. The reported Task Manager crash from a malformed settings file is a concrete warning [35]. Expose Reset all settings with confirmation [86].
13. **Accessibility as a parity requirement.** Every icon-only status (leaf, pause, not responding) needs a tooltip and UI Automation name; heatmaps must not be color-only; all commands reachable by keyboard with visible focus; test at 100%/150%/200% DPI and high contrast. This follows Microsoft's Win32 design guidance and the project's UI/UX draft [21][L2].
14. **Performance budget.** Mission Center explicitly uses hardware-accelerated graph rendering to reduce its own CPU use [60]. Use Direct2D, coalesce updates, pause rendering when minimized/hidden, and avoid per-row Win32 query storms. The audit measured 306 processes, 3,736 threads, 119,159 handles, 289 services, and 12 startup items on the reference machine [L1]; the UI must stay responsive at that scale.
15. **Build-aware columns.** Gate `CPU Utility` (baseline), and NPU/Isolation/GPU neural engines (post-baseline) on OS build and hardware. Don't show empty “NPU” columns on machines/builds that cannot support them [9][11].

### 7.4 Acceptance criteria for the plan (draft)

- **Parity:** every P0 checklist item in §1.10 passes a scripted UI/behavior test on the RDP runner against reference Task Manager 10.0.26100.7462; screenshots and action logs are attached to CI.
- **Efficiency mode:** a test process shows the leaf only after low priority + EcoQoS are applied; a self-applied test process also shows the leaf; core Windows process shows disabled with reason; prompt opt-out persists [12][18][19][20].
- **Search:** name, PID, and publisher each find expected rows; filter persists across pages; no-results text appears; `Ctrl+F` focuses; down arrow enters results [15][16][89].
- **Settings:** corrupt/truncated settings file falls back to defaults without crash; reset works; values survive restart; no dependency on Windows Task Manager's JSON [35][86].
- **Safety:** End process tree, Sign off, Restart Explorer, and live kernel dump each show scope/warning and can be cancelled; access denied produces an actionable error, not a crash [3][L1].
- **Performance:** at audit-scale data, the UI remains responsive at 1 s updates and the process stays within the project memory budget [L1][L2].
- **Licensing:** dependency and asset manifest confirms no copied Microsoft/Process Explorer/System Informer/GPL/Apple code, icons, strings, or themes (§8).

---

## 8. Licensing and IP caution

### 8.1 License map

| Product | License / status | What it means for us | Sources |
| --- | --- | --- | --- |
| Windows Task Manager | Proprietary in-box Microsoft component | No code/assets/strings/icons to copy; behavior parity via documented public behavior and OS APIs only | [8][L1] |
| Sysinternals Process Explorer | Proprietary freeware; use on unlimited devices; no redistribution, no reverse engineering; no source-code license | Do not copy code, assets, dialogs, help text; do not bundle/redistribute; no driver reuse | [24][25] |
| System Informer | **MIT** since 2022-06-14; predecessor Process Hacker 2.x was GPLv3 + linking exception; bundled libs have separate licenses | MIT is permissive, but project policy is still clean-room/no code copying; if any component were ever reused, review `COPYRIGHT.txt` per-component | [38][39][43][45] |
| htop | GPLv2+ | Do not copy code into a non-GPL product; ideas/interaction patterns only | [48] |
| btop | Apache-2.0 | Code reuse would require notices/attribution; project policy: no code copying | [50] |
| GNOME System Monitor | GPL-2.0 | No code copying; ideas only | [53] |
| Mission Center | GPL-3.0-or-later | No code copying; ideas only | [60] |
| macOS Activity Monitor | Proprietary Apple in-box app | No code/assets/strings copying; ideas only | [64] |

### 8.2 Clean-room rules

1. **Separate specification from implementation.** This research and the public docs form the behavioral specification. Implementation authors should work from that spec and public API docs, not from decompiled binaries, leaked source, or copied competitor code.
2. **No reverse engineering.** Do not decompile/disassemble Task Manager, Process Explorer, System Informer, or Apple binaries. The Sysinternals license explicitly prohibits it except where law permits [24]; project policy prohibits it regardless.
3. **No asset copying.** Do not extract or reuse icons, glyphs, fonts, themes, screenshots, dialogs, help text, or sounds from any reference product. Use original assets or properly licensed system/stock assets.
4. **No string/UI text copying beyond functional labels.** Generic functional labels (e.g., “End task,” “Run new task,” “Efficiency mode”) are needed for parity; do not copy descriptive paragraphs, tooltips, or help content verbatim.
5. **No GPL/AGPL code into Task Manager RS.** This includes snippets from htop, btop, GNOME System Monitor, Mission Center, or legacy Process Hacker unless the product's outbound license is deliberately changed and legally reviewed. The current plan assumes a proprietary/permissive-compatible standalone product; confirm the intended outbound license before accepting any third-party code.
6. **No kernel driver and no third-party plugin ABI.** This avoids both security risk and the licensing/trust complexity of loading third-party modules.
7. **Trademark and naming.** “Task Manager RS” is the working product name. Avoid Microsoft/Windows logos, product icons, or presentation that suggests Microsoft publishes or endorses it. Use “Windows 11” only descriptively (e.g., “for Windows 11”) and follow Microsoft's trademark guidance; legal review is advised.
8. **Reputation services.** If VirusTotal/Hybrid Analysis-style lookup is ever added, make it explicit opt-in, hash-only by default, never auto-upload unknown binaries, disclose the third-party service, and honor its terms [34][41].
9. **Document provenance.** Keep an SBOM/license manifest and a clean-room log (who specified, who implemented, what sources were consulted). This is not a guarantee against infringement, but it is the defensible process.

> **Not legal advice.** This section is a planning risk assessment. Have counsel review the outbound license, trademark use, and any third-party integration before release.

---

## 9. Unverified items and open questions

| Item | Status | What would verify it |
| --- | --- | --- |
| Exact CPU “standard metrics” formula and per-page differences | **[Unverified]** — Microsoft says “standard metrics” but the reviewed pages do not give the formula [9][10] | Instrument reference Task Manager on RDP runner across Processes/Performance/Users/Details; compare with candidate formulas and `CPU Utility` |
| Mica on Task Manager 26100.7462 | **[Unverified]** — third-party reports Mica in 22H2 [78][84]; reference screenshot does not prove it; Microsoft release notes only say updated UX [4] | RDP screenshot/DWM inspection; compare title-bar material against Settings app |
| Exact default columns and overflow menu items in 26100.7462 | Partially verified — Processes defaults/command bar observed [L1]; other pages from third-party/docs | RDP UI pass on each page |
| High/Normal/Low update intervals (2/s, 1/s, every 4 s) | **[Unverified]** — third-party [82][84] | Measure timestamp cadence in reference Task Manager |
| Settings JSON path/schema and write-on-close | **[Unverified]/unofficial** — community reports [35][86][87][88][90] | Do not depend on it; design our own schema. Optionally inspect on RDP runner if needed |
| Whether Run new task/Properties dialogs are fully themed in 26100.7462 | **[Unverified]** — 25247 noted exceptions [15] | RDP UI pass |
| Process Explorer `PROCEXP152.SYS` load behavior in v17.22 | Community/third-party [32][33]; Microsoft page does not document it [23] | Not needed for parity; do not replicate |
| System Informer driver capability set and admin requirements | Official driver README [40], release notes [41], discussion [42], third-party architecture [46] | Not needed for parity; do not replicate |
| GNOME System Monitor per-core/disk limitations | Official docs show CPU per-core; third-party says no disk I/O/GPU graphs [57][92] | Not needed for parity; treat as idea source only |
| Activity Monitor per-core graph | Not documented in Apple guide [66] | Not needed for parity |
| Mission Center per-user columns / exact table fields | Not verified | Not needed for parity |
| Windows Task Manager file version vs OS build | Project audit records `Taskmgr.exe` 10.0.26100.7462 on OS build 26100 [L1]; KB5072033 maps 26100.7462 to 24H2/25H2 [9] | Already sufficient for baseline; note the OS build string is 26100, not 26200 |

---

## 10. Sources

> Accessed 2026-12-28. Microsoft Support/Learn URLs are English unless noted. Third-party sources are labeled in the text; where a third-party claim is used for a parity requirement, it is marked in the claim or in §9.

### Windows Task Manager — official Microsoft

1. Microsoft Support — *Use a screen reader to navigate Windows support tools* (Task Manager tabs, End Task, Performance, App history, Startup, Users, Details, Services, Settings): https://support.microsoft.com/en-us/accessibility/windows/use-a-screen-reader-to-navigate-windows-support-tools
2. Microsoft Learn — *Troubleshoot processes by using Task Manager*: https://learn.microsoft.com/en-us/troubleshoot/windows-server/support-tools/support-tools-task-manager
3. Microsoft Learn — *Task Manager live memory dump*: https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/task-manager-live-dump
4. Microsoft Learn — *What's new in Windows 11, version 22H2 for IT pros* (Task Manager improvements): https://learn.microsoft.com/en-us/windows/whats-new/whats-new-windows-11-version-22h2
5. Microsoft Learn — *What's new in Windows 11, version 23H2 for IT pros* (Task Manager enhancements): https://learn.microsoft.com/en-us/windows/whats-new/whats-new-windows-11-version-23h2
6. Microsoft Support — *Configure startup applications in Windows* (Task Manager startup impact definitions): https://support.microsoft.com/en-us/windows/experience/startup-boot/configure-startup-applications-in-windows
7. Microsoft Support — *Keyboard shortcuts in Windows*: https://support.microsoft.com/en-us/accessibility/windows/keyboard-shortcuts-in-windows
8. Microsoft Support — *System configuration tools in Windows*: https://support.microsoft.com/en-us/windows/experience/system-configuration-tools-in-windows
9. Microsoft Support — *December 9, 2025—KB5072033 (OS Builds 26200.7462 and 26100.7462)*: https://support.microsoft.com/en-us/servicing/os/windows-11/2025/12/december-9-2025-kb5072033-os-builds-26200-7462-and-26100-7462
10. Microsoft Support — *March 27, 2025—KB5053656 (OS Build 26100.3624) Preview* (CPU metric change, CPU Utility): https://support.microsoft.com/en-us/servicing/os/windows-11/2025/03/march-27-2025-kb5053656-os-build-26100-3624-preview
11. Microsoft Support — *May 26, 2026—KB5089573 (OS Builds 26200.8524 and 26100.8524) Preview* (NPU/Isolation columns): https://support.microsoft.com/en-gb/servicing/os/windows-11/2026/05/may-26-2026-kb5089573-os-builds-26200-8524-and-26100-8524-preview
12. Microsoft Support — *Learn about performance features in Microsoft Edge* (Efficiency mode in Task Manager, leaf icon, confirmation, single-process scope): https://support.microsoft.com/en-us/edge/learn-about-performance-features-in-microsoft-edge
13. Windows Insider Blog — *Announcing Windows 11 Insider Preview Build 22557* (redesign, command bar, dark theme, Efficiency mode): https://blogs.windows.com/windows-insider/2022/02/16/announcing-windows-11-insider-preview-build-22557/
14. Windows Insider Blog — *Announcing Windows 11 Insider Preview Build 22598* (Alt+N/E/V, access keys, Delete, Ctrl+Tab): https://blogs.windows.com/windows-insider/2022/04/13/announcing-windows-11-insider-preview-build-22598/
15. Windows Insider Blog — *Announcing Windows 11 Insider Preview Build 25247* (filter, independent theme, Efficiency dialog opt-out): https://blogs.windows.com/windows-insider/2022/11/18/announcing-windows-11-insider-preview-build-25247/
16. Windows Insider Blog — *Announcing Windows 11 Insider Preview Build 25272* (Ctrl+F, no-results message, filter fixes): https://blogs.windows.com/windows-insider/2023/01/05/announcing-windows-11-insider-preview-build-25272/
17. Windows Insider Blog — *Announcing Windows 11 Insider Preview Build 22579* (Run New Task on all pages): https://blogs.windows.com/windows-insider/2022/03/18/announcing-windows-11-insider-preview-build-22579/
18. Microsoft DevBlogs — *Reduce Process Interference with Task Manager Efficiency Mode*: https://devblogs.microsoft.com/performance-diagnostics/reduce-process-interference-with-task-manager-efficiency-mode/
19. Microsoft Learn — *SetProcessInformation function*: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-setprocessinformation
20. Microsoft Learn — *Quality of Service*: https://learn.microsoft.com/en-us/windows/win32/procthread/quality-of-service
21. Microsoft Learn — *Windows app development best practices* (Mica, rounded corners, themes): https://learn.microsoft.com/en-us/windows/apps/get-started/best-practices
22. Microsoft Learn — *Mica material*: https://learn.microsoft.com/en-us/windows/apps/design/style/mica

### Process Explorer — official and security

23. Microsoft Learn — *Process Explorer - Sysinternals* (v17.22, two sub-windows, handles/DLLs, requirements): https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer
24. Microsoft Learn — *Sysinternals Software License Terms*: https://learn.microsoft.com/en-us/sysinternals/license-terms
25. Microsoft Learn — *Sysinternals Licensing FAQ*: https://learn.microsoft.com/en-us/sysinternals/license-faq
26. Microsoft Tech Community — *Process Explorer v17.0, Handle v5.0, Process Monitor v3.92, and Sysmon v14.11*: https://techcommunity.microsoft.com/blog/sysinternals-blog/process-explorer-v17-0-handle-v5-0-process-monitor-v3-92-and-sysmon-v14-11/3663465
27. Microsoft Tech Community — *ProcExp, ZoomIt, BgInfo, ListDLLs, ProcDump, ProcMon, PsKill, Sigcheck, ZoomIt for macOS, RDCMan* (v17.2 additions): https://techcommunity.microsoft.com/blog/sysinternals-blog/procexp-zoomit-bginfo-listdlls-procdump-procmon-pskill-sigcheck-zoomit-for-macos/4564991
28. Microsoft Tech Community — *Process Monitor v4.2, Sysmon v15.3, Process Explorer, Process Explorer for macOS, and more* (v17.22 GPU usage details): https://techcommunity.microsoft.com/blog/sysinternals-blog/process-monitor-v4-2-sysmon-v15-3-process-explorer-process-explorer-for-macos-an/4580802
29. Microsoft Tech Community — *Updates: release of The Windows Sysinternals Administrator's Reference, Process Explorer v15…* (GPU monitoring, service restart): https://techcommunity.microsoft.com/blog/sysinternals-blog/updates-release-of-the-windows-sysinternals-administrators-reference-process-exp/725962
30. Microsoft Tech Community — *Updates: Pendmoves v1.2, Process Explorer v15.3…* (heat maps): https://techcommunity.microsoft.com/blog/sysinternals-blog/updates-pendmoves-v1-2-process-explorer-v15-3-sigcheck-v1-91-zoomit-v4-42/726001
31. Microsoft Learn — *Defrag Tools: #2 - Process Explorer*: https://learn.microsoft.com/en-us/shows/defrag-tools/2-process-explorer
32. Microsoft Q&A — *Need to update Process Explorer* (community description of `PROCEXP152.SYS` loading when elevated): https://learn.microsoft.com/en-us/answers/questions/5823571/need-to-update-process-explorer
33. Sophos — *‘AuKill’ EDR killer malware abuses Process Explorer driver*: https://www.sophos.com/en-us/blog/aukill-edr-killer-malware-abuses-process-explorer-driver
34. Malwarebytes Labs — *Process Explorer: an introduction* (VirusTotal column, unknown executable submission): https://www.malwarebytes.com/blog/news/2016/05/process-explorer-an-introduction
35. Microsoft Q&A — *Task Manager UI is broken on Windows 11* (user report of crash from malformed `settings.json`): https://learn.microsoft.com/en-us/answers/questions/5937640/task-manager-ui-is-broken-on-windows-11

### System Informer

36. System Informer — official overview: https://systeminformer.sourceforge.io/
37. System Informer — GitHub README (requirements, features, MIT, portable): https://github.com/winsiderss/systeminformer
38. System Informer — `LICENSE.txt` (MIT): https://raw.githubusercontent.com/winsiderss/systeminformer/master/LICENSE.txt
39. System Informer — commit `c6e44b2` “Update copyright and license (#1256)”, 14 June 2022: https://github.com/winsiderss/systeminformer/commit/c6e44b2feaaa0eb50d8d5fbd2f3db3fa4c176dbb
40. System Informer — `KSystemInformer/README.md` (driver security/verification): https://raw.githubusercontent.com/winsiderss/systeminformer/master/KSystemInformer/README.md
41. System Informer — Releases, v4.0.26241.138 and v3.2.25011.2103: https://github.com/winsiderss/systeminformer/releases
42. System Informer — Discussion #1375, “Should i enable kernel-mode driver?”: https://github.com/winsiderss/systeminformer/discussions/1375
43. System Informer — `COPYRIGHT.txt` (bundled component licenses): https://raw.githubusercontent.com/winsiderss/systeminformer/master/COPYRIGHT.txt
44. System Informer — About: https://systeminformer.sourceforge.io/about.php
45. Process Hacker 2.x — `LICENSE.txt` (GPLv3 with dynamic-linking exception): https://sourceforge.net/p/processhacker/code/HEAD/tree/2.x/trunk/LICENSE.txt
46. DeepWiki — *System Informer: Architecture* (third-party generated analysis; optional driver layer): https://deepwiki.com/winsiderss/systeminformer/2-architecture

### Linux monitors

47. htop — official site: https://htop.dev/
48. htop — man page (`htop.1.in`): https://raw.githubusercontent.com/htop-dev/htop/main/htop.1.in
49. htop — FAQ: https://htop.dev/faq.html
50. btop — README (features, config, license): https://github.com/aristocratos/btop
51. btop — man page: https://raw.githubusercontent.com/aristocratos/btop/main/manpage.md
52. GNOME Help — *System Monitor*: https://help.gnome.org/users/gnome-system-monitor/stable/
53. GNOME System Monitor — README (features, GPL-2.0): https://github.com/GNOME/gnome-system-monitor
54. GNOME Help — *Force Stop ("kill") a program immediately*: https://help.gnome.org/users/gnome-system-monitor/stable/process-kill.html
55. GNOME Help — *Find which program is using a specific file*: https://help.gnome.org/users/gnome-system-monitor/stable/process-identify-file.html
56. GNOME Help — *Make the information update faster or slower*: https://help.gnome.org/users/gnome-system-monitor/stable/process-update-speed.html
57. GNOME Help — *Check how much processor (CPU) capacity is being used*: https://help.gnome.org/users/gnome-system-monitor/stable/cpu-check.html
58. Apps for GNOME — *System Monitor*: https://apps.gnome.org/en/SystemMonitor/
59. Mission Center — official site: https://missioncenter.io/
60. Mission Center — README: https://gitlab.com/mission-center-devs/mission-center/-/raw/main/README.md
61. Flathub — *Mission Center*: https://flathub.org/en/apps/io.missioncenter.MissionCenter
62. Tom's Hardware — *How to manage your Linux resources with Mission Center*: https://www.tomshardware.com/software/linux/how-to-manage-your-linux-resources-with-mission-center
63. Mission Center — Merge request !551, *apps-page: Add option to disable the process tree*: https://gitlab.com/mission-center-devs/mission-center/-/merge_requests/551

### macOS Activity Monitor — Apple Support

64. Apple Support — *Activity Monitor User Guide for Mac*: https://support.apple.com/guide/activity-monitor/welcome/mac
65. Apple Support — *View information about Mac processes in Activity Monitor*: https://support.apple.com/guide/activity-monitor/view-information-about-processes-actmntr1001/mac
66. Apple Support — *View CPU activity in Activity Monitor on Mac*: https://support.apple.com/guide/activity-monitor/view-cpu-activity-actmntr43452/mac
67. Apple Support — *View GPU activity in Activity Monitor on Mac*: https://support.apple.com/guide/activity-monitor/view-gpu-activity-actm9329b315/mac
68. Apple Support — *View memory usage in Activity Monitor on Mac*: https://support.apple.com/guide/activity-monitor/view-memory-usage-actmntr1004/mac
69. Apple Support — *View energy consumption in Activity Monitor on Mac*: https://support.apple.com/guide/activity-monitor/view-energy-consumption-actmntr43697/mac
70. Apple Support — *View disk activity in Activity Monitor on Mac*: https://support.apple.com/guide/activity-monitor/view-disk-activity-actmntr1005/mac
71. Apple Support — *View network activity in Activity Monitor on Mac*: https://support.apple.com/guide/activity-monitor/view-network-activity-actmntr1006/mac
72. Apple Support — *View cache activity in Activity Monitor on Mac*: https://support.apple.com/guide/activity-monitor/view-cache-activity-actmcdbbd395/mac
73. Apple Support — *Run system diagnostics in Activity Monitor on Mac*: https://support.apple.com/guide/activity-monitor/run-system-diagnostics-actmntr2225/mac
74. Apple Support — *Quit an app or process in Activity Monitor on Mac*: https://support.apple.com/guide/activity-monitor/quit-a-process-actmntr1002/mac
75. Apple Support — *Change how often information is updated in Activity Monitor on Mac*: https://support.apple.com/guide/activity-monitor/change-how-often-information-is-updated-actmntr2224/mac
76. Apple Support — *Check if your Mac needs more RAM in Activity Monitor*: https://support.apple.com/guide/activity-monitor/check-if-your-mac-needs-more-ram-actmntr34865/mac

### Windows Task Manager — third-party / community (labeled in text)

77. Thurrott — *Task Manager (24H2)*: https://www.thurrott.com/books/windows-11-field-guide/312232/task-manager-24h2
78. Windows Central — *What's new with Task Manager on Windows 11 2022 Update*: https://www.windowscentral.com/whats-new-task-manager-windows-11-version-22h2
79. Windows Central — *These are my 19 tips to help you get even more from Task Manager on Windows 11*: https://www.windowscentral.com/software-apps/windows-11/these-are-my-19-tips-to-help-you-get-even-more-from-task-manager-on-windows-11
80. Winaero — *Customize Windows 11 Task Manager Columns and Settings*: https://winaero.com/customize-windows-11-task-manager-columns-and-settings/
81. How-To Geek — *Windows Task Manager: The Complete Guide*: https://www.howtogeek.com/405806/windows-task-manager-the-complete-guide/
82. Lifewire — *Task Manager (What It Is & How to Use It)*: https://www.lifewire.com/task-manager-2626025
83. HelpDeskGeek — *Windows 11 Task Manager In-Depth Guide and Overview*: https://helpdeskgeek.com/windows-11-task-manager-in-depth-guide-and-overview/
84. gHacks — *New Task Manager in Windows 11: Features, Efficiency Mode*: https://www.ghacks.net/2022/01/21/windows-11-has-a-new-task-manager-with-a-fluent-design-heres-how-you-can-try-it-in-the-insider-program/
85. ElevenForum — *Add or Remove Columns in Task Manager in Windows 11*: https://www.elevenforum.com/t/add-or-remove-columns-in-task-manager-in-windows-11.7173/
86. ElevenForum — *Reset All Task Manager Settings to Default in Windows 11* (community finding of `settings.json`): https://www.elevenforum.com/t/reset-all-task-manager-settings-to-default-in-windows-11.21869/
87. NinjaOne — *How to Turn 'Hide When Minimized' On or Off for Task Manager in Windows 11* (unofficial `settings.json` details): https://www.ninjaone.com/blog/hide-when-minimized/
88. ElevenForum — *Open Task Manager in Windows 11* (Ctrl+PageUp/Down, filter notes): https://www.elevenforum.com/t/open-task-manager-in-windows-11.484/
89. Windows Insider Blog — *Announcing Windows 11 Insider Preview Build 22621.1250 and 22623.1250* (down-arrow from search into results): https://blogs.windows.com/windows-insider/2023/02/02/announcing-windows-11-insider-preview-build-22621-1250-and-22623-1250/
90. ElevenForum — *Turn On or Off Always On Top for Task Manager in Windows 11* (`Alt+A`, `AlwaysOnTop`): https://www.elevenforum.com/t/turn-on-or-off-always-on-top-for-task-manager-in-windows-11.9591/
91. System Informer — `README.txt` (ExtendedTools disk/network requires admin; legacy text): https://raw.githubusercontent.com/winsiderss/systeminformer/master/README.txt
92. LinuxReviews — *GNOME System Monitor* (third-party feature/limitations overview; older-version caveats): https://linuxreviews.org/GNOME_System_Monitor
93. Process Explorer documentation (archived third-party copy) — *Columns and Column Sets*: https://documentation.help/procexp/documentation.pdf
94. Borehole — *Open-source licence changes across 1658 projects* (records `winsiderss/systeminformer`: GPL-3.0 → MIT, 2022-06-14): https://borehole.dev/data/licence-changes

### Local project evidence

- **[L1]** `docs/00-AUDIT.md` — project audit: `Taskmgr.exe` **10.0.26100.7462**, Windows 11 build 26100 (24H2), Processes screenshot, machine scale, and capture limits. Local file; not a public URL.
- **[L2]** `research/04-ui-ux.md` — project UI/UX draft: proposed status line, process-tree indentation, Details pane (`Ctrl+I`), accessibility and performance budgets. Local file; not a public URL.

---

*End of draft.*
