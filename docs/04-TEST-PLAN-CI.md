# 04 — Test Plan and CI on the RDP Runner

**Hard constraint (locked):** no local tests, builds, lint, `cargo`, packaging, or UI automation on the developer machine. Every compile, lint, test, screenshot, package, and release runs on the GitHub Actions self-hosted Windows RDP runner. Local work is limited to editing source/docs and read-only inspection. Local evidence is recorded in `docs/00-AUDIT.md`; CI evidence is recorded in workflow artifacts.

## 1. Test strategy

Test pyramid adapted for a native Windows desktop utility:

| Layer | What | Where | Tooling |
| --- | --- | --- | --- |
| Unit | Pure logic: aggregation, grouping, sorting, formatting, severity thresholds, settings schema/migration, privilege policy, confirmation policy, PID identity checks, command argument quoting, IPC message validation | RDP runner | `cargo nextest run --workspace` |
| Integration (Win32) | Real collectors on the runner: process/thread/handle enumeration, memory/CPU sampling, PDH counters, SCM service enumeration, startup sources, WTS sessions, TCP table, GPU availability (skip-with-reason if no GPU), settings file I/O | RDP runner (interactive session) | `cargo nextest` with `serial` test group |
| Safety / red-first | Destructive and privileged paths listed in §2 | RDP runner | Unit + integration; written failing first |
| UI automation | Launch real app, navigate all 8 tabs, invoke command bar/context actions, keyboard traversal, dialog behavior, accessible names/roles, sorting/filtering, pause/resume | RDP runner interactive desktop | Windows UI Automation (IUIAutomation / Rust `uiautomation` or direct COM) |
| Visual evidence | Real screenshots: light/dark, 100%/150%/200% DPI, 1280x800 + 1024x720, all tabs + dialogs + high contrast + focus | RDP runner interactive desktop | Screenshot script + golden/geometry checks + oil-ui-pro reviewer pass |
| Packaging smoke | Install MSI silently, launch installed exe, verify version/About/startup shortcut behavior, uninstall; unzip portable ZIP and launch | RDP runner (dedicated VM snapshot or cleanup script) | `msiexec /i ... /qn`, PowerShell checks, UIA smoke |
| Performance guard | Startup time, idle working set, idle CPU at Normal refresh, handle count; compare budgets | RDP runner (benchmark job, manual/nightly) | ETW/timestamp + `GetProcessMemoryInfo`; no hard gate until stable baseline |

Runner: labels `[self-hosted, windows, x64, taskmgr-rdp]`; Windows 11 24H2+ (baseline image: 24H2 build 26100; 22H2 is EOL — minimum support target remains 22H2 per product decision, but CI baseline should be 25H2/26H2 where available); screen 1920x1080 at 100% DPI; interactive logged-in desktop session (runner started via `run.cmd` as a user process at logon, not as a Windows service in Session 0). **Accepted tradeoff:** all jobs use one self-hosted RDP runner (user-locked) instead of two-tier GitHub-hosted + RDP; therefore jobs are serialized (`concurrency` group global, `cancel-in-progress: false`) and the runner is a single point of failure.

## 2. Red-first tests (no money path)

**Money path:** N/A — Task Manager RS has no payments, billing, balances, or financial transactions. Per the user's rule, "red-first for the money path" is therefore not applicable. The equivalent **irreversible/safety paths** get red-first tests: each test is committed failing (or as a compile-time TODO harness that fails) before the implementation PR that makes it pass.

| ID | Safety path | Red-first assertions (must fail before implementation) |
| --- | --- | --- |
| R1 | End task confirmation policy | Destructive action never executes without explicit confirmation; default button is Cancel; Enter does not confirm; system/critical targets show extra warning; multi-select confirm lists count/names |
| R2 | Self/protected target guard | Ending own PID, PID 0, PID 4, System, Secure System, Memory Compression, and registered critical processes is refused or requires the explicit critical-warning path; never crashes |
| R3 | PID reuse race | Kill uses open handle (`PROCESS_TERMINATE`/`PROCESS_QUERY_LIMITED_INFORMATION`) captured with PID + creation time; if process exited and PID reused, abort with "process already exited"; tree walk only kills descendants of that handle/creation time |
| R4 | End process tree scope | Only descendants discovered before action are terminated; confirmation lists root + child count; failure on one child does not silently kill unrelated PIDs; partial failure reported |
| R5 | Elevation helper security | Named-pipe helper accepts only allowlisted commands, verifies client is same user/session and a per-launch random nonce, rejects oversized/malformed messages, rejects disallowed command names, rejects unauthenticated clients; helper never executes arbitrary shell/command strings |
| R6 | Privilege boundary | Standard-user app cannot perform privileged operation without elevation; denied action shows exact "Access is denied" state with Elevate option and performs no partial change |
| R7 | Settings integrity | Corrupt/truncated/unknown-schema settings fall back to defaults without crash; writes are atomic (temp file + replace); unknown fields preserved or safely dropped per schema policy; reset restores defaults |
| R8 | Startup registry safety | Enable/Disable changes only the intended value under the intended hive/key via StartupApproved (HKCU works unelevated; HKLM Run key prompts elevation via helper; packaged task deep-links to Settings, never fakes a toggle); failure rolls back or reports no change; test uses isolated HKCU test key |
| R9 | Run new task validation | Empty/whitespace input disabled; executable and arguments passed directly to `CreateProcessW` with quoting, never through `cmd.exe /c`; browse path with spaces works; failure keeps dialog open with exact Win32 error |
| R10 | Dump file safety | Save path validated; existing file requires overwrite confirmation; dump failure leaves no partial file reported as success; progress UI responsive and honestly non-cancellable (no documented cancel); result path shown |
| R11 | Sign off / shut down / restart | Require confirmation with default Cancel; cancel performs no OS call; only explicit confirm calls the documented API |
| R12 | Priority/affinity guards | Raising priority to High/Real time warns and requires elevation; setting affinity rejects empty mask; failures reported without changing state |
| R13 | UI thread responsiveness | Refresh at 1 s with 300+ processes never blocks the UI thread (collector runs off-thread; UI test asserts window responds within 100 ms while refresh active) |
| R14 | Pause/resume | Paused refresh stops updating displayed samples and resumes cleanly; no stale pending action remains disabled/enabled incorrectly |
| R15 | Installer/uninstaller | Silent MSI install/uninstall on clean runner preserves user settings on upgrade, removes only own files/shortcuts/registry keys, never touches built-in `taskmgr.exe` or its protected registration |

Tests must run against real Win32 APIs on the runner. Where a destructive call would harm the runner (shutdown, sign off, killing critical process), use an injectable OS-action trait with a fake in unit tests plus a real, harmless target process spawned by the test for kill/tree/dump tests. The real OS call path is covered by a small set of integration tests that spawn and kill their own `notepad`/`timeout`-style child processes only.

## 3. GitHub Actions on the RDP runner

### 3.1 Security gate for a public repo with a self-hosted runner

- Workflow trigger uses `pull_request` (never `pull_request_target` with PR-head checkout). Forks get a read-only token and no secrets.
- Every job that touches the RDP runner declares `environment: rdp-runner`. The environment has a **required reviewer** protection rule (maintainer — the agent — approves after auditing the diff and workflow changes). This means even same-repo PRs/pushes wait for maintainer approval; that is intended.
- Repository settings (mandatory): Actions → "Require approval for all external contributors" — repository-level setting, because a fork can modify the workflow and remove a workflow-level environment gate. Also enable fork PR approval; runner group restricted to this repository only; runner is dedicated to this repo (no other workloads); no repository secrets exposed to PR jobs; release signing secrets only available in the tag release environment/job. Maintainer (agent) approves after auditing the diff and `.github/**` changes.
- Workflow files and `.github/` changes are reviewed manually like code; CODEOWNERS requires maintainer review for `.github/**`, `scripts/ci/**`, `installer/**`.
- Runner VM is disposable/cleanable: workspace cleaned between jobs, test artifacts uploaded, no persistent credentials beyond the runner registration; a snapshot/restore procedure is documented for the VM.

### 3.2 Runner provisioning checklist (owner: user/agent, once RDP is online)

1. Windows 11 24H2+ x64 VM (baseline 24H2 build 26100 or newer; 25H2/26H2 preferred — 22H2 is EOL), 1920x1080 display, 100% DPI, English (en-US) UI.
2. Dedicated local user (e.g., `ci`) with auto-logon enabled; session stays logged in at the console (do not lock/log off; for RDP use `tscon` to console or keep console session active). GitHub runner starts via `run.cmd` as a logon task in this interactive session — **not** as a Windows service (Session 0 has no interactive desktop, so UIA/screenshots fail).
3. Install: Git, Visual Studio 2022 Build Tools (MSVC v143 + Windows 11 SDK), Rust toolchain **1.101.0** (MSVC, rustfmt, clippy), `cargo-nextest` **0.9.154**, `cargo-deny` **0.22.3**, **WiX Toolset 7.0.1** + .NET SDK 8, PowerShell 7 optional. Note: WiX 7 uses the OSMF EULA — legal review flag for the user before release; Smart App Control on the runner may block unsigned test binaries (document workaround or use a dedicated VM snapshot).
4. Download and register GitHub Actions runner with labels `self-hosted`, `windows`, `x64`, `taskmgr-rdp`; runner group limited to `fazulfi/taskmgr-rs`; install as logon task for `ci`.
5. Verify with a manual `workflow_dispatch` "runner-smoke" workflow that prints OS version, screen resolution, DPI, session ID, and captures a screenshot — all from CI, never local.
6. UAC in CI: keep UAC enabled. UI tests cover the pre-prompt and denied/cancelled paths; functional elevation tests use the helper protocol with a test hook or an interactive automation step that accepts the UAC prompt (if reliable) — otherwise elevation integration is a manual pre-release checklist item on the VM and the helper security tests remain automated. Document which mode is used.

### 3.3 Workflow template

File: `.github/workflows/ci.yml` (to be added in T0/T1 by the implementation swarm; this is the contract).

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  # Single persistent RDP runner: serialize globally, never cancel an in-flight UI/package job.
  group: ci-rdp-runner
  cancel-in-progress: false

env:
  CARGO_TERM_COLOR: always
  RUST_BACKTRACE: 1

jobs:
  lint:
    name: Lint & supply chain
    environment: rdp-runner
    runs-on: [self-hosted, windows, x64, taskmgr-rdp]
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - run: rustup toolchain install 1.101.0 --profile minimal --component rustfmt,clippy --target x86_64-pc-windows-msvc
      - run: rustup default 1.101.0
      - uses: Swatinem/rust-cache@d1527c8f67ef9af357290475d4af4b0fab8f12e0 # v2.9.3
      - uses: taiki-e/install-action@v2.91.11
        with:
          tool: cargo-deny@0.22.3
      - run: cargo fmt --all -- --check
      - run: cargo clippy --workspace --all-targets -- -D warnings
      - run: cargo deny check

  test:
    name: Unit & integration (Windows)
    environment: rdp-runner
    runs-on: [self-hosted, windows, x64, taskmgr-rdp]
    timeout-minutes: 45
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - run: rustup toolchain install 1.101.0 --profile minimal --target x86_64-pc-windows-msvc
      - run: rustup default 1.101.0
      - uses: Swatinem/rust-cache@d1527c8f67ef9af357290475d4af4b0fab8f12e0 # v2.9.3
      - uses: taiki-e/install-action@v2.91.11
        with:
          tool: cargo-nextest@0.9.154
      - run: cargo nextest run --workspace --no-fail-fast --profile ci
      - run: cargo test --workspace --doc
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        if: always()
        with:
          name: test-results
          path: target/nextest/ci/junit.xml
          if-no-files-found: ignore
          retention-days: 14

  ui:
    name: UI automation & screenshots
    needs: test
    environment: rdp-runner
    runs-on: [self-hosted, windows, x64, taskmgr-rdp]
    timeout-minutes: 45
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - run: rustup toolchain install 1.101.0 --profile minimal --target x86_64-pc-windows-msvc
      - run: rustup default 1.101.0
      - uses: Swatinem/rust-cache@d1527c8f67ef9af357290475d4af4b0fab8f12e0 # v2.9.3
      - run: cargo build --workspace --release
      - run: pwsh -NoProfile -File scripts/ci/run-ui-tests.ps1
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        if: always()
        with:
          name: ui-screenshots
          path: artifacts/ui/**
          retention-days: 30
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        if: failure()
        with:
          name: ui-failure-logs
          path: artifacts/ui-logs/**
          retention-days: 14

  package:
    name: MSI + portable ZIP
    needs: ui
    environment: rdp-runner
    runs-on: [self-hosted, windows, x64, taskmgr-rdp]
    timeout-minutes: 45
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - run: rustup toolchain install 1.101.0 --profile minimal --target x86_64-pc-windows-msvc
      - run: rustup default 1.101.0
      - uses: Swatinem/rust-cache@d1527c8f67ef9af357290475d4af4b0fab8f12e0 # v2.9.3
      - run: cargo build --workspace --release
      - run: pwsh -NoProfile -File scripts/ci/package.ps1 -Version "${{ github.run_number }}"
      - run: pwsh -NoProfile -File scripts/ci/smoke-install.ps1
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        if: always()
        with:
          name: windows-packages
          path: dist/**
          retention-days: 30
```

Notes:

- Action versions: checkout/rust-cache/upload-artifact are pinned to full SHAs (v7.0.1/v2.9.3/v7.0.2); `taiki-e/install-action@v2.91.11` must be converted to its full SHA at T0 and updated via reviewed PRs. Rust toolchain is pinned to 1.101.0; nextest 0.9.154 and cargo-deny 0.22.3 are pinned in the install steps. `cargo deny` config (`deny.toml`) allows MIT/Apache-2.0/BSD-style licenses and denies known vulnerabilities.
- `ui` and `package` jobs require the interactive desktop session; they run serialized on the single runner (global concurrency group, `cancel-in-progress: false`).
- Release workflow (`.github/workflows/release.yml`, added in T10) triggers on `v*` tags, builds with the same jobs, optionally signs MSI/exe with an Authenticode certificate from repository secrets (only if the user provides one; otherwise release notes state unsigned), generates SHA-256 checksums, creates a GitHub Release with MSI + ZIP + checksums. No auto-update in v1.
- Nightly/manual `benchmark.yml` (`workflow_dispatch`, environment `rdp-runner`) runs the performance guard and uploads JSON + screenshots; not required for every PR until budgets are stable.

## 4. CI evidence required per task (definition of done)

Every item in `BUILD-QUEUE.md` must link to its evidence:

1. Passing workflow run URL (lint + test + relevant UI/package jobs).
2. For UI tasks: screenshot artifact link (`artifacts/ui/<run-id>/<dpi>/<theme>/<tab>/<state>.png` + `manifest.json` + `uia/`) covering Tier A (~92 PNGs: 100% light/dark all 8 tabs, key states, high contrast, 200%, 1024x720) per PR; Tier B (~60–80) nightly/release; mobile N/A (desktop-only app per locked decision).
3. For safety tasks R1–R15: red-first test commit/run showing failure before implementation, then green run after.
4. For packaging tasks: MSI/ZIP artifact, SHA-256 checksums, install/uninstall smoke log.
5. For performance changes: benchmark JSON compared to budgets (startup < 500 ms to first frame target, idle working set ≤ 80 MB, idle CPU ≤ 1% at Normal refresh, handles ≤ 2,000 target — targets, measured on runner; first run establishes baseline).
6. Plan audit note updated in `docs/06-REVIEW.md` if implementation deviates from this plan.

## 5. Local verification boundary

- Allowed locally: reading files, editing source/docs, git operations (commit/push), read-only system inspection documented in audit.
- Forbidden locally: `cargo build`, `cargo check`, `cargo test`, `cargo clippy`, `cargo fmt --check`, running the built exe, UI automation, screenshot capture of our app, packaging, installing. If the agent needs any of these, it pushes a branch/PR and waits for the RDP runner workflow.
- If the RDP runner is offline, tasks remain blocked in the queue; do not fall back to local builds. The agent may still write code/docs and open the PR for later CI.
