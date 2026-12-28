# 06 — Plan Audit & Review

Audit date: 2026-12-28. Scope: the complete planning package for **Task Manager RS** against the actual repository state, the real baseline machine data, and every locked user decision.

## 1. What exists right now (verified)

| Surface | State | Evidence |
| --- | --- | --- |
| GitHub repo `fazulfi/taskmgr-rs` (public, `main`) | README + LICENSE only; **zero application code, zero tests, zero CI workflows, zero installer** | GitHub commits `aa7c1ce` (README), `43e079f` (LICENSE) |
| Production data / database | **None** — product is a greenfield local desktop utility; no server, DB, job, or user flow exists | Locked decision 1 (greenfield) |
| Local workspace `rewrite-task manager/` | Plan docs + research appendix + one sanitized reference screenshot | file listing below |
| Real baseline machine | Windows 11 24H2 26100, 306 processes, 289 services, 12 startup items, PDH 26.1059% | `docs/00-AUDIT.md`, `docs/01-RESEARCH.md` §1 |
| Reference Task Manager UI | One real dark Processes screenshot, 974×875 | `assets/audit/taskmgr-processes-cropped.png` |

Because the repo is greenfield, "audit against existing code/DB" reduces to: (a) confirm no existing implementation is duplicated, (b) verify the plan only uses APIs/data sources that really exist, (c) verify all docs agree with each other and with the locked decisions. No duplicate code, schema, job, or UI is created.

## 2. Locked decisions → plan coverage

| # | Decision | Where honored | Status |
| --- | --- | --- | --- |
| 1 | Greenfield, public repo `fazulfi/taskmgr-rs`, `main` | README, all docs | ✅ |
| 2 | Standalone "Task Manager RS", optional documented Ctrl+Shift+Esc path, never replace `taskmgr.exe` | PLAN §4.8, T9, T10, R15 | ✅ |
| 3 | Full Windows 11 parity: 8 tabs + command bar | PLAN §1/§5, UI spec §5, T3–T8 | ✅ |
| 4 | Native Win32 + `windows-rs` + Direct2D/DirectWrite; desktop only; English UI; light/dark | PLAN §2/§4.5, UI spec, T1–T8 | ✅ |
| 5 | Windows 11 22H2+; baseline 24H2 26100 / Task Manager 10.0.26100.7462 | PLAN §2, RESEARCH §1, TEST §1 | ✅ (runner baseline 24H2+, 22H2 EOL flagged) |
| 6 | Standard user, UAC on demand | PLAN §4.6, R6, helper contract | ✅ |
| 7 | Zero local tests/builds/CI; RDP self-hosted runner only | TEST whole doc, BUILD-QUEUE header, megaprompt | ✅ |
| 8 | Public repo fork PRs need manual approval (maintainer approves after diff audit) | TEST §3.1, workflow env gate + repo setting, T0 | ✅ |
| 9 | Portable ZIP + MSI, MIT | PLAN §4.8, T9, README/LICENSE | ✅ |
| 10 | Plan + megaprompt + queue in new repo only | README, `docs/`, `BUILD-QUEUE.md` | ✅ |
| 11 | UI: oil-ui-pro final authority | UI spec, RESEARCH §5, T3/T8 review gates | ✅ |
| 12 | No mobile viewport | UI spec "desktop-only", TEST §4 mobile N/A | ✅ |

## 3. Contradictions found during plan audit and fixed

| # | Problem found | Fix applied |
| --- | --- | --- |
| A1 | `docs/03-UI-UX-SPEC.md` first draft used blue `#005FB8/#60CDFF`, sidebar 224, summary strip, 32 px header, Low 2 s, Ctrl+N, save-dialog dump, 2-column Settings — all contradicted measured reference + oil-ui-pro research | Rewrote `docs/03` to the Quiet instrument contract (teal fallback, 236 sidebar, no summary tiles, 48 aggregate header, 28 rows, Low 4 s, non-cancellable dump progress, single-column Settings max 760) |
| A2 | PLAN still said startup sources include **Task Scheduler**, and toggle HKLM/**scheduled task** via helper | Removed scheduled tasks from Startup tab (matches Windows Settings); toggle = StartupApproved (HKCU) / HKLM Run key helper / packaged task deep-link to Settings |
| A3 | PLAN implied startup impact from "documented source" | No public API; default `Not measured`; optional own observer labelled estimated with documented thresholds |
| A4 | PLAN app history was vague ("documented source if available") and risked SRUDB parsing | Own hourly JSON store from first run, keyed app identity + user SID, no SQLite, no SRUDB parsing, Delete usage history |
| A5 | PLAN listed per-process "Disk" via `GetProcessIoCounters` as disk-only; system disk used `% Disk Time` | Relabelled `Disk & I/O` / `I/O` with tooltip; system disk uses `% Idle Time` (100 − idle) |
| A6 | PLAN listed "Switch user" action | No simple documented WTS call; removed from UI command bar; only Sign off / Disconnect / Send message |
| A7 | PLAN said power usage without source | Added estimate row (CPU+GPU+disk, ~2 min), labelled estimate, hide on desktops/no battery |
| A8 | PLAN helper allowlist mentioned scheduled task and weak client verification | Allowlist HKLM Run key only; hardened pipe (DACL, `PIPE_REJECT_REMOTE_CLIENTS`, `FILE_FLAG_FIRST_PIPE_INSTANCE`, client PID/image/session, impersonation check, nonce, one-shot preferred) |
| A9 | PLAN dump said "progress/cancel" | No documented cancel; UI shows honest non-cancellable progress; R10 updated |
| A10 | TEST workflow template used `checkout@v4`, `dtolnay@stable`, `rust-cache@v2`, `upload-artifact@v4`, WiX v3/v4, 22H2 runner, `cancel-in-progress: true`, wrong approval setting name | Pinned Rust 1.101.0, checkout v7.0.1 SHA, rust-cache v2.9.3 SHA, upload-artifact v7.0.2 SHA, install-action v2.91.11, nextest 0.9.154, deny 0.22.3, WiX 7.0.1 + .NET SDK 8, 24H2+ runner, global concurrency `cancel-in-progress: false`, repo setting "Require approval for all external contributors" |
| A11 | BUILD-QUEUE T0/T6/T7 repeated outdated startup/users/app-history wording | Updated rows T0, T6, T7 and evidence paths |
| A12 | `docs/00-AUDIT.md` startup sources listed scheduled tasks; storage said "no database" | Aligned to Settings startup sources; storage now settings JSON + bounded app-history JSON, no SQL DB/service |
| A13 | README doc index lacked `docs/01-RESEARCH.md`, `docs/06-REVIEW.md`, `research/` appendix | Updated README (pushed with final docs) |

## 4. Consistency checks performed

- Terminology: cadence **High 0.5 s / Normal 1 s / Low 4 s / Paused** matches across 00, 02, 03, 04, queue.
- Sizes: sidebar 236 expanded / 56 rail, rows 28, details pane 320, min 960×540 DIP, Settings max 760, dialogs 420–640 — consistent across 03/04/queue.
- Test IDs: R1–R15 referenced consistently; money path explicitly **N/A** with R1–R15 as equivalent irreversible-path red-first tests.
- Runner labels: `[self-hosted, windows, x64, taskmgr-rdp]` and environment `rdp-runner` consistent everywhere.
- Artifact path: `artifacts/ui/<run-id>/<dpi>/<theme>/<tab>/<state>.png` + `manifest.json` + `uia/` consistent between 03 and 04.
- No SQLite/DB, no SRUDB parsing, no kernel driver, no service, no scheduled-task mixing, no `taskmgr.exe` replacement in the product plan/UI/queue.
- Zero local verification commands appear as allowed actions; megaprompt explicitly forbids them.

## 5. Open unverified items (must be resolved by CI spikes, not guessed)

1. Built-in Task Manager light theme, non-Processes tabs, dialogs, high-contrast and 150/200% layouts — only dark Processes tab was captured (elevation blocked further capture).
2. Exact label/column differences across Windows 11 22H2 / 24H2 / 25H2.
3. GPU/NPU availability flags and per-process GPU attribution on the RDP VM (may have no GPU — tests skip with reason).
4. System accent color API behavior (WinRT `UISettings`) and contrast gate on high-contrast.
5. Text scaling API and RDP DPI mechanism (CI runner may force 100% DPI; test via `SetProcessDpiAwarenessContext` + simulated `WM_DPICHANGED` where real DPI cannot be set).
6. Ctrl+Shift+Esc ownership — likely OS-reserved; T9 must confirm and otherwise show honest Settings note.
7. "Hide when minimized" / "Minimize on use" exact Task Manager semantics; "Show history for all processes" semantics.
8. Dump cancellation — no documented cancel; confirm progress UX on runner.
9. UIA patterns for custom grid cells (`GridItem`/`SelectionItem`/`Invoke`) against Windows 11 Narrator/Inspect.
10. WiX 7.0.1 OSMF EULA legal acceptance for distribution.
11. `taiki-e/install-action` SHA pin and actual `tool:` syntax at T0.
12. Smart App Control / Defender on runner may block unsigned test binaries — document VM snapshot workaround.
13. Real UAC secure-desktop automation reliability (fallback: helper protocol tests + documented manual pre-release check).

## 6. Accepted tradeoffs / limits

- Single RDP runner for all CI jobs (user-locked) instead of two-tier GitHub-hosted + RDP: serialized, single point of failure, untrusted PR code reaches the runner only after repo-level approval + diff audit. Mitigation: dedicated runner, no PR secrets, environment reviewer, snapshot/cleanup.
- No mobile viewport (desktop-only product); DPI matrix replaces it.
- Honest gaps vs built-in Task Manager: startup impact default Not measured, app history since first run, per-process network bytes require elevation, per-process Disk & I/O is all I/O, power usage is an estimate, no Switch user action, packaged startup toggle deep-links to Settings.
- No code signing certificate assumed; unsigned release notes state SmartScreen warning.
- No auto-update in v1.
- No SQLite/DB; JSON files only.
- Docs connector was unavailable in this environment (only markdown docs written via repo files).

## 7. Build queue mapping

`BUILD-QUEUE.md` has 11 PR-sized rows: T0 runner/repo gate (blocked on RDP provisioning), T1 workspace + CI baseline + hello window, T2 core models/settings/collectors, T3 Processes representative screen, T4 Performance, T5a Details/read-only, T5b destructive actions + helper (red-first R1–R6, R9, R10, R12), T6 Startup + Services, T7 Users + App history, T8 Settings/accessibility/polish, T9 packaging/beta, T10 v1.0 release audit. Each row has start conditions, evidence requirements, and a reviewer gate; T6/T7 may split if too large.

Queue issue opened: https://github.com/fazulfi/taskmgr-rs/issues/1 (mirrors `BUILD-QUEUE.md`); `docs/05-MEGAPROMPT.md` is the execution brief for the build swarm, constrained to the RDP runner only.

## 8. Evidence index

- Real baseline: `docs/00-AUDIT.md`, `assets/audit/taskmgr-processes-cropped.png`
- Research: `docs/01-RESEARCH.md` + `research/01..04`
- Plan: `docs/02-PLAN.md`
- UI contract: `docs/03-UI-UX-SPEC.md`
- CI/test contract: `docs/04-TEST-PLAN-CI.md`
- Execution brief: `docs/05-MEGAPROMPT.md`
- Queue: `BUILD-QUEUE.md`
- This review: `docs/06-REVIEW.md`
