# 00 — Audit (greenfield + reference product + live machine baseline)

Audit date: **2026-12-28** (local time ~16:54). All checks below were **read-only**. No build, test, lint, or app code was run or created.

## 1. Scope and evidence status

| Item | Finding | Evidence |
| --- | --- | --- |
| Target repo | `fazulfi/taskmgr-rs`, public, default branch `main` | Created via GitHub MCP; first commit `aa7c1ce` (README), `43e079f` (LICENSE) |
| Existing code in target | **0 files** of application code, **0 tests**, **0 CI workflows**, **0 installer scripts** before this plan | Repo was empty at start; no local task-manager source found on the audit machine |
| Prior related plans/decisions | None for this product. The parent workspace `C:\Users\faizz\hack` contains unrelated plan files (BL-9 cloud storage, etc.) — not related and not reused | `plan/` files in parent repo inspected only for queue convention (`plan/fase/<slug>.md`, `plan/megaprompt/<slug>.md`, `plan/BUILD-QUEUE.md`) |
| Source of truth for parity | Installed Windows Task Manager **10.0.26100.7462** on Windows 11 build 26100 | `C:\Windows\System32\Taskmgr.exe` file version; real screenshot |
| UI screenshot evidence | One real screenshot of the reference Task Manager Processes tab (dark theme, 974x875 crop) | `assets/audit/taskmgr-processes-cropped.png`, 113,516 bytes, SHA-256 `CC2D2EFAC030B80B5741D6CCCDCC005F521073A783F6C6E085B14A064D5D8C4A` |
| Mobile screenshot | **N/A by locked decision**: product is desktop-only (Win32/Direct2D); no mobile viewport will be built | User decision round 4 |
| Other tabs screenshot | Not captured: Task Manager runs elevated/protected; shell automation (UIPI) was denied (`Access Denied`, `taskkill /F` blocked). Only the already-open Processes tab was captured | Read-only audit attempts; no privilege bypass attempted |

> **No-guess rule:** everything in this document is either a measured value, a file/commit reference, or an explicit locked decision. Design targets (budgets) are marked as targets in `docs/02-PLAN.md`, not as facts.

## 2. Live machine baseline (read-only, real numbers)

Machine: Windows 11 Home Single Language, version **10.0.26100**, build **26100** (24H2), 64-bit, culture `en-US`.

| Metric | Measured value | Why it matters for the rewrite |
| --- | ---: | --- |
| CPU | AMD Ryzen 5 7530U with Radeon Graphics, **6 cores / 12 logical** | Per-process CPU must aggregate all logical processors and normalize correctly |
| Total RAM | **13.84 GB** | Typical 16 GB laptop class; memory footprint is a first-class budget |
| Free RAM at audit | **3.29 GB** | Machine is under memory pressure; the tool itself must stay small |
| Processes | **306** | Processes tab must group and virtualize hundreds of rows at 1 s cadence |
| Threads | **3,736** | Details/thread-level data volume |
| Handles | **119,159** | Handle counts must be read cheaply (no per-handle enumeration) |
| Services | **289 total — 132 running, 157 stopped** | Services tab needs SCM enumeration + status/start type columns |
| Startup items | **12** (`9router`, OneDrive, LenovoVantage, Steam, launcher, GoogleChromeAutoLaunch_..., Discord, com.minimax.agent, WorkBuddy.WorkBuddyAI, Tailscale, SecurityHealth, RtkAudUService) | Startup apps must read all real sources matching Windows Settings: registry Run/RunOnce keys, Startup folders, packaged startup tasks — scheduled tasks are NOT mixed in |
| User sessions | **2** | Users tab must group by session and show per-session CPU/memory/disk/network |
| TCP established / listening | **39 established / 25 listening** | Network columns need ETW/PDH-grade data; counting sockets per process is feasible at this scale |
| PDH sample | `\Processor(_Total)\% Processor Time` = **26.1059453311429 %** at 12/28/2026 4:54:17 PM | Confirms PDH works for system-level CPU counter |
| System disk C: | **474.7 GB total, 80.5 GB free** | Disk tab needs capacity; per-process `GetProcessIoCounters` is all I/O, so the column is labelled `Disk & I/O` with tooltip |
| Screen | **1920x1080** | Primary desktop design target; still must resize down to 1024x720 and 960x540 DIP minimum and scale 150%/200% DPI |
| Task Manager process | `Taskmgr.exe` **10.0.26100.7462**, visible working set **68.5 MB** in screenshot | Reference baseline for our own memory budget |
| Installed Task Manager theme | Dark (follows Windows app theme) | Our app must follow Windows light/dark automatically |

Top memory consumers at audit time (from read-only process sample):

| Process | Working set |
| --- | ---: |
| TiWorker | 1098.2 MB |
| SearchIndexer | 641.1 MB |
| opencode-cli | 472.2 MB |
| claude | 448.8 MB |
| MsMpEng | 422.0 MB |
| brave | 375.4 MB |
| brave | 297.9 MB |
| claude | 283.5 MB |
| claude | 230.4 MB |
| brave | 192.2 MB |

Reference screenshot summary (what the user actually sees in the captured crop):

- Left sidebar: **Processes, Performance, App history, Startup apps, Users, Details, Services, Settings** (8 destinations).
- Command bar: **Run new task**, **End task**, **Efficiency mode**, overflow `...`.
- Aggregate table header (two-line, not separate tiles): CPU **29% / 21%**, Memory **77%**, Disk **5% / 6%** (two sampled readings visible).
- Table rows are grouped by app: `Brave Browser (15) 978.2 MB`, `Bun 700 MB`, `Claude (13) 677.7 MB`, `SearchIndexer 620 MB`, `Defender 267.4 MB`, `Task Manager 68.5 MB`.
- Pixel measurements from the 974x875 crop (see `research/04-ui-ux.md`): sidebar **236 px** wide (x=8..243), active nav item 230x36, nav pitch 36, row pitch **28 px**, 25 rows visible, title bar ~42 px, centered search field ~326x32, content canvas `#191919`.

## 3. Problems this rewrite must solve (with numbers)

Because the target is greenfield, "problems" are the gap between today's empty repo and a parity product that works on the measured machine:

1. **Scale of live data**: 306 processes / 3,736 threads / 119,159 handles / 289 services / 12 startup items / 2 sessions / 64 TCP sockets must refresh at 1 s without UI jank. A naive per-row Win32 query loop is not acceptable.
2. **Memory pressure**: only **3.29 GB free of 13.84 GB**; reference Task Manager uses **68.5 MB**. Plan budget: ≤ **80 MB** working set idle, ≤ **120 MB** with all tabs visited (target, verified in CI benchmark on RDP runner).
3. **Privilege boundary**: standard-user launch + UAC on demand. Protected/system processes cannot be killed or inspected fully from a standard token; the UI must show real "Access denied" states instead of crashing or silently failing. The audit itself proved this: shell actions against elevated Task Manager were denied by UIPI.
4. **Parity breadth**: 8 tabs + command-bar actions + settings + dialogs + installer + portable ZIP. Zero of these exist today.
5. **Trust/safety**: End task, End process tree, Restart, Sign off, Shut down, Restart, Create dump, Open file location, Debug, Switch to, Run new task (with optional admin) are destructive or privileged. They need confirmation, clear scope (process vs tree), and red-first tests on the safety paths.
6. **CI constraint**: zero local test/build allowed. The entire verification loop (compile, clippy, unit, integration, UI automation, screenshots, MSI/ZIP) depends on one self-hosted Windows RDP runner that is **not provisioned yet** (user confirmed RDP is being prepared). Until it is online, nothing can be built or tested.
7. **Public repo + self-hosted runner risk**: a fork PR must never execute on the RDP runner without maintainer approval. This is a hard release gate.

## 4. What exists vs what must change (per area)

| Area | Current condition | Must change |
| --- | --- | --- |
| Source code | None (0 lines) | New Rust workspace: app, core data collectors, Win32 UI, elevation helper, tests |
| Data layer | None | Process/thread/handle/service/session/startup/network/GPU/disk collectors using documented Win32/PDH/ETW APIs |
| UI | None | Native Direct2D/DirectWrite shell: sidebar + command bar + 8 pages + dialogs, light/dark, keyboard/UIA |
| Settings/storage | None | Versioned JSON settings at `%LOCALAPPDATA%\TaskManagerRS\settings.json` + own bounded app-history JSON file (`app-history.json`); no SQL database or service |
| Privilege | None | Standard-user process + separate elevated helper launched via UAC only for privileged actions |
| Tests | None | Unit + integration + UI automation + screenshot diff, all on RDP runner |
| CI/CD | None | GitHub Actions workflows: PR gate with manual approval for forks, build/lint/test, UI screenshot artifacts, MSI+ZIP release |
| Packaging | None | WiX MSI + portable ZIP; optional Ctrl+Shift+Esc registration documented, never overwrite protected `taskmgr.exe` |
| Docs | README + LICENSE only | This full doc set + BUILD-QUEUE |

## 5. UI/UX audit of the target reference (desktop)

- **Layout**: classic two-pane workspace — narrow sidebar navigation, title bar with centered search, page header + command bar, two-line aggregate table header (no separate summary tiles), dense table. Fits the oil-ui-pro workspace skeleton (toolbar + list, actions near the object).
- **Visual language**: quiet native instrument: neutral surfaces, thin borders, system Segoe UI Variable, small row height, color used for load severity (green/yellow/red) and selection; dark theme shown. Icons are monochrome line glyphs.
- **Information density**: high — 28 px rows, right-aligned numeric columns, app grouping with rollup counts `(15)` and aggregated memory.
- **What we keep**: sidebar 8 destinations, command bar placement, aggregate table header, grouped process rows, details-on-demand (right-click / row expand), keyboard-first navigation.
- **What we improve (within oil-ui-pro rules)**: clearer focus states, non-color-only severity indicators (icon/label + color), consistent empty/error/access-denied states, accessible names for screen readers, readable at 150%/200% DPI, and a visible refresh-speed control instead of hidden menu-only.
- **Screenshot gap**: only Processes tab was capturable from the shell because the installed Task Manager is elevated/protected. Other tabs' behavior will be specified from official documentation and competitor research (`docs/01-RESEARCH.md`) and validated during UI build on the RDP runner against a real Task Manager instance.
- **Mobile**: not applicable (desktop-only locked decision). No mobile screenshots will be produced; window minimum size is 960x540 DIP (1024x720 at 100% DPI), verified at 100%/150%/200% DPI.

## 6. Audit limits and honesty notes

- No production server/database exists for this product (it is a local desktop utility), so "production data" here means **real read-only measurements of the target Windows machine and the installed reference Task Manager**.
- No code exists at `origin/main` beyond README/LICENSE, so there are no `path:line` source citations for our own product yet; every future implementation task in `BUILD-QUEUE.md` cites the reference/API sources it must follow.
- Task Manager's own protected elevation prevented deeper automated inspection of its other tabs; no attempt was made to bypass security controls.
