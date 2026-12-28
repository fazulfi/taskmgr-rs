# 03 — UI/UX Specification (binding contract)

Authority: **oil-ui-pro** is the final UI decision-maker, together with the user's locked decisions. This file is the condensed implementation contract; the exhaustive research appendix (measurements, rationale, per-screen state tables, token contrast math, unverified list) is [`research/04-ui-ux.md`](../research/04-ui-ux.md) and is part of this repository. Where this file and the appendix differ, this file wins.

Locked constraints: native Win32 + `windows-rs` + Direct2D/DirectWrite; desktop only (no mobile viewport, no mobile screenshots); English UI only; theme follows Windows light/dark; Windows 11 22H2+ x64; Per-Monitor V2 DPI aware; standard user by default with UAC on demand; baseline desktop 1920x1080, minimum window **960x540 DIP** (1024x720 at 100%; 1280x720 at 150%; 960x540 at 200% — the last two are the same physical 1920x1080 panel at 150%/200% scaling).

---

## 1. Direction — "Quiet instrument" (oil-ui-pro, one direction, no exploration)

A calm, dense, trustworthy Windows 11 system instrument. Warm porcelain/graphite neutral surfaces, hairline borders, Segoe UI Variable, tabular numerals, a restrained **signal-teal** accent (Windows system accent is used only when it passes contrast against the token pairs, otherwise the teal fallback is used). Status is always **label/icon + color** (never color alone). It should sit comfortably beside Windows Settings and built-in Task Manager while improving clarity of states, accessibility and focus.

What we deliberately do **not** do:

- No card-heavy dashboard, no summary tiles on Processes, no gradients/glassmorphism/decorative motion.
- No clone of Microsoft binaries/assets; original vector glyphs (our own Direct2D paths or Segoe Fluent Icons glyphs licensed with Windows), our own wording.
- No color-only severity/selection; no icon-only control without accessible name/tooltip.
- No hidden-only refresh control: cadence and freshness are always visible in the status line and Settings.
- No mobile layout or touch-first mode.
- No fake data in shipped UI. `--test-fixture` backend exists only for deterministic CI tests/screenshots and is visibly labelled `Fixture` in title/status; it is never enabled in normal launches.

Six-line workspace contract:

1. **Shell**: custom-drawn title bar (DWM dark-aware) with centered search + left sidebar (8 destinations, Settings pinned bottom) + page header + command bar + content + 24 DIP status line.
2. **Toolbar**: page commands in the command bar; disabled commands stay visible with a reason tooltip; overflow `…` for secondary commands.
3. **Actions near object**: row context menu mirrors the command bar; double-click/Enter opens Properties/details; destructive commands are visually and spatially separated.
4. **Density**: 28 DIP process rows (32 icon-density, 40 Users two-line), right-aligned tabular numbers, sticky header, virtualized rows, no layout shift between samples.
5. **Progressive disclosure**: Processes header shows system totals; groups expand to children; extra columns via chooser or auto-reveal at wide widths; a 320 DIP details pane is docked at wide widths and an overlay sheet below 1440 DIP.
6. **Feedback**: pending state on the invoking control, then success/failure inline (banner/toast) with the exact reason (e.g. "Access is denied. Elevate to end this process."). Never silent failure.

---

## 2. Window layout, breakpoints and sizing (DIP)

| Region | Size | Notes |
| --- | --- | --- |
| Title bar | 44 | App icon, "Task Manager RS", centered search 360x32 (300 at 1000–1279, 260 at 960–999), caption buttons OS-owned; DWM dark mode. |
| Sidebar | 236 expanded / 56 compact rail | Compact rail below 1120 DIP; 8 destinations, 36 DIP pitch, 16px glyph + label; selected = tinted surface + accent marker + semibold + UIA Selected. |
| Page header | 56 | Page title 20/28 semibold; contextual actions; on Processes carries nothing else (totals live in table header). |
| Command bar | 36–40 | Per-tab commands, overflow `…`, search not duplicated here (search lives in title bar on list pages). |
| Table header | 48 on Processes (two-line aggregate: column label + system total CPU/Memory/Disk), 36 elsewhere | Sortable; sort arrow; right-click / Alt+Down opens header menu; column chooser. |
| Rows | 28 dense / 32 icon / 40 Users | 14/20 text; group rows semibold with count `(n)` and chevron; tree indent 16/level with guides. |
| Details pane | 320 | Docked at ≥1440 DIP; overlay sheet below 1440; toggle `Ctrl+I`. |
| Status line | 24 | Left: freshness/cadence (`Updated now · Normal 1s`, `Paused`, `Stale`), center: selection/item count, right: privilege (`Standard` / `Administrator` + shield). |
| Default window | 1280x800 DIP | Centered on primary work area; position/size persisted and clamped to work area. |
| Minimum window | 960x540 DIP | Below 960 DIP width is unsupported (layout does not break; content scrolls, controls never clip). |
| Dialogs | 420–640 wide (see §6) | Centered on owner, modal, focus trap, Esc cancels, destructive default = Cancel. |

Breakpoints: **≥1716** (extended columns + docked details), **1440–1715** (docked details), **1120–1439** (sidebar expanded, details overlay), **960–1119** (compact rail, reduced columns/search width, details overlay). GPU columns appear only when a GPU/engine data source exists; NPU only when an NPU exists. All sizes scale by Per-Monitor V2; no fixed pixel bitmaps.

---

## 3. Design tokens (`ui/theme.rs`, runtime-resolved)

Contrast pairs must pass WCAG 2.2 AA (≥4.5:1 body text, ≥3:1 large text/UI boundaries/icons); verified by a computed-luminance test in CI and screenshot review. `research/04-ui-ux.md` contains the full contrast table.

### 3.1 Light

| Token | Value | Use |
| --- | --- | --- |
| `canvas` | `#FAF9F6` | Window/content background |
| `chrome` | `#F1EFEA` | Sidebar, title bar, command bar |
| `raised` | `#FFFFFF` | Inputs, dialogs, menus, details pane |
| `subtle` | `#ECE9E2` | Header/row dividers, inset blocks |
| `hover` | `#E6E2DA` | Row/control hover |
| `pressed` | `#DCD7CD` | Pressed |
| `selected` | `#DCEDEB` | Selected row/nav |
| `selectedHover` | `#CFE5E2` | Selected hover |
| `disabledBg` | `#F2F0EB` | Disabled control fill |
| `inverse` | `#1E2225` | Tooltip/dark-on-light chips |
| `textPrimary` | `#1A1C1E` | Body |
| `textSecondary` | `#4B5055` | Secondary |
| `textTertiary` | `#575C61` | Captions/labels |
| `textDisabled` | `#98968F` | Disabled text (non-essential only) |
| `onAccent` | `#FFFFFF` | Text on accent/danger solid |
| `borderSubtle` | `#D9D4CA` | Hairlines |
| `borderStrong` | `#B3ADA1` | Group boundaries |
| `borderControl` | `#7D766A` | Inputs, checkboxes, focus-adjacent boundaries |
| `accent` / `accentHover` / `accentPressed` | `#0B666B` / `#09575B` / `#07484C` | Primary actions, links, active nav marker |
| `accentSubtle` | `#DCEDEB` | Selected tint/badge |
| `scrollThumb` | `#857E72` | Scrollbar thumb (auto-hide) |
| `success` / `warning` / `danger` / `dangerSolid` / `info` | `#17663A` / `#7A4A00` / `#A3231D` / `#B3261E` / `#0B5A7A` | Semantic text/icon; `dangerSolid` for destructive button fill |
| Heat ramp (0, >0–2%, >2–8%, >8–20%, >20%) | `#FAF9F6`, `#ECF0EE`, `#E0E9E7`, `#D1E0DE`, `#BED4D3` | CPU/memory/disk/network/GPU cell heat; text stays `textPrimary`; heat never the only cue (number present). |

### 3.2 Dark

| Token | Value | Use |
| --- | --- | --- |
| `canvas` | `#191B1D` | Content background (matches observed reference canvas) |
| `chrome` | `#202325` | Sidebar/title/command bar |
| `raised` | `#24282B` | Inputs, dialogs, menus, details pane |
| `subtle` | `#222629` | Dividers/inset blocks |
| `hover` | `#2C3135` | Hover |
| `pressed` | `#363C41` | Pressed |
| `selected` | `#173638` | Selected row/nav |
| `selectedHover` | `#1C4042` | Selected hover |
| `disabledBg` | `#1F2224` | Disabled fill |
| `inverse` | `#F1F3F2` | Inverse chips |
| `textPrimary` | `#F3F5F4` | Body |
| `textSecondary` | `#BEC4C2` | Secondary |
| `textTertiary` | `#A6AEAC` | Captions |
| `textDisabled` | `#6C7376` | Disabled text |
| `onAccent` | `#062022` | Text on accent |
| `borderSubtle` | `#33383C` | Hairlines |
| `borderStrong` | `#4A5156` | Group boundaries |
| `borderControl` | `#7F878D` | Controls |
| `accent` / `accentHover` / `accentPressed` | `#63C7C9` / `#7AD4D6` / `#4DB4B6` | Primary actions/links/active marker |
| `accentSubtle` | `#16383A` | Selected tint/badge |
| `scrollThumb` | `#6C747A` | Scrollbar thumb |
| `success` / `warning` / `danger` / `dangerSolid` / `info` | `#78D99A` / `#F3C46A` / `#FF9E96` / `#B3261E` / `#8CCBEA` | Semantic |
| Heat ramp | `#191B1D`, `#1F292B`, `#243537`, `#2B4446`, `#325557` | Cell heat; observed reference heat cells ≈ `#202429`/`#2A333D`. |

Chart background: light `#FCFBF9`, dark `#141618`. Chart series (6, colorblind-aware, always labelled or patterned): teal, violet, blue, amber, plum, olive (exact values in appendix §tokens). Solid destructive button uses `dangerSolid #B3261E` + white text in both themes.

### 3.3 High contrast

When Windows high contrast is active (`SPI_GETHIGHCONTRAST` or `WM_SETTINGCHANGE`), ignore the palettes above: use system colors (`COLOR_WINDOW`, `COLOR_WINDOWTEXT`, `COLOR_HIGHLIGHT`, `COLOR_HIGHLIGHTTEXT`, `COLOR_HOTLIGHT`, `COLOR_GRAYTEXT`, `COLOR_BTNFACE`, `COLOR_BTNTEXT`), 2px floating borders on surfaces/controls, hatch/pattern fills for heat and chart series, no Mica/transparency. Focus ring = `COLOR_HIGHLIGHT` 2px with 2px offset. Status still has text/icon labels.

### 3.4 Typography

| Role | Font | Size / line (DIP) | Weight |
| --- | --- | --- | --- |
| Page title | Segoe UI Variable Display | 20 / 28 | Semibold 600 |
| Section header | Segoe UI Variable Text | 16 / 22 | Semibold 600 |
| Aggregate value (Processes header) | Segoe UI Variable Text, tabular | 16 / 20 | Semibold 600 |
| Body / table | Segoe UI Variable Text | 14 / 20 | Regular 400 |
| Table header / caption / status | Segoe UI Variable Small | 12 / 16 | Semibold 600 (header) / Regular 400 (caption/status) |
| Metric (Performance) | Segoe UI Variable Display, tabular | 28 / 34 | Semibold 600 |
| Monospace (paths, command line, PID detail) | Cascadia Mono (fallback Consolas) | 12 / 16 | Regular |

Minimum text 12 DIP. Numeric columns use tabular figures and right alignment. Fallback chain Segoe UI Variable → Segoe UI → system sans; never rely on font smoothing for contrast.

### 3.5 Space, radius, elevation, icons, motion

- Spacing scale 4/8/12/16/24/32 DIP; page padding 16; table cell horizontal padding 8; nav item 230x36 inside 236 sidebar.
- Radius: 4 controls/inputs/rows, 6 menus/cards/dialogs, 8 larger surfaces; pills only for status badges.
- Elevation: dialogs/menus get 1px border + soft shadow (`0 8 24 rgba(0,0,0,0.18)` light / `0.45` dark); tables/panes flat, hairline dividers.
- Icons: 16 DIP inline (1.5 stroke), 20 DIP nav/command bar; currentColor; status glyphs leaf (running) / pause (suspended) etc. with text.
- Motion (all ≤200 ms, ease-out unless noted): press 90 ms, state change 120 ms, enter 150 ms, exit 100 ms, pane-in 180 ms, dialog in 160 ms / out 110 ms; graphs redraw instantly per sample, no tween. Reduced motion: when `SPI_GETCLIENTAREAANIMATION` is off, all durations = 0 ms and spinners become static labelled progress. No flashing; no layout shift when a value changes.

---

## 4. Information architecture and refresh model

Sidebar order: **Processes · Performance · App history · Startup apps · Users · Details · Services**, then **Settings** pinned at bottom. `Ctrl+1..8` switches page; `Ctrl+Tab`/`Ctrl+Shift+Tab` cycles pages. Sidebar keyboard: Up/Down/Home/End, Enter/Space activates; `F6` cycles sidebar → title/search → command bar → content/table → details pane → status line. Every nav item exposes `SelectionItem` + `AutomationId=Nav<Page>`.

Refresh: **High 0.5 s / Normal 1 s (default) / Low 4 s / Paused**. Cadence is global and visible in the status line and Settings. `F5` ("Refresh now") takes exactly one snapshot and remains paused if paused. Paused shows a `Paused` badge + warning status line and keeps data visible; data older than 3× the interval is labelled `Stale` (not silently presented as current). Resume forces a fresh CPU-delta baseline (first sample shows "Collecting first sample…", never fake zeros). No layout shift between samples; selection persists by identity.

Search (title bar, list pages): `Ctrl+F` or `Ctrl+E` focuses; 120 ms debounce; per-tab query retained; matches name/publisher/PID/description as appropriate to the tab; shows match count badge; clear button; empty state "No <items> match" + Clear filter. Search does not exist on Performance/Settings.

---

## 5. Screens

### 5.1 Processes (representative screen)

- **Command bar**: `Run new task` (visible on all pages), `End task`, `Efficiency mode`, `…` (Restart, End process tree, Create dump file, Analyze wait chain, Open file location, Go to details, Go to service(s), Search online, Properties). Disabled commands stay visible with reason tooltip.
- **Aggregate table header** (two-line, 48 DIP): column labels plus system totals for CPU / Memory / Disk (and GPU when present), e.g. `CPU 29%`, `Memory 77%`, `Disk 5%`, tabular; totals are live and carry the same heat scale. There is **no separate summary-tile strip**.
- **Columns**: core defaults — Name (flex, min 220), Status (44), CPU (76), Memory (96, active working set), Disk & I/O (96, tooltip: includes non-disk I/O; never labelled disk-only), Network (88), GPU (84 if present), Power usage (96, label Low/Medium/High/Very high with "estimate" tooltip); auto-reveal at content width ≥1480: GPU engine (116), Power usage trend (104), NPU (72 if present). Default sort: Memory desc. Click sorts; right-click/Alt+Down header menu; chooser dialog for all columns.
- **Grouping**: group-by-type headers **Apps / Background processes / Windows processes**; groups roll up metrics and show `(n)`; expand/collapse via chevron, Enter, Right/Left; tree indent 16/level with guides; selection is by identity (PID + creation time); group actions apply to all group processes after confirmation listing count.
- **Row states**: hover, selected, focus ring, suspended (pause glyph + `Suspended`), not responding (warning glyph + `Not responding`), Efficiency mode, access-denied fields `—` with tooltip reason; heat cells use ramp + numeric value.
- **Details pane**: 320 DIP, docked ≥1440 else overlay sheet; shows selected process summary, path, command line, user, CPU/memory/IO and quick actions; `Ctrl+I` toggles.
- **Paused / stale / errors**: paused badge + warning line; inline banner (40 DIP) above table for partial data ("Some process details require elevation." + `Elevate`); partial data still shown.
- **Initial load**: skeleton rows + "Collecting first sample…" until first sample is ready.

### 5.2 Performance

- **Resource rail** 232 DIP (200 below 1120): CPU, Memory, Disk 0..n, Ethernet/Wi-Fi, GPU 0..n; each row has mini 60s graph, name, current value; selected row accent marker; Up/Down navigates.
- **Main panel**: resource title, large 60s graph (height `clamp(160, 30%, 320)` DIP) with hover crosshair (timestamp + value), stats grid (4 columns wide, 3 medium, 2 narrow), CPU adds per-logical-processor mini graphs (140x64; 12 logical on baseline → 3x4 grid, adapt) and Kernel times toggle.
- **Stats**: CPU — Utilization %, Speed, Processes, Threads, Handles, Up time, Base speed. Memory — In use (GB/%), Available, Committed, Cached, Paged pool, Non-paged pool, Hardware reserved. Disk — Active time %, Avg response time, Read/Write speed, Capacity (used/total). Network — Send/Receive Mbps, Adapter, Link speed, IPv4/IPv6. GPU — Utilization %, Dedicated/Shared/Total GPU memory, Driver version/date, DirectX version, Physical location, Hardware reserved.
- **Unavailable data**: omit the rail item (no GPU/battery) or show `Not available` with reason; never fake a graph. `Open Resource Monitor` launches `resmon.exe`.
- **Graphs**: 60 samples at current cadence; 1 px line + 20% alpha area fill; subtle grid; sane y-scale (CPU 0–100%, memory 0–total). UIA exposes `Name` + text summary (e.g. "CPU utilization, 26 percent, 60 second history") updated ≤1 Hz, not per-frame.

### 5.3 App history

- **Command bar**: `Delete usage history` (confirm), `Switch to`, `Search online`, `Properties`.
- **Columns**: Name, CPU time, Network, Metered network, Notifications; optional Non-metered network, Downloads, Uploads. Columns whose data source is unavailable are hidden and documented, or show `—` with tooltip — never invented numbers (see `docs/02-PLAN.md` data-source contract).
- **Sorting/search** like Processes. **Empty state**: "No app history yet. Usage appears after apps run." + explanation that history is collected by Task Manager RS since first run (own hourly store; SRUM is not read) and kept until cleared. **Clear**: dialog "Clear usage history for all apps? This cannot be undone." (danger, default Cancel) → toast.

### 5.4 Startup apps

- **Command bar**: `Enable`, `Disable`, `Open file location`, `Search online`, `Properties`.
- **Columns**: Name, Publisher, Status (`Enabled`/`Disabled`), Startup impact (3-bar meter + label; default `Not measured`, optional own observer labelled estimated with High/Medium/Low thresholds), Startup type (`Registry (user)`, `Registry (machine)`, `Startup folder`, `Packaged app`), optional Command/Path. Scheduled tasks/services are not mixed into this tab (matches Windows Settings startup list).
- **Impact**: label + bar/icon (color reinforces only); default `Not measured` (no public API). Default sort: impact desc then Name.
- **Enable/Disable**: user-scope registry/StartupApproved without elevation; HKLM Run key via helper with elevation pre-prompt; packaged app startup task has no public toggle API → action deep-links to Settings > Apps > Startup; failures inline with exact error; rollback/no-change reported.
- **Empty state**: "No startup apps found."

### 5.5 Users

- **Command bar**: `Sign off`, `Disconnect` (when applicable), `Send message` (optional), `…` (Properties/Search online); destructive actions confirm with default Cancel. No fake `Switch user` action (no simple documented WTS call; omitted or routed to Windows UI).
- **Columns**: User, Status (text + dot: Active/Disconnected/Signed in), CPU, Memory, Disk, Network, GPU; 40 DIP two-line rows; child process rows 28 DIP indent 24; expand a user to processes (Name, PID, CPU, Memory) with `End task` after confirmation.
- **Sessions**: system/service sessions hidden by default or shown as `System` without sign-off; non-admin sees sessions but privileged actions explain and pre-prompt elevation.

### 5.6 Details

- **Command bar**: `Run new task`, `End task`, `End process tree`, `Set priority` (submenu), `Set affinity`, `Create dump file`, `Analyze wait chain`, `UAC virtualization`, `Switch to`, `Bring to front`, `Open file location`, `Go to service(s)`, `Search online`, `Properties`, `…` (column chooser).
- **Default columns**: Name (260, frozen), PID (72, mono/tabular), Status (88), User name (150), CPU (76), Memory (active private working set, 160), Architecture (96), Description (flex, min 200). 40+ optional columns via searchable, grouped chooser dialog (560): Command line, Image path, Platform, Start time, Handles, Threads, Priority, I/O reads/writes/other, GPU %, GPU engine, Power usage/trend, UAC virtualization, Page faults, WS/private/shared bytes, etc. (full list in appendix).
- **Table**: flat, virtualized, multi-select (Ctrl/Shift); right-click mirrors command bar; double-click/Alt+Enter Properties; `Ctrl+C` copies selection as TSV (headers + visible columns).
- **Set priority**: Real time/High/Above normal/Normal/Below normal/Low; current checked; High/Real time extra warning; raising requires elevation; failure inline.
- **Set affinity**: checkbox per logical processor, Select all/Clear all, empty mask rejected; disabled with reason if denied.
- **UAC virtualization**: shows Enabled/Disabled/Not allowed with tooltip.
- **Access denied**: toast/banner "Access is denied. Elevate to retry." + `Elevate`; never silent.

### 5.7 Services

- **Command bar**: `Start`, `Stop`, `Restart`, `Open Services` (`services.msc`), `Go to details` (navigates to Details filtered by PID, or banner if not running).
- **Columns** (fixed): Name (service name), PID, Description, Status (`Running`/`Stopped`/`Start pending`/`Stop pending`/`Paused`), Group; optional Start type, Logon as via chooser.
- **Actions** enabled by state; most modifications require elevation via helper with pre-prompt; list renders what a standard user can enumerate; banner "Some services cannot be modified without elevation." + `Elevate`; pending states show labelled progress; refresh at cadence or manual.

### 5.8 Settings (single column, max 760 DIP, pinned bottom of sidebar)

Apply immediately, inline "Saved" confirmation (no Save button), reset requires confirm. Sections:

1. **Start page** — default Processes.
2. **Update speed** — High 0.5 s / Normal 1 s (default) / Low 4 s / Paused (same global state as status line).
3. **Window management** — Always on top; Hide when minimized; Minimize on use (Run new task / Properties).
4. **Other options** — Show full account name; Show history for all processes; Show suspended status (default on); Confirm before ending tasks (default on; cannot disable confirmation for system/critical targets).
5. **Appearance** — Follow Windows (default) / Light / Dark; use Windows accent color when it passes contrast (default on, falls back to teal otherwise); row density Compact 28 (default) / Comfortable 32; show severity icons (forced on in high contrast).
6. **About** — app version, commit, license MIT, repo/issue links, `Copy diagnostics` (OS build, app version, elevation state, last error; no PII beyond that, previewable), `Open log folder`, reset settings.

Persistence: `%LOCALAPPDATA%\TaskManagerRS\settings.json`, versioned schema, atomic write, corrupt → `.bak` → defaults with one-time toast. Ctrl+Shift+Esc option: only if safe/supported per T9; never replaces `taskmgr.exe`; otherwise honest note + shortcut/taskbar-pin guidance. "Start when I sign in" writes per-user Run key only after confirmation, off by default.

---

## 6. Dialogs and flows

| Dialog (width DIP) | Trigger | Content | Buttons / default | Notes |
| --- | --- | --- | --- | --- |
| Confirm End task (420) | End task | Object name(s)+PID(s), "Unsaved data in this app may be lost.", extra warning for system/critical targets; multi-select lists count + names | `End task` danger solid; `Cancel` default focus | Destructive never Enter default; Delete key opens this dialog, never kills directly. |
| End process tree (420) | End process tree | Root name/PID, "All child processes will also end.", expandable child list (max 8 rows + "and N more") | `End process tree` danger; `Cancel` default | Only descendants discovered before action; partial failure reported. |
| Restart (420) | Restart | "Restart <name>? The process and its unsaved data will close and start again." | `Restart` danger; `Cancel` default | If mechanism unsupported, explain exact limitation. |
| Create new task (480) | Run new task / Alt+N | "Open" input with helper text, `Browse…`, checkbox "Create this task with administrative privileges", inline validation/error area | `OK` accent, `Cancel` | Enter submits when valid; empty/whitespace disabled; admin path uses OS UAC via `ShellExecuteEx(runas)`; failure keeps dialog open with exact Win32 error; no shell interpolation. |
| Create dump file (520) | Create dump file | Step 1 warning/explanation + path via native Save dialog (`*.dmp`, overwrite confirm); step 2 non-cancellable progress; step 3 success with path + `Copy` + `Open location` | `Continue`, `Cancel`, `Close` | Cancellation is not claimed if the OS API cannot cancel; failure leaves no success state and reports exact error. |
| Analyze wait chain (640) | Analyze wait chain | Chain list/tree process → thread → wait reason/object; plain-English explanation; refresh timestamp; empty/denied state | `Refresh`, `Close` | Read-only; handles cycles/access denied. |
| Set affinity (440) | Set affinity | Logical processor checkboxes, Select all/Clear all, current mask summary | `OK` accent, `Cancel` | Empty mask rejected; failure keeps dialog open. |
| Send message (420) | optional secondary | Simple message dialog if retained; otherwise omitted | `Send`, `Cancel` | Only if implemented with documented mechanism. |
| Column chooser (560) | Header menu / `…` | Searchable, grouped checkbox list with reorder for visible columns; Reset to defaults | `OK`, `Cancel` | Changes apply on OK; visible columns never empty. |
| Delete usage history (420) | App history | "Clear usage history for all apps? This cannot be undone." | `Delete` danger; `Cancel` default | Confirmation required; toast on success. |
| Properties (560–640) | Double-click/Alt+Enter | Tabs General (name, PID, path, command line, publisher, version, signature status, start time, user), Performance (CPU, memory, handles, threads, I/O), Details (read-only key values) | `Close` | Copyable fields; no editing. |
| Sign off / Disconnect (420) | Users | User name + consequence; sign-off warns unsaved work will close | destructive action; `Cancel` default | Only explicit confirm calls WTS API. |
| Elevation pre-prompt (420) | Any privileged action as standard user | "This action needs administrator rights. Windows will ask for permission next." + action name | `Continue` accent, `Cancel` | Never draw a fake UAC; OS prompt follows; declined/cancelled elevation returns "Elevation was cancelled." with no retry loop. |
| Reset settings (420) | Settings | "Reset all settings to defaults?" | `Reset` danger; `Cancel` default | Resets file, keeps app running. |

Global dialog behavior: Esc closes (dump progress step explains non-cancellable state); focus trap; focus returns to invoker; destructive default focus = Cancel; toasts bottom-right above status line, 4 s (5 s for irreversible, 6 s when they carry an action), dismiss button, UIA live region polite; any action >150 ms shows pending state on invoking control while UI stays responsive.

---

## 7. Keyboard, accessibility, UIA (WCAG 2.2 AA)

- **Global**: `Ctrl+1..8` pages; `Ctrl+Tab`/`Ctrl+Shift+Tab` cycle; `Ctrl+F`/`Ctrl+E` search; `F5` refresh now; `F6`/`Shift+F6` cycle regions; `Ctrl+I` details pane; `Alt+F4` close; `Ctrl+,` Settings; `Alt+N` Run new task; `Alt+E` End task; `Alt+V` Efficiency mode; `Alt+M` manage users; `Alt+O` Open Services; `Alt+Enter` Properties; `Alt+Down` column header menu; `Shift+F10`/menu key context menu.
- **Sidebar**: Up/Down/Home/End, Enter/Space.
- **Table**: Up/Down/PageUp/PageDown/Home/End move; Shift+arrows extend; Ctrl+arrows move focus; Ctrl+A select all; Ctrl+C copy TSV; Enter toggles group / opens Properties; Right/Left expand/collapse; Space toggles group; Delete opens End task confirmation.
- **Dialog**: logical Tab order, explicit initial focus, Enter = non-destructive primary, Esc = Cancel, destructive default = Cancel.
- **UIA**: every control exposes Name, ControlType, HelpText, IsEnabled, IsSelected, ToggleState, Value, and Invoke/SelectionItem/Grid patterns as applicable. Stable `AutomationId` contract: `Nav<Page>`, `SearchBox`, `CmdRunNewTask`, `CmdEndTask`, `CmdEfficiencyMode`, `CmdDetailsPane`, `CmdOverflow`, `Table<Page>`, `Col<Name>`, `StatusLine`, `Dialog<Name>`, `DialogPrimary`, `DialogCancel`, etc. (full list in appendix). Grid/Table patterns with row/column headers; sort state in `ItemStatus`; toasts/status via `LiveRegionChanged` polite; graphs expose name + text summary refreshed ≤1 Hz.
- **Focus visible**: 2px focus ring with 2px offset on every interactive element; never removed; selected and focused are visually distinct.
- **Contrast**: text ≥4.5:1; large text ≥3:1; UI boundaries/icons ≥3:1; verified by computed-luminance CI test + screenshots.
- **Non-color-only**: status, severity, errors, selection, chart series include text/icon/pattern.
- **Motion**: honor `SPI_GETCLIENTAREAANIMATION`; no animation >200 ms; graphs static per sample.
- **Text scaling/DPI**: all layout in DIPs; 200% DPI pass; no clipped text at 960x540 DIP (minimum) or 1024x720 at 100%.

---

## 8. Visual review and CI screenshot evidence (RDP runner only)

Local screenshots/tests/builds of our app are forbidden. All visual verification runs on the self-hosted interactive RDP runner (`docs/04-TEST-PLAN-CI.md`):

1. Build release on runner.
2. UI tests run against the real machine; deterministic screenshots use the read-only `--test-fixture` backend (visibly labelled `Fixture`, never shipped enabled) for stable row/state coverage.
3. **Tier A per PR** (~92 PNGs, target): 100% DPI light+dark × all 8 tabs (16); key states ~36 (group expanded, search active, empty search, paused, stale, access-denied banner, selection, context menu, focus, all dialogs); high contrast × 8; 200% DPI × 8; 1024x720 × 8. **Tier B nightly/release** (~60–80 more): 150% DPI, multi-select, long names, overflow, additional dialogs, hover/crosshair, resize breakpoints 1440/1120/960. Mobile N/A (desktop-only).
4. Artifacts: `artifacts/ui/<run-id>/<dpi>/<theme>/<tab>/<state>.png` + `manifest.json` + `uia/` snapshots; upload via `actions/upload-artifact`. Automated checks: visual diff (anti-aliasing/font-hinting tolerance only), token contrast, layout invariants (no clipped/overlapping text, target ≥24x24 DIP), UIA snapshots, keyboard walk, reduced-motion/theme/DPI switch, and a guard that fails if local-run evidence is claimed.
5. Independent oil-ui-pro reviewer reads the real artifacts and checks the six-line contract, hierarchy, density, focus, state coverage, accessibility; findings become follow-up queue items. Reviewer does not score visuals without screenshots.

Every UI queue task requires these artifacts; a UI task is not done without light/dark screenshots at 100% and 150% DPI (200% for layout-critical tasks).

---

## 9. Out of scope for v1 UI

- Mobile/tablet layouts, touch gestures, web views.
- Localization (English only; strings centralized for later).
- System tray icon/minimize-to-tray; auto-update UI; telemetry/analytics.
- Custom accent beyond Windows accent (contrast-gated) or the teal fallback.
- Unverified reference behaviors remain explicitly open until a runner spike or documented API confirms them (list in appendix §open items: e.g. exact Windows 11 22H2 vs 24H2 label differences, NPU/GPU availability flags, system accent API, text-scaling API, RDP DPI mechanism, Mica optional, Ctrl+Shift+Esc OS ownership, hide/minimize semantics, dump cancellation).
