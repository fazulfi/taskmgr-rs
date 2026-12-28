# 02 — Implementation Plan: Task Manager RS

Status: **plan only** (no application code yet). Audit: `docs/00-AUDIT.md`. Research: `docs/01-RESEARCH.md`. UI contract: `docs/03-UI-UX-SPEC.md`. Tests/CI: `docs/04-TEST-PLAN-CI.md`. Megaprompt: `docs/05-MEGAPROMPT.md`. Plan review: `docs/06-REVIEW.md`. Queue: `BUILD-QUEUE.md`.

## 1. Goal and non-goals

**Goal:** a standalone, native Rust Windows 11 Task Manager replacement with full parity across Processes, Performance, App history, Startup apps, Users, Details, Services, Settings, plus command-bar actions, dialogs, portable ZIP and MSI installer — built and verified only on a self-hosted Windows RDP CI runner.

**Non-goals for v1:**

- No mobile/web/Electron/WebView UI; desktop native only.
- No localization (English only; strings centralized).
- No telemetry, accounts, cloud sync, auto-update, tray icon, or plugin system.
- No replacing or patching protected Windows binaries (`taskmgr.exe`, winlogon hotkey handler, system DLLs).
- No SQL database or service; settings are a single versioned JSON file and app history is a bounded JSON file under `%LOCALAPPDATA%\TaskManagerRS`.
- No money/payment features; there is no money path and no money deadline (see §13).

## 2. Locked decisions (from user grilling rounds)

| # | Decision |
| --- | --- |
| D1 | Greenfield public repo `fazulfi/taskmgr-rs`, default branch `main`; plan/docs live in this repo |
| D2 | Product name **Task Manager RS**; optional documented Ctrl+Shift+Esc path only if safe/supported; never replace protected `taskmgr.exe` |
| D3 | Full Windows 11 Task Manager parity: 8 tabs + command bar actions |
| D4 | Native Win32 + `windows-rs` + Direct2D/DirectWrite; English UI; follows Windows light/dark; desktop only |
| D5 | Windows 11 22H2+ x64; baseline Windows 11 build 26100 (24H2), Task Manager 10.0.26100.7462 |
| D6 | Standard user by default; UAC elevation on demand |
| D7 | Zero local tests/builds/lint/packaging; GitHub Actions self-hosted Windows RDP runner only; interactive desktop session; labels `[self-hosted, windows, x64, taskmgr-rdp]` |
| D8 | Public repo: fork/external PRs require manual approval before runner; maintainer approves after diff audit |
| D9 | Distribution: portable ZIP + MSI; MIT license |
| D10 | Plan + megaprompt + build queue in this repo; no app code until queue starts |

## 3. Current condition and problems (with numbers)

The target repo had **0 application files, 0 tests, 0 workflows, 0 installers**. The live baseline machine measured **306 processes, 3,736 threads, 119,159 handles, 289 services (132 running / 157 stopped), 12 startup items, 2 user sessions, 39 established + 25 listening TCP sockets, 13.84 GB RAM with only 3.29 GB free, 6 cores / 12 logical CPUs, 1920x1080 screen**. Installed Task Manager showed **68.5 MB** working set in the captured Processes screenshot. Full measurements and commands are in `docs/00-AUDIT.md`.

Key problems to solve:

1. **Data scale and cadence:** render 300+ grouped rows, expand to thousands of threads/handles, refresh at High 0.5 s / Normal 1 s / Low 4 s / Paused without blocking the UI thread or allocating unbounded memory.
2. **Memory/CPU budget:** under memory pressure (3.29 GB free), target **≤ 80 MB** working set idle and **≤ 120 MB** with all tabs visited; idle CPU **≤ 1%** at Normal refresh (targets measured on the RDP runner; first benchmark establishes baseline).
3. **Privilege honesty:** standard-user token cannot read/kill everything; show real access-denied states, request elevation only for allowlisted actions, never crash or fake zeros.
4. **Destructive action safety:** End task/tree, restart, sign off/shutdown, dump, priority/affinity, startup registry writes, service control need confirmation, PID-reuse protection, and red-first tests (R1–R15).
5. **Parity breadth:** 8 screens + dialogs + accessibility + dark/light + DPI + installer; zero of this exists.
6. **CI dependency:** nothing can be compiled or verified until the RDP runner is online; the runner must be interactive (Session 0 service runner cannot do UIA/screenshots). This is the top schedule blocker.
7. **Self-hosted runner risk on a public repo:** fork PR code must never run without maintainer approval and environment gate.

## 4. Architecture

### 4.1 Cargo workspace

```
taskmgr-rs/
  Cargo.toml                      # workspace, resolver = "2", rust-version pinned
  crates/
    taskmgr-core/                 # pure Rust: models, aggregation, sorting, formatting,
                                  # policies (confirmation/protected targets), settings schema,
                                  # collector traits, severity thresholds
    taskmgr-win/                  # Win32/PDH/ETW/SCM/WTS/registry collectors (unsafe isolated here)
    taskmgr-ipc/                  # named-pipe protocol + auth + allowlisted request/response types
    taskmgr-ui/                   # Direct2D/DirectWrite widgets, layout, pages, UIA providers, theme
    taskmgr-app/                  # binary taskmgr-rs.exe: main loop, single instance, wiring, CLI
    taskmgr-elevated/             # binary taskmgr-rs-helper.exe: elevated allowlisted operations
    taskmgr-test-support/         # dev-only: fixture collector backend, test harness helpers
  scripts/ci/                     # PowerShell scripts run only on the runner (UI tests, packaging, smoke)
  installer/                      # WiX source for MSI
  docs/                           # this plan set
  .github/workflows/              # ci.yml, release.yml, benchmark.yml, runner-smoke.yml
```

Why separate crates: isolate `unsafe` Win32 code (`taskmgr-win`), make pure logic unit-testable without Win32 (`taskmgr-core`), keep IPC message validation shared and auditable (`taskmgr-ipc`), and keep UI rendering independent of data collection (`taskmgr-ui`). `taskmgr-elevated` is a separate small binary with `requireAdministrator` manifest; the main app stays `asInvoker`.

### 4.2 Dependency policy

Minimal, license-checked (MIT/Apache-2.0/BSD), `cargo deny` in CI. Expected set (final versions locked in `Cargo.lock` during T1, verified by research):

- `windows` **0.101** (windows-rs 0.101 generation, verified 2026-12-28; requires Rust ≥1.85) with only needed features: `Win32_Foundation`, `Win32_System_Threading`, `Win32_System_ProcessStatus`, `Win32_System_Diagnostics_ToolHelp`, `Win32_System_Performance`, `Win32_System_Services`, `Win32_System_RemoteDesktopServices`, `Win32_System_Registry`, `Win32_System_IO`, `Win32_System_Pipes`, `Win32_System_LibraryLoader`, `Win32_System_Memory`, `Win32_NetworkManagement_IpHelper`, `Win32_System_Com`, `Win32_UI_Shell`, `Win32_UI_WindowsAndMessaging`, `Win32_UI_Input_KeyboardAndMouse`, `Win32_UI_HiDpi`, `Win32_UI_Accessibility`, `Win32_Graphics_Direct2D`, `Win32_Graphics_Direct2D_Common`, `Win32_Graphics_DirectWrite`, `Win32_Graphics_Dwm`, `Win32_Graphics_Dxgi`, `Win32_Graphics_Gdi`, `Win32_Security`, `Win32_Storage_FileSystem`, `Win32_System_TaskScheduler` (if COM task scheduler used), etc. Trim features per crate to keep build time/size low; feature/API pairs are confirmed in CI (T1), not assumed.
- Toolchain: Rust **1.101.0** pinned in `rust-toolchain.toml`, target `x86_64-pc-windows-msvc`, MSVC Build Tools + Windows 11 SDK on the runner.
- `serde` 1.0.230 (+ `derive`) + `serde_json` 1.0.157 for settings and IPC (length-prefixed JSON); JSON chosen for debuggability/versioning.
- `thiserror` 2.0.27 for typed error enums; no `anyhow` in library crates.
- `tracing` 0.1.45 + `tracing-subscriber` 0.3.24 (with `env-filter`) for structured logs to rotating files; no telemetry. A custom rotating appender may replace `tracing-appender` if dependency review prefers.
- Build-only: `embed-resource` 3.0.12 for icon/manifest/`VERSIONINFO` (not `winres`, which is unmaintained).
- Dev-only: `uiautomation` 0.26.0 (matches `windows` 0.101) for UI tests; `criterion` 0.8.2 for pure-logic microbenchmarks; test fixtures crate. `accesskit_windows` 0.35.3 is not used because it still depends on `windows` 0.62 and would duplicate the stack.
- No async runtime and no Windows service in v1: dedicated collector threads + channels keep startup/memory predictable and avoid tokio/service bloat. A background collector service would be a separate future design.
- Windows-only `#[cfg(windows)]`; CI runner is Windows MSVC. Rendering starts with `ID2D1HwndRenderTarget`; DXGI swap-chain presentation is evaluated in the T1/T3 rendering spike only if frame pacing needs it.

### 4.3 Threading and data flow

```
[Collector threads] --snapshot(Arc<DataSnapshot>)--> [App state (UI thread)]
  process/cpu/mem/io/disk/net/gpu/services/startup/users/app-history       |
  cadence: High 0.5s / Normal 1s / Low 4s / Paused                         v
                                                                    [D2D render on WM_PAINT]
[Action worker thread] <--command-- [UI event] --> result/error --> posted message to UI
[Elevated helper process] <--named pipe (authenticated, allowlisted)--> privileged ops
```

- Each collector samples on its own cadence group; results are merged into an immutable `Arc<DataSnapshot>` published via `ArcSwap` (or `Mutex<Arc<...>>` with short lock) — UI never blocks on Win32.
- UI repaints at 30–60 Hz only when needed (dirty flag); graphs append samples on collector events; no continuous 60 Hz polling when idle/hidden/minimized (unless "Always on top" visible).
- First sample: show "Collecting first sample…" for ~1 s; CPU deltas need two samples.
- Action worker executes non-privileged actions and helper calls off the UI thread; posts completion via `PostMessage(WM_APP_ACTION_DONE)`; pending state shown on invoking control.
- Pause stops collector publication (graphs freeze, status bar shows Paused); resume forces fresh CPU delta baseline.

### 4.4 Data sources and privilege matrix

Final API choices and citations are in `docs/01-RESEARCH.md`; this table is the implementation contract. Anything requiring elevation shows `—` / banner with `Elevate` when running as standard user.

| Domain | Primary source (contract) | Cadence | Standard user? | Fallback / notes |
| --- | --- | --- | --- | --- |
| Process list (PID, PPID, name, threads, handles, session, create time, CPU time, I/O) | `NtQuerySystemInformation(SystemProcessInformation)` snapshot; open handles for detail queries | 1 s (0.5/4) | Mostly yes; protected processes limited | Fallback/detail via `CreateToolhelp32Snapshot`, `GetProcessTimes`, `GetProcessIoCounters`, `GetProcessMemoryInfo` |
| CPU % per process | Delta `KernelTime + UserTime` / wall delta / logical CPU count | 1 s | Yes | Use `GetSystemTimes` / PDH for system total |
| Memory per process | Working set + private working set (`GetProcessMemoryInfo`, `QueryWorkingSetEx` as needed); system memory `GlobalMemoryStatusEx` + `GetPerformanceInfo` | 1 s | Yes | Protected/system processes show available fields or `—` |
| Disk & I/O per process | `GetProcessIoCounters` read/write/other bytes delta (all I/O, **not disk-only**; column labelled `Disk & I/O` / `I/O` with tooltip); system disk PDH `\PhysicalDisk(*)\% Idle Time` (100 − idle) and `Disk Read/Write Bytes/sec` | 1 s | Yes | Disk capacity `GetDiskFreeSpaceExW`; no documented disk-only per-process API in v1 |
| System CPU / per-core | PDH `\Processor(*)\% Processor Time`, `\Processor(*)\% Idle Time` or `NtQuerySystemInformation(SystemProcessorPerformanceInformation)` | 1 s | Yes (PDH sample confirmed 26.1059% on audit machine) | Mini graphs per logical core |
| Network system | `GetIfTable2` / `GetAdaptersAddresses` + `GetIfEntry2` deltas; PDH network counters if useful | 1 s | Yes | Adapter metadata from IP Helper |
| Network per process | ETW `Microsoft-Windows-Kernel-Network` realtime session via elevated helper/Performance Log Users; fallback: connection count from `GetTcpTable2`/`GetUdpTable` only | 1 s | **Bytes require elevation** | If denied/unavailable: byte columns `—` + banner, connection count labelled; never fake zero |
| GPU | PDH `\GPU Engine(*)\Utilization Percentage` (busiest engine, not average), `\GPU Adapter Memory(*)\Dedicated/Shared Usage`; DXGI/DXCore adapter info; NPU only if feature-detected | 1 s | Usually yes | Missing counters = `—` (unknown, not 0); hide GPU/NPU rail item if absent |
| Power usage / trend | No documented public API; internal qualitative estimate from CPU + GPU + disk over ~2-minute window, clearly labelled "estimate" | 1 s | Yes | Hide/`Not available` when no battery or data missing; never claim exact Windows bucket parity |
| Services | SCM: `OpenSCManagerW`, `EnumServicesStatusExW(SC_ENUM_PROCESS_INFO, SERVICE_WIN32, SERVICE_STATE_ALL)`, `QueryServiceConfigW`, `QueryServiceStatusEx` | 2 s or manual | Enumerate mostly yes; modify needs elevation | Start/Stop/Restart via helper (restart = Stop → poll STOPPED → Start); Pause/Continue only if `dwControlsAccepted` allows; protected services cannot stop; PID blank when stopped |
| Startup apps | Registry Run/RunOnce (HKCU/HKLM incl. WOW64 views), Startup folders, packaged startup tasks (Settings list parity); **scheduled tasks are NOT mixed in** | On open + manual refresh | HKCU toggle yes; HKLM needs helper elevation | Toggle via `StartupApproved` binary (documented gap: community-observed 02/06 enabled, 03 disabled); packaged task toggle has no public API → deep-link to Settings > Apps > Startup; impact `Not measured` unless optional observer (label estimated) |
| Users/sessions | `WTSEnumerateSessionsW`, `WTSQuerySessionInformationW`, process session IDs; per-session aggregation | 1 s | Yes for basic; other-user process detail needs Administrators | Disconnect (`WTSDisconnectSession`), Sign off (`WTSLogoffSession`, confirm), Send message (`WTSSendMessageW`); **no fake Switch user** — omit or route through documented Windows UI |
| App history | Own hourly usage store from first run (CPU time, network when available, notifications if obtainable), keyed by app identity + user SID; SRUM/SRUDB.dat undocumented and **not parsed** | 1 s accumulate / on open | Yes | File `%LOCALAPPDATA%\TaskManagerRS\app-history.json`, retention documented ("since first run"), Delete usage history; unavailable columns hidden/`—` |
| Details extras | `OpenProcess` + `QueryFullProcessImageNameW`, `GetProcessTimes`, `GetPriorityClass`, `GetProcessAffinityMask`, `GetProcessHandleCount`, command line via PEB read (may need elevation), UAC virtualization via token/`ProcessInformation` | On open/selection + 1 s | Partial; many fields need elevation | Access denied shown per field; no crash |
| Properties | Version info (`GetFileVersionInfo`/`VerQueryValue`), Authenticode (`WinVerifyTrust`), file path/size, start time, owner SID (`OpenProcessToken`/`GetTokenInformation`) | On open | Mostly yes | Signature status text + icon |
| Wait chain | `GetThreadWaitChain` (WCT) | On dialog open/refresh | Depends | Explain chain; handle access denied |
| Dump | `MiniDumpWriteDump` (DbgHelp) on worker thread (needs `PROCESS_QUERY_INFORMATION`+`VM_READ`, plus `DUP_HANDLE`/`THREAD_ALL_ACCESS`) | On demand | Usually elevation for other processes | Helper performs dump; progress shown, **non-cancellable** (no documented cancel; UI says so); protected processes denied |
| Run new task | `CreateProcessW` directly (no shell) or `ShellExecuteExW` with `runas` verb when admin checkbox checked | On demand | Yes | Empty input disabled; exact Win32 errors; browse via `IFileOpenDialog` |

All collectors must be time-bounded (never block UI); failed/denied domains degrade independently.

### 4.5 UI implementation architecture

- Native window with DWM dark-mode title bar; `SetProcessDpiAwarenessContext(DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2)`; `WM_DPICHANGED` re-layout.
- Custom Direct2D/DirectWrite widgets for shell, tables (virtualized rows), sidebar/compact rail, command bar, Processes aggregate table header, Performance graphs, details pane, toasts, tooltips, context menus, dialogs. Native `Edit` controls for text input (title-bar search, Run new task, Properties copyable fields) to get IME/selection/accessibility right; native `IFileOpenDialog`/`IFileSaveDialog` for file pickers; OS-owned UAC prompt.
- Theme tokens resolved at startup and on `WM_SETTINGCHANGE` (`ImmersiveColorSet`, high contrast, animation setting); light/dark/high-contrast palettes from `docs/03-UI-UX-SPEC.md`.
- UIA: implement `IRawElementProviderSimple` / fragment providers for custom controls (sidebar items, buttons, table/grid cells, toggles, tabs, dialogs, graph summaries); expose Name/ControlType/HelpText/IsEnabled/IsSelected/ToggleState/Value/Invoke/SelectionItem/Grid patterns as applicable; live regions for toasts/status.
- Rendering: DirectWrite font fallback (Segoe UI Variable → Segoe UI → system), tabular numerals for metrics; vector glyphs (Segoe Fluent Icons via `IDWriteTextFormat` with icon font or our own path glyphs; verify licensing/availability on Win11 22H2+ in research 01). Graph draws 60 samples with 1 px stroke + 20% area fill.
- Window state (size/position, maximized) persisted in settings; multi-monitor clamp to work area.
- Single instance: named mutex + activation message; second launch focuses existing window and optionally navigates to requested page.

### 4.6 Elevation helper and security

- Main app manifest `asInvoker`; helper manifest `requireAdministrator`. Helper launched only on demand via `ShellExecuteExW(..., "runas", ...)` after our own pre-prompt explaining the action.
- Transport: named pipe with a per-launch random suffix, explicit DACL (SYSTEM + Administrators + current user), `PIPE_REJECT_REMOTE_CLIENTS`, `FILE_FLAG_FIRST_PIPE_INSTANCE`. Server verifies client via `GetNamedPipeClientProcessId` (PID/image/session), `ImpersonateNamedPipeClient` return check, token user SID + session ID + 128-bit handshake nonce; never trusts a PID sent in the message. Length-prefixed JSON with max size (64 KB), strict schema, version, request id, timeout.
- Allowlisted operations only: `TerminateProcess(pid, creation_time)`, `TerminateProcessTree(root pid, creation_time)`, `SetPriority(pid, creation_time, class)`, `SetAffinity(pid, creation_time, mask)`, `CreateDump(pid, creation_time, path)`, `ServiceControl(service_name, start|stop|restart)`, `SetStartupEnabled(entry_id, enabled)` (HKLM Run key only; HKCU done in-process; packaged startup tasks deep-link to Settings), `WtsLogoff(session_id)`, `WtsDisconnect(session_id)`. No arbitrary command execution, no shell, no generic registry/file write, no `CreateProcess` via helper (Run new task admin uses `ShellExecuteExW(runas)` directly from the app, OS UAC handles consent).
- Prefer one-shot helper for single actions; a persistent session helper is allowed only for continuous privileged ETW network collection and uses the same hardened pipe. Helper never enables `SeDebugPrivilege` in the main UI; never accepts PID-only destructive requests without creation-time match; re-validates target and returns structured error; exits after 60 s idle or when app disconnects; no persistent service, no scheduled task, no auto-start. UIPI blocks `WM_CLOSE` to higher-integrity windows, so graceful close of elevated targets goes through the helper.
- Logging: helper logs operation names/result codes (no command lines/secrets) to `%LOCALAPPDATA%\TaskManagerRS\logs\helper.log`; if helper runs as admin same user profile, path resolves consistently; avoid logging PII.
- IPC tests R5 red-first; fuzz/malformed message tests; helper security review by independent reviewer before merge.

### 4.7 Settings, storage, migration

- Files: `%LOCALAPPDATA%\TaskManagerRS\settings.json` (preferences) and `app-history.json` (own hourly usage store); no SQL database, no service.
- Schema: `{ "schemaVersion": 1, "general": {...}, "appearance": {...}, "data": {...}, "history": {...}, "startup": {...}, "window": {...} }`; serde with `#[serde(default)]` for forward/backward tolerance; unknown fields ignored (forward-compatible) and known defaults kept; document policy.
- App history: hourly buckets keyed by app identity + user SID, CPU time and network when available, retention documented (default keep until cleared; UI states "since first run"); Delete usage history clears file atomically; corrupt history → rename `.corrupt` and start empty (toast), never crash.
- Atomic write: serialize to temp file in same directory, `FlushFileBuffers`, `ReplaceFileW`/`MoveFileExW(MOVEFILE_REPLACE_EXISTING|MOVEFILE_WRITE_THROUGH)`; keep `.bak` of last good file; on read failure/corruption: try `.bak`, then defaults; one-time toast "Settings were reset".
- Migrations: `schemaVersion` match; v1 initial; future migrations are pure functions in `taskmgr-core` with unit tests (v1→v2 fixture). No migration from built-in Task Manager settings (not touched).
- Uninstall/portable: settings remain in `%LOCALAPPDATA%` on uninstall by default (documented; optional MSI property/checkbox to remove? v1 keep settings, README explains how to delete). MSI writes only its own Program Files files, Start Menu shortcut, uninstall registry entries; no system-wide settings file.
- Logs: `%LOCALAPPDATA%\TaskManagerRS\logs\app.log`, rotating max 5 files × 1 MB, no telemetry; "Copy diagnostics" includes app version, OS build, elevation state, last error code.

### 4.8 Packaging and distribution

- Portable ZIP: `taskmgr-rs.exe`, `taskmgr-rs-helper.exe`, `LICENSE`, `README.txt` (short usage + privacy note), no installer, run from any folder.
- MSI: **WiX Toolset 7.0.1** (current as of research date; `cargo-wix` not preferred) building x64 MSI, per-user scope where possible and per-machine only where required; installs to the chosen Program Files location; Start Menu shortcut; optional "Start with Windows" handled in-app (per-user Run key), not MSI; UpgradeCode stable; major upgrade replaces files; uninstall removes own files/shortcut/registry; preserves user settings.
- Optional Authenticode signing: if user supplies certificate via GitHub secrets, release workflow signs exe + MSI and timestamps; otherwise unsigned release notes state SmartScreen warning expected. No auto-update in v1.
- Ctrl+Shift+Esc: investigate only documented/safe options in T9. If Windows reserves the hotkey (likely; winlogon handles it) and no supported per-user API exists, do **not** hack registry/IFEO/protected files; Settings shows an honest note ("Windows manages Ctrl+Shift+Esc") and offers taskbar pin / Start shortcut instructions. Never replace `taskmgr.exe`.
- Release artifacts: MSI, ZIP, `SHA256SUMS.txt`; GitHub Release notes include measured performance baseline, known limitations (per-process network/elevation, GPU absent on VM), license.

## 5. Changes by area (implementation map)

| Area | Current | Change | Queue |
| --- | --- | --- | --- |
| Repo/CI foundation | README/LICENSE only | Workspace skeleton, `Cargo.toml`, `rust-toolchain.toml`, `deny.toml`, CI workflows, runner smoke, branch protection/env approval docs | T0, T1 |
| Core models/settings | None | Domain structs, snapshot merge, sorting/grouping, formatting, policies, settings v1 + atomic write + corruption fallback | T2 |
| Win32 collectors | None | Process/CPU/memory/IO, PDH system, disk, network, GPU, services, startup, users, app history, details fields; each with access-denied degradation | T2–T7 |
| App shell/UI | None | Window, D2D/DirectWrite renderer, theme tokens, sidebar, command bar, status bar, virtualized table, dialogs, toasts, UIA, keyboard, DPI, high contrast | T1, T3, T4, T8 |
| Processes tab | None | Aggregate table header (no summary tiles), grouping, title-bar search, columns, sorting, details pane, context menu, End task/Efficiency mode | T3 |
| Performance tab | None | Resource rail, 60s graphs, stats, per-core CPU grid, adapters/disks/GPU | T4 |
| Details + actions + helper | None | Flat table, column chooser, priority/affinity/UAC virtualization, dump, wait chain, properties, Run new task, elevation helper + red-first safety tests | T5 |
| Startup apps + Services | None | Multi-source startup enumeration/impact/toggle; SCM enumeration + start/stop/restart + Open Services/Go to details | T6 |
| Users + App history | None | WTS sessions/grouping/actions; app history data source + clear history + empty states | T7 |
| Settings + accessibility + polish | None | Settings pages, persistence, theme/accent, accessibility audit, focus/keyboard/UIA completion, visual polish from CI screenshots | T8 |
| Packaging/release | None | WiX MSI, portable ZIP, smoke install/uninstall, checksums, signing hook, Ctrl+Shift+Esc investigation, release workflow | T9, T10 |

## 6. Data model (core types, indicative)

```rust
pub struct ProcessSnapshot {
    pub pid: u32,
    pub parent_pid: u32,
    pub name: String,
    pub image_path: Option<String>,
    pub session_id: u32,
    pub create_time: u64,       // FILETIME ticks; identity key (pid, create_time)
    pub threads: u32,
    pub handles: u32,
    pub cpu_percent: f32,
    pub cpu_time_ticks: u64,
    pub working_set_bytes: u64,
    pub private_bytes: u64,
    pub disk_read_bps: f64,
    pub disk_write_bps: f64,
    pub network_send_bps: Option<f64>,
    pub network_recv_bps: Option<f64>,
    pub gpu_percent: Option<f32>,
    pub gpu_engine: Option<String>,
    pub power_usage: Option<PowerUsage>,
    pub status: ProcessStatus,
    pub user_name: Option<String>,
    pub description: Option<String>,
    pub publisher: Option<String>,
    pub priority: Option<PriorityClass>,
    pub affinity_mask: Option<u64>,
    pub uac_virtualization: Option<UacVirtualization>,
    pub access: FieldAccess,    // flags for denied fields
}

pub struct DataSnapshot {
    pub seq: u64,
    pub sampled_at: SystemTime,
    pub processes: Vec<ProcessSnapshot>,
    pub system: SystemSnapshot,     // cpu total/per-core, memory, disk, network, gpu
    pub services: Vec<ServiceSnapshot>,
    pub startup: Vec<StartupEntry>,
    pub sessions: Vec<UserSession>,
    pub app_history: Vec<AppHistoryRow>,
    pub history: HistoryBuffers,    // 60-sample ring buffers per metric
    pub privilege: PrivilegeState,
    pub degraded: Vec<DegradedDomain>, // e.g. NetworkPerProcessRequiresElevation
}
```

- Identity for processes and actions is **(pid, create_time)**, never PID alone.
- Groups are computed in `taskmgr-core` from a grouping strategy (app identity by image/package/app user model; research 02/01 defines exact rules matching reference behavior as closely as documented; fallback: image base name + publisher).
- All numeric formatting (bytes, rates, %, uptime, dates) lives in core with unit tests; tabular numerals in UI.

## 7. Security, privacy, and safety

- No network calls in the app; no telemetry; no crash upload. Logs local only, rotating, no command lines or user documents content.
- Helper attack surface minimized (allowlist, auth, size limits, no shell); security tests R5; independent review before enabling.
- Never kills own process, PID 0/4, System/Secure System/Memory Compression; critical processes list (smss, csrss, wininit, services, lsass, winlogon, dwm, explorer? Explorer can be restarted safely — treat as warning not hard block; document list in core policy with tests). Killing explorer is allowed with warning (like built-in); hard-block only truly fatal core processes. Tests cover policy.
- Confirmation dialogs default Cancel; destructive actions never bound to Enter default; keyboard `Delete` also opens confirmation.
- No privilege escalation by design: main app `asInvoker`; UAC only via OS consent; helper binary signed/installed alongside app and launched by full path from install dir (not PATH search).
- Public repo CI security as in `docs/04-TEST-PLAN-CI.md` §3.1.

## 8. Migration

- **Greenfield, no existing app/DB/users:** no data migration from a previous version; first run creates settings v1 with defaults.
- **Settings schema migration:** `schemaVersion` field; migration functions tested for future versions; corrupt file → `.bak` → defaults (R7).
- **Installer upgrade:** stable UpgradeCode; major upgrade removes old files, preserves `%LOCALAPPDATA%` settings/logs; portable↔MSI share the same settings path.
- **Registry footprint:** only per-user Run key if user enables "Start when I sign in"; only per-user StartupApproved values when toggling startup entries; MSI own uninstall keys/shortcut. No changes to built-in Task Manager settings/registration; no `taskmgr.exe` replacement.

## 9. UI and UX

Full binding contract in `docs/03-UI-UX-SPEC.md` (oil-ui-pro final authority): quiet native instrument direction, tokens, 8 screens, dialogs, keyboard, WCAG 2.2 AA/UIA, motion, high contrast, DPI, screenshot evidence matrix. Implementation notes:

- Build the shell + Processes tab first (T3) as the representative screen, validate with real CI screenshots at 1280x800, 1024x720 and 960x540 DIP-equivalent minimum, light+dark, 100%/150% DPI before rolling out other tabs (oil-ui-pro rollout rule). The full screenshot matrix (Tier A per PR ~92 PNGs, Tier B nightly/release) is in `docs/03-UI-UX-SPEC.md` §8.
- Reuse one virtualized table widget, one command bar, one dialog frame, one toast/tooltip/context-menu component across pages.
- Every screen has loading, empty, error/access-denied, paused, and dense-data states; tests/screenshots cover them.
- No mobile screenshots (N/A).

## 10. Test and CI

Full contract in `docs/04-TEST-PLAN-CI.md`: unit + integration + UI automation + visual screenshots + MSI smoke, all on RDP runner; red-first tests R1–R15 for irreversible/safety paths (money path N/A); environment approval gate for public repo; workflow YAML template; runner provisioning checklist; local verification boundary (zero local build/test).

## 11. Release order and milestones

| Milestone | Scope | Queue | Exit criteria (all on RDP runner) |
| --- | --- | --- | --- |
| **M0 Foundation** | T0 runner provisioning prep + T1 workspace/CI/hello window + T2 core/settings/process collector | T0, T1, T2 | Runner smoke passes; lint/test green; first real screenshot of app window; collector integration tests show real process count matching `Get-Process` on runner |
| **M1 Processes + Performance (alpha 0.1)** | T3 Processes tab; T4 Performance tab | T3, T4 | UI screenshots light/dark 100/150% for both tabs; 1 s refresh with 300+ processes; graphs/stats populated; performance baseline recorded |
| **M2 Details + actions + elevation** | T5 Details, Run new task, helper, R1–R6/R9/R10/R12 red-first green | T5 | Helper security tests green; confirmation/PID-reuse/protected guards green; screenshots of dialogs and states |
| **M3 Startup + Services + Users + App history** | T6, T7 | T6, T7 | Real enumeration counts on runner; enable/disable/start/stop tests (HKCU test key, harmless test service/process); access-denied states screenshots |
| **M4 Settings + accessibility + polish** | T8 | T8 | Keyboard-only traversal of all tabs/dialogs; UIA checks; high contrast + 200% DPI screenshots; oil-ui-pro reviewer approval |
| **M5 Packaging + beta 0.9** | T9 | T9 | MSI silent install/uninstall + portable ZIP smoke; checksums; Ctrl+Shift+Esc finding documented honestly; signing hook ready |
| **M6 v1.0 release** | T10 | T10 | Plan-vs-implementation review updated; full R1–R15 green; release workflow creates GitHub Release; short user report |

Dependencies are sequential except T6/T7 may run in parallel after T5 if runner concurrency allows (single runner serializes anyway). Release tags: `v0.1.0-alpha.1` after M1, `v0.9.0-beta.1` after M5, `v1.0.0` after M6.

## 12. Evidence plan

- Every queue row records: PR link, CI run URL, artifact links (test-results, ui-screenshots, windows-packages), red/green commit/run for safety tests, benchmark JSON for perf tasks.
- Reference evidence already in repo: `assets/audit/taskmgr-processes-cropped.png` + `docs/00-AUDIT.md` measurements.
- Research sources: `docs/01-RESEARCH.md` with URLs per claim; direct read-only checks listed there.
- Plan review: `docs/06-REVIEW.md` records cross-checks and corrections before saving.

## 13. Constraints, assumptions, risks, and safeguards

**Hard constraints:** zero local tests/builds; CI on RDP only; public repo approval gate; Windows 11 22H2+ x64; English/desktop-only; standard user + UAC on demand; no protected binary replacement; MIT license; no app code before queue execution.

**Money-path / money-deadline safeguards:** **N/A** — Task Manager RS has no payments, balances, billing, invoices, financial transactions, or money deadlines. The equivalent safeguards are the irreversible-action guards (confirmation, PID identity, protected-process blocklist, helper allowlist, red-first tests R1–R15) and release gates (environment approval, MSI smoke, checksum).

| Risk | Impact | Mitigation |
| --- | --- | --- |
| RDP runner not yet provisioned | Blocks all builds/tests/evidence | T0 checklist; write code/docs and open PRs; never fall back to local builds; user provides RDP access when ready |
| Runner as Windows service (Session 0) | UIA/screenshots fail | Run runner as interactive logon task in logged-in console session; runner-smoke checks session/desktop/screenshot |
| UAC secure desktop not automatable | Elevation integration flaky | Automated helper protocol/security tests + pre-prompt UI tests; real UAC smoke as documented manual/VM step; never disable UAC silently |
| Per-process network/GPU need elevation/GPU absent on VM | Missing columns/cards | Honest `—` + Elevate banner; hide unavailable GPU; integration tests skip-with-reason on VM; document limitation |
| App history data source undocumented/limited | Feature parity gap | SRUM undocumented/not parsed; own hourly store from first run clearly labelled; hide/fill `—` for unsupported columns; document in README |
| Startup impact metric unavailable | Column shows "Not measured" | No public API; optional own observer with documented thresholds (High >1s CPU or >3MB disk; Medium 300ms–1s or 292KB–3MB; Low <300ms & <292KB), label estimated; do not fabricate High/Medium/Low |
| Ctrl+Shift+Esc reserved by Windows | Cannot become default safely | T9 investigation; if unsupported, no hack; honest Settings note + shortcut/taskbar pin guidance; never replace taskmgr.exe |
| Custom D2D text input/IME/UIA complexity | Accessibility/input bugs | Hybrid: native Edit controls for text input; custom widgets with UIA providers; keyboard/UIA tests per screen; 200% DPI screenshots |
| Self-hosted runner compromise via fork PR | Supply-chain risk | `pull_request` only; environment required reviewer; maintainer diff audit before approval; runner group repo-only; no secrets in PR jobs; pin actions to SHAs |
| `NtQuerySystemInformation`/ETW/PDH behavior varies by Windows build | Data gaps/crashes | Documented APIs + fallbacks per matrix; degrade per field; integration tests on runner build 26100; error states not crashes |
| Scope too large for one pass | Unfinished features | Queue in small PRs with milestones; T6/T7 can split; no skipping safety tests; queue honest about splits |
| Unsigned installer SmartScreen | User friction | Optional Authenticode signing hook via secrets; release notes disclose unsigned status if no cert |

**Open decisions:** none remaining from grilling. Implementation-level choices (exact crate versions, WiX version, UIA crate) are resolved in T1 with research citations and recorded in `docs/06-REVIEW.md`.

## 14. Workflow mapping (Matt Pocock style + full swarm)

1. **Audit** (`docs/00-AUDIT.md`) — real baseline + reference screenshot, read-only.
2. **Research swarm** (`docs/01-RESEARCH.md`) — 4 parallel subagents: Windows APIs, competitors/standards, Rust/CI, UI/UX (oil-ui-pro).
3. **Grill** — 5 rounds AskUserQuestion (20 questions), decisions locked in README/§2.
4. **Plan + UI spec + test/CI + megaprompt** — synthesized in this repo.
5. **Plan audit** (`docs/06-REVIEW.md`) — cross-check against repo/data/decisions; fix before saving; push docs + queue.
6. **Build swarm** (`docs/05-MEGAPROMPT.md`, `BUILD-QUEUE.md`) — one task per PR, red-first safety tests, CI on RDP runner with maintainer approval, independent reviewer + oil-ui-pro UI reviewer, evidence per row, milestone releases.

## 15. Definition of done for the plan phase

- [x] Audit with real numbers and evidence screenshot.
- [x] Broad research with official docs, competitors, standards, direct read-only checks.
- [x] Target-system audit (greenfield; reference Task Manager + baseline machine; desktop screenshot; mobile N/A).
- [x] Multiple AskUserQuestion rounds until no decisions remain (5 rounds).
- [x] Complete plan covering problems, decisions, per-area changes, migration, UI, tests (red-first safety paths; money path N/A), release order, evidence, constraints, safeguards.
- [x] Plan audit against repo/data and corrections recorded (`docs/06-REVIEW.md`).
- [x] Plan + megaprompt + build queue saved in repo and pushed; build queue issue created.
