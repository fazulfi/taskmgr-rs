# 04 — UI/UX Design Draft: Task Manager RS

| Field | Value |
| --- | --- |
| Status | Draft for swarm integration — design authority: `oil-ui-pro` (workspace skeleton) |
| Product | **Task Manager RS** — standalone native Windows 11 Task Manager, English UI |
| Platform | Windows 11 22H2+ · Win32 + `windows-rs` + Direct2D/DirectWrite · desktop only · 1920×1080 primary |
| Scope | UI direction, reference audit, screen/flow specs, tokens, interaction/motion, DPI/resize, CI evidence plan |
| Evidence | Real reference PNG: `assets/audit/taskmgr-processes-cropped.png` (974×875). No product build, test, cargo, lint, or executable run was performed. |
| Claim labels | **[Measured]** = read from the reference PNG or computed from listed tokens · **[Proposed]** = this design's decision · **[Unverified]** = parity/API/behavior claim not proven in this environment |

> **Hard boundary:** this document is a design draft only. Nothing here claims a rendered product, passing interaction, or passing accessibility test. All product screenshots must come from the RDP CI runner (Section 8), never from a local machine.

---

## 0. Executive summary

Task Manager RS should feel like a **quiet instrument**: a calm, exact Windows-native diagnostic surface where the live process table and performance traces are the protagonists, chrome recedes, numbers line up like calibrated ticks, and every action has a visible, honest state. It should read immediately as Windows Task Manager's sibling — same eight destinations, same command bar, same dense table, same heatmap and status glyphs — but with a warmer neutral surface, a restrained signal-teal fallback accent, explicit process-tree hierarchy, a persistent status line for update cadence/paused state, and accessibility built into the token layer rather than added later.

**Do not build:** a generic AI dashboard with KPI cards, gradient hero panels, glassmorphism, pill-shaped badges on every row, animated count-up numbers, or decorative charts. The instrument is the table, the trace, and the controls around them.

---

## 1. oil-ui-pro "six lines" for this workspace

### 1.1 User and task

Windows 11 desktop users — power users, developers, support engineers, and ordinary people whose PC feels slow or has a hung app — on a 1920×1080 primary display, using mouse and keyboard, in English. They open Task Manager to answer **"What is using this PC right now, is it a problem, and what can I do about it?"** and then act without losing their place: end a task, throttle an app with Efficiency mode, disable a startup app, restart a service, inspect a process, run a new task, or read resource history.

### 1.2 Protagonist and primary action

| Surface | Protagonist | Primary action | Everything else |
| --- | --- | --- | --- |
| Processes (default) | The live process table, with system aggregates in its column headers | **Select a process → End task** (confirmed), with **Efficiency mode** as the gentler alternative | Search, Run new task, details pane, column/sort tools are supporting; destructive actions never look like the default |
| Performance | The selected resource's large live trace + stat block | **Copy** or **Open Resource Monitor** (monitoring is read-only) | Resource list, graph-type changes, sub-charts |
| App history | The per-app usage ledger | **Open app** (when launchable) | Delete usage history is a separated destructive action |
| Startup apps | The startup list with impact micro-meters | **Enable / Disable** selected app | Properties, file location, online search |
| Users | Signed-in users and their expandable processes | **Disconnect** (session-safe) | Sign off, send message, switch/manage accounts |
| Details | The wide per-process table | **End task** (multi-select aware) | Process tree, priority, affinity, dump, wait chain, properties |
| Services | The service list with state | **Start / Stop / Restart** (state-dependent) | Open Services, Go to details, online search |
| Settings | Immediate preference controls | Change a setting (applies immediately) | Reset defaults is secondary and confirmed |

`Run new task` is the one persistent secondary command on every page. No screen has two filled-accent buttons competing.

### 1.3 Baseline and deviation

**Baseline (keep — users already expect it):** left navigation with eight destinations and Settings pinned at the bottom; centered search in the title bar; one compact page header with title + command bar + overflow; table-first data tabs; 28 px rows; two-line aggregate headers on Processes; accent-tinted heat cells behind exact numbers; leaf/pause status glyphs; right-click context menus; dedicated Settings page for start page, update speed, and window behavior; light/dark follows Windows.

**Deviations (only where this product earns them):**

1. **Porcelain/graphite neutral surfaces + signal-teal fallback accent** instead of stock neutral gray/blue. The reference is flat dark gray; a slightly warmer light canvas and a more deliberate graphite dark canvas make long monitoring sessions calmer. Heatmap and selection accent still follow the Windows accent when it passes contrast; teal is the accessible fallback and CI baseline.
2. **A 24 px instrument status line** at the bottom of the content area, showing update cadence, freshness, paused state, and selection summary. The reference gives no persistent indication that updates are paused or how stale data is; this is the main status-clarity addition. It costs 24 px and no table rows at 1920×1080.
3. **Explicit process-tree indentation and guides.** In the reference, child rows align their icon and text with the parent and only lose the chevron, so hierarchy is hard to scan (Section 2). Task Manager RS indents 16 px per level and draws a 1 px guide.
4. **Status is never color-only.** Every status glyph has a tooltip and UIA name; Startup impact uses text + bar count; Services and Startup states use icon + text; heat cells always contain the number. In high contrast, heat fills become hatched/neutral and chart series use dash patterns + direct labels.
5. **Opt-in details pane** (`Ctrl+I`) for causal/contextual detail instead of duplicating list fields. It docks at ≥1440 DIPs and becomes an overlay sheet below that.
6. **Adaptive defaults at small DIP widths and high DPI:** nav auto-compacts below 1120 DIPs; Processes reveals its extended default columns only when content width ≥1480 DIPs; Details freezes Name. This keeps 1024×720 at 100% and 1920×1080 at 200% usable without hiding the primary table.
7. **Column chooser has a discoverable overflow entry** (`…` → Select columns…) in addition to the native header right-click. Details gets a searchable grouped chooser because it has 40+ columns.

No other structural deviation is justified. If a choice is not listed above, match Windows Task Manager behavior.

### 1.4 Direction

**"Quiet instrument."** Task Manager as a precision bench instrument: calm, exact, and continuous. One surface, not a grid of cards. Data is the hero; rules are thin; numbers are calibrated; one live trace carries the product's pulse. The first impression at 1920×1080 is a dense but breathable process table with system totals already visible in the header, subtle heat cells showing where the load is, and a single restrained accent used for live/selected state — not decoration.

**Signature devices (use sparingly, repeat consistently):**

- **The aggregate header as system gauge:** Processes' column header shows system totals (CPU 29%, Memory 77%, Disk 5%, Network 0%) above the column labels, exactly as the reference does. This is the product's native instrument readout.
- **Calibrated heat:** 5-step accent-tinted cell ramp, no borders, full-cell fill, numbers always readable on top. Step 0 is the canvas.
- **Live trace:** the app icon's pulse line, the status-line live dot, and Performance graphs share the same signal accent and 1.5 px trace weight. A paused state turns the live dot into a pause glyph and labels the status line.
- **Calm neutral split:** chrome (title bar, nav, status line) is one step distinct from the opaque canvas; content is never placed on translucent Mica/Acrylic. Mica, if enabled at all, is limited to the title bar/nav backdrop behind opaque chrome and must fall back to the solid token values.

### 1.5 Typography, color, and visual

- **Type:** Segoe UI Variable (Display/Text/Small via optical sizing), weights Regular 400 and Semibold 600 only; no italics or faux bold. Page title 20/28 semibold; body and table cells 14/20; captions/headers 12/16; system aggregates 16/20 semibold; Performance hero numbers 28/34 semibold. All numeric columns, aggregates, stat values, axes, and timers use tabular lining numerals.
- **Color:** light = warm porcelain canvas `#FAF9F6`, chrome `#F1EFEA`, ink `#1A1C1E`; dark = graphite canvas `#191B1D`, chrome `#202325`, soft-white text `#F3F5F4`. Interactive accent is the Windows system accent when it passes contrast, otherwise signal teal `#0B666B` (light) / `#63C7C9` (dark). Semantic green/amber/red/blue appear only for state. Heatmap uses the resolved accent mixed into the canvas in five steps. Chart series use a separate six-hue instrument palette (teal, violet, blue, amber, plum, olive) with direct labels.
- **Visual identity:** vector app icon (16/20/24/32/48/256): a neutral rounded tile with a single teal pulse/trace line. Icons use Fluent System Icons (via `Segoe Fluent Icons` glyphs or vector equivalents) at 16/20 px, one visual weight. Process/app icons come from the shell at native DPI with a generic process fallback. No bitmap hero, no illustration, no decorative background.

### 1.6 Motion and states

Live values update in place at the selected cadence with zero layout shift; nothing counts up or flashes. Press feedback appears immediately (scale 0.98/90 ms); selection and focus appear instantly to ≤120 ms; flyouts/menus enter 150 ms and exit 100 ms; dialogs enter 160 ms and exit 110 ms; the details pane enters 180 ms and exits 120 ms. All of it collapses to 0 ms under Windows "Show animations" off / reduced motion. First load shows the shell immediately and a skeleton only after 150 ms if data has not arrived; routine updates keep existing content and mark freshness in the status line. Main states covered on every tab: first-load skeleton, live updating, paused, search active, search no-results, true empty, operation pending, success, inline failure with recovery, access denied with elevation handoff, and UAC-declined return.

---

## 2. Audit of the real Windows Task Manager reference

### 2.1 Evidence and limits

- Source: `assets/audit/taskmgr-processes-cropped.png` — 974×875 PNG, dark theme, Processes tab, no row visibly selected, Memory column sorted/focused.
- **Limits:** only the Processes tab, only dark theme, and the right side of the table is cut off (the Network column is only partially visible, later columns are not shown). Light theme, other tabs, hover/selection, dialogs, empty/loading/error states, keyboard focus traversal, UIA, and DPI behavior are **not observable** in this reference and are therefore **[Unverified]** against the real app. Tab specifics in Section 4 are based on public Windows 11 Task Manager documentation plus known behavior and are marked where parity needs confirmation.
- The task brief estimated row density at ~25 px; **[Measured] row pitch in this PNG is 28 px** (heat-cell boundaries at y = 155–182, 183–210, 239–294, … at 1 px = 1 DIP in the crop). This spec uses **28 px**.

### 2.2 Measured geometry and color [Measured from PNG]

| Region | Measurement | Notes |
| --- | --- | --- |
| Crop | 974×875 px | Includes ~8 px shadow/border on left/right; visible window spans x=8..965 (958 px), y=1..866 (866 px) |
| Title bar | y=1..42, ~42 px tall; bg `#202020` | App icon 16 px at x≈28; title "Task Manager" x≈66, y≈24; caption buttons at x≈856, 899, 941 |
| Search field | x≈309..634 (326 px wide), y≈10..41 (32 px tall) | Centered pill, radius 16, fill `#2D2D2D`, top border `#353535`, 16 px search icon, placeholder 14 px, no clear button while empty |
| Side bar | x=8..243 (236 px wide), y=43..865; bg `#202020` | Hamburger icon at x≈28, y≈76 |
| Nav item (active) | x≈13..242 (230×36), y≈98..133; fill `#2D2D2D`, radius 4 | Accent indicator at x≈12, y=110..121 (3×12 px visible; sampled `#B0C6CB`); 16 px icon + 14 px label |
| Nav list | Item pitch ≈36 px | Processes y≈116, Performance ≈152, App history ≈188, Startup apps ≈224, Users ≈260, Details ≈297, Services ≈333; Settings pinned at y≈849 |
| Content canvas | x=244..965 (722 px visible), bg `#191919` | Page header region y=43..102 (~60 px): title "Processes" ~20 px semibold at left x≈261; command buttons centered y≈84 |
| Table header | y=104..153 (~50 px) | Two-line headers: aggregate value above label; Name x≈261, Status x≈588; Memory header focused/sorted box x≈780..853, y≈105..152 (74×48), 1 px `#FAFAFA` border, radius 4 |
| Column widths (visible) | Name ≈327, Status ≈119, CPU ≈72, Memory ≈72, Disk ≈73, Network ≥48 (clipped) | CPU cell x≈706..779, Memory 780..852, Disk 853..925, Network 926+ |
| Rows | First row top y=155; pitch **28 px**; 25 rows visible to y≈849 | No zebra striping; bg `#191919`; 16 px icons at x≈288, names at x≈312; chevrons at x≈272 |
| Status icons | 16 px at x≈680 | Leaf `#5FCB55` (Efficiency mode) on Brave Browser, WebView2 Manager, LenovoVantageService; pause-in-circle `#B9E10A` (Suspended) on Phone Link |
| Heat cells | CPU/Memory/Disk/Network cells filled per intensity | Sampled low `#202429`, higher `#2A333D`; no gaps inside a column, text stays white; aggregate row `29% CPU`, `77% Memory`, `5% Disk` |
| Scrollbar | Track y≈850..865 (~16 px), thumb `#171717` | Very low thumb/track distinction in dark theme |

**Sampled palette:** title/nav `#202020`, content `#191919`, active/search `#2D2D2D`, search border `#353535`, primary text `#FFFFFF`/`#D9D9D9`, disabled command text/icons ~`#7F7F7F`, leaf `#5FCB55`, pause `#B9E10A`, heat low `#202429`, heat higher `#2A333D`, accent indicator `#B0C6CB` (system-derived). These are reference observations, not our tokens.

### 2.3 Strengths to keep

1. **Clear shell hierarchy:** left nav with all eight destinations visible, Settings pinned at the bottom, title bar search, and a single command row per page. No menu bar archaeology.
2. **Search is always present and prominent** in the title bar, with a placeholder that names the searchable fields ("name, publisher, or PID").
3. **Commands stay in place when disabled.** Disabled End task / Efficiency mode remain visible rather than disappearing, so users learn where actions live.
4. **Aggregate header readout** shows system CPU/Memory/Disk/Network totals while the table is sorted by one resource. It is the product's best native "instrument" feature.
5. **Heatmap + exact value together.** Heat cells support pre-attentive scanning; right-aligned numbers keep precision and accessibility for users who cannot rely on color.
6. **Calm dense table.** 28 px rows, no zebra striping, no grid lines, 16 px identity icons; 25 rows visible in an 866 px-tall window.
7. **Compact status glyphs** (leaf, pause) keep the Status column narrow and quiet.
8. **Dark theme is neutral, not blue-black.** Content `#191919` and chrome `#202020` are close enough to feel like one object, with hierarchy from layout and type rather than heavy borders.
9. **Consistent alignment:** title, table header, and names share a left axis; numeric headers and values are right-aligned.

### 2.4 Weaknesses and opportunities

| # | Observation in reference | Impact | Task Manager RS response |
| --- | --- | --- | --- |
| W1 | Child rows ("Claude Code", Node.js instances, Search children) align icon/text at the same x as the parent; only the chevron disappears | Users cannot scan parent/child ownership or depth; looks like a flat list with arbitrary chevrons | 16 px indent per tree level, 1 px vertical guide, parent group label + child count, persistent expansion, Left/Right tree keys |
| W2 | Status glyphs are color + shape only; no text in the cell and no visible legend | Leaf vs pause vs other states require memorized meaning; low-vision/color-blind users lose the cue | Distinct silhouettes + tooltip + UIA status name; Status header info tooltip; state text in details pane; HC uses system foreground + text |
| W3 | Memory header shows both focus outline and sort caret; focus and sort are visually entangled, and only the focused header has a strong outline | Users cannot tell at a glance which column defines row order vs where keyboard focus is | Sort = persistent caret + label weight/semibold; focus = separate inset ring; active sort stays visible when focus moves to the table |
| W4 | Disabled commands are low-contrast and give no visible reason; with no selection, End task/Efficiency mode look merely "off" | Users may not know how to enable them or why Efficiency mode is unavailable for a given process | Tooltips/HelpText state the reason ("Select a process to end"; "Not available for this system process"); disabled tokens meet 3:1 for icons/3:1+ for labels where informative (WCAG exempts disabled, we still keep them readable) |
| W5 | No persistent update-cadence, freshness, or paused indicator | A paused or stalled table can be mistaken for live data; a key cause of wrong decisions | 24 px status line: live dot, "Updated 0.4 s ago · Normal (1 s)", selection summary; paused state gets warning background + pause glyph + "Refresh now"; Paused badge beside title |
| W6 | Heat ramp steps (`#202429` vs `#2A333D`) are subtle and rely on fill alone for magnitude | Hot rows can be missed on low-quality panels or glare; color-only magnitude | Slightly wider luminance/alphas across 5 steps; numeric value always present; HC switches to hatch/neutral; heatmap stays on by default with no extra toggle |
| W7 | Units repeat in every cell (`978.2 MB`, `0.1 MB/s`, `0 Mbps`); digits and units share weight | Visual noise slows numeric comparison | Keep units for parity and sortable exactness, but render the unit suffix one step smaller/secondary (unit at 12/16 or secondary color) inside the same cell while the number stays 14/20 primary; right-align number + unit as one string |
| W8 | Search has no visible clear affordance or result count in the crop; no no-results state observable | Users may not know if a filter is active or how to exit | Clear button appears when non-empty; title badge "N matches"; status line "N of M match “query”"; explicit no-results empty state with Clear search; Esc clears then blurs |
| W9 | Tree/column discovery is hidden behind right-click; long names have no visible overflow affordance | New users miss column chooser; truncated values become indistinguishable | Keep native header right-click and add overflow "Select columns…"; ellipsis + tooltip + details pane for full values; resize handles show on header hover |
| W10 | Scrollbar thumb (`#171717` on `#191919`) is nearly invisible in the crop | Users cannot gauge list position or discover scrollability | Scrollbar thumb uses 3:1+ contrast token (`#857E72` light / `#6C747A` dark), thickens on hover, track subtle; always visible when overflow exists |
| W11 | Network column is clipped in the crop; no frozen identity column is demonstrated | Long horizontal tables (Details, all columns enabled) can lose row identity while scrolling | Freeze Name (and Status where present); horizontal scrollbar always visible when needed; adaptive default column sets by width |
| W12 | Other tabs/empty/loading/error/light-theme states are not observable | Unknown risks in Performance, Settings, Details, Services, dialogs | Full specs in Sections 3–5; parity verification required on target Windows 11 build |

### 2.5 Keep / improve summary

| Keep (parity) | Improve (justified) |
| --- | --- |
| 8-destination left nav + pinned Settings + hamburger | Auto-compact to 56 px rail below 1120 DIPs; overlay expand; persist manual preference ≥1120 |
| Titlebar search (name/publisher/PID) | 360 px field, clear button, result badge, no-results state, per-tab retained query |
| Page header + command bar + overflow | Disabled-reason tooltips, pressed states for toggles, discoverable Select columns…, details-pane toggle |
| Two-line aggregate headers | Sort caret separated from focus ring; aggregate tooltip "System total, unaffected by search" |
| 28 px rows, no zebra, heat cells, leaf/pause glyphs | 5-step heat ramp, unit suffix de-emphasis, explicit tree indent/guides, status tooltips/UIA, HC hatch |
| Right-click header column toggles | Searchable grouped chooser for Details; Alt+Up/Down reorder; Reset widths |
| Settings page for start page/update speed/window options | Immediate save with inline "Saved"; reset defaults; "Confirm before ending tasks" safety option |
| Mica-like neutral dark/light | Warm porcelain/graphite tokens; solid opaque content; optional Mica limited to chrome with solid fallback |

---

## 3. Shell, layout, and shared components

### 3.1 Window anatomy at 1920×1080 (client area, 100% DPI, DIPs)

Assumption: layout dimensions are in **DIPs** (1 DIP = 1/96 in; 1 px at 100% scaling). The 1920×1080 target refers to the client area of the primary display; OS taskbar and outer window frame are outside this grid. **[Assumption]**

```
┌──────────────────────────────────────────────────────────────────────────────────────────────┐ y=0
│ [icon] Task Manager RS              [ 🔍 Type a name, publisher, or PID…    ]     [–][□][×] │ Title bar 44
├──────────────┬───────────────────────────────────────────────────────────────────────────────┤ y=44
│ ☰            │ Processes                         [Run new task][End task][Efficiency][…]    │ Page header 56
│ ▎Processes   ├───────────────────────────────────────────────────────────────────────────────┤ y=100
│  Performance │ Name                 Status │ 29% CPU │ 77% Memory │ 5% Disk │ 0% Network │ … │ Table header 48
│  App history ├───────────────────────────────────────────────────────────────────────────────┤
│  Startup apps│ ▸ Brave Browser (15)        🌿 │   8.7%  │   978.2 MB  │ 0.1 MB/s│ 0 Mbps  │ … │ Row 28
│  Users       │   🦭 Bun                          │   0.0%  │   700.0 MB  │ 0.1 MB/s│ 0 Mbps  │ … │ Row 28
│  Details     │ ▾ 🟠 Claude (13)                  │   0.0%  │   677.7 MB  │ 0.1 MB/s│ 0 Mbps  │ … │ Row 28
│  Services    │     🟠 Claude Code                 │   0.1%  │   107.8 MB  │ 0 Mbps  │ 0 Mbps  │ … │ Row 28
│              │ …                                                                             │
│              │ [ horizontal scrollbar when needed ]                                          │
│ ⚙ Settings   ├───────────────────────────────────────────────────────────────────────────────┤
│              │ ● Updated 0.4 s ago · Normal (1 s)              24 processes · 1 selected   │ Status line 24
└──────────────┴───────────────────────────────────────────────────────────────────────────────┘ y=1080
  nav 236        content 1684
```

| Region | Size / position | Background | Notes |
| --- | --- | --- | --- |
| Title bar | Full width × 44 DIPs | `surface.chrome` | App icon 16 at x=16; title 14/20 semibold at x=40; search 360×32 centered (x=780..1140 at 1920); caption buttons 46×32 each at far right (Minimize, Maximize/Restore, Close); remaining area drag region; double-click maximizes; `Alt+Space` opens system menu |
| Nav pane (expanded) | 236 wide × (H−44), x=0 | `surface.chrome` | Hamburger 32×32 at (12, 8); nav list starts y=44+52=96; items 36 high, 2 gap, 8 side margin, 12 left padding; icon 16 + 12 gap + label 14/20; active 3×16 indicator + `surface.selected` rounded 4; Settings pinned at bottom with 8 margin and 1 px top divider inset 16 |
| Nav pane (compact) | 56 wide | `surface.chrome` | Items 40×36 centered; icon 16; active indicator 3×16 at x=4; tooltip on hover/focus: "Processes (Ctrl+1)"; hamburger 40×32 |
| Page header | Content width × 56, y=44..100 | `surface.canvas` | Left: page title 20/28 semibold at x=16 (plus optional "N matches" badge 12/16 when searching). Right: command bar buttons 32 high, 4 gap, right padding 12; overflow button 32×32. No bottom hairline: the table header's 1 px bottom border provides separation; page header and table header share the canvas |
| Meta strip (App history, Startup apps only) | Content width × 32 | `surface.canvas` | Sits directly below page header; 12/16 secondary text; bottom hairline `border.subtle` |
| Table header | 48 (Processes) or 36 (other tables) | `surface.canvas` with 1 px bottom `border.strong` | Processes two-line; other tables single-line; sticky inside table scroll region |
| Rows | 28 dense tables; 32 icon rows (Startup, Users, App history) | `surface.canvas` | No zebra; hover/selected fills; no horizontal grid lines; heat cells sit flush in their column |
| Status line | Content width × 24, y=H−24..H | `surface.chrome` | Top hairline `border.subtle`; left: live dot/pause + freshness + cadence; right: selection/count summary; when paused or stale, warning-tinted chrome + "Refresh now" button |
| Details pane | 320 wide, y=44..H−24, right-docked when window ≥1440 DIPs | `surface.raised` | Left border `border.subtle`; overlay sheet (320 or W−56) with scrim below 1440 DIPs |

**Why title bar 44 and page header 56:** reference title bar is ~42 and the page-header region is ~60; 44/56 preserves the airy header rhythm while keeping a 4 px grid. Table header 48 (vs ~50 measured) and rows 28 (measured) keep the row grid exact.

### 3.2 Navigation

- Destinations, in order: **Processes, Performance, App history, Startup apps, Users, Details, Services**, then **Settings** pinned bottom. Each has a 16 px Fluent icon: Processes (list/pulse), Performance (speedometer/graph), App history (clock), Startup apps (rocket/arrow), Users (people), Details (list/details), Services (gear-ish service glyph), Settings (gear). Icons are labels' companions, never the only label in expanded mode.
- **State:** current item = `surface.selected` + 3×16 accent indicator + `text.primary`; hover = `surface.hover`; pressed = `surface.pressed`; focus = 2 px accent ring inset 2 px + 1 px inner; current item keeps its indicator while focus is elsewhere. Selected indicator does not animate on first paint or resize; when switching tabs it moves/fades in ≤140 ms (reduced motion: instant).
- **Interaction:** click/Enter selects; `Up/Down` moves roving focus, `Home/End` first/last, `Ctrl+Tab`/`Ctrl+Shift+Tab` cycle pages, `Ctrl+1..8` jumps directly. Switching pages preserves each tab's scroll position, selection by identity if still present, search query, sort, and column state.
- **Collapse:** hamburger toggles expanded (236) ↔ compact (56) at ≥1120 DIPs; preference persisted. Below 1120 DIPs the rail is always compact and the hamburger opens a 236 px overlay pane with elevation.2, scrim `rgba(0,0,0,.24)`; focus moves to the current nav item, closes on selection / Esc / outside click / focus loss, and returns focus to the hamburger. `Ctrl+Tab` still works while the overlay is closed.
- **Tooltips:** compact mode and any truncated label: 500 ms delay, label + shortcut; never the only accessible name (UIA Name is always the destination label).

### 3.3 Command bar and overflow menu

- Buttons are 32 high, 12 horizontal padding, 4 gap between icon 16 and label 14/20; transparent rest; hover `surface.hover`; pressed `surface.pressed`; open menu `surface.selected`; focus 2 px ring outside with 1 px inner. Toggle commands (Efficiency mode, Enable/Disable, Always on top, Details pane) use `surface.selected` + accent icon when on and expose Toggle state in UIA. Disabled = `text.disabled`/icon disabled, remains in place, with tooltip + UIA HelpText explaining the enabling condition.
- Processing state: icon slot swaps to a 16 px indeterminate ring (1.5 px stroke, 900 ms linear rotation; reduced motion: static ellipsis) and label stays; button width is fixed by measuring the widest state (label + icon) before switching so nothing shifts.
- Overflow `…` (32×32, tooltip "More options") opens a 320-wide menu, items 32 high, 8 padding, icons 16, checkmarks 16, shortcuts right-aligned 12/16 tertiary; separators 1 px with 4 vertical margin; destructive items separated at the bottom in `danger` text. Opens below-right of the trigger, flips above/left if needed, 8 px viewport margin. Focus moves to first item; arrows/Home/End move; Enter invokes; Esc/outside click closes and returns focus to trigger.
- **Command bar per tab** (visible buttons left→right, then overflow):

| Tab | Visible commands | Overflow (grouped by separators) |
| --- | --- | --- |
| Processes | Run new task (Alt+N) · End task (Alt+E) · Efficiency mode (Alt+V) · Details pane (Ctrl+I) · … | Refresh now (F5) / Update speed ▸ (High 0.5 s, Normal 1 s, Low 4 s, Paused) / Resource values ▸ (Memory, Disk, Network → Values/Percents) · View ▸ (Group by type, Expand all, Collapse all) · Select columns… · Reset column widths · Copy (Ctrl+C) · Always on top |
| Performance | Run new task · Copy · Open Resource Monitor · … | Refresh now / Update speed ▸ · Change graph to ▸ · Show kernel times (CPU only) · Always on top |
| App history | Run new task · Open app · … | Delete usage history… (danger, separated) / Refresh now / Update speed ▸ · Select columns… · Always on top |
| Startup apps | Run new task · Enable/Disable (single label swaps) · Properties · … | Open file location · Search online / Refresh now · Select columns… · Always on top |
| Users | Run new task · Disconnect/Connect (contextual) · Manage user accounts · … | Send message… · Switch user account · Sign off… (danger) / Expand all · Collapse all / Refresh now / Update speed ▸ · Select columns… · Always on top |
| Details | Run new task · End task · Properties · … | End process tree… (danger) · Efficiency mode / Set priority ▸ · Set affinity… · UAC virtualization / Create dump file… · Analyze wait chain… / Go to service(s) · Open file location · Search online · Copy / Select columns… (dialog) · Refresh now / Update speed ▸ · Always on top |
| Services | Run new task · Start · Stop · Restart · Open Services · … | Go to details · Search online · Copy / Refresh now · Always on top |
| Settings | Run new task · … | Reset all settings to defaults… (danger-subtle, separated) |

`Run new task` stays visible on every page including Settings for muscle memory. Commands with no valid selection are disabled with reasons: "Select a process to end", "Select a process to turn on Efficiency mode", "Select a startup app", "Select a service to start", "No launchable app selected", "Requires administrator privileges — restart Task Manager as administrator".

### 3.4 Table primitives

**Column header**

- Processes: 48 high, two lines. Line 1 (y=4..24): system aggregate, 16/20 semibold, tabular, right-aligned for resource columns, blank for Name/Status. Line 2 (y=24..44): label 12/16 semibold, left for Name/Status, right for resources, with an 8×8 sort caret after the label when active. Name/Status labels sit on line 2, vertically aligned with resource labels.
- Other tables: 36 high, single line, label 12/16 semibold, same alignment rules; sort caret 8×8.
- States: rest transparent; hover `surface.hover`; pressed `surface.pressed`; active sort = `text.primary` label + accent caret + (for Processes aggregates) primary aggregate; unsorted = `text.secondary` label, `text.primary` aggregate. Focus = inset 2 px `accent` ring + 1 px inner ring, rounded 2, independent of sort. Resize handle = 8 px invisible hit zone centered on the column's right divider; divider shows 1 px `accent` on header hover/drag; cursor `sizewe`. Drag resizes live; double-click divider auto-fits to widest visible value + 24 padding (min/max apply); Esc cancels an in-progress resize and restores width.
- Header click sorts; first click on a numeric column sorts descending, on a text column ascending; subsequent clicks toggle. Stable tie-break: Name ascending, then PID. Header keyboard: Left/Right moves between headers, Enter/Space sorts, `Alt+Down` opens header context menu. `Shift+F10`/Menu key also opens it.
- Column widths: min 44 (numeric), Name min 180 (Processes/Details 220), max 480; columns can be hidden/reordered through chooser; Name is locked first and frozen during horizontal scroll (Status is frozen with it in Processes if horizontal overflow occurs).

**Rows**

- Height 28 (dense) or 32 (icon rows). Text 14/20, vertically centered (4 px top/bottom in dense rows). Name cell: 8 left padding + tree indent/chevron slot + icon 16 + 8 gap + text. Numeric cell: right padding 12, right-aligned tabular number 14/20 primary, unit suffix 12/16 secondary, 2 px gap. Status cell: centered 16 px glyph(s). No cell borders.
- States: rest canvas; hover `surface.hover`; selected `surface.selected`; selected+hover `surface.selected-hover`; pressed `surface.pressed`; focus = inset 2 px accent ring + 1 px inner (rounded 2) drawn above fill, independent of selection; row being acted on (End task pending) shows a 12 px spinner in the Status slot and `text.secondary` name suffix "Ending…" without changing row height.
- Selection: Processes/Services/Startup/App history/Performance single-select; Details multi-select with Ctrl/Shift (click, Shift+click range, Ctrl+click toggle, Ctrl+A all visible filtered rows; Shift+Up/Down extends; Ctrl+Space toggles); Users single selection of a user row or child process row. Clicking a group header does not select a process. Selection is stored by object identity (PID + creation time for processes, service name for services, user SID for users, app ID for app history, startup entry ID for startup), never by row index. Selection follows the object across sort/filter/update; if the object disappears, selection moves to the next visible row (or previous if last) and a polite announcement states what happened.
- Long text: end ellipsis at cell width; tooltip shows full value (max width 480, wraps to 3 lines, full value in UIA HelpText/Name); Name tooltip includes full name, publisher, PID; Details pane shows full path/command line with wrap and copy buttons. No row height change for long text.
- Copy: `Ctrl+C` copies selection as TSV (headers + visible column values, CRLF) to clipboard and shows toast "Copied N row(s)" (4 s). If nothing selected, disabled with reason.
- Virtualization: render visible rows + 6 overscan; live ticks patch visible cells in place; no row enter/exit animation during live ticks. User-initiated filter/sort updates rows immediately (no flying rows).

**Heat cells**

- Applies to Processes resource columns (CPU, Memory, Disk, Network, GPU, GPU power/NPU when shown), Users aggregate resource cells, App history CPU time/Network/Metered network, and optionally Performance resource list sparkline backgrounds (not main charts).
- Fill spans the full cell height and cell width minus a 1 px horizontal gutter (`heat.gap` = 1 px of canvas) between adjacent heat columns, so neighboring columns read as separate cells. No radius, no border. Step 0 = canvas (no fill). Steps 1–4 use tokens `heat.1..heat.4`.
- Mapping: per column, normalize against the system aggregate/capacity for that resource: step 0 for 0; step 1 for >0–2% of capacity (or <1% if tiny); step 2 for >2–8%; step 3 for >8–20%; step 4 for >20%. The exact thresholds are a visual aid only; numbers are authoritative. Hovering a heat cell does not change its text color; tooltip is not needed for heat itself.
- With runtime system accent, compute each step as `mix(accent, canvas, alpha)` with light alphas 0/6/11/17/25% and dark 0/8/15/24/34%, then clamp luminance so `text.primary` contrast on every step is ≥7:1 and `text.secondary` on every step is ≥4.5:1. Fallback teal ramp (verified): light `#FAF9F6 / #ECF0EE / #E0E9E7 / #D1E0DE / #BED4D3` (primary contrast 16.23 → 11.03); dark `#191B1D / #1F292B / #243537 / #2B4446 / #325557` (primary 15.77 → 7.45, secondary 9.76 → 4.61). Heat step changes animate fill 150 ms linear (reduced motion: 0 ms).
- High contrast: no accent fill; steps 2–4 use `ButtonFace` with diagonal `WindowText` hatch at 12.5/25/50% density; text always remains. This is non-color-only by construction.

**Scrollbars**

- Vertical: 12 wide overlay track `surface.subtle`, thumb 8 wide inset 2, radius 4, `scroll.thumb` (`#857E72` light, `#6C747A` dark; 3.8:1 / 3.6:1 on canvas), hover `scroll.thumb-hover` (`#6F685D` / `#7F878D`), thumb grows to 10 wide on hover/drag; arrows none; click track pages; drag smooth. Horizontal: 12 high, same styling, only shown when columns overflow; Name frozen. In high contrast use `WindowText` thumb on `Window` track with 1 px border.
- Auto-hide is not used: if content overflows, the scrollbar thumb is visible at rest (addresses reference W10); no fade-out while typing.

### 3.5 Search and filtering

- **Placement:** title bar, centered, 360×32 at window ≥1280 DIPs, 300 at 1000–1279, 260 at 960–999. Rest: `surface.raised` (light `#FFFFFF`) / `#2C3135` (dark `surface.hover`-level) with 1 px `border.subtle`; hover border `accent.hover` 1 px; focus border `accent.rest` 2 px + outer 1 px inner ring; radius 16. Left search icon 16 at 12; text 14/20 primary; placeholder 14/20 `text.tertiary` (6.76:1 light on `#FFFFFF`; 5.80:1 dark on `#2C3135`); clear button 24×24 at right 4 with 16 px X, tooltip "Clear search (Esc)", visible only when non-empty; no inline spinner.
- **Behavior:** `Ctrl+F` or `Ctrl+E` focuses and selects existing text; typing filters the **current tab** live with a 120 ms debounce (local snapshot; no network). Query is trimmed; case-insensitive, diacritic-insensitive; multiple whitespace-separated tokens are ANDed across the tab's searchable fields. A digits-only token also matches PID exactly. Per-tab queries persist in memory while the app runs, so returning to a tab restores its filter; switching tabs changes the placeholder and badge to the new tab's query/result state.
- **Searchable fields by tab:** Processes — name, publisher, PID, description; Performance — resource name/model (filters left resource list); App history — name, publisher; Startup apps — name, publisher, command line; Users — user name, full account name, child process name, PID; Details — name, publisher, PID, description, user name, command line; Services — service name, display name, description, PID, group; Settings — setting label + description + section title.
- **Feedback:** page title gains a 12/16 badge "N matches" (`surface.selected`, text primary, 4 px radius, 4 px left gap). Status line left reads `N of M <items> match “query”` with a text "Clear" action (not only the field X). During live updates, counts update with rows; rows reorder by the active sort immediately without animation. Ancestor rows required to preserve tree context are shown even if they don't match; they are counted separately in status ("N matches · 3 parent groups shown").
- **No results:** list is replaced by the shared empty state: 24 px search icon, title `No <items> match “query”`, body "Check the spelling, search by PID, or clear the search.", primary "Clear search". The query stays in the search field and focus remains in the field while typing; the empty-state button is reachable by Tab. Clearing restores the full list, previous selection if still present, and scroll position (or top if the object disappeared).
- **Esc:** if query non-empty → clear query and keep focus in search; if already empty → blur search and return focus to the previous control (or table). `Down` in search moves focus to the first visible row while keeping the query; `Enter` does nothing special (no hidden command).
- **Settings search** filters the settings list and highlights matching substrings with `surface.selected`; sections with no matches collapse out of view; no-results empty state uses "Clear search" and "Reset search" is not needed. Editing a control while filtered works normally.

### 3.6 Sorting, column chooser, and persistence

- **Default sorts [Proposed; verify against target build]:** Processes = Memory descending; Performance = CPU; App history = CPU time descending; Startup apps = Name ascending; Users = CPU descending; Details = Name ascending; Services = Name ascending. The sorted header always shows the caret; Processes aggregate values remain system totals regardless of sort/filter.
- **Column chooser:** for ≤12 columns (Processes, Users, App history, Startup apps) header right-click opens a menu with a checkable column list at top (scrolling if needed) + "Column chooser…"; overflow also exposes "Select columns…" which opens a 360-wide flyout anchored to the overflow button. For Details (40+ columns) "Select columns…" opens a 560-wide modal dialog: search field, grouped collapsible sections (Core, CPU & scheduling, Memory, I/O, GPU & power, Security), checkbox rows 32 high with 16 px checkboxes, Name locked checked with "Always shown", reorder via drag handle or `Alt+Up/Down`, footer "Reset to defaults" left and "Cancel" / "Done" right. The Details dialog applies on Done and discards on Cancel; small flyouts apply immediately. Services: columns fixed; menu item disabled with reason "Services columns are fixed".
- **Persistence:** per-tab visible columns, order, widths, sort column/direction; global update speed, start page, window options, nav expanded/compact preference, "Show full account name", "Show history for all processes", "Show suspended status", "Confirm before ending tasks"; stored in the app's per-user settings file. Column state resets to defaults via overflow "Reset column widths" (widths only) or chooser "Reset to defaults" (columns + widths + order). Search queries and tree expansion are session-only.
- **Column reorder:** in the chooser only (drag or Alt+Up/Down); Name stays first. Reordering preserves widths attached to columns.

### 3.7 Process tree and grouping

- **Group by type** (default on, Processes): three group header rows — `Apps`, `Background processes`, `Windows processes` — 28 high, `surface.subtle` fill, 12/16 semibold `text.secondary`, count right-aligned `text.tertiary`; sticky at the top of the table viewport while their group is in view; 1 px top border `border.subtle`. Clicking the 24×24 chevron or double-clicking the header collapses/expands the group; group headers are keyboard-focusable toggle buttons (ExpandCollapse pattern) but are not selectable as processes. Group order is fixed. When Group by type is off, all rows are a flat sorted list; parent groups still expand/collapse.
- **Tree rows:** indent 16 DIPs per level starting at the Name cell's 8 px padding: level 0 chevron slot at x=8..32 (24×24 hit target, 16 px glyph), icon at x=36, label at x=60; each deeper level adds 16 px to chevron/icon/label. A 1 px `border.subtle` vertical guide runs at `indent + 12` from the parent row's bottom to the last visible child's bottom, breaking at sibling gaps; it is omitted at level 0 and under collapsed parents. Max visual indent level 4; deeper levels add 12 px per level and share the level-4 guide. Parent label 14/20 regular, child count in `text.secondary` (e.g., "Brave Browser (15)"); child label 14/20 regular. Expanded parent's chevron points down; collapsed points right; leaf rows keep the 24 px chevron slot empty so icons align.
- **Interaction:** click chevron or double-click label toggles; `Right` expands or moves to first child; `Left` collapses or moves to parent; `*` expands all siblings, `-` collapses all siblings (Explorer convention, optional); Enter opens details pane; `Space` selects (single-select). Expansion is keyed by stable group identity (app ID / process name + start time) and persists across live updates and sorting. New children appear under expanded parents; if a collapsed parent gains children, its count updates in place. Search auto-expands ancestor paths of matching children (without overwriting stored expansion; clearing search restores prior expansion). "Expand all"/"Collapse all" apply to the current tab only and do not affect other tabs. Group headers and tree guides are non-color-only and remain in high contrast.
- **Focus:** focus moves by visible row; collapsing a parent with focus inside moves focus to the parent row. After End task removes a subtree, focus/selection moves to the next visible row.

### 3.8 Status icons, tooltips, and badges

| State | Glyph | Color | Text equivalent | Placement |
| --- | --- | --- | --- | --- |
| Efficiency mode | Leaf outline, 16 px, 1.5 px stroke | `semantic.success` | Tooltip "Efficiency mode"; UIA ItemStatus "Efficiency mode"; Details pane "Efficiency mode: On"; menu item checked | Processes/Details/Users child Status cell; command toggle pressed |
| Suspended | Circle with two pause bars, 16 px | `semantic.warning` | Tooltip "Suspended"; UIA ItemStatus "Suspended"; status text in details pane | Processes/Details/Users child Status cell (shown only when "Show suspended status" is on) |
| Elevated | Shield outline 14 px | `text.secondary` | "Elevated" text in details pane/properties | Details pane Identity, column "Elevated" value "Yes" |
| Startup impact | 3-bar micro-meter (3×2 px bars, 4 px tall, 2 px gap) + text | Active bars `text.secondary`; High bars+text use `semantic.warning`; text always present | "Startup impact: High/Medium/Low/None/Not measured" | Startup impact cell |
| Service state | Play/check (Running), square (Stopped), spinner (Starting/Stopping), pause bars (Paused) + text | `semantic.success` / `text.tertiary` / accent / `semantic.warning` | Status text label in cell | Services Status cell |
| User session | Small dot 6 px + text | `semantic.success` Active, `text.tertiary` Disconnected | Text "Active"/"Disconnected" in cell | Users Status cell (user rows) |
| Lock (restricted) | Lock 14 px | `text.tertiary` | Tooltip "Administrator privileges required to view this user's processes." | Users child expansion/disabled actions |

- If a process is both Suspended and in Efficiency mode, the Status cell shows both glyphs left→right in 44 px (16+4+16 = 36, fits): Suspended then Efficiency. UIA ItemStatus joins both with comma.
- **Tooltips:** 500 ms hover/focus delay for all tooltips, show above/below trigger with 8 px offset, 4 px radius, 1 px border, `surface.inverse` + `text.inverse`, max width 320, 12/16 text, wraps to 3 lines; remain while hovered/focused; hide 100 ms after leave/blur; Esc dismisses; never the only label. Tooltips do not steal focus and are exposed via UIA HelpText.
- **Badges:** only four badge uses: search match count in page title; "Paused" warning badge beside page title when paused; "N selected" in status line; "N processes" child count in group labels (inline text, not a badge). No per-row status pills.

### 3.9 Details pane

- **Trigger:** command bar "Details pane" toggle (icon panel-right, 32×32) or `Ctrl+I`; closed by default. Opening selects nothing new; it reflects the current selection and shows a neutral prompt ("Select a process to see details") if nothing is selected.
- **Layout:** 320 wide, docked right from y=44 to H−24 when window ≥1440 DIPs; content/table width shrinks by 320. Header 48 high: "Details" 16/22 semibold + close 32×32 (tooltip "Close details pane (Esc)"). Body scrolls vertically (one scroll region). Object block: 32 px icon, name 16/22 semibold (wraps to 2 lines, then ellipsis), publisher 12/16 secondary, status line 12/16 (icon + text), then action row: primary **End task** (danger-subtle: `danger` text/icon, hover `danger-bg`, confirm), secondary toggle **Efficiency mode**, overflow `…` for Create dump, Analyze wait chain, Set priority, Set affinity, UAC virtualization (Details only). Sections use 12/16 semibold secondary headings with 8 px top spacing and 4 px below; key/value rows 24 high, label 12/16 secondary left, value 13/18 primary tabular right or wrapping; hairline `border.subtle` between sections, never around each row.
- **Content by tab:** Processes/Details: Identity (PID, Parent PID, User, Session, Architecture, Elevated, Publisher, Version, Path with Copy), State (Status, Efficiency mode, Priority, CPU time, Handles, Threads), Resources (CPU, Memory active private/working set, Disk, Network, GPU, NPU, Power usage) with 60 s sparklines 96×24 (same series color, 1.5 px trace, no axes) beside the current value. Users: identity + session + status + actions Disconnect/Sign off/Send message. Startup apps: status, impact explanation, startup type, command line, actions Enable/Disable, Open file location, Properties. Services: description, status, PID, group, actions Start/Stop/Restart, Open Services, Go to details. App history: usage since date, totals, Open app/Search online/Properties. Performance: no pane (toggle hidden/disabled with reason "Performance graphs fill the page").
- **Behavior:** selection changes update the pane in place (no re-entry animation); if the selected object ends, pane shows "This process has ended." + Close. Docked pane is complementary (non-modal); opening moves focus to the close button, closing via Esc/close returns focus to the selected row. Below 1440 DIPs it becomes a right-side overlay sheet (320 or W−56 wide) with scrim `rgba(0,0,0,.32)` light / `.55` dark and a modal focus trap; Esc/scrim closes and returns focus to the row. At 1024×720 (compact nav) the sheet overlays the table instead of crushing columns.

### 3.10 Context menus and dialogs (shared behavior)

- **Context menu:** opens at pointer (or at selected row's left edge + 24 px on keyboard), 8 px viewport margin, flips if needed; 8 px radius, 1 px border, elevation.2; 8 px vertical padding; items 32 high, 8 horizontal padding, icon slot 16 + 8 gap, label 14/20, shortcut 12/16 tertiary right, checkmark 16; separators 1 px with 4 vertical margin. Default action (e.g., Switch to for windowed apps) is semibold. Destructive items use `danger` text and sit below a separator. Disabled items keep their place with a tooltip/HelpText reason. Focus enters first enabled item; Up/Down/Home/End; Right opens submenu, Left closes; type-ahead; Esc closes and returns focus to the row/header/trigger; right-click on an unselected row selects it first (Details multi-select: right-click on a selected row preserves the selection; right-click on an unselected row replaces selection with that row).
- **Dialog shell:** scrim over the app window only; dialog `surface.raised`, 1 px border, radius 8, elevation.3; title 20/28 semibold at 24 px padding top/left; close X 32×32 top-right (unless progress state cannot be dismissed); body 14/20 with 24 px horizontal padding and 16 px vertical rhythm; footer 64 high, right-aligned buttons 32 high (min width 88, 8 gap), destructive action rightmost in `danger.solid` with white text; secondary standard; cancel left of primary. Width: confirm 420, run task 480, dump 520, wait chain 640, set affinity 440, send message 420, details column chooser 560, delete history 420; max height = min(720, H−96) with body scrolling. Focus is trapped; initial focus is specified per dialog; Esc closes (same as Cancel) unless a non-cancellable operation is running; focus returns to the invoking control/row on close.

---

## 4. Screen and flow specifications

Shared rules from Section 3 apply on every tab. Only tab-specific layout, columns, actions, and flows are repeated below.

### 4.1 Processes

**Purpose:** real-time grouped view of running apps/background/Windows processes with system resource aggregates and direct action.

**Layout:** standard shell. Table header 48; rows 28; default core columns at table width <1480 DIPs: Name (flex, min 220), Status 44, CPU 76, Memory 96, Disk 88, Network 88, GPU 84, Power usage 96 — 7 fixed columns totaling 572, leaving Name = tableWidth − 572. At table width ≥1480 (e.g., 1920×1080: 1652) auto-reveal extended defaults: add GPU engine 116, Power usage trend 104, NPU 72 **only if an NPU exists**; with GPU engine + Power trend (no NPU) fixed = 792, Name = 860; with NPU fixed = 864, Name = 788. Once the user edits columns on this tab, their saved set overrides auto-reveal. If columns overflow at any width, Name and Status freeze left and numeric columns scroll horizontally with a 12 px scrollbar.

| Column | Width (DIPs) | Alignment / format | Notes |
| --- | --- | --- | --- |
| Name | flex, min 220 | Left; tree indent + chevron slot + 16 px icon + 8 gap + label 14/20 | Label "Name (15)" for group parent, count secondary; icon from shell, fallback process glyph |
| Status | 44 | Center; 16 px glyphs | Suspended and/or Efficiency mode; tooltips; empty cell if none |
| CPU | 76 (aggregate header) | Right; one decimal % in cells (`0.0%`, `8.7%`, `12.3%`); aggregate integer (`29%`) | Numeric sort; heat cell |
| Memory | 96 | Right; one decimal MB with thousands separator (`978.2 MB`), aggregate integer % (`77%`) | Heat cell; memory shown as working set (private + shared) for parity |
| Disk | 88 | Right; one decimal MB/s (`0.1 MB/s`, `0 MB/s`), aggregate integer % (`5%`) | Heat cell |
| Network | 88 | Right; one decimal Mbps (`0.1 Mbps`, `0 Mbps`), aggregate integer % | Heat cell |
| GPU | 84 | Right; one decimal % (`0.0%`), aggregate integer % if available | Heat cell; omitted entirely when no GPU exists (Name absorbs the 84 px; core fixed total becomes 488); when present it is in both core and extended sets |
| GPU engine | 116 | Left/truncate; e.g., "GPU 0 - 3D" | Extended default; optional |
| Power usage | 96 | Left/center text: Very low, Low, Moderate, High, Very high | Extended default; text + 3-bar meter (non-color-only) |
| Power usage trend | 104 | Left/center text: Very low, Low, Moderate, High, Very high | Extended default; optional |
| NPU | 72 | Right; one decimal %, aggregate integer % | Extended default only if NPU exists |
| Type, Publisher, PID, Process name, Command line | optional | Text / numeric | Off by default; available in chooser (Type shows App/Background process/Windows process) |

**Command bar:** Run new task · End task · Efficiency mode · Details pane · … (see 3.3). End task enabled with any process selected; Efficiency mode enabled when selection is eligible (not a system-critical/unsupported process; disabled reason tooltip explains).

**Row actions and context menu:** see 3.10 and 5.6. Default action for a windowed app: Switch to (semibold first item). "Restart" appears only for Windows Explorer (confirm: "Restart Windows Explorer? Desktop, taskbar, and open File Explorer windows will close briefly and restart." Button "Restart Explorer"). "Go to details" switches to Details, selects the process's PID, scrolls it into view, and focuses its row. "Go to service(s)" switches to Services with associated services selected (or just switches if none). "Open file location" opens Explorer with the image selected; if path unavailable, disabled with reason. "Search online" opens default browser searching `<image name> <description>`; failure shows inline error banner "Couldn't open your browser." "Properties" opens the native file properties sheet; failure inline error.

**End task flow:** Select row → End task (command, Delete, or context) → if "Confirm before ending tasks" is on (default), dialog: title "End task?"; identity row icon + `Brave Browser (15)` + `PID 1234`; body "Ending this task closes its windows and any unsaved work is lost." + if children: "This will also close 14 child processes."; buttons Cancel / **End task** (danger). On confirm, dialog closes; row stays with "Ending…" spinner in Status; commands for that object disabled; on success the row/subtree disappears, selection/focus moves to next visible row, status line announces "Ended Brave Browser (15)", toast "Ended Brave Browser · 15 processes closed" (5 s, no Undo). On failure row returns to normal, error banner above table: "Couldn't end Brave Browser: Access is denied. Restart Task Manager as administrator to end this process." actions "Restart as administrator" / "Dismiss"; selection retained. If "Confirm before ending tasks" is off, skip the dialog but keep the same pending/success/failure handling. If the process ends before confirmation, dialog switches to "This process has already ended." with Close only.

**Efficiency mode flow:** Select eligible row → Efficiency mode toggle (Alt+V) or context menu. No confirmation (reversible). Pending spinner in Status; on success leaf appears in Status, command stays pressed, toast "Efficiency mode turned on for Brave Browser" with "Undo" (6 s); Undo runs the reverse operation and reports failure inline if it fails. On failure error banner with reason (e.g., "Efficiency mode isn't available for this process."). System-critical/unsupported rows: command disabled with reason; context item disabled with same reason.

**Empty/loading/error:** initial load skeleton (8 rows at 28 px, bars in Name/Status/CPU/Memory/Disk/Network slots, no shimmer; subtle 1.2 s opacity pulse only if motion allowed); shell and headers render immediately. Error state replaces rows area: "Couldn't load processes" + explanation + "Try again" + "Restart as administrator" when relevant; nav/search/command bar remain usable (commands needing rows disabled). Search no-results as 3.5. No true empty state in normal Windows operation; if the process snapshot returns zero rows, show "No processes to show" + "Refresh now" + "If this persists, restart Task Manager as administrator." Paused: status line warning + "Paused" badge next to title; values remain fully readable; Refresh now (F5) takes one sample and stays paused.

### 4.2 Performance

**Purpose:** read-only live resource monitoring and hardware identity, with copy/Resource Monitor handoff.

**Layout:** page header with Run new task · Copy · Open Resource Monitor · …; content split below header into a 232-wide resource list (200 at window <1120) and a flexible detail pane (padding right 16). No meta strip. Resource list: items 40 high, 20 px icon, label 14/20, 96×20 sparkline thumbnail right-aligned in `text.tertiary`/series color, selected = `surface.selected` + 3×16 accent indicator; list scrolls vertically if needed. Item order: CPU, Memory, then each physical disk (`Disk 0 (C:)`, …), each network adapter (Wi‑Fi/Ethernet), each GPU (`GPU 0`), NPU if present. Arrow keys move selection; list is a single-select listbox.

**Detail pane:**

- Header: resource name 20/28 semibold + model/hardware line 12/16 secondary (e.g., "12th Gen Intel(R) Core(TM) i7-12700H" or "16.0 GB DDR5-4800"); a "Live" dot + current percentage 16/20 semibold tabular right-aligned. If resource is unavailable (e.g., GPU removed), in-place message with "Refresh now".
- Main graph: full pane width, height `clamp(160, 30% of available content height, 320)` DIPs; `chart.bg`, 1 px `border.subtle`, radius 4; plot padding left 52 (y labels right-aligned in 44), right 12, top 12, bottom 24; 4 horizontal grid lines (25/50/75/100% of scale) 1 px `chart.grid`; time labels "60 seconds ago" left and "now" right 12/16 `text.tertiary`; no vertical grid lines; 1.5 px series stroke, 18% alpha fill to baseline; live head dot 4 px; at 60 s window with sample cadence High 0.5 s = 120 samples, Normal 1 s = 60, Low 4 s = 15 (line connects samples; time axis always 60 s). Y scale: CPU 0–100%, Memory 0–installed RAM, Disk active time 0–100% (main graph) with read/write MB/s in stats, Network auto-scale to nice ceiling (1/10/100 Mbps/1 Gbps) with label, GPU 0–100% (or engine-specific max 100%), NPU 0–100%. Hover/focus: crosshair at nearest sample + tooltip "12:04:32 · 8.7%" (keyboard Left/Right moves sample, Home/End ends; Esc clears); hover tooltip follows pointer with 8 px offset. Graph redraws on each tick without transition; paused freezes; no y-axis width jump because label column is fixed 44 and values are right-aligned.
- Stat grid below graph: 4 columns at pane width ≥900, 3 at ≥600, 2 below; each stat cell: label 12/16 secondary, value 16/22 semibold tabular + unit 12/16 secondary; 12 px vertical gap, 24 horizontal; no boxes/borders, only spacing and a 1 px divider above the group. Per-resource stats:
  - CPU: Utilization %, Speed (GHz), Processes, Threads, Handles, Up time (d hh:mm:ss), base/virtualization info line optional.
  - Memory: In use (GB), Available, Committed (GB), Cached, Paged pool, Non-paged pool; plus a 12 px stacked composition bar (In use, Modified, Standby, Free) with legend 12/16 text + values (labels, not color-only).
  - Disk: Active time %, Average response time (ms), Read speed (MB/s), Write speed (MB/s), Capacity, Formatted, System disk type (SSD/HDD), Page file info.
  - Network: Send (Mbps), Receive (Mbps), Adapter name, Connection type, IPv4/IPv6 addresses (selectable/copyable), Link speed.
  - GPU: Utilization %, GPU memory usage (GB), Dedicated GPU memory, Shared GPU memory, Driver version, Driver date, DirectX version, Physical location; sub-chart grid of engine utilization (3D, Copy, Video Decode, Video Processing, Compute) as mini graphs 140×64 with labels + values.
  - NPU: Utilization %, memory if available, driver/version.
- Sub-charts: CPU logical processors grid (mini graphs 140×64, 2–4 columns depending width, each titled "CPU 0" etc. + current %; scrolls with pane); Memory composition; GPU engines; disk transfer rate mini graph if useful. Mini graphs share chart rules (no axes except 100% label; 1.5 px trace; 12% fill).
- Scrolling: the detail pane is the single vertical scroll region below the header; graph scrolls away only if content is taller than viewport; at 720 height the graph + first stat rows are visible without scrolling. At 540 DIPs height: graph 160, stats 2 columns, pane scrolls.

**Command bar flows:** Copy copies a plain-text/TSV block of the selected resource's current stats + timestamp to clipboard and shows toast "Performance data copied" (4 s). Open Resource Monitor launches `resmon.exe`; failure inline error banner. Change graph to (context menu or overflow): CPU → Overall utilization, Logical processors, NUMA nodes (if >1 node); GPU → Overall utilization, Engine utilization; Memory composition toggle; selecting changes the main graph and remembers per-resource choice for the session. Show kernel times (CPU only) adds a second 1.5 px trace (dashed in HC) for kernel time and legend "Kernel" + "User" (values still in stat block). Right-clicking a resource list item selects it and opens the same graph menu.

**States:** initial load skeleton for resource list + graph area (150 ms delay); error state in detail pane "Couldn't read <resource> data" + Try again; resources absent are simply not listed (no empty placeholder cards for GPU/NPU); paused freezes traces with "Paused" badge and "Refresh now" in status line; after resume, trace resumes with new samples, no reconnect animation; if window was minimized, the 60 s buffer is still filled at cadence so the graph is populated on restore **[Proposed]**.

### 4.3 App history

**Purpose:** accumulated per-app resource usage since a visible start date; reset history.

**Layout:** page header + 32 px meta strip: left "Resource usage since 12/1/2026" 12/16 secondary (date format per Windows locale; English UI example uses short date); right danger text button "Delete usage history" (trash icon 16) with tooltip "Reset all app usage to zero". If "Show history for all processes" is off, an inline info strip 32 high above the table (not a card): info icon + "Showing Store apps only. Desktop apps are hidden." + text button "Show all processes in Settings" which navigates to Settings and focuses that toggle. This strip collapses once the setting is on. Row height 32, app icon 20.

| Column | Default width (DIPs) | Format | Notes |
| --- | --- | --- | --- |
| Name | flex, min 220 | Left; 20 px icon + 8 gap + label 14/20 | Locked first |
| CPU time | 120 | Right; `h:mm:ss` or `0:00:00` tabular; heat cell | Default sort desc |
| Network | 120 | Right; MB/GB with 1 decimal, e.g., `124.6 MB`; heat cell | Total = downloads + uploads |
| Metered network | 140 | Right; MB/GB 1 decimal; heat cell | — |
| Notifications | 120 | Right; MB/GB 1 decimal | Keep column label "Notifications" (reference uses it) |
| Non-metered network | 140 | Right; MB/GB 1 decimal | Optional, off by default |
| Downloads | 120 | Right; MB/GB 1 decimal | Optional |
| Uploads | 120 | Right; MB/GB 1 decimal | Optional |

At 960 DIPs compact, default fixed columns = 120+120+140+120 = 500, table 872 → Name 372; fits. Default sort CPU time desc; headers sortable; column chooser flyout. Row selection single; double-click or Enter invokes "Open app" if launchable. Heat applies to CPU time, Network, Metered network (and optional network columns) using the same ramp.

**Command bar:** Run new task · Open app · … (Delete usage history… separated, Refresh now, Update speed, Select columns…, Always on top). Open app disabled with reason "This app can't be opened from here" if no launch target; if the app is running, context menu also offers Switch to. Context menu: Open app, Switch to (if running), Search online, Properties, Copy.

**Flows:** Open app launches the app via its registered launch target; if it fails, error banner "Couldn't open <name>: <reason>" with Dismiss. Delete usage history opens confirm 420: title "Delete usage history?"; body "This resets CPU time and network usage for all apps to zero. This can't be undone."; buttons Cancel / **Delete history** (danger). On confirm, pending state on meta strip ("Deleting…" + spinner, button disabled); on success all numeric cells update to zero/empty in place, "Resource usage since" updates to today, toast "Usage history deleted" (5 s, no Undo); on failure inline error banner "Couldn't delete usage history: <reason>" + Try again. If no history exists: empty state title "No app history yet", body "Usage appears after apps run. To include desktop apps, turn on Show history for all processes.", actions "Open Settings" + "Refresh now". Loading skeleton rows 32 high; search no-results per 3.5.

### 4.4 Startup apps

**Purpose:** inspect and enable/disable apps that start at sign-in, with startup impact.

**Layout:** page header + 32 px meta strip: right-aligned "Last BIOS time: 7.0 seconds" 12/16 secondary with info icon tooltip "Time from firmware handoff to Windows boot loader completion" **[Unverified wording]**; if unavailable "Last BIOS time: Not available". Rows 32, icon 20.

| Column | Default width (DIPs) | Format | Notes |
| --- | --- | --- | --- |
| Name | flex, min 260 | Left; icon 20 + 8 gap + label 14/20 | Locked |
| Publisher | flex, min 180 | Left; 14/20 primary text, truncate with tooltip | Blank shows "—" |
| Status | 104 | Icon + text: Enabled (check, success) / Disabled (dash, tertiary) | Non-color-only |
| Startup impact | 148 | 3-bar micro-meter + text: High / Medium / Low / None / Not measured | High uses warning text/bars; others secondary; tooltip explains thresholds |
| Startup type | 120 | Text: actual source label (Registry, Folder, Startup task, …) | Optional |
| Disk I/O at startup | 140 | Right; MB/KB 1 decimal | Optional |
| CPU at startup | 120 | Right; ms/seconds | Optional |
| Running now | 110 | Text: Running / Not running | Optional |
| Disabled time | 180 | Local date/time; blank if enabled | Optional |
| Command line | flex, min 260 | Left; ellipsis + tooltip, full in details pane | Optional |

Default columns: Name, Publisher, Status, Startup impact. At 960 DIPs table 872: fixed 104+148=252, Name+Publisher share 620 with min 260/180 → Name 360, Publisher 260. Default sort Name ascending (headers sortable). Selection single; status/impact changes update in place.

**Command bar:** Run new task · Enable/Disable (label = action available for selected row: "Disable" if enabled, "Enable" if disabled) · Properties · … (Open file location, Search online, Refresh now, Select columns…, Always on top). Context menu: Disable/Enable, Open file location, Search online, Properties. Unavailable file actions are disabled with reason "File location isn't available for this startup entry."

**Enable/Disable flow:** no confirmation (reversible). Row commands disabled for that entry while pending; Status cell shows spinner 12 px + "Disabling…"/"Enabling…" in secondary. On success Status updates with icon + text, impact cell updates (`None` when disabled; `Not measured` when newly enabled until next sign-in, per Windows behavior), toast "Startup app disabled: OneDrive · Takes effect next sign-in" with "Undo" (6 s); Undo reverses and reports failure inline. On failure status reverts and an error banner above the table: "Couldn't disable OneDrive: <reason>" + "Try again"/"Dismiss"; selection retained. Disabling an app does not remove it from the list. `Properties` opens native file properties; `Open file location` opens Explorer with file selected; `Search online` opens default browser. All shell failures use the inline banner.

**States:** empty: "No startup apps found" + "Apps registered to start when you sign in will appear here." + secondary "Open Startup settings" (opens `ms-settings:startupapps`); loading skeleton 6 rows × 32; search no-results per 3.5; access denied for enabling/disabling a machine-wide entry as standard user → inline banner "Administrator privileges required to change this startup app." + "Restart as administrator" (row stays unchanged).

### 4.5 Users

**Purpose:** see signed-in users and their resource use, expand a user to inspect their processes, and manage sessions.

**Layout:** page header + table. User rows 32 (40 if "Show full account name" is on and both display name and account name are shown on two lines); child process rows 28. User cell: 24 px account picture or initials fallback (circle 24, `surface.subtle`, 1 px `border.strong`, 11/14 semibold initials) + 8 gap + display name 14/20 + count "(12)" in secondary; full account name (when setting on) on line 2 in 12/16 secondary. Tree indent: child process rows indent 24 px with 1 px guide; child icon 16, name 14/20.

| Column | Default width (DIPs) | Format | Notes |
| --- | --- | --- | --- |
| User | flex, min 240 | Left; avatar + name + (N) | Locked; group parent; child rows show process name without avatar |
| Status | 104 | User row: 6 px dot + "Active"/"Disconnected"; child row: suspended/efficiency glyphs 16 + tooltip | Non-color-only for user state |
| CPU | 76 | Right; one decimal %, aggregate integer % in header | Heat cell (user aggregate + child) |
| Memory | 96 | Right; one decimal MB, aggregate % | Heat cell |
| Disk | 88 | Right; one decimal MB/s, aggregate % | Heat cell |
| Network | 88 | Right; one decimal Mbps, aggregate % | Heat cell |
| GPU | 84 | Right; one decimal %, aggregate % | Shown when GPU present |
| GPU engine | 116 | Text | Optional |
| ID | 72 | Right; integer | Optional (session ID) |
| Session | 120 | Text ("Console", "RDP-Tcp#…") | Optional |
| Client name | 140 | Text (remote host) | Optional |

At 960 DIPs table 872: default fixed 104+76+96+88+88+84=536 → User 336, fits. Default sort CPU descending; sorting a user row sorts users, child rows stay under their user sorted by the same column (or Name asc if not applicable). Expand/collapse per 3.7; expansion state keyed by user SID. User aggregate cells = sum of their visible processes, including children hidden while collapsed. Search matches user or child; child matches auto-expand ancestors.

**Command bar:** Run new task · Disconnect/Connect (label swaps by selected session state; enabled when valid) · Manage user accounts · … (Send message…, Switch user account, Sign off…, Expand all, Collapse all, Refresh now, Update speed, Select columns…, Always on top). Context menu on user row: Expand/Collapse; Connect (disconnected session, enabled when available) / Disconnect (connected session); Send message…; Switch user account; Sign off… (danger, separated); Manage user account. Context menu on child process row: Switch to (if window), End task…, Efficiency mode, Go to details, Open file location, Properties.

**Flows:**

- **Disconnect:** confirm 420: title "Disconnect <user>?"; body "Apps stay open and the session keeps running. The user will need to sign in again to reconnect."; button **Disconnect user** (primary accent, not destructive-red because no data loss). Pending state on user row; on success Status → "Disconnected" (dot tertiary + text), command label becomes "Connect" if available; toast "Disconnected <user>" (4 s). On failure error banner with reason.
- **Sign off:** confirm 420: title "Sign off <user>?"; body "Unsaved work in this user's open apps will be lost. 12 apps will close."; button **Sign off user** (danger). Pending; on success user row disappears, selection moves to next user (or empty state "No other users are signed in" with only current user? If the current user signed off, the window closes as the session ends; no fake success UI). On failure error banner. Signing off the current user is allowed only after the stronger warning "You will be signed out and this Task Manager window will close."; button **Sign off and close** (danger).
- **Send message:** dialog 420: To (read-only user), Title input max 64 chars with counter, Message textarea 4 rows max 255 chars with counter, validation inline on blur/submit ("Enter a title." / "Enter a message."), Send/Cancel. Pending on Send (label stays, spinner icon); success closes dialog + toast "Message sent to <user>" (5 s); failure keeps dialog open with inline error "Couldn't send the message: <reason>" and input preserved.
- **Connect / Switch user account / Manage user accounts:** shell handoff to Windows sign-in/account UI. Connect disabled with reason "This session can't be connected from here" when unavailable; failure banner with reason. Manage user accounts opens the Windows user accounts control panel; Switch user account opens the sign-in screen with that user selected.
- **Access restrictions:** standard users may see other signed-in users without process counts; their user row shows a lock glyph and no count, expansion disabled with tooltip "Administrator privileges required to view this user's processes."; Sign off/Send message/Disconnect for other users disabled with "Requires administrator privileges" reason. Never silently drop rows.

**States:** current user always present; no true empty. Loading skeleton: 1 user row + 3 child rows at 28/32. Error state per 3.10. Search no-results per 3.5. If no other users: list shows current user only (no "add user" CTA; not this product's job).

### 4.6 Details

**Purpose:** exhaustive per-process table for advanced troubleshooting, with the full Windows column catalog, multi-select, and process-level actions.

**Layout:** standard shell. Table header 36; rows 28; Name column frozen left with 1 px right border `border.subtle` when horizontally scrolled; horizontal scrollbar visible when columns overflow. Default columns and widths:

| Column | Width | Format | Notes |
| --- | --- | --- | --- |
| Name | 260 (min 220, frozen) | Left; 16 px process icon + 8 gap + image name (e.g., `brave.exe`) 14/20 | Locked; tree not shown here |
| PID | 72 | Right; integer tabular | — |
| Status | 88 | Left; "Running"/"Suspended" 14/20 primary; Suspended also shows a warning glyph | Text is primary; glyph supplementary |
| User name | 150 | Left; truncate + tooltip | e.g., `SYSTEM`, `faizz` |
| CPU | 76 | Right; one decimal % | Heat cell |
| Memory (active private working set) | 160 | Right; one decimal MB | Heat cell |
| Architecture | 96 | Left; x64 / x86 / ARM64 | — |
| Description | flex, min 200 | Left; truncate + tooltip | Uses remaining width |

At 1920×1080 (table 1652) fixed = 260+72+88+150+76+160+96 = 902 → Description 750. At 1024×720 (table 936): fixed 902 → Description 200 min → total 1102 > 936, so horizontal scroll engages with Name frozen; acceptable for this power-user table. Users can hide columns. Optional columns available in the grouped chooser (default off): Package name; Session ID; Job Object ID; CPU time; Cycle; Working set (memory); Peak working set; Working set delta; Memory (active working set); Memory (private working set); Memory (shared working set); Commit size; Paged pool; NP pool; Page faults; PF Delta; Base priority; Handles; Threads; User objects; GDI objects; I/O reads; I/O writes; I/O other; I/O read bytes; I/O write bytes; I/O other bytes; Image path name; Command line; Operating system context; Platform; Elevated; UAC virtualization; DEP; Hardware-enforced Stack Protection; Extended Control Flow Guard; GPU; GPU engine; Power usage; Power usage trend; NPU. Column chooser dialog (3.6) handles the catalog; Name is locked; reorder supported. `Memory (active private working set)` header truncates at 160; tooltip shows full label; numeric right-aligned.

**Default sort:** Name ascending; headers sortable; stable tie-break PID. Multi-select: Ctrl/Shift/Ctrl+A; status line "N selected"; command bar End task applies to all selected, other commands single-selection only (disabled with reason "Select one process" when >1 selected). Copy copies all selected rows as TSV. Selection follows PID + creation time; if a selected process exits, remove it from selection and keep remaining; if none remain, select next visible row. `System Idle Process` is included for parity (PID 0); it cannot be ended/efficiency-mode (disabled with reason "This is a system process").

**Command bar:** Run new task · End task · Properties · … (End process tree…, Efficiency mode, Set priority ▸, Set affinity…, UAC virtualization, Create dump file…, Analyze wait chain…, Go to service(s), Open file location, Search online, Copy, Select columns…, Refresh now, Update speed, Always on top).

**Context menu (grouped):** Switch to (windowed apps); End task…; End process tree…; Efficiency mode; —; Set priority ▸ (Realtime, High, Above normal, Normal, Below normal, Low; current checked; High/Realtime marked "May make the system unstable" and confirmed); Set affinity…; UAC virtualization (toggle; disabled with reason if not allowed); —; Create dump file…; Analyze wait chain…; —; Go to service(s); Open file location; Search online; Properties; —; Copy. Multi-select right-click shows End task (N processes)…, Efficiency mode, Copy; other items disabled/hidden as single-only.

**Flows:**

- **End task (multi):** confirm lists first 5 identities (`name (PID)`), then "and N more"; body states unsaved work may be lost; pending per row ("Ending…" spinner in Status); rows that succeed disappear; failed rows stay and remain selected; after completion, if any failures, error banner "Couldn't end 2 of 5 processes: Access is denied." with "Retry failed" (applies only to failed rows) and "Dismiss"; success rows removed, selection moves to next visible. Never report all-success when partial.
- **End process tree:** confirm with identity + "This ends the process and all child processes it started." + count if known; danger button **End process tree**. Same pending/partial-failure rules; on failure "Retry failed" retries only remaining tree.
- **Set priority:** submenu selects a new priority; Normal/Low/Below normal/Above normal apply immediately (reversible, no confirm) with toast "Priority set to Above normal for brave.exe" (4 s) and failure banner on error; High/Realtime open a confirm: "Set priority to Realtime? Realtime priority can make the system unresponsive, including Task Manager." button **Set priority** (danger). Requires privilege; access denied banner with "Restart as administrator".
- **Set affinity:** dialog 440: title "Set affinity for <name> (PID)"; body lists CPU cores as checkboxes (3 columns, 32 high rows; >64 cores grouped by processor group heading, scrollable), "Select all" / "Clear all" text buttons; validation inline if zero checked ("Select at least one CPU."); OK/Cancel; pending on OK; success toast "Affinity updated for <name>" (4 s); failure inline in dialog with input preserved.
- **UAC virtualization:** toggle; no confirm; toast "UAC virtualization turned off for <name>" (4 s); failure banner; disabled with reason if not allowed.
- **Create dump file…** and **Analyze wait chain…:** see 5.7/5.8.
- **Go to service(s):** switch to Services and select services whose PID matches; if none, switch to Services with no selection and show inline info banner "No service is associated with <name>." (Dismiss). **Open file location / Search online / Properties:** shell handoffs; failures inline.
- **Go to details (from other tabs):** selects matching row by PID (first if duplicates), scrolls to center, focuses row, applies a 1.2 s accent outline pulse (reduced motion: static selected fill only).

**States:** loading skeleton 10 rows at 28; error panel "Couldn't load process details" + Try again; search no-results; empty search-filtered state; access-denied banner where relevant; paused. The wide table never uses card layout; horizontal scroll is the intended narrow-width behavior, with Name frozen.

### 4.7 Services

**Purpose:** list Windows services and start/stop/restart them; hand off to Services console or Details.

**Layout:** page header + table; no meta strip; columns fixed (no chooser). Rows 28.

| Column | Width (DIPs) | Format | Notes |
| --- | --- | --- | --- |
| Name | flex, min 220 (base 280) | Left; 16 px service glyph + 8 gap + service name 14/20 | Locked; tooltip full name |
| PID | 72 | Right; integer or "—" when stopped | — |
| Description | flex, min 220 | Left; 14/20 primary text for readability; truncate + tooltip | Takes remaining width |
| Status | 104 | Icon + text: Running / Stopped / Starting… / Stopping… / Paused | Icon + text, never color-only |
| Group | 160 | Left; truncate + tooltip; "—" if none | Fixed |

At 960 DIPs table 872: 220 + 72 + 220 + 104 + 160 = 776 → extra 96 goes to Description (316). Default sort Name ascending; headers sortable. Single-select. Status cell glyphs: Running = check/play `semantic.success`; Stopped = square `text.tertiary`; Starting/Stopping = 12 px spinner + accent; Paused = pause bars `semantic.warning`; if the service is marked for deletion or unknown, text "Unknown" + info icon tooltip.

**Command bar:** Run new task · Start · Stop · Restart · Open Services · … (Go to details, Search online, Copy, Refresh now, Always on top). Enablement: Start enabled when selected service is Stopped (and for Paused if Continue is supported — label "Start" per parity **[Unverified]**); Stop enabled when Running (or Paused); Restart enabled when Running/Paused; Open Services always enabled; Go to details enabled only when PID exists. Each disabled button has a reason tooltip ("Select a stopped service to start", "Select a running service to stop", "Select a service"). Standard-user state: Start/Stop/Restart disabled with shield glyph + reason "Requires administrator privileges — restart Task Manager as administrator"; Open Services remains available.

**Context menu:** Start, Stop, Restart (same enablement), —, Open Services, Go to details, Search online, Copy. No columns menu (disabled item not shown).

**Flows:** Start: no confirm; row Status → spinner + "Starting…", commands for that service disabled; success Status → Running, PID appears/updates, toast "Started <name>" (4 s); failure reverts status and shows error banner "Couldn't start <name>: <reason>" + "Open Services"/"Try again". Stop: if service has dependents or is flagged critical (e.g., RPC, DCOM Server Process Launcher, Plug and Play — engineering supplies critical list via SCM flags, **[Unverified]**), confirm 420: title "Stop <name>?"; body "Stopping this service may also stop: <dependent names>. Windows may restart it automatically."; danger button **Stop service**. Otherwise no confirm (reversible via Start). Pending "Stopping…"; success Status → Stopped, PID "—"; failure banner. Restart: if critical/dependent, confirm "Restart <name>?" with same consequences; otherwise immediate pending "Stopping…" → "Starting…"; success toast "Restarted <name>" (4 s); failure leaves accurate state and banner. If service disappears mid-operation, show "This service is no longer installed." banner and remove row; selection moves next. Search filters name/description/PID/group; no-results per 3.5. Empty (rare): "No services found" + "Refresh now"; error panel "Couldn't load services" + Try again / Restart as administrator. Loading skeleton 10 rows at 28.

### 4.8 Settings

**Purpose:** persistent preferences, applied immediately, grouped as a calm form; no Save button.

**Layout:** standard shell, command bar with Run new task + overflow (Reset all settings to defaults…). Content scrolls vertically; settings column max width 760, left-aligned with 24 px left padding (not centered), 24 px right padding. Sections separated by 24 px top spacing + 1 px `border.subtle` rule (not cards, no boxes around rows). Section title 16/22 semibold, 8 px below; row min-height 44, label 14/20 primary + description 12/16 secondary (max 2 lines), control on the right (width 240 for selects, 40×20 toggle with 40×32 hit target); row vertical padding 8. At narrow widths (<760 content), control wraps below label with 8 px gap.

| Section | Setting | Control | Default | Helper / behavior |
| --- | --- | --- | --- | --- |
| Start page | Default start page | ComboBox: Processes, Performance, App history, Startup apps, Users, Details, Services | Processes | "The page Task Manager RS opens to." Saved immediately; next launch uses it |
| Update speed | Real time update speed | ComboBox: High — 0.5 s, Normal — 1 s, Low — 4 s, Paused | Normal | "How often live values refresh. Paused freezes the list and graphs." Helper updates: Paused → "Use Refresh now (F5) to take one sample."; changing cadence reschedules the next tick immediately; status line reflects it |
| Window management | Always on top | Toggle | Off | "Keep Task Manager RS above other windows." Applies to HWND_TOPMOST |
| Window management | Hide when minimized | Toggle | Off | "Remove Task Manager RS from the taskbar while minimized. Press Ctrl+Shift+Esc to restore it." **[Unverified parity detail]** |
| Window management | Minimize on use | Toggle | Off | "Minimize Task Manager RS when you switch to another app or run a new task." **[Unverified parity detail]** |
| Other options | Show full account name | Toggle | Off | "Show the full account name under each user in Users." Re-renders Users rows in place |
| Other options | Show history for all processes | Toggle | Off | "Include desktop apps in App history." App history refreshes immediately and the Store-only info strip disappears/appears |
| Other options | Show suspended status | Toggle | On | "Show suspended processes in the Status column." Affects Processes, Details, Users child rows; when off, the suspended glyph is hidden, while UIA ItemStatus and the details pane still report "Suspended" **[Proposed]** |
| Other options | Confirm before ending tasks | Toggle | On | "Ask for confirmation before ending a task, process tree, or signing off a user." Turning off skips those confirmations but never skips pending/failure reporting |
| About | Version / build | Read-only text | app version | "Task Manager RS <version> (build <sha>)"; "Requires Windows 11 22H2 or later." No external links required |

- **Apply model:** every change applies immediately on toggle/selection; while writing, the control is disabled with a 12 px inline spinner beside its label; on success show "Saved" 12/16 success text with check icon next to the row for 2 s (polite live region), then fade to nothing (no layout shift: reserve 56 px width in the row's trailing slot); on failure revert the control to the previous value and show inline error text under the description in `danger` ("Couldn't save this setting. <reason>") with "Try again" text button; error stays until resolved or dismissed. No global toast for setting saves.
- **Reset all settings to defaults:** confirm 420: title "Reset all settings to defaults?"; body "Start page, update speed, window options, and display options return to their defaults. Column layouts and saved search text are not changed."; button **Reset settings** (danger). On success controls animate/update to defaults (reduced motion instant), toast "Settings reset to defaults" (4 s); on failure banner. (Column layouts reset separately in each table's chooser.)
- **Search:** filters rows by label/description/section; matching sections remain, non-matching rows hide; highlight matches in labels with `surface.selected`; no-results empty state "No settings match “query”" + Clear search. Changing a filtered setting works normally and stays visible.
- **States:** loading skeleton (3 section headers + 6 rows) only if settings read takes >150 ms; read failure shows error panel "Couldn't load settings" + Try again + "Continue with defaults" (session uses defaults without writing until next change); no true empty.

---

## 5. Global overlays, flows, and states

### 5.1 Run new task (Create new task)

- **Trigger:** command bar "Run new task" on any tab, `Alt+N`, or context menu where present.
- **Dialog 480:** title "Create new task" (command label stays "Run new task", matching Windows); body label "Open" (visible, persistent, 14/20) above a ComboBox/Edit 100% width × 32. Prefill with the current selection's image name only when invoked from a process context; otherwise empty. Recent entries dropdown (last 8 successful commands, newest first, 32 high rows, no delete button; clearing is via selecting and deleting text). Helper text under input: "Enter a program, folder, document, or Internet resource, and Windows will open it for you." Checkbox 16 px "Create this task with administrative privileges" (unchecked; shows shield glyph 14 secondary). Footer: Cancel (standard) / **OK** (primary accent).
- **Validation:** inline under input in `danger` with 14 px error icon, focus moves to input, `aria-invalid`/UIA HelpText: empty → "Enter a program, folder, document, or Internet resource."; not found → "Windows cannot find “<input>”. Check the spelling and try again."; invalid → "This file can't be opened as a task. Choose a program or document." Validation runs on submit and clears as soon as the input changes. Input preserved on all errors.
- **Execution:** pressing OK puts button in pending state (spinner + label unchanged, width fixed), input disabled; if not elevated, launch via `ShellExecuteEx`/`CreateProcess`; on success close dialog, toast "Started <name>" (4 s) and if "Minimize on use" is on, minimize the window. On failure keep dialog open, inline error with reason and input preserved, OK re-enabled. If elevation is requested, hand off to UAC (5.9). On UAC decline/cancel: dialog stays open, inline warning under checkbox in `warning`/`danger` text: "Administrator privileges weren't granted. The task wasn't started." The checkbox stays checked and the warning stays visible so the user can retry with elevation or uncheck it to run unelevated. Focus moves to OK (or the input if the text needs editing).
- **Keyboard:** Enter submits from input/checkbox; Esc cancels; Tab cycles input → dropdown arrow (if present) → checkbox → Cancel → OK; focus trap; initial focus = Open input with text selected.

### 5.2 End task / process tree / sign off / disconnect / stop / restart / delete history confirmations

Use the shared confirmation shell (3.10). Every destructive confirm names the object and consequence, and the button names the action:

| Confirm | Title | Body essentials | Primary button | Default focus |
| --- | --- | --- | --- | --- |
| End task (single/multi) | End task? / End N tasks? | Identity list (max 5 + "and N more"); unsaved work warning; child count if applicable | **End task** / **End N tasks** (danger) | Cancel |
| End process tree | End process tree? | Identity; "Ends this process and all child processes it started." + count | **End process tree** (danger) | Cancel |
| Restart Windows Explorer | Restart Windows Explorer? | "Desktop, taskbar, and open File Explorer windows close briefly and restart." | **Restart Explorer** (danger.solid: closes visible UI surfaces) | Cancel |
| Sign off user | Sign off <user>? | Unsaved work lost; N apps close; current-user variant says window closes | **Sign off user** (danger) | Cancel |
| Disconnect user | Disconnect <user>? | Apps stay open; session keeps running; user must sign in to reconnect | **Disconnect user** (primary accent) | Cancel |
| Stop service (critical/dependent) | Stop <name>? | Dependent services list; "Windows may restart it automatically." | **Stop service** (danger) | Cancel |
| Restart service (critical/dependent) | Restart <name>? | Same consequences; brief interruption | **Restart service** (danger) | Cancel |
| Delete usage history | Delete usage history? | Resets all apps' CPU time and network usage to zero; can't be undone | **Delete history** (danger) | Cancel |
| Reset settings | Reset all settings to defaults? | Lists affected groups; column layouts unaffected | **Reset settings** (danger) | Cancel |
| Set priority High/Realtime | Set priority to <level>? | Stability warning; Realtime stronger | **Set priority** (danger) | Cancel |

If the target object disappears before the user confirms, the dialog switches to an informational state ("This process has already ended." / "This service is no longer installed.") with Close only; no fake success. If the user confirms after the object is already gone, treat as success-with-note: toast "The process had already ended" and refresh selection.

### 5.3 Create memory dump

- **Trigger:** Processes/Details context menu or overflow "Create dump file…" (Details also command overflow). Enabled when a single process is selected and dump creation is supported; disabled with reason "Select one process to create a dump file" or "Dump files aren't available for this process."
- **Dialog 520:** title "Create memory dump file". Step 1 (warning/summary): identity row (icon, name, PID), body "A dump file captures this process's memory for debugging. It can be very large (often hundreds of MB or more) and may contain sensitive data from memory."; destination line "Saved to your temporary folder as `<name>_<pid>_<yyyyMMdd-HHmmss>.dmp`" (path shown in full, selectable, wraps); footer Cancel / **Create dump** (primary accent).
- **Step 2 (progress):** same dialog switches to "Creating dump file…" with identity, 4 px progress track (indeterminate sweep if total size unknown; if bytes written are available, determinate progress + "Writing… 412 MB" in 12/16 tabular), no Cancel button because the OS dump write isn't safely cancellable **[Unverified API behavior; if a cancellable native API exists, show Cancel and report cancellation honestly]**; closing X/Esc is ignored while writing; window close is blocked with a brief "Still creating the dump file" status. Prevent duplicate invocation via a pending flag.
- **Step 3 success:** title "Dump file created"; identity; read-only path field 100% × 32 with Copy button; size ("1.24 GB") 12/16 secondary; body "You can open its folder or copy the path." Footer: Close (standard) / **Open file location** (primary accent). Copy shows inline "Copied" for 1.5 s + toast "Dump file path copied" (4 s). Opening location failure shows inline error "Couldn't open File Explorer: <reason>" with Retry.
- **Step 3 failure:** inline error panel in the dialog: "Couldn't create the dump file" + human-readable reason + expandable "Details" (HRESULT/status code, 12/16). If access-related: body "Administrator privileges may be required for this process." + buttons Close / **Try again** + text "Restart as administrator" if not elevated. Preserve identity and path info; no partial file path is presented as success. If a partial file exists, say so and offer "Open temp folder" only if true.
- **Keyboard/focus:** initial focus Cancel (safe) on step 1; the dialog remains modal and focus-trapped through progress; on success initial focus is **Open file location** (primary), with Close next; Esc closes on step 1/3 and returns focus to the selected row.

### 5.4 Analyze wait chain

- **Trigger:** Processes/Details context menu or Details overflow; enabled for a single running process; disabled for suspended/exited with reason "Wait chain analysis isn't available for a suspended process." (Windows doesn't allow suspended per docs).
- **Dialog 640:** title "Analyze wait chain". Body:
  - Loading: 150 ms delay, then skeleton tree rows (3 rows × 32) + "Checking wait chain…"; if >1 s, keep skeleton + caption.
  - Normal: info icon 20 + "<name> (PID) is running normally. No threads are waiting on another process." + Close.
  - Chain: explanatory line "A deadlocked thread is waiting on another process. Select a deadlocked process to end it." Tree/list 560 wide (minus padding), row 32, indent 20 per depth, 1 px guide, icons: process 16, thread glyph 16, checkbox 16 for endable nodes, primary label process/thread name 14/20, secondary `PID <n> · Thread <id>` 12/16, status label 12/16 with icon: "Deadlocked" (danger icon + danger text), "Waiting" (neutral hourglass/ellipsis), "Running" (neutral). Multi-select via checkboxes; checked rows use `surface.selected`. Tree exposes Tree/TreeItem + ExpandCollapse + Toggle patterns. Footer: Close (standard) / **End process** (danger; disabled until at least one deadlocked node checked, tooltip reason "Select a deadlocked process to end").
  - Ending: button pending (spinner, width fixed), tree disabled; success removes ended nodes/refreshes analysis; if the chain resolves, switch to a success note "Wait chain resolved." + Close and toast "Ended <name>" (4 s); if still blocked, keep tree updated and show info line "The chain is still blocked."; failure inline error panel "Couldn't end <name>: <reason>" with Try again + "Restart as administrator" if denied; checked state preserved where nodes still exist.
  - Error: "Couldn't analyze the wait chain" + reason + Details expander + Close/Try again.
- **Keyboard:** focus enters tree (first item) on chain state, Close on normal state; Up/Down moves, Space toggles checkbox, Left/Right collapses/expands; Esc closes and returns focus to row.

### 5.5 Set affinity and Send message

- **Set affinity dialog 440** and **Send message dialog 420** are specified with Details (4.6) and Users (4.5). Both use the shared dialog shell, inline validation at the field, preserved input on failure, pending primary button with fixed width, Esc = Cancel, focus returns to invoking row.

### 5.6 Context menu catalog (per surface)

| Surface | Items (grouped by `—`; * = destructive, confirm) |
| --- | --- |
| Processes — parent/leaf row | **Switch to** (windowed apps, semibold default) · Bring to front (windowed apps) · Restart* (Explorer only) · End task* · Efficiency mode (toggle) — Create dump file… · Analyze wait chain… — Resource values ▸ (Memory/Disk/Network → Values/Percents) — Go to details · Open file location · Search online · Properties — Expand/Collapse (if group) · Expand all · Collapse all |
| Processes — group header row | Expand/Collapse · Expand all · Collapse all |
| Details — row (single) | Switch to · End task* · End process tree* · Efficiency mode — Set priority ▸ · Set affinity… · UAC virtualization — Create dump file… · Analyze wait chain… — Go to service(s) · Open file location · Search online · Properties — Copy |
| Details — multi-selection | End N tasks* · Efficiency mode — Copy |
| Services — row | Start · Stop* (confirm only if critical/dependent) · Restart* (confirm only if critical/dependent) — Open Services · Go to details · Search online · Copy |
| Startup apps — row | Disable/Enable — Open file location · Search online · Properties |
| Users — user row | Expand/Collapse — Connect/Disconnect · Send message… · Switch user account · Sign off* — Manage user account |
| Users — child process row | Switch to · End task* · Efficiency mode — Go to details · Open file location · Properties |
| App history — row | Open app · Switch to (if running) — Search online · Properties — Copy |
| Performance — resource row / graph | Change graph to ▸ · Show kernel times (CPU only) — Copy · Open Resource Monitor |
| Column header (sortable tables) | Sort ascending · Sort descending — Column list with checkmarks (≤12 columns) or Select columns… (Details) — Resource values ▸ (Processes/Users) — Reset column widths |
| Search field | Cut · Copy · Paste · Select all (standard edit menu) |
| Text field / path field | Cut · Copy · Paste · Select all |

All items are reachable by keyboard via `Shift+F10`/Menu key; disabled items remain with reasons; separators are 1 px; no item shows a fake enabled state.

### 5.7 UAC and elevation handoff

Task Manager RS never draws its own UAC prompt and never attempts to overlay the secure desktop. Elevation-requiring actions (Run new task with admin checkbox, "Restart as administrator", and any privileged operation that returns access denied) follow this handoff:

1. **Prepare:** if the action requires elevation, disable the triggering control and set a pending indicator; for "Restart as administrator", validate that the current state is safe to hand off (do not close the current window yet).
2. **Prompt:** call the OS elevation API (`ShellExecuteEx` with `runas`, or launch a new elevated instance with a `--restore-tab=<tab>` argument **[Proposed]**). Windows dims the desktop and shows the secure UAC consent prompt; our window does not try to stay on top of it.
3. **Approved:** for Run new task, the elevated process starts; close the dialog, toast "Started <name> as administrator" (4 s), keep the current window. For Restart as administrator, wait for confirmation that the elevated instance initialized (e.g., a named event/window message handshake **[Proposed]**), then close the current instance; if confirmation fails, keep the current window and show an error.
4. **Declined/cancelled:** stay in the current window/dialog; do not fake success. Run new task: inline warning "Administrator privileges weren't granted. The task wasn't started." inside the dialog, input preserved, focus returns to OK/input. Restart as administrator: inline banner "Administrator privileges weren't granted. Task Manager RS is still running without elevation." with Dismiss/Retry. Other privileged actions: error banner with the OS reason and "Restart as administrator" if not already elevated.
5. **Access-denied before prompting:** when an operation fails with access denied and the user is not elevated, show the inline error + "Restart as administrator" action rather than silently disabling the original command.

After any handoff, selection, scroll, search, and tab are preserved in the original window (except when it closes after a successful elevated restart, where the new instance restores the tab and default layout).

### 5.8 Error, empty, loading, and paused state patterns

| State | Where it appears | Visual | Copy pattern | Recovery |
| --- | --- | --- | --- | --- |
| Initial loading | Rows/graph area only; shell/header/nav/search already present | Skeleton rows matching final row height (28/32) with 8 px bars in `surface.subtle`; graph skeleton = rectangle + axis ticks; no full-page spinner; shown only after 150 ms delay; opacity pulse 1.2 s only when motion allowed | Status line: "Loading processes…" | Auto-resolves; if >5 s, add "Still loading…" to the status line; after 10 s replace the skeleton with an error panel with Retry (no fake cancel) **[Proposed]** |
| Tab switch with cached data | Content area | Cached snapshot rendered immediately; values update on next tick; no skeleton flash | Status line freshness continues | — |
| Live refresh with existing data | Status line + changed cells only | No overlay, no dimming, no skeleton; values patch in place; heat fades 150 ms | "Updated 0.4 s ago" | — |
| Paused | Status line + title badge | Warning-tinted status line, pause glyph, "Paused" badge next to title | "Updates paused — values frozen at 14:32:08" + "Refresh now" | Refresh now (one sample, stays paused) or change speed in Settings/overflow |
| Stale/delayed update | Status line | Warning-tinted status line, warning icon | "Updating is taking longer than expected" + "Refresh now" | Refresh now; if failure persists, error panel with Retry |
| Inline operation failure | Banner directly above table (or inside dialog) | 40 px message bar: icon + text + actions + dismiss X; `danger-bg` + `danger` text + 1 px `danger-border`; not a toast | "Couldn't <action> <object>: <reason>." + specific recovery ("Retry failed", "Restart as administrator", "Open Services", "Try again") | Action-specific; selection preserved; banner stays until resolved/dismissed |
| Data load failure | Rows/graph area | Centered panel max 420 wide: 24 px danger icon, title 16/22 semibold, body 14/20 secondary, error code in a collapsed "Details" disclosure (12/16 tabular), actions | "Couldn't load processes" / "Couldn't read CPU data" + explanation | Primary "Try again"; secondary "Restart as administrator" when relevant |
| Search no-results | Rows area | Shared empty state 24 px icon, title, body, primary "Clear search" | "No processes match “node”" | Clear search / edit query |
| True empty | Rows area | Same shared empty component, 24 px neutral icon, title, body, one action | e.g., "No startup apps found" | Action specific |
| Access restricted | Inline banner / disabled reason / lock glyph | Lock/shield icon + text | "Administrator privileges required to <action>." | "Restart as administrator" |
| UAC declined | Dialog inline or banner | Warning icon + warning text (not a transient toast) | "Administrator privileges weren't granted. <object> wasn't <action>." | Retry / uncheck admin box |
| Partial batch failure | Banner + rows | Failed rows stay selected with error; succeeded rows gone | "Couldn't end 2 of 5 processes: Access is denied." | "Retry failed" acts only on failed rows |
| Shell handoff failure | Inline banner | Danger message bar | "Couldn't open File Explorer: <reason>." | Try again / Dismiss |
| Off-screen result | Toast bottom-right above status line | `surface.raised`, border, elevation.2, 360 max width, icon + 14/20 text + optional action | "Copied 3 rows", "Dumped path copied", "Ended Brave Browser · 15 processes closed" | Auto-dismiss 4 s (6 s with action, 5 s for irreversible completion); hover/focus pauses timer; Esc dismisses; max 3 stacked |

A banner inserts 40 px between the page header and table header only while present; this is a deliberate, user-action-related change, never caused by live ticks, search typing, or value updates. Search results and live updates never add/remove rows above the list. Dialogs never stack on dialogs; a second full task escalates to the pane/page (per oil-ui-pro surfaces rule) — wait chain and affinity are the only nested task flows and they are single-level modals.

### 5.9 State preservation matrix

| Event | Preserve | Reset / change |
| --- | --- | --- |
| Live tick | Selection by identity, scroll offset (viewport stays stable; no auto-scroll on tick), expansion, sort order (rows reorder in place), search query, focus | Values, heat steps, aggregates, counts |
| Sort change | Selection, expansion, search query, scroll-to-selection (bring selected row into view if it moves off-screen) | Row order; focus stays on header if sorting via header |
| Search change | Scroll position when query clears; per-tab query; expansion restored after clear | Visible row set; auto-expand ancestor paths while searching |
| Tab switch | Per-tab scroll, selection by identity, query, sort, columns, expansion | Focus stays on the selected nav item; table focus returns on Tab/click |
| Details pane open/close | Selection, scroll, search; focus returns to row/trigger on close | Table width changes (docked) |
| Theme change (system) | All state; scroll positions | Token values; redraw only, no reload, no flash |
| DPI change | All state; window resizes to suggested rect; scroll anchored to selection | Pixel-snapped hairlines, icons reloaded, layout reflows |
| Update speed change | All state | Next tick rescheduled; history buffer preserved |
| Pause/resume | All state, current values frozen | Live dot ↔ pause glyph; on resume, new samples append after a 1 px break marker in the trace (no fake interpolation across the pause) **[Proposed]** |
| Window minimize/restore | All state; Performance history buffer continues at cadence **[Proposed]** | Rendering paused while minimized |

---

## 6. Design tokens

Tokens are semantic roles resolved per theme; implementation should map them to a Direct2D resource table and never hardcode raw hex in drawing code. Hex values below are the **fallback/baseline** palette used for CI. System accent override and high contrast are resolved at runtime.

### 6.1 Color — surfaces, text, borders, accent (Light / Dark)

Contrast ratios below are computed against the stated background with the WCAG relative-luminance formula (sRGB).

| Token | Light | Light contrast | Dark | Dark contrast | Use |
| --- | --- | --- | --- | --- | --- |
| `surface.canvas` | `#FAF9F6` | — | `#191B1D` | — | Content background, table body, heat step 0 |
| `surface.chrome` | `#F1EFEA` | — | `#202325` | — | Title bar, nav pane, status line |
| `surface.raised` | `#FFFFFF` | — | `#24282B` | — | Dialogs, menus, flyouts, details pane, search field (light) |
| `surface.subtle` | `#ECE9E2` | — | `#222629` | — | Group headers, table header subtle fills, scrollbar track, skeleton bars |
| `surface.hover` | `#E6E2DA` | — | `#2C3135` | — | Row/button/nav hover; dark search fill |
| `surface.pressed` | `#DCD7CD` | — | `#363C41` | — | Pressed controls/rows |
| `surface.selected` | `#DCEDEB` | — | `#173638` | — | Selected row/nav, toggle-on command fill, match badge/highlight |
| `surface.selected-hover` | `#CFE5E2` | — | `#1C4042` | — | Hover on selected row/item |
| `surface.disabled` | `#F2F0EB` | — | `#1F2224` | — | Disabled input/toggle track |
| `surface.inverse` | `#1E2225` | — | `#F1F3F2` | — | Tooltip background |
| `text.primary` | `#1A1C1E` | 16.23 on canvas; 14.87 on chrome; 14.10 on subtle; 14.13 on selected | `#F3F5F4` | 15.77 on canvas; 14.44 on chrome; 13.92 on subtle; 11.83 on selected | Names, values, titles |
| `text.secondary` | `#4B5055` | 7.74 on canvas; 7.09 on chrome; 6.72 on subtle; 6.73 on selected | `#BEC4C2` | 9.76 on canvas; 8.93 on chrome; 8.61 on subtle; 7.32 on selected | Labels, descriptions, units, metadata |
| `text.tertiary` | `#575C61` | 6.42 on canvas; 5.88 on chrome; 5.57 on subtle; 5.23 on hover; 4.71 on pressed; 5.58 on selected | `#A6AEAC` | 7.63 on canvas; 6.98 on chrome; 6.73 on subtle; 5.80 on hover; 4.93 on pressed; 5.72 on selected | Placeholders, axis labels, shortcuts, metadata that must survive hover/pressed fills |
| `text.disabled` | `#98968F` | exempt | `#6C7376` | exempt | Disabled labels/icons only (never essential info) |
| `text.inverse` | `#F5F7F6` | high on inverse | `#141618` | high on inverse | Tooltip text |
| `text.on-accent` | `#FFFFFF` | 6.72 on accent `#0B666B` | `#062022` | 8.52 on accent `#63C7C9` | Primary button labels, selected accent fills |
| `border.subtle` | `#D9D4CA` | decorative 1.40 on canvas | `#33383C` | decorative 1.46 on canvas | Hairlines, group separators, card/dialog edges, tree guides |
| `border.strong` | `#B3ADA1` | decorative 2.12 on canvas | `#4A5156` | decorative 2.14 on canvas | Strong dividers, table header bottom, scrollbar/control grouping; never the only control boundary |
| `border.control` | `#7D766A` | 4.27 on canvas; 4.50 on raised | `#7F878D` | 4.73 on canvas; 4.07 on raised | Input/combobox/button outlines, checkbox borders, focus-adjacent boundaries (≥3:1) |
| `accent.rest` | `#0B666B` | 6.38 on canvas; 5.84 on chrome | `#63C7C9` | 8.67 on canvas; 7.94 on chrome | Focus ring, links, active indicators, toggle-on, live trace, chart series 1, heat source |
| `accent.hover` | `#09575B` | 8.31 with white text | `#7AD4D6` | 10.05 on canvas | Accent hover/primary hover |
| `accent.pressed` | `#07484C` | — | `#4DB4B6` | — | Accent pressed/primary pressed |
| `accent.subtle` | `#DCEDEB` | — | `#16383A` | — | Toggle-on fill, selected accent surface (same as `surface.selected`) |
| `accent.on` | `#FFFFFF` | 6.72 | `#062022` | 8.52 | Text/icon on accent fills |
| `focus.ring` | `#0B666B` | 6.38 on canvas | `#7AD4D6` | 10.05 on canvas | 2 px outer focus ring |
| `focus.inner` | `#FFFFFF` | — | `#0A0D0E` | — | 1 px inner focus ring/separator against fills |
| `scroll.thumb` | `#857E72` | 3.82 on canvas | `#6C747A` | 3.63 on canvas | Scrollbar thumb at rest (≥3:1) |
| `scroll.thumb-hover` | `#6F685D` | >4.5 on canvas | `#7F878D` | 4.73 on canvas | Scrollbar hover/drag |
| `selection.text` | `text.primary` | 14.13 | `text.primary` | 11.83 | Selected row text stays primary; no white-on-accent body text |

**System accent resolution:** read Windows accent at runtime. Use it for `accent.*`, `focus.ring`, active indicator, heat source, and live trace only if (a) its contrast against `surface.chrome` is ≥3:1 and (b) the better of `#FFFFFF`/`#062022` text on it is ≥4.5:1; otherwise fall back to the teal values above. Derive hover/pressed by ±10% luminance and `accent.subtle` by 12% accent over canvas. CI uses the teal fallback baseline plus one separate screenshot set with a non-default system accent (e.g., Windows blue `#0078D4`, which passes 4.53:1 with white text on light; dark variant derived to pass). **[Proposed; exact UISettings/DWM color API and contrast derivation for engineering to verify]**

### 6.2 Color — semantic states

All semantic text pairs below pass 4.5:1; backgrounds are paired with text + icon, never color alone.

| Token | Light | Dark | Contrast (text on bg) | Use |
| --- | --- | --- | --- | --- |
| `semantic.success` / `success.bg` / `success.border` | `#17663A` / `#E3F2E8` / `#9CC9AB` | `#78D99A` / `#122A1C` / `#2F6E48` | 6.05 light / 8.87 dark | Running, Enabled, efficiency leaf, Saved |
| `semantic.warning` / `warning.bg` / `warning.border` | `#7A4A00` / `#FFF1D4` / `#D8B05C` | `#F3C46A` / `#30240C` / `#7A5C22` | 6.69 light / 9.34 dark | Suspended, Paused, High impact, stale updates |
| `semantic.danger` / `danger.bg` / `danger.border` | `#A3231D` / `#FBE7E5` / `#E0A19B` | `#FF9E96` / `#371716` / `#8C3A34` | 6.27 light / 8.16 dark | Errors, destructive text, deadlocked, banner text |
| `danger.solid` / `danger.solid-hover` / `danger.solid-pressed` / `on-danger` | `#B3261E` / `#9E2019` / `#861A14` / `#FFFFFF` | same | 6.54 white on solid | Destructive dialog primary buttons |
| `semantic.info` / `info.bg` / `info.border` | `#0B5A7A` / `#E2F1F8` / `#9FC9DB` | `#8CCBEA` / `#102833` / `#2D6075` | 6.59 light / 8.63 dark | Informational banners, normal wait-chain status, tips |
| `overlay.scrim` | `rgba(0,0,0,0.32)` | `rgba(0,0,0,0.55)` | — | Modal dialogs, overlay nav/sheet |

### 6.3 Heat ramp

Default fallback ramp (verified): see 3.4. Tokens `heat.0..heat.4`:

| Step | Light | Primary contrast | Dark | Primary / secondary contrast |
| --- | --- | --- | --- | --- |
| 0 | `#FAF9F6` | 16.23 | `#191B1D` | 15.77 / 9.76 |
| 1 | `#ECF0EE` | 14.86 | `#1F292B` | 13.60 / 8.41 |
| 2 | `#E0E9E7` | 13.82 | `#243537` | 11.70 / 7.24 |
| 3 | `#D1E0DE` | 12.56 | `#2B4446` | 9.50 / 5.88 |
| 4 | `#BED4D3` | 11.03 | `#325557` | 7.45 / 4.61 |

Runtime with system accent: mix at light 0/6/11/17/25%, dark 0/8/15/24/34%; clamp so primary ≥7:1 and secondary ≥4.5:1. High contrast: steps 2–4 hatched `ButtonFace` + `WindowText`, steps 0–1 plain `Window`.

### 6.4 Chart and series colors

Chart backgrounds: `chart.bg` light `#FCFBF9`, dark `#141618`; `chart.grid` light `#E7E3DA`, dark `#2B3034`; `chart.axis` = `text.tertiary`; fill = series color at 18% (light) / 22% (dark) alpha; stroke 1.5 DIP; head dot 4 DIP.

| Series | Role | Light (contrast on `#FCFBF9`) | Dark (contrast on `#141618`) | HC fallback |
| --- | --- | --- | --- | --- |
| 1 | CPU / primary live trace | `#0B666B` (6.49) | `#63C7C9` (9.11) | `WindowText`, solid 2 px |
| 2 | Memory | `#6A45C2` (6.26) | `#B7A0FF` (8.19) | `HotLight`, dashed 6-3 |
| 3 | Network | `#1E6BB0` (5.36) | `#6DB7F2` (8.38) | `Highlight`, solid 2 px + circle markers |
| 4 | Disk | `#A65A12` (4.96) | `#F0A35E` (8.73) | `WindowText`, dotted 2-3 |
| 5 | GPU | `#9B3E8F` (5.84) | `#E08EDB` (7.83) | `HotLight`, dash-dot + square markers |
| 6 | NPU / AI | `#5B6B16` (5.70) | `#B7CE6E` (10.42) | `Highlight`, dotted + triangle markers |

- All six pass ≥4.5:1 against chart backgrounds (above the 3:1 non-text requirement). Multiple instances of one resource type (Disk 0/1, GPU 0/1, Wi‑Fi/Ethernet) share the family hue and are distinguished by pattern (solid, 6-3 dash, 2-2 dash) + direct labels at line end or legend rows with values; never color alone. Memory composition bar uses steps of series 2 + direct labels/values. In high contrast, direct labels and patterns carry identity; color is not the only key.

### 6.5 Typography

Font stack: `Segoe UI Variable Display` for ≥20 px, `Segoe UI Variable Text` for 12–18 px, `Segoe UI Variable Small` for ≤11 px (we do not use ≤11 px for UI text); fallback `Segoe UI`. Optical size axis automatic via DirectWrite; weights 400 Regular, 600 Semibold (700 only if DirectWrite cannot select 600 on a fallback; do not use 700 in normal UI). All numeric roles use tabular lining figures (`tnum`, `lnum`); OpenType feature names to be verified with DirectWrite `IDWriteTypography` **[Unverified implementation detail]**.

| Role | Size / line height (DIPs) | Weight | Font | Use |
| --- | --- | --- | --- | --- |
| `type.title` | 20 / 28 | 600 | Variable Display | Page title, dialog title |
| `type.section` | 16 / 22 | 600 | Variable Text/Display | Section headings, details pane object name, empty-state title |
| `type.aggregate` | 16 / 20 | 600, tabular | Variable Text | Processes column aggregates, status-line emphasis, dialog identity name |
| `type.body` | 14 / 20 | 400 | Variable Text | Table cells, labels, buttons, menus, inputs, body |
| `type.body-strong` | 14 / 20 | 600 | Variable Text | Default menu action, selected toggle label, identity name in compact rows |
| `type.caption` | 12 / 16 | 400 | Variable Small/Text | Helper text, metadata, axis labels, shortcuts, counts, group counts, badges |
| `type.caption-strong` | 12 / 16 | 600 | Variable Small/Text | Column headers, group header labels, section captions, tabs in settings |
| `type.unit` | 12 / 16 | 400 | Variable Small/Text | Unit suffix inside numeric cells, stat units |
| `type.metric` | 28 / 34 | 600, tabular | Variable Display | Performance hero values (e.g., CPU utilization %) |
| `type.metric-sm` | 16 / 22 | 600, tabular | Variable Text | Stat grid values, details sparkline current values |
| `type.mono` | 12 / 16 | 400, tabular | Cascadia Mono (fallback Consolas) | Error codes/HRESULTs and command lines when shown in Details; file paths use body |

Rules: minimum visible text 12 px (no 9–11 px); sentence case for UI labels; no all-caps labels; letter spacing 0 for body; no italics; wrapping allowed in dialog body, details pane, empty-state body; single-line table cells ellipsize. Respect Windows text-size setting by scaling the type ramp and row/control min-heights by the text scale factor (100–200%), with wrapping/scroll fallback; exact Win32 API to read the accessibility text scale factor is **[Unverified]** and must be confirmed by engineering.

### 6.6 Spacing, sizes, radii

| Token | Value (DIPs) | Use |
| --- | --- | --- |
| `space.1` … `space.12` | 2, 4, 6, 8, 12, 16, 20, 24, 32, 40, 48 | Base 4; 2/6 for icon/text optical alignment. In-group 4–8, group gap 12–16, section gap 24–32 |
| `page.pad-x` | 16 (tables), 24 (Settings, dialogs) | Content horizontal padding |
| `titlebar.h` | 44 | Full width |
| `pageheader.h` | 56 | Title + command bar |
| `metastrip.h` | 32 | App history / Startup apps |
| `tableheader.h` | 48 Processes, 36 others | Sticky header |
| `row.h` | 28 dense, 32 icon rows, 40 Users two-line | Data rows |
| `groupheader.h` | 28 | Apps / Background processes / Windows processes |
| `statusline.h` | 24 | Bottom of content |
| `control.h` | 32 buttons/inputs/combos, 36 nav item, 24 small icon button hit min, 32 icon button | All hit targets ≥24×24; icon-only buttons 32×32; nav 220×36 |
| `toggle` | track 40×20, thumb 12, hit area 40×32 | Settings |
| `checkbox` | box 16×16, hit area 32×32 (row 32) | Choosers, dialogs, wait chain |
| `focus.ring` | 2 outer + 1 inner gap, offset 0 (outside) or inset 2 on rows/headers | Never clipped; reserve 3 px around controls |
| `radius.xs` | 2 | Focus inner, badges (search match) |
| `radius.sm` | 4 | Buttons, inputs, nav items, menu items, chart surface, active indicator, tooltips |
| `radius.lg` | 8 | Menus, flyouts, dialogs, details pane overlay |
| `radius.pill` | 999 | Search field (height/2), toggle track, avatars |
| `divider` | 1 physical px | Hairlines; snapped to physical pixels |

### 6.7 Elevation and shadow

Stroke-first like Windows: every raised surface has a 1 px border; shadow only for floating surfaces. Two-layer shadow (contact + ambient) with background-tinted black, never pure `#000` in light theme.

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `elevation.0` | none | none | Canvas, tables, page header, status line |
| `elevation.1` | none + 1 px `border.subtle` | none + 1 px `border.subtle` | Details pane (docked), selected nav/rows |
| `elevation.2` | `0 1px 2px rgba(26,28,30,.10), 0 8px 24px rgba(26,28,30,.16)` + 1 px border | `0 1px 2px rgba(0,0,0,.40), 0 8px 24px rgba(0,0,0,.48)` + 1 px border | Menus, flyouts, tooltips, toasts, overlay nav/sheet |
| `elevation.3` | `0 2px 4px rgba(26,28,30,.12), 0 24px 48px rgba(26,28,30,.22)` + 1 px border | `0 2px 4px rgba(0,0,0,.45), 0 24px 48px rgba(0,0,0,.60)` + 1 px border | Modal dialogs |
| `elevation.4` | `0 2px 4px rgba(26,28,30,.10), 0 12px 32px rgba(26,28,30,.18)` + 1 px border | `0 2px 4px rgba(0,0,0,.42), 0 12px 32px rgba(0,0,0,.52)` + 1 px border | Overlay details sheet / compact nav overlay (optional; 2 is acceptable) |

Shadows are never used on table rows, cards, or buttons. Hover does not lift rows.

### 6.8 High contrast tokens

High contrast uses the active Windows contrast theme's system colors, never hardcoded colors. Exact Win32 `GetSysColor`/`SystemColors` mapping is engineering's responsibility; roles map as follows:

| Role | High contrast mapping |
| --- | --- |
| Canvas, chrome, raised, subtle, selected surfaces | `Window` background; selected/current uses `Highlight` background; hover/pressed also `Highlight` with `HighlightText` (per Windows list rules) |
| Primary/secondary text | `WindowText` on `Window`; on selected rows `HighlightText` on `Highlight` (no reduced-opacity secondary text; use full `WindowText` for all essential text) |
| Disabled text/icons | `GrayText` only (never for secondary body text) |
| Links | `HotLight`, underlined (only for actual hyperlinks) |
| Buttons | `ButtonFace` bg + `ButtonText` text + 1 px `WindowText` border; pressed/hover `Highlight`/`HighlightText` |
| Accent/focus | `Highlight` for focus/selection; focus ring = 2 px `Highlight` + 1 px `WindowText` outer (or dotted `WindowText` ring on `Highlight` fills) so it is visible on every surface |
| Borders/dividers | 1 px `WindowText` where a boundary is needed (table header bottom, dialog/flyout borders 2 px, pane separation, focused control boundary); 2 px borders on dialogs/flyouts |
| Semantic states | Text label + distinct icon/glyph (`WindowText`); banners/panels get 1 px `WindowText` border and `Window`/`ButtonFace` background; no green/amber/red fills. Destructive buttons use `Highlight`/`HighlightText` + explicit action label + 2 px `WindowText` border |
| Heat | Steps 0–1: `Window`; steps 2–4: `ButtonFace` + diagonal `WindowText` hatch at 12.5/25/50%; numeric text always present |
| Chart | `Window` bg, `WindowText` axes/grid, series = `WindowText` solid, `HotLight` dashed, `Highlight` solid + markers, `WindowText` dotted, `HotLight` dash-dot + markers; direct labels + legend; fill removed |
| Scrollbars | `Window` track, `WindowText` thumb, 1 px border |
| Icons | `WindowText`/`ButtonText` on `Window`/`ButtonFace`; selected uses `HighlightText`; no accent-colored fills |

Rules: test all four built-in contrast themes (Aquatic, Desert, Dusk, Night sky) plus at least one custom theme; theme changes apply at runtime without restart; Mica is replaced by the contrast background; no text or icon is conveyed by color alone. References: Microsoft Learn Contrast themes and Accessible text requirements (Section 9).

### 6.9 Icon and asset rules

- Fluent System Icons via `Segoe Fluent Icons` glyphs or equivalent vector paths, 16 px in controls/rows/nav, 20 px in resource list/dialog identity, 24 px in empty states; single visual weight matching 14 px Regular text. No emoji, no mixed icon families, no filled/outline mixing within one surface.
- App/process icons: shell small icons at 16/20 px, re-fetched on DPI change; generic process fallback is a 16 px outline chip glyph in `text.tertiary`; user avatars 24 px circle with account picture or initials (11/14 semibold) on `surface.subtle` + 1 px `border.strong`. Never use colored letter tiles as process identity.
- App icon: custom vector; 16/20/24/32/48/256 px exports; neutral rounded tile (`surface.chrome`/graphite) with a 1.75 px signal-teal pulse line; in high contrast, monochrome `WindowText` pulse on transparent/`Window` background. No gradient, no text in the mark.
- No bitmap illustrations or generated imagery are needed for this product. All visuals are vector chrome, data, and system icons.

---

## 7. Interaction and motion

### 7.1 Update cadence and live data

| Mode | Interval | Behavior | Status line |
| --- | --- | --- | --- |
| High | 500 ms (2 samples/s) | Process list + Performance traces update twice per second; graph 60 s window = 120 samples | "High (0.5 s)" |
| Normal (default) | 1000 ms (1 sample/s) | Once per second; 60 samples; 60 s window | "Normal (1 s)" |
| Low | 4000 ms (4 s) | Every 4 s; 15 samples; 60 s window | "Low (4 s)" |
| Paused | — | Values and graphs frozen; Refresh now (F5) takes exactly one snapshot and remains paused | Warning chrome: pause glyph + "Paused · frozen at HH:mm:ss" + "Refresh now" button |

- **Tick scheduling:** schedule next tick after the previous sample completes (no overlapping enumerations); if a tick is late by >3× interval, show "Updating is taking longer than expected" in the status line + Refresh now; if sampling fails, keep the last good data, mark freshness with warning icon, and after two consecutive failures show an inline error banner with "Retry" (do not blank the table).
- **What updates:** visible table cells, aggregates, counts, status icons, heat fills (150 ms linear), Performance trace (new sample appended; x-axis scrolls; no tween), status line freshness text (updated every 250 ms without live-region announcements), details pane values/sparklines (60 s), Users aggregates, Services statuses/PIDs (SCM notifications plus cadence reconciliation **[Proposed]**), Startup apps only on explicit refresh/notification.
- **No layout shift:** fixed column widths, tabular numerals, fixed y-axis label width, fixed unit/status slots, fixed button widths during pending, fixed row heights; value changes never resize cells; no count-up animation; row order changes on sort ticks happen in place without FLIP animation. The only layout changes are user-initiated (resize, column chooser, pane open/close, window resize) and the 40 px inline banner.
- **Paused:** freeze data, heat, sparklines; status line warning; "Paused" badge beside page title; Refresh now takes one snapshot (toast not needed; freshness resets to "Updated just now · Paused"); changing update speed in overflow/Settings resumes immediately if not Paused. Switching tabs while paused shows the frozen snapshot (clearly marked Paused); switching to a tab with no snapshot yet shows its last known data or skeleton + "Updates paused — Refresh now" (do not show "No data" as if empty).
- **Minimized/background:** rendering stops while minimized; collectors continue at the selected cadence so Performance history and freshness are correct on restore **[Proposed]**; if battery/power policy requires throttling, mark status line "Low power mode: updating every 4 s" rather than silently slowing **[Proposed]**.
- **History buffer:** Performance keeps a 60 s ring buffer per resource at the current cadence. When cadence changes, resample the existing stored buffer to the new sample grid for display only (no fake samples beyond stored timestamps) and continue; if no history exists, label the graph "Collecting…" until the first sample arrives **[Proposed]**.

### 7.2 Motion specification

Durations/easing: `motion.instant 0 ms`, `motion.press 90 ms`, `motion.state 120 ms`, `motion.enter 150 ms`, `motion.exit 100 ms`, `motion.pane-in 180 ms`, `motion.pane-out 120 ms`, `motion.dialog-in 160 ms`, `motion.dialog-out 110 ms`. Easing: enter/standard `cubic-bezier(0.2, 0, 0, 1)` (decelerate); exit `cubic-bezier(0.4, 0, 1, 1)` (accelerate); press/release `cubic-bezier(0.33, 0, 0.67, 1)`; heat fill linear 150 ms. All durations ≤200 ms (within the brief's 150–200 ms ceiling; exits faster than enters).

| Change | Motion | Reduced motion / "Show animations" off |
| --- | --- | --- |
| Button press | Scale 0.98 on press immediately (≤90 ms), release back 120 ms; icon/label do not move layout | Scale 1; color state changes instantly |
| Checkbox/toggle | Check draw/thumb slide 120 ms; track fill 90 ms | Instant |
| Row hover/selection/focus | Hover fill 80 ms; selected fill 100 ms; focus ring 0 ms (instant) | All instant |
| Nav selection | Selected indicator moves/fades to new item 140 ms; page content cross-fades 120 ms (no slide) | Instant; content swaps directly |
| Tab/page switch | Quick fade of content 120 ms; header/title text swaps immediately; no slide, no shared-element morph | Instant |
| Command overflow / context menu | Opacity 0→1 + translateY 4 px + scale 0.98→1 from trigger edge, 150 ms enter; exit 100 ms | Instant show/hide |
| Tooltip | Fade 100 ms after 500 ms delay; exit 80 ms | Instant after 500 ms |
| Dialog | Scrim fade 120 ms; surface opacity + scale 0.98→1 160 ms enter; exit 110 ms (scale 1→0.99 + fade) | Instant |
| Details pane (docked) | Width snaps instantly to avoid table reflow jank; pane content fades in 120 ms; closing snaps width and returns focus immediately | Instant |
| Details pane (overlay) | Slide in from right 180 ms + scrim fade 120 ms; exit 120 ms | Instant |
| Banner | Height 120 ms + opacity 100 ms enter; exit 100 ms | Instant (table jumps by 40 px) |
| Toast | Fade + 4 px rise 150 ms enter; 100 ms exit | Instant |
| Search clear / filter results | Rows replace instantly; match badge fades 100 ms; no per-row animation | Instant |
| Pause toggle | Live dot morphs to pause glyph 120 ms; status line color 120 ms | Instant |
| Live value change | Text swaps in place; no fade, no count-up, no flash; heat fill 150 ms linear | Heat instant |
| Performance graph tick | New sample drawn directly; no tweening between ticks; line scrolls smoothly by one sample spacing | Same: graph data continues to update because it is information, not decorative motion; no animation is added |
| Loading skeleton | Opacity pulse 0.55↔0.85 over 1.2 s ease-in-out, looping only while loading; shown after 150 ms | Static bars at 0.7 opacity; no pulse |
| Spinner (pending) | 900 ms linear rotation, 1.5 px ring | Static ring (no rotation) in the same slot; label unchanged and control disabled, so pending state is still conveyed |
| Copy toast | No motion beyond toast enter; check icon 120 ms | Instant |

No page-entry choreography, no staggered row reveals, no parallax, no hover lift, no bouncing, no confetti. The only ambient motion is the live trace and (while loading only) the skeleton pulse. Motion never blocks input; all transitions are interruptible (latest state wins). Focus ring is never animated.

### 7.3 Component state matrix

| Component | Rest | Hover | Focus (keyboard) | Pressed / Active | Selected / On | Disabled | Pending |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Command button | Transparent, text primary, icon secondary/primary | `surface.hover` | 2 px accent outer ring + 1 px inner; 2 px offset | `surface.pressed` | Toggle on: `surface.selected` + accent icon | `text.disabled`, stays in place, reason tooltip | Spinner replaces icon, label fixed, disabled |
| Primary dialog button | `accent.rest` + `text.on-accent` | `accent.hover` | 2 px focus ring + 1 px inner offset 2 | `accent.pressed`, scale 0.98 | — | `surface.disabled` + `text.disabled` | Spinner + label, fixed width |
| Danger dialog button | `danger.solid` + white | `danger.solid-hover` | focus ring offset 2 | `danger.solid-pressed` | — | `surface.disabled` + `text.disabled` | Spinner + label |
| Nav item | Transparent | `surface.hover` | Inset ring + 1 px inner | `surface.pressed` | `surface.selected` + 3×16 accent bar + primary text | n/a | n/a |
| Table row | Canvas | `surface.hover` | Inset 2 px accent + 1 px inner ring | `surface.pressed` | `surface.selected` (hover → `selected-hover`) | n/a | "Ending…" spinner in Status, commands for object disabled |
| Column header | Transparent; sorted = caret + primary label | `surface.hover`; resize handle accent | Inset ring | `surface.pressed` | Active sort caret; menu open `surface.selected` | n/a | n/a |
| Input / combo | `surface.raised` (or dark hover fill), 1 px `border.control` | 1 px `accent.hover` border | 2 px `accent.rest` border + 1 px inner ring | `surface.pressed` | Open combo: 2 px accent border | `surface.disabled` + `text.disabled` | Inline spinner at right; text preserved |
| Checkbox / radio | 16 px box, 1 px `border.control`, `surface.raised` | border accent, fill `accent.subtle` | 2 px accent ring + 1 px inner, 2 px offset | `surface.pressed` | Checked: `accent.rest` fill + `accent.on` check | `surface.disabled` + `border.subtle` | Checkbox itself never spins; the owning row/dialog shows pending text/spinner |
| Toggle | Track `border.control`/`surface.subtle`, thumb `surface.raised` | border accent | Ring on track + 1 px inner | Thumb scale 0.94 | On: `accent.rest` track + `text.on-accent` thumb (white in light, ink in dark; ≥6.7:1); off: `border.control` track + `surface.raised` thumb | Track `surface.disabled`, thumb `text.disabled` | Inline spinner beside row label |
| Menu item | Transparent | `surface.hover` | `surface.hover` + inset 2 px accent ring | `surface.pressed` | Checked/radio: checkmark accent + text primary | `text.disabled`, reason in tooltip | n/a |
| Link/text button | Accent text (or primary for neutral text button), no underline at rest | Underline accent / `surface.hover` | Focus ring | `accent.pressed` | — | `text.disabled` | Spinner + label |
| Graph | Chart bg, grid, trace | Crosshair + tooltip | 2 px accent inset ring around graph; arrow keys move sample | — | — | n/a | Skeleton only on first load; stale data marked in status line |
| Scrollbar thumb | `scroll.thumb` | `scroll.thumb-hover`, width 10 | 2 px accent ring around thumb | `accent.pressed` | — | Track/thumb hidden only when no overflow | n/a |
| Toast | `surface.raised`, border, elevation.2 | Pauses auto-dismiss timer | Focus ring on action/close | Action pressed | — | n/a | Progress variant: 4 px bar + live text (not used for dump; dump is modal) |

Target sizes: all interactive targets ≥24×24 (WCAG 2.2 AA 2.5.8); icon buttons 32×32; nav 220×36; rows full-width × 28/32; checkbox/toggle hit areas 32+; adjacent command buttons 4 px apart but each 32 high (target size exception for inline/spacing: 4 px gap, 32 px target ≥24 so no issue). Focus ring is never clipped by parent containers; scroll containers reserve 2 px padding around focusable rows/cells or draw the ring inset.

### 7.4 Keyboard map

| Shortcut | Scope | Action |
| --- | --- | --- |
| `Ctrl+Shift+Esc` | OS | Launch/focus Task Manager RS (registered shell/OS behavior; **[Unverified implementation]**) |
| `Alt+N` | Global | Run new task |
| `Alt+E` | Processes/Details | End task (opens confirm) |
| `Alt+V` | Processes/Details | Toggle Efficiency mode |
| `Alt+M` | Users | Manage user accounts |
| `Alt+O` | Services | Open Services |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Global | Next / previous page (wraps; skips nothing) |
| `Ctrl+1` … `Ctrl+8` | Global | Jump to Processes … Settings in nav order |
| `Ctrl+F` / `Ctrl+E` | Global | Focus search and select existing query |
| `Esc` (search) | Search | Clear query if non-empty; else blur to previous control |
| `Down` (search) | Search | Move focus to first visible row, keeping query |
| `F5` | Global | Refresh now (one snapshot; stays paused if paused) |
| `Delete` | Processes/Details/App history/Users child | End task/process (confirm); App history: no delete per row (ignored) |
| `Ctrl+C` | Tables | Copy selected rows as TSV |
| `Ctrl+A` | Details table / text fields | Select all visible filtered rows / all text |
| `Ctrl+I` | Processes/Details/Users/Startup/Services/App history | Toggle details pane |
| `Alt+Enter` | Tables | Properties (if available; disabled reason otherwise) |
| `Alt+Down` | Header / combo | Open header menu / combo dropdown |
| `Up/Down/Home/End/PageUp/PageDown` | Tables/nav | Move current row/nav item; keep selection semantics (single-select moves selection; Details moves current cell/row without clearing existing multi-selection unless Shift) |
| `Shift+Up/Down` | Details | Extend selection |
| `Ctrl+Space` | Details | Toggle current row selection |
| `Left/Right` | Process tree | Collapse/move to parent; expand/move to first child |
| `*` / `-` (numpad or Shift+8) | Process tree | Expand all / collapse all siblings |
| `Space` | Rows/buttons/checkboxes | Toggles focused checkbox/checkable item or activates the focused button; `Enter` performs the row's default action (open details pane) |
| `Enter` | Row | Open details pane where supported (Processes, Details, Users, Startup apps, Services, App history); tree expansion uses Right/Left, double-click, or the chevron button |
| `Shift+F10` / Menu key | Global | Context menu for focused row/header/trigger |
| `Alt` (tap/release) | Global | Show access-key underlines |
| `Alt+F4` | Global | Close window (if dump write in progress, block with status message) |
| `F6` / `Shift+F6` | Global | Cycle focus regions: titlebar search → nav → page header/command bar → table → details pane → status line (when it has controls) → back |
| `Tab` / `Shift+Tab` | Within region | Move through focusable controls; table is a single tab stop with roving focus inside |

Text inputs and open overlays never steal bare character keys. Single-key shortcuts (tree `*`/`-`) are limited to the table when no text field has focus and no modal/menu is open, and every action also has a menu/command-bar equivalent.

### 7.5 Focus order and focus management

1. **Title bar:** search field, then custom-drawn Minimize / Maximize-Restore / Close buttons (32×32, tooltips with shortcuts; system menu still reachable via `Alt+Space`, close via `Alt+F4`). App icon and title are not tab stops. **[Proposed for custom titlebar]**
2. **Nav pane:** hamburger (when compact/collapsible) → current nav item → Settings. Nav items use roving focus; Up/Down moves focus and selection together (WinUI NavigationView behavior), and the page updates immediately.
3. **Page header:** enabled command buttons left→right (including overflow; disabled buttons are skipped in Tab order, stay exposed to UIA, and show their reason on pointer hover/focus via HelpText) → details pane toggle if separate → any meta-strip action (Delete usage history, Show all processes link).
4. **Table:** header row (single tab stop; Left/Right between headers; Enter sorts; Alt+Down opens menu) → rows (single tab stop; arrows move current row and single-select selection; when nothing is selected, the first visible row receives focus and selection; Details moves a current row without clearing multi-selection unless Shift is held) → horizontal scrollbar when overflow (focusable; Left/Right scrolls; Shift+Wheel also works).
5. **Details pane (docked, open):** close button → primary action → secondary actions → overflow → scrollable content controls (Copy path, etc.). Opening via Ctrl+I moves focus to close; closing returns focus to the selected row. The non-modal pane follows the table in Tab order and is skipped when closed.
6. **Status line:** not in Tab order while it is read-only (StatusBar, polite live region). When paused/stale and the "Refresh now" button is present, that button is a tab stop after the table/pane, before wrapping to the title bar.
7. **Dialogs:** initial focus per dialog (Run new task → Open input; confirmations → Cancel; Create dump warning → Cancel; wait chain chain state → first tree item; Set affinity → "Select all" then first core checkbox; Send message → Title); Tab/Shift+Tab trapped; Esc = Cancel/Close; on close focus returns to the exact invoking control/row (if the row is gone, the next visible row).
8. **Menus/flyouts:** focus enters the first enabled item (or the checked item for radio menus); arrows/Home/End/type-ahead; Right/Left submenus; Esc closes to the trigger; Tab closes the menu and returns focus to the trigger.
9. **Overlay nav/sheet (<1120 nav / <1440 details):** modal focus trap; Esc/outside click closes; focus returns to the hamburger/row.
10. **Toasts:** not in Tab order; they are polite live regions. Every toast action (Undo, Copy) also exists on the original surface (toggle again to undo; Copy button in the dump dialog), so toast actions are pointer conveniences and never the only keyboard path.

### 7.6 UI Automation (UIA) contract

Because the UI is Direct2D-drawn, all controls must be exposed through UI Automation providers (or equivalent accessible layer); no accessibility can be inferred from pixels. **[Proposed contract; implementation approach to verify]**

| Element | UIA ControlType / patterns | Name / Value / HelpText |
| --- | --- | --- |
| Window | Window; Transform (resize/move as supported) | Name "Task Manager RS" |
| Nav item | `ControlType.ListItem`, SelectionItem + Invoke; `AutomationId="NavProcesses"` …; Name "Processes"; `AcceleratorKey="Ctrl+1"` | Selected state; position in set; compact tooltip = Name |
| Hamburger | Button, ExpandCollapse | Name "Navigation" / "Collapse navigation"; state expanded/collapsed |
| Search | Edit, Value, Text | Name "Search <current tab>"; HelpText placeholder; Value = query; `HasKeyboardFocus` |
| Command button | Button, Invoke, Toggle (for toggles) | Name = visible label; AcceleratorKey (Alt+N etc.); HelpText = disabled reason; ToggleState for toggles |
| Overflow menu button | Button, ExpandCollapse, Invoke | Name "More options" |
| Menu | Menu, MenuItem (Invoke/ExpandCollapse for submenus, Toggle for checkable) | Name = label; AcceleratorKey = shortcut; HelpText = disabled reason |
| Table | DataGrid (or Table) with Grid pattern; headers `HeaderItem` with Invoke; rows `DataItem` with SelectionItem (multi-select via SelectionItem AddToSelection/RemoveFromSelection); cells `Custom`/`Text` with GridItem | Row Name = primary identity + key values (e.g., "Brave Browser (15), 8.7% CPU, 978.2 MB memory"); Cell Name = column label + value; `ItemStatus` = "Suspended, Efficiency mode"; `ColumnHeader` Name = label + aggregate; `IsOffscreen`; virtualized items via `VirtualizedItem` pattern where supported |
| Tree rows (Processes/Users) | TreeItem, ExpandCollapse, SelectionItem, Invoke | Name = label + count; Level = depth; ExpandCollapseState; child count; `ItemStatus` = status text |
| Group header | TreeItem or Button, ExpandCollapse | Name "Apps, 12 processes"; not selectable as process |
| Details pane | Pane (complementary); close Button; headings Text; values Text; sparklines Image | Name "Details for <object>"; sparkline Name "CPU usage over the last 60 seconds, currently 8.7 percent" |
| Performance graph | Image with Value/HelpText, focusable | Name "CPU utilization over the last 60 seconds"; HelpText current stats summary; keyboard sample readout updates `Value`/HelpText and is announced politely |
| Status line | StatusBar; LiveSetting = Polite on a dedicated child Text for announcements | Freshness/cadence text; selection summary; do not mark the ticking "Updated 0.4 s ago" as live |
| Tabs/Toggle | Button + Toggle; CheckBox + Toggle | Name, ToggleState; HelpText description |
| ComboBox | ComboBox, ExpandCollapse, Selection, Value | Name = label; items ListItem; selected item Name |
| Dialog | Window (ControlType.Window) / Pane; IsModal = true; focus trapped | Name = dialog title; `HelpText` summary; child controls normal; `AutomationId` stable per dialog |
| Banner/error | Text/Group with LiveSetting = Assertive for errors (only when newly appearing), Polite for info/success; buttons normal | Full error text + recovery action names |
| Toast | Group/Pane, LiveSetting = Polite; not focusable unless action exists | Text + action button names |
| Tooltip | ToolTip; IsHelpText = true | Text; not focusable |
| Icons | Image with Name when informative (status, app identity); decorative icons `IsControlElement=false` / no name | Status icon Name "Efficiency mode" / "Suspended" |

Stable `AutomationId`s are required for CI UIA tests: `Nav<Page>`, `SearchBox`, `CmdRunNewTask`, `CmdEndTask`, `CmdEfficiencyMode`, `CmdDetailsPane`, `CmdOverflow`, `Table<Page>`, `Col<Name>`, `StatusLine`, `Dialog<Name>`, `DialogPrimary`, `DialogCancel`, etc. UIA announcements: use polite live region for "Ended X", "Updates paused", "Search: N matches"; assertive only for new error banners and UAC decline. Never announce each tick.

### 7.7 Reduced motion, high contrast, text scaling, and input

- **Reduced motion:** read the Windows animation setting at startup and on change (`SPI_GETCLIENTAREAANIMATION` / system animation setting **[Unverified API]**); when off, all durations become 0 ms, skeleton pulse stops (static bars), spinners become static progress text/ring, graph data still updates (data is not motion), and scrollbars/menus appear directly. Functionality and information are identical.
- **High contrast:** theme detection at startup and on change; all colors resolve to system colors; borders 2 px on floating surfaces; no Mica; heat hatches; chart patterns; focus rings visible on all fills; icons never colored-only. Test all four built-in contrast themes.
- **Text scaling:** scale type ramp + minimum row/control heights; allow wrapping in Settings descriptions, dialogs, details pane, empty states; table cells ellipsize and tooltip; at 200% text, rows grow to fit (28→~40 DIPs) and tables scroll; no clipping of essential labels. **[Proposed; API to verify]**
- **Input:** mouse, keyboard, and touch (if present) all reach every action; pointer targets ≥24×24; double-click is only a shortcut (single-click + Enter/chevron equivalents exist); no task-required action is drag-only — column resize is an optional layout convenience with keyboard chooser/reorder alternatives, scrollbars work with wheel/keyboard, tree toggles work with Right/Left/Enter, and Set affinity uses checkboxes.

---

## 8. Desktop-only note, resizing, and high DPI

### 8.1 Desktop-only statement

This product is a native Windows desktop application; **no mobile viewport, touch-first layout, or web responsive breakpoint is required**. The supported display is a Windows 11 desktop with a 1920×1080 primary monitor; the supported window range covers full-screen/maximized 1920×1080 down to 1024×720 at 100% scaling, plus 150% and 200% display scaling on 1920×1080 (effective logical 1280×720 and 960×540 DIPs). The layout is still adaptive within that desktop range — it reflows, compacts the nav, freezes identity columns, and scrolls internal panes rather than shrinking text or hiding essential status.

### 8.2 Logical layout and breakpoints (window width in DIPs)

| Window width (DIPs) | Typical case | Nav | Content width | Table behavior | Performance | Details pane |
| --- | --- | --- | --- | --- | --- | --- |
| ≥1716 | 1920×1080 @100% (expanded nav) | Expanded 236 (or user-collapsed 56) | 1684 | Table 1652; Processes extended defaults auto-reveal (GPU engine, Power trend, NPU if present); Name 860 without NPU / 788 with NPU | Resource list 232 + graph/stats; stats 4 columns | Docked 320 (window ≥1440) |
| 1440–1715 | 1920×1080 @100% with pane open (1364 content) / 2560×1440 @150% (1707 DIPs) | Expanded 236 | 1204–1479 | Core default columns; Name 632+; extended auto-reveal turns off below content 1480 | Resource list 232; stats 3–4 cols | Docked 320 |
| 1120–1439 | 1280×720 @150% (1280 DIPs) | Expanded 236 (or compact 56) | 884–1203 | Core columns fit at 1280 (table 1012, Name 440); at 1120 table 852, Name 280; Details scrolls horizontally | Resource list 232 (200 below 1280 window); stats 3 cols at ≥600 pane | Overlay sheet (window <1440) |
| 960–1119 | 1024×720 @100% (1024 DIPs), 1920×1080 @200% (960 DIPs) | **Compact rail 56** always; hamburger opens 236 overlay | 904–1063 | 1024: table 936, Name 364; 960: table 872, Name 300; core columns fit; Details scrolls horizontally with frozen Name | Resource list 200; stats 2–3 cols; pane scrolls | Overlay sheet 320 (or W−56) |
| <960 DIPs | Not supported as a layout floor | — | — | Minimum window track size prevents this at 100% (1024×720) and DPI-scaled minimum at 200% equals 1920×1080 physical (960×540 DIPs) | — | — |

**Minimum window size:** express minimum track size in DIPs as 960×540 (covers 1920×1080 @200% in physical pixels); at 100% the documented minimum is 1024×720. At 150%, 960×540 DIPs = 1440×810 physical, which fits a 1920×1080 display. **[Assumption/open question:** if the requirement means a 1024×720 *physical* window at 150% DPI (683×480 DIPs), the 6-column table cannot remain legible without a further collapsed "minimal" mode; this draft treats 1024×720 as the 100%-scale window minimum and 1920×1080@150/200% as the high-DPI cases. Flag for product confirmation.**]**

### 8.3 Resizing behavior by height

| Window height (DIPs) | Rows visible in Processes (title 44 + header 56 + table header 48 + status 24 = 172 fixed) | Behavior |
| --- | --- | --- |
| 1080 | 32 rows (last partial) | Full layout; Performance graph up to 320 |
| 720 | 19 rows | Full layout; Performance graph ~200–220 + 3 stat columns; Settings scrolls; details pane scrolls |
| 540 (1920×1080 @200%) | 13 rows | Compact nav; Performance graph 160 + 2-column stats + scroll; Settings scrolls; dialogs max height 444 with body scroll; meta strips stay 32 |

Resizing: layout recomputes immediately on `WM_SIZE` (no transition); column widths keep user-set widths, Name flex absorbs/sheds space down to min 220 then horizontal scroll engages; table scroll position anchors to the top visible row (or selected row if visible); details pane docked width stays 320. While dragging the window edge, do not run expensive re-enumeration per frame; relayout cached snapshot and resume cadence on settle **[Proposed]**.

### 8.4 High-DPI implementation contract (150% / 200%)

- **Awareness:** Per-Monitor V2 DPI awareness via manifest / `SetProcessDpiAwarenessContext(DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2)`; handle `WM_DPICHANGED` by resizing to the suggested rect, updating DPI-dependent resources, and recreating D2D/DirectWrite device-dependent resources (render targets, bitmap icons, stroke caches). **[Unverified implementation detail]**
- **Coordinates:** all layout, hit-testing, typography, radii, shadows, and icon sizes are in DIPs. Direct2D render targets use 96 DPI with DIP coordinates, or explicitly scale by `dpi/96`; do not mix physical pixels into layout math. At 150%, 1 DIP = 1.5 physical px; at 200%, 2 px.
- **Text:** DirectWrite font sizes in DIPs; optical size axis enabled; layout widths/heights in DIPs; text metrics re-measured at DPI; no bitmap text scaling. At 150%/200% text remains vector-crisp; line heights scale exactly (14/20 DIP → 21/30 px at 150%, 28/40 px at 200%).
- **Hairlines and snapping:** hairlines/dividers use exactly 1 physical pixel (`1.0 / scale` DIP), aligned to physical pixel centers so they stay crisp. Control, focus, and dialog borders use `max(1, round(1 DIP × scale))` physical pixels: 1 px at 100%, 2 px at 150%, 2 px at 200%. Snap all rectangle edges to the physical pixel grid; verify at 150% that no border looks blurry.
- **Icons and bitmaps:** shell/app icons requested at 16×scale / 20×scale physical pixels (e.g., 24 px at 150%, 32 px at 200%) from the system image list or shell; multi-size app icon assets; no upscaled 16 px bitmaps. Vector glyph icons remain vector. Re-fetch on `WM_DPICHANGED`.
- **Charts:** axis positions and 1 px grid lines snapped to physical pixels; 1.5 DIP trace stroke scales to 2.25 px at 150% / 3 px at 200%; sample dot scales; labels remain DIP text. At 200% on 1920×1080 the Performance graph is ~720×160 DIPs (1440×320 px) and still readable.
- **Hit-testing:** compare pointer coordinates converted to DIPs (or layout bounds scaled consistently); hit targets stay ≥24 DIPs (48 physical px at 200%). Do not use physical-pixel constants (e.g., 32 px) in layout.
- **RDP/CI:** RDP session must be a real desktop session with the target DPI (100/150/200) and 1920×1080 physical resolution; verify actual `GetDpiForWindow` = 96/144/192 and log it in the artifact manifest. At 200% the window is effectively 960×540 DIPs, exercising the compact rail and 2-column Performance stats.
- **Multi-monitor:** not a primary target, but Per-Monitor V2 means dragging to a monitor with a different DPI reflows via `WM_DPICHANGED` without restart; test only if a second monitor is available on the runner. **[Unverified in this plan]**

---

## 9. Review checklist and CI screenshot evidence plan

### 9.1 Review checklist (oil-ui-pro workspace review + accessibility + parity)

**Direction and visual system**

- [ ] "Quiet instrument" is visible on first paint: table/trace is protagonist; no KPI card grid, gradients, glass, decorative hero, or generic AI-dashboard patterns.
- [ ] One accent family, one neutral family, one semantic family; heat/chart colors resolve from tokens; no hardcoded colors outside the token table.
- [ ] Chrome/canvas separation reads in both themes; light is warm porcelain, dark is graphite; no pure black/white surfaces except raised light surfaces and text.
- [ ] App icon, Fluent icons, shell icons, and user avatars are consistent, crisp at 100/150/200%, and never emoji or letter tiles for processes.
- [ ] No duplicate borders/rules; spacing groups before lines; shadows only on floating surfaces; radii concentric.

**Shell, navigation, and information architecture**

- [ ] All eight destinations present in order, Settings pinned bottom; expanded/compact states, overlay nav <1120, current indicator, tooltips.
- [ ] Search is centered, visible at all widths, with clear button, per-tab placeholder, match badge, no-results empty state, Esc/Down behavior.
- [ ] Page header + command bar + overflow match the per-tab catalog; disabled reasons exist; toggles show on/off; pending width is stable.
- [ ] Status line shows cadence, freshness, paused/stale, selection; pauses are unmistakable; live-region behavior does not spam.
- [ ] Tab switches preserve scroll, selection by identity, query, sort, columns, expansion.

**Tables, trees, and data display**

- [ ] Numeric columns right-aligned, tabular numerals, one decimal conventions consistent, units de-emphasized but readable, aggregates are system totals and unaffected by search.
- [ ] Heat ramp 5 steps passes text contrast (primary ≥7:1, secondary ≥4.5:1), heat is off in HC with hatch, numbers always present.
- [ ] Process tree indentation 16 px/level, guides, chevrons 24×24 hit, keyboard Left/Right, expansion persists, search preserves ancestors, collapse/selection behavior correct.
- [ ] Sort caret vs focus ring distinct; sorted column stays visible; stable tie-break; default sort per tab documented.
- [ ] Column resize handles, auto-fit, min/max, reset; column chooser (flyout ≤12, Details dialog with search/groups/reorder), Name locked; Services fixed; persistence.
- [ ] Frozen Name on horizontal overflow; scrollbar thumb 3:1+ and visible at rest; long values ellipsize with tooltip/full details; no clipped header labels without tooltip.
- [ ] Row heights 28/32, headers 48/36, no zebra, no row-height jump; Details multi-select + partial failure; Users aggregate + restricted state; Services fixed columns + state actions; Startup impact bars + text; App history meta/Store-only strip.

**States and flows**

- [ ] Every tab has first-load skeleton (150 ms delay, no flash), error panel with Retry, search no-results, true empty where applicable, paused, access-restricted, and pending/success/failure operation states.
- [ ] Run new task validation, UAC checkbox, pending, decline, failure; End task single/multi/tree confirms, pending, success, failure, partial failure retry; Create dump warning/progress/success/failure; Wait chain normal/chain/loading/error/end; Set affinity validation; Send message validation; Sign off/Disconnect/Stop critical/Delete history/Reset settings confirms.
- [ ] Details pane docked/overlay, selection updates, object-ended state, focus return, sparklines, actions.
- [ ] Context menus complete, grouped, keyboard accessible, disabled reasons, destructive items separated.
- [ ] Live tick has zero layout shift; paused shows frozen timestamp; stale state appears after 3 missed ticks; refresh now works while paused.
- [ ] Theme switch (light↔dark, contrast theme) applies live with no restart/flash; DPI change reflows and stays crisp.

**Accessibility (WCAG 2.2 AA + Windows)**

- [ ] Text contrast ≥4.5:1 (verified token pairs; recheck placeholders on field fills, disabled-adjacent text, chart labels).
- [ ] Non-text contrast ≥3:1 for focus rings, control boundaries, icons, scrollbar thumbs, chart series, selection indicators; `border.strong` not used as the sole control boundary.
- [ ] Focus visible on every interactive element in all themes, never clipped or obscured (2.4.11), 2 px ring + inner gap; focus order logical; dialogs trap/return focus; no keyboard traps.
- [ ] Full keyboard path for locate → inspect → act → result → next on every tab; shortcuts documented in menus/tooltips; bare keys don't fire in inputs/overlays.
- [ ] UIA names/roles/values/states for nav, search, commands, tables, headers, tree, graphs, dialogs, status line, toasts; live regions only for meaningful events; virtualized rows exposed.
- [ ] Non-color-only status everywhere (icons + text/tooltips, impact bars, service state, session state, heat numbers/hatch, chart patterns/labels).
- [ ] High contrast tested in all four built-in themes + one custom; 2 px borders on floating surfaces; no hardcoded colors.
- [ ] Target size ≥24×24 (2.5.8); pointer targets 32+ for icon buttons; double-click/drag never the only path (2.5.7 dragging alternatives for column reorder; resize is optional layout, chooser reorder keyboard-accessible).
- [ ] Text scaling 100–200% does not clip labels/actions; dialogs scroll; tables grow rows; reduced motion removes all non-data motion.
- [ ] Consistency (3.2.6): same help/access patterns (shortcuts, tooltips, "Restart as administrator") across tabs; redundant entry avoided (UAC decline keeps input).

**Motion and performance**

- [ ] Press feedback immediate; state changes ≤200 ms; exits shorter than enters; no layout shift from live updates; no count-up/flash.
- [ ] Reduced motion = 0 ms transitions, static skeleton, no spinner rotation, data still updates.
- [ ] Animations interruptible; rapid tab switching / repeated dialogs end in the correct final state; focus/selection/scroll preserved.
- [ ] No animation runs when idle except live trace/data and loading pulse; no background CPU burn from decorative motion.

**Parity and evidence**

- [ ] Every tab, command, context item, dialog, and setting in Section 4 exists and behaves per target Windows 11 build; deviations are only those in 1.3 and documented.
- [ ] All CI artifacts come from the RDP runner, never local; manifest records build SHA, OS build, DPI, logical size, theme, HC theme, fixture id, state; baselines reviewed by an independent reviewer (oil-ui-pro workspace review).
- [ ] Screenshot review at 100% actual size, not just thumbnails; no text overlap/clipping; no placeholder "lorem" data in product; fixture data only in test builds.

### 9.2 CI screenshot evidence plan (RDP runner only)

**Runner contract**

- Windows 11 VM on the 22H2+ baseline pinned per release train (record exact build; e.g., 22621/26100 **[Proposed]**), English (United States), 1920×1080 physical display, 32-bit color, desktop session reached over RDP (not a headless virtual display without DWM composition), DWM composition on, no custom third-party theme, Segoe UI Variable installed. RDP session uses a real user profile with deterministic settings and the `--visual-fixture` test data provider (test builds only; disabled in release) so names, values, heat steps, and counts are repeatable. **[Proposed]**
- DPI runs: 100% (96 DPI, 1920×1080 DIPs), 150% (144 DPI, 1280×720 DIPs), 200% (192 DPI, 960×540 DIPs). Set via RDP client display scaling or VM display settings; the runner logs actual `GetDpiForWindow` and logical client size and fails if they do not match (e.g., 96/144/192). Exact RDP `desktopscalefactor` mechanism is **[Unverified]** and must be validated when the runner is built.
- Capture: runner-side screenshot service captures the full 1920×1080 physical frame (or exact client region recorded in manifest) after waiting for transitions to settle (≥250 ms) and for fixture ticks to reach the labeled sample; static states pause updates. Artifacts are uploaded from the runner; **no local machine builds, runs, or captures product screenshots**.
- Fixture scenarios: `default` (representative healthy load: apps, background processes, Windows processes, heat steps 0–4, leaf + pause icons, one suspended+efficiency row, one long name, one long publisher, services running/stopped/starting, startup entries enabled/disabled/high/medium/low/none/not measured, multiple users one disconnected, app history with values, CPU/GPU/disk/network/NPU resources present; separate `no-gpu`/`no-npu` hardware variants for optional columns). Fixture names are realistic and stable; no "foo/bar" placeholders. Live sanity capture (no fixture) is taken once per run for Processes and Performance and is excluded from pixel-diff baselines (volatile values masked).

**Artifact naming**

`artifacts/ui/<run-id>/<dpi>/<theme>/<tab>/<state>.png` plus `artifacts/ui/<run-id>/manifest.json`, `uia/<dpi>/<theme>/<tab>/<state>.json`, and optional short screen recordings for motion/reduced-motion checks (`.mp4`, runner-side). Example: `artifacts/ui/2026-12-28-01/dpi150/dark/processes/default.png`.

**Coverage matrix**

| Tier | Dimensions | Shots | Purpose |
| --- | --- | --- | --- |
| A — every PR | 100% DPI, light + dark, all 8 tabs, `default` | 16 | Baseline visual regression + parity sanity |
| A — every PR | 150% DPI, light + dark, all 8 tabs, `default` | 16 | High-DPI reflow, crispness, compact/expanded behavior at 1280×720 DIPs |
| A — every PR | 100% DPI, dark + light, key states: Processes search active, search no-results, process tree expanded, paused, details pane docked, column chooser (Processes flyout + Details dialog), context menu open, error banner (End task denied), empty state (Startup apps none), Run new task dialog (validation + UAC declined), End task confirm, Create dump success, Wait chain chain, Set affinity, Send message, Settings reset confirm | ~18 states × 2 themes = 36 (both themes captured for every state) | States, dialogs, overlays, focus/selection |
| A — every PR | High contrast: Aquatic and Night sky, 100% DPI, Processes/Performance/Settings/Details | 2 × 4 = 8 | System colors, hatch, chart patterns, focus |
| A — every PR | 200% DPI, light + dark, Processes/Performance/Settings/Details | 8 | 960×540 DIPs floor, 2-col stats, scrollbars |
| A — every PR | 100% DPI, 1024×720 window, light + dark, Processes/Performance/Details/Services | 8 | Minimum 100% window |
| B — nightly / release | 100% + 150%, light + dark, all dialogs and every context menu; Users expanded/restricted; Services stop confirm; App history Store-only strip + delete confirm; Startup apps pending/undo; Details multi-select + partial failure; Performance CPU/GPU/NPU variants; column chooser all tabs; text scale 150%/200%; custom contrast theme; non-default system accent; motion captures (normal vs reduced motion) | ~60–80 | Full state × theme × DPI coverage |
| B — release only | Independent reviewer pass using workspace-review checklist on Tier A artifacts; UIA tree snapshots + keyboard walk logs | — | Sign-off evidence |

Total Tier A ≈ 92 PNGs per run; acceptable for a nightly/PR UI job if parallelized by DPI/theme. Tier B is scheduled, not required on every PR. All screenshots include both themes per the brief; high-contrast and 200% are additional accessibility evidence.

**Automated checks on runner artifacts**

1. **Visual diff:** compare against approved baselines per `(dpi, theme, tab, state, fixture)`; thresholds: ≤0.1% changed pixels outside masked volatile regions (clock/freshness text masked); static fixture text regions should match exactly. Exact numeric thresholds are tuned by engineering during runner bring-up; any diff requires reviewer approval. Baseline updates only via reviewed PR from runner artifacts.
2. **Token/contrast audit:** script computes WCAG contrast for every `(text token, surface token)` pair in the theme tables and fails if <4.5 (text) or <3 (non-text); also samples rendered pixels for heat steps/chart lines against chart bg (≥3:1) and focus ring (≥3:1 adjacent).
3. **Layout invariants from UIA/rendered bounds:** no control clipped outside window; no text overlap (bounding boxes of sibling text); at 960×540 DIPs no horizontal page scroll (only internal table scroll), command bar overflow works, search visible; focus ring bounding box fully inside window; dialogs fit and footer buttons visible.
4. **UIA snapshot assertions:** required AutomationIds exist with expected ControlType, Name, patterns; table row count/columns match fixture; selected row state; status line live region; disabled reasons present as HelpText.
5. **Keyboard walk trace:** scripted key sequence per tab (locate → open details → act → confirm/cancel → next) logs focused AutomationId and selection; asserts focus returns correctly after dialog/menu/pane close.
6. **Reduced motion / theme / DPI switch:** runner captures before/after screenshots and asserts state preservation (scroll/selection/tab) and immediate token/DPI change; motion recordings reviewed for no blocked input (visual only; actual frame timing measured only if instrumented).
7. **No local evidence:** CI fails if artifact paths or build logs indicate a non-runner host; only runner artifacts are accepted into `artifacts/ui/`.

**What this task did not do**

- Did not run any local build, test, cargo, lint, or executable. Did not capture product screenshots. Did not verify UIA, Direct2D/DirectWrite behavior, UAC handoff, or RDP DPI mechanics. The reference audit is limited to the single 974×875 PNG. All product claims await runner evidence.

---

## 10. Open questions and unverified parity items

1. **Screenshot coverage:** only Processes/dark is observable. Light theme, all other tabs, hover/selection/focus, dialogs, empty/loading/error, and UIA must be verified against the target Windows 11 22H2+ build; tab details in Section 4 are based on public docs and known behavior, not direct screenshots.
2. **Parity target build:** Windows Task Manager details vary across 22H2/23H2/24H2+ (e.g., Users command bar, Services paused behavior, App history columns, Settings "Minimize on use", exact labels like "Create memory dump file" vs "Create dump file"). Pick the target build and confirm each label/menu item before implementation freeze. **[Unverified]**
3. **Row density:** brief said ~25 px; measured PNG is 28 px. Spec uses 28 px. Confirm if a compact 24 px mode is desired; not included to preserve legibility.
4. **1024×720 at 150% DPI:** interpreted as 100%-scale minimum plus 1920×1080@150/200% high-DPI cases (logical 1280×720 / 960×540). If 1024×720 physical at 150% (683×480 DIPs) is required, a further collapsed layout is needed; flag for product.
5. **System accent API and contrast guard:** exact Windows 11 API to read accent and preferred text-on-accent, and whether heat/selection should always follow it or use teal fallback, to be confirmed by engineering; baseline tokens above are verified for contrast.
6. **Mica:** optional DWM backdrop behind chrome with custom Direct2D is **[Unverified]**; solid tokens are the required fallback and CI baseline. Recommendation: ship solid tokens first, add Mica only if it does not complicate contrast/theme switching.
7. **Text scaling API:** Windows "Text size" integration in a custom Direct2D app is **[Unverified]**; implement and test 100–200% if the OS setting can be read reliably.
8. **Dump cancellation:** whether the Windows dump-write API exposes a safe cancel path is **[Unverified]**; the dialog omits Cancel during write unless a real cancel is implemented.
9. **RDP DPI mechanism:** how the runner sets 150%/200% scaling in an RDP session must be validated; manifest must log actual DPI.
10. **Shortcut registration:** `Ctrl+Shift+Esc` launch/focus behavior for a standalone app (shell hotkey) is **[Unverified]**; it may remain OS-owned. Do not break the OS shortcut.
11. **"Hide when minimized" / "Minimize on use" semantics:** exact Windows behavior (taskbar/tray/restore) needs verification; helper copy above is the intended meaning.
12. **Performance resource list thumbnails, GPU engine sub-charts, NPU fields, Users ID/Session/Client columns, Services critical flags:** specifics to confirm against target build and available hardware; layout rules above already reserve space and define non-color-only fallbacks.

---

## 11. References

**oil-ui-pro (authority for this draft)**

- `C:\Users\faizz\.agents\skills\oil-ui-pro\references\direction-workspace.md` — workspace skeleton, data/list rules, self-check.
- `...\references\light-path.md` — six-line direction, implement/verify/review/delivery.
- `...\references\workspace-review.md`, `workspace-interaction.md`, `interaction-and-state.md`, `layout-and-viewport.md`, `layout-surfaces.md`, `motion.md`, `visual-language.md`, `visual-polish.md` — supporting rules applied above.

**Fluent 2 design system (Microsoft)**

- Layout (spacing ramp, grid): https://fluent2.microsoft.design/layout/
- Typography (type ramp, Segoe UI Variable): https://fluent2.microsoft.design/typography/
- Color (neutral/shared/brand, interaction states, contrast): https://fluent2.microsoft.design/color/
- Elevation (shadow ramp, Windows strokes): https://fluent2.microsoft.design/elevation
- Motion (duration/easing, accessible motion): https://fluent2.microsoft.design/motion/
- Design tokens: https://fluent2.microsoft.design/design-tokens/
- Accessibility: https://fluent2.microsoft.design/accessibility/
- Content design: https://fluent2.microsoft.design/content-design/

**Microsoft Learn — Windows app design and controls**

- Design guidelines overview: https://learn.microsoft.com/en-us/windows/apps/design/guidelines-overview
- Windows 11 design principles: https://learn.microsoft.com/en-us/windows/apps/design/design-principles
- Typography in Windows (Segoe UI Variable, type ramp, minimum 12/14 sizes): https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/typography
- Color in Windows: https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/color
- Mica material: https://learn.microsoft.com/en-us/windows/apps/design/style/mica
- Content layout and spacing: https://learn.microsoft.com/en-us/windows/apps/design/basics/content-basics
- NavigationView (adaptive pane behavior): https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/navigationview
- Collections and lists: https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/lists
- Display tabular data in a WinUI app (column alignment, sorting, selection, DataGrid caveats): https://learn.microsoft.com/en-us/windows/apps/get-started/line-of-business/display-tabular-data
- Design for productivity in WinUI LOB apps (theme resources, control sizing, Mica/Acrylic, accessibility): https://learn.microsoft.com/en-us/windows/apps/get-started/line-of-business/design-for-lob
- Contrast themes (system color mapping, 2 px floating borders, HC rules): https://learn.microsoft.com/en-us/windows/apps/design/accessibility/high-contrast-themes
- Accessible text requirements (contrast ratios, text roles): https://learn.microsoft.com/en-us/windows/apps/design/accessibility/accessible-text-requirements
- Accessibility testing: https://learn.microsoft.com/en-us/windows/apps/design/accessibility/accessibility-testing
- Develop accessible Windows apps: https://learn.microsoft.com/en-us/windows/apps/develop/accessibility

**Standards and Task Manager parity sources**

- WCAG 2.2 (W3C): https://www.w3.org/TR/WCAG22/
- Windows Task Manager overview (Microsoft Learn troubleshooting): https://learn.microsoft.com/en-us/troubleshoot/windows-server/support-tools/support-tools-task-manager
- Configure startup applications in Windows (impact thresholds): https://support.microsoft.com/en-us/windows/experience/startup-boot/configure-startup-applications-in-windows
- Windows Insider Webcast, Windows 11 Task Manager (left nav, command bar, accent heatmap, dark mode, leaf/pause icons): https://www.youtube.com/watch?v=vU1gZgbUwa8
- Windows Central, What's new with Task Manager on Windows 11 2022 Update: https://www.windowscentral.com/whats-new-task-manager-windows-11-version-22h2
- Winaero, Customize Windows 11 Task Manager columns and settings: https://winaero.com/customize-windows-11-task-manager-columns-and-settings/
- Thurrott, Task Manager (24H2): https://www.thurrott.com/books/windows-11-field-guide/312232/task-manager-24h2
- gHacks, New Task Manager in Windows 11: https://www.ghacks.net/2022/01/21/windows-11-has-a-new-task-manager-with-a-fluent-design-heres-how-you-can-try-it-in-the-insider-program/

---

*End of draft — implement with tokens and flows above; capture evidence only from the RDP runner; update this document when parity labels are confirmed against the target Windows 11 build.*
