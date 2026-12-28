# 01 — Research Synthesis: Task Manager RS

Status: research complete for planning (2026-12-28). Full evidence, per-claim labels (`[D]` documented, `[C]` community-observed, `[M]` measured, `[P]` proposed), and source URLs live in the appendix:

- `research/01-windows-apis.md` — Windows platform/API contract (sections 0–9, 100+ Microsoft/W3C/Rust sources)
- `research/02-competitors.md` — Windows Task Manager baseline + 8 competing monitors (94 sources)
- `research/03-rust-ci.md` — Rust crates, self-hosted RDP CI, public-repo security, packaging, benchmarks (134 sources)
- `research/04-ui-ux.md` — oil-ui-pro design draft, measured reference audit, all 8 screens, dialogs, UIA, screenshot matrix

Method: official vendor documentation first (Microsoft Learn, Microsoft Support, Rust docs, W3C WCAG 2.2, GitHub Docs, WiX), competitor official docs/repos for feature comparison, community sources only labelled `[C]` and never used as the sole basis for a destructive or privileged behavior. Local evidence is read-only; no local build/test/package was run.

---

## 1. Direct read-only checks on the baseline machine (`[M]`)

Performed 2026-12-28 ~16:54 local time, read-only PowerShell/CIM/PDH queries plus the already-open Windows Task Manager screenshot. No files changed on the system.

| Check | Result |
| --- | --- |
| OS | Microsoft Windows 11 Home Single Language, 10.0.26100 (24H2), x64, en-US |
| Built-in Task Manager | `taskmgr.exe` 10.0.26100.7462 (elevated/protected; external automation blocked by UIPI — confirms our app must stay `asInvoker` and use its own helper) |
| CPU / logical CPUs | AMD Ryzen 5 7530U with Radeon Graphics, 6 cores / 12 logical |
| Memory | 13.84 GB total, 3.29 GB free at sample |
| Processes / threads / handles | 306 / 3,736 / 119,159 |
| Services | 289 total (132 running, 157 stopped) |
| Startup items | 12 (9router, OneDrive, LenovoVantage, Steam, launcher, Chrome auto-launch, Discord, MiniMax agent, WorkBuddy, Tailscale, SecurityHealth, RtkAudUService) |
| Sessions | 2 |
| TCP | 39 established / 25 listening |
| PDH live sample | `\Processor(_Total)\% Processor Time` = **26.1059453311429 %** (12/28/2026 16:54:17) |
| Disk C: | 474.7 GB total, 80.5 GB free |
| Top memory processes | TiWorker 1,098.2 MB; SearchIndexer 641.1 MB; opencode-cli 472.2 MB; claude 448.8 MB; MsMpEng 422 MB; brave 375.4 MB |
| Screenshot | `assets/audit/taskmgr-processes-cropped.png` (974×875, dark theme, Processes tab; SHA-256 `CC2D2EFA…5D8C4A`) |

Limits of the direct check: only the Processes tab (dark, cropped) could be captured because the built-in Task Manager runs elevated and blocks synthetic input; all other tabs/dialogs/light theme/high-contrast/DPI states are **not yet observed** and are tracked as open verification items in `docs/06-REVIEW.md` and `docs/03-UI-UX-SPEC.md`. Mobile viewport is N/A: the product is a Windows desktop app by locked decision; desktop screenshots at 100/150/200% DPI are the evidence contract.

---

## 2. Platform and API research (`research/01-windows-apis.md`)

Key official sources: Microsoft Learn for `NtQuerySystemInformation`, `GetProcessTimes`, `GetProcessMemoryInfo`, `QueryWorkingSetEx`, `GetProcessIoCounters`, PDH/PDH counter paths, ETW `Microsoft-Windows-Kernel-Network`, SCM (`EnumServicesStatusEx`, `QueryServiceConfig`, `ControlService`), WTS session APIs, `StartupApproved` (community-observed), `ShellExecuteEx`, `CreateProcess`, `MiniDumpWriteDump`, `GetThreadWaitChain`, `SetProcessInformation` (power throttling), Direct2D/DirectWrite, DWM attributes, UI Automation, and WCAG 2.2.

### 2.1 Data-source contract (what is real vs fallback)

| Domain | Contract | Honest fallback / gap |
| --- | --- | --- |
| Process snapshot | `NtQuerySystemInformation(SystemProcessInformation)` dynamically loaded from `ntdll.dll`; identity = **(PID, creation time)**, never PID alone | Toolhelp + per-process Win32 queries |
| CPU % | Δ(user + kernel) / ΔQPC / logical CPUs; system total from `GetSystemTimes` / PDH | Protected processes show `—` |
| Memory | Active private working set (Win11 22H2+ Sep 2023 update; `QueryWorkingSetEx` fallback), working set, commit; system from `GlobalMemoryStatusEx`/`GetPerformanceInfo` | Available fields only |
| Per-process "disk" | `GetProcessIoCounters` = **all I/O, not disk-only** → UI label **`Disk & I/O`** (Processes) / `I/O` (Details) + tooltip | System disk from PDH `\PhysicalDisk(*)\% Idle Time` (100 − idle), not `% Disk Time` |
| Per-process network | ETW `Microsoft-Windows-Kernel-Network` needs admin/Performance Log Users or elevated helper | Without elevation: connection counts from `GetTcpTable2`/`GetUdpTable`, byte columns `—`; never fake zero |
| GPU / NPU | PDH `\GPU Engine(*)\Utilization Percentage` = **busiest engine**, not average; GPU Adapter Memory; DXGI/DXCore adapter info; NPU feature-detected | Missing counter = `—` (unknown), hide rail item if absent |
| Services | SCM `EnumServicesStatusEx(SC_ENUM_PROCESS_INFO, SERVICE_WIN32, SERVICE_STATE_ALL)`, `QueryServiceConfigW`, `QueryServiceStatusEx` | Restart = Stop → poll STOPPED → Start; Pause/Continue only when `dwControlsAccepted` allows; protected services cannot be stopped |
| Startup apps | Run/RunOnce (HKCU/HKLM incl. WOW64), Startup folders, packaged startup tasks = Windows Settings list | Scheduled tasks are **not** mixed in. Toggle via `StartupApproved` (community-observed binary 02/06 enabled, 03 disabled); packaged task toggle has no public API → deep-link to Settings. Impact has no public API → `Not measured` unless optional own observer labelled estimated (High >1 s CPU or >3 MB disk; Medium 300 ms–1 s or 292 KB–3 MB; Low <300 ms & <292 KB) |
| Users/sessions | WTS enumerate/query; `WTSDisconnectSession`, `WTSLogoffSession`, `WTSSendMessageW` | No simple documented "Switch user" call → omit/fake-free; other-user process detail needs Administrators |
| App history | SRUM/SRUDB.dat is undocumented; **do not parse it** | Own hourly JSON store from first run, keyed app identity + user SID, labelled "since first run"; Delete usage history |
| Power usage/trend | No documented public API | Internal qualitative estimate from CPU+GPU+disk over ~2 min, labelled estimate; hide on desktops/no battery |

### 2.2 Actions and safety semantics

- **End task**: check `IsProcessCritical`; graceful `WM_CLOSE` to top-level windows bounded ~5 s (UIPI blocks higher-integrity windows → helper), then force-terminate with explicit confirm; tree descendants by (ParentProcessId, CreationDate); never PID-only.
- **Restart**: no single API; resolve image/command line, launch replacement first (standard `CreateProcessW` or `ShellExecuteExW` runas; packaged via `IApplicationActivationManager`), verify alive, then close old; warn that working directory/command line are non-authoritative.
- **Run new task**: `CreateProcessW` with explicit non-NULL `lpApplicationName`, `bInheritHandles=FALSE`, `CREATE_UNICODE_ENVIRONMENT`; admin via `ShellExecuteExW` runas (COM STA); never log or persist command lines.
- **Efficiency mode**: EcoQoS via `SetProcessInformation(ProcessPowerThrottling)` — `EXECUTION_SPEED` on; off resets StateMask=0; not suspend.
- **Dump**: `MiniDumpWriteDump` on worker thread; needs `PROCESS_QUERY_INFORMATION`+`VM_READ` (+ `DUP_HANDLE`, `THREAD_ALL_ACCESS`); no documented cancel → progress is honest and non-cancellable; protected processes denied.
- **Wait chain**: `GetThreadWaitChain` needs `SE_DEBUG_NAME`; max 16 nodes; suspended processes cannot be analyzed; cycle = deadlock.
- **Helper**: main UI never enables `SeDebugPrivilege`; one-shot helper preferred, persistent helper only for continuous privileged ETW. Hardened pipe: explicit DACL (SYSTEM/Admins/user), `PIPE_REJECT_REMOTE_CLIENTS`, `FILE_FLAG_FIRST_PIPE_INSTANCE`, `GetNamedPipeClientProcessId` + image/session, `ImpersonateNamedPipeClient` check, 128-bit nonce, closed allowlist, no arbitrary exec/registry, idle exit.
- **UI stack**: Win32 + `windows-rs` + Direct2D/DirectWrite; DWM dark titlebar attribute **20** (19 does not exist; 38 = backdrop), Per-Monitor V2 manifest + `WM_DPICHANGED`; native EDIT for text/IME; full server-side UIA providers for custom controls; WCAG 2.2 AA including pause/stop (2.2.2), focus not obscured (2.4.11), dragging (2.5.7), target size (2.5.8), error prevention (3.3.4), status messages (4.1.3).

### 2.3 Gaps that will be documented, not faked

Startup impact values, SRUM-backed App history, exact per-process disk/network bytes without elevation, exact Power usage buckets, NPU on unsupported hardware, "Switch user", and Ctrl+Shift+Esc replacement. Each has a labelled fallback or is omitted with an explanation in-app/README.

---

## 3. Competitor and baseline research (`research/02-competitors.md`)

- **Windows 11 Task Manager (10.0.26100.7462)**: 8 tabs, command bar, Efficiency mode = low base priority + EcoQoS, startup impact thresholds, user-mode live kernel dump, wait-chain analysis; shortcuts Alt+N/E/V, Ctrl+F, Delete, Ctrl+Tab.
- **Sysinternals Process Explorer**: deep inspection (handles, DLLs, stacks) and kernel driver; adopt depth-on-demand ideas, avoid kernel drivers/plugins and GPL-incompatible copy.
- **System Informer**: MIT since 2022-06-14; kernel driver `KSystemInformer.sys`; adopt grouping/service detail ideas, avoid driver dependency and plugin surface.
- **htop / btop / GNOME System Monitor / Mission Center**: keyboard-first navigation, pause/follow, clear graceful-vs-force wording, grouped services, per-core graphs.
- **macOS Activity Monitor**: memory pressure, diagnostics, Dock graphs; adopt clear memory summary, avoid copying macOS chrome.
- **P0 parity checklist**: every tab, default columns, key actions, confirmations, settings, shortcuts and honest degraded states listed in appendix §1.10; 15 UX opportunities (e.g. explicit data-source tooltips, accessible pause badge) folded into `docs/03-UI-UX-SPEC.md`.
- **Clean-room**: no copied assets/code/strings; Windows Task Manager is not open source; competitor UIs used only for feature/UX comparison. System Informer MIT notice is kept only as reference; no code copied.

---

## 4. Rust, CI, and packaging research (`research/03-rust-ci.md`)

Pinned stack (verified 2026-12-28): Rust **1.101.0**; `windows` **0.101.0**; `serde` 1.0.230 / `serde_json` 1.0.157; `thiserror` 2.0.27; `tracing` 0.1.45 / `tracing-subscriber` 0.3.24; `embed-resource` 3.0.12; dev `uiautomation` 0.26.0, `criterion` 0.8.2; `cargo-nextest` 0.9.154; `cargo-deny` 0.22.3. No `accesskit` (duplicates `windows` 0.62), no async runtime/service. Rendering starts with `ID2D1HwndRenderTarget`, with a DXGI swap-chain spike if needed.

CI on the **single self-hosted Windows RDP runner** (user-locked): labels `[self-hosted, windows, x64, taskmgr-rdp]`, interactive desktop logon via `run.cmd` (Session 0 cannot do UIA/screenshots), environment `rdp-runner` required reviewer = maintainer, repo-level **"Require approval for all external contributors"** (mandatory because a fork can strip a workflow-level gate), branch protection, CODEOWNERS on `.github/**`, `scripts/ci/**`, `installer/**`. Workflow pins: `actions/checkout` v7.0.1 SHA `3d3c42e5…`, `Swatinem/rust-cache` v2.9.3 SHA `d1527c8f…`, `actions/upload-artifact` v7.0.2 SHA `cf430e03…`, `taiki-e/install-action` v2.91.11 (SHA to pin at T0). Global concurrency group, `cancel-in-progress: false`.

Accepted tradeoff: research recommends two-tier (GitHub-hosted for untrusted builds + RDP for UI) but the user locked all jobs to the RDP runner; the plan mitigates with repo-level approval, diff audit, dedicated runner, and serialized jobs. Runner OS baseline is 24H2 build 26100+ (25H2/26H2 preferred; 22H2 is EOL though still the product's minimum support target).

Packaging: **WiX Toolset 7.0.1** (OSMF EULA — legal review flag) + .NET SDK 8, portable ZIP, SHA-256 checksums, optional Authenticode (SHA-256 + RFC 3161 timestamp / Azure Artifact Signing) only if user supplies certificate; unsigned release notes state SmartScreen warning. Performance budgets: startup < 500 ms to first frame, idle working set ≤ 80 MB, idle CPU ≤ 1% at Normal refresh, handles ≤ 2,000 (targets; first CI run establishes baseline).

---

## 5. UI/UX research (`research/04-ui-ux.md`, condensed contract in `docs/03-UI-UX-SPEC.md`)

- Direction: **Quiet instrument** — warm porcelain/graphite neutrals + signal-teal fallback accent (`#0B666B` light / `#63C7C9` dark); Windows system accent used only when contrast passes, else teal. No blue `#005FB8`, no summary tiles.
- Measured reference: 974×875 crop; titlebar ~42 px, centered search ~326×32, sidebar 236 px, active nav 230×36, row pitch **28 px** (25 rows visible), canvas `#191919`, two-line aggregate table header (~50 px) with system totals, heat cells `#202429`/`#2A333D`, leaf/pause status glyphs, weak tree indent, low-contrast scrollbar.
- Layout contract: titlebar 44, page header 56, table header 48 (Processes aggregate) / 36, rows 28 dense / 32 icon / 40 Users, status line 24; sidebar 236 expanded / 56 compact rail below 1120 DIP; details pane 320 docked ≥1440 else overlay; min window 960×540 DIP; breakpoints ≥1716 / 1440–1715 / 1120–1439 / 960–1119.
- Full specs for all 8 screens, dialogs, keyboard map, UIA AutomationIds, light/dark/high-contrast tokens, motion (≤200 ms; reduced motion = 0 ms), cadence (0.5 s / 1 s / 4 s / paused; F5 single refresh stays paused; stale after >3× interval), and screenshot matrix (Tier A ~92 PNGs per PR, Tier B ~60–80 nightly/release) are in `docs/03-UI-UX-SPEC.md` and `research/04-ui-ux.md`.
- oil-ui-pro final authority: this direction and token set are the accepted UI baseline; any later UI skill output must conform or request an explicit direction change.

---

## 6. Research decisions carried into the plan

1. Honesty over fake parity for undocumented data (startup impact, SRUM history, per-process network/disk, power buckets).
2. Startup tab matches Windows Settings sources only; scheduled tasks excluded.
3. App history = own hourly JSON file, no SQLite, no SRUDB parsing.
4. Helper is allowlisted, hardened, one-shot preferred; no kernel drivers, no service.
5. All tests/builds/CI run only on the RDP runner; zero local verification.
6. Single runner accepted tradeoff with repo-level approval gate and serialized concurrency.
7. Desktop-only UI; mobile viewport explicitly N/A, DPI matrix instead.
8. Money path N/A; red-first safety tests R1–R15 cover irreversible/privileged paths.

Open verification items (runner spikes or documented API checks before code): exact Win11 label differences across 22H2/24H2/25H2, NPU/GPU availability flags, system accent API behavior, text-scaling API, RDP DPI mechanism, Mica optional, Ctrl+Shift+Esc ownership, hide/minimize semantics, dump cancellation, UIA patterns for custom grid cells. See `docs/06-REVIEW.md`.
