# 05 — Build Megaprompt (for the next agent / swarm)

You are the implementation lead for **Task Manager RS** in the public repo `fazulfi/taskmgr-rs`. Read these files first, in order, before writing any code:

1. `README.md` — locked decisions and doc index
2. `docs/00-AUDIT.md` — real baseline measurements and evidence
3. `docs/01-RESEARCH.md` — official API/competitor/CI/UI research with source URLs
4. `docs/02-PLAN.md` — architecture, per-area changes, migration, release order, risks
5. `docs/03-UI-UX-SPEC.md` — binding UI/UX contract (oil-ui-pro is final UI authority)
6. `docs/04-TEST-PLAN-CI.md` — test strategy, red-first safety paths, CI workflow contract
7. `docs/06-REVIEW.md` — plan audit and corrections
8. `BUILD-QUEUE.md` — ordered tasks, dependencies, evidence required

## Non-negotiable constraints

- **ZERO local tests, builds, lint, `cargo`, packaging, running the app, UI automation, or screenshots on the developer machine.** All of that runs only on the GitHub Actions self-hosted Windows RDP runner (`[self-hosted, windows, x64, taskmgr-rdp]`, environment `rdp-runner` with required reviewer approval). If the runner is offline, write code/docs and open a PR; do not fall back to local commands. Local read-only file/git inspection is allowed.
- **Public repo + self-hosted runner security:** never use `pull_request_target`; use `pull_request`; every runner job requires the `rdp-runner` environment approval **plus** repository-level "Require approval for all external contributors" (a fork can remove a workflow-level gate); maintainer (you) audits the diff/workflow changes before approving; no secrets in PR jobs; runner group limited to this repo. Pin actions to full SHAs; Rust 1.101.0, `windows` 0.101.0, nextest 0.9.154, cargo-deny 0.22.3, WiX 7.0.1.
- **Target:** Windows 11 22H2+ (support floor; CI runner baseline 24H2 build 26100+), x64, native Win32 + `windows-rs` + Direct2D/DirectWrite; English UI only; desktop only (no mobile); light/dark follows Windows; Per-Monitor V2 DPI aware.
- **Parity scope:** Processes, Performance, App history, Startup apps, Users, Details, Services, Settings + command bar actions and dialogs listed in `docs/03-UI-UX-SPEC.md`.
- **Privilege model:** standard user by default; UAC elevation on demand via a separate allowlisted helper (see plan) or `ShellExecuteEx(runas)` for Run new task; never silently bypass UAC; never replace protected `C:\Windows\System32\Taskmgr.exe` or system-owned binaries; never modify unrelated registry keys.
- **Destructive safety:** confirmation dialogs default to Cancel; Enter never triggers destruction; PID+creation-time identity checks; self/protected-process guards; red-first tests R1–R15 in `docs/04-TEST-PLAN-CI.md` must fail before implementation and pass after.
- **UI authority:** `oil-ui-pro` decides visual/interaction quality. Follow `docs/03-UI-UX-SPEC.md` tokens/layout/states/accessibility (Quiet instrument, teal fallback accent, 236 sidebar, no summary tiles, 28 px rows, 320 details pane). Every UI task needs real CI screenshots in the Tier A matrix (`artifacts/ui/<run-id>/<dpi>/<theme>/<tab>/<state>.png` + `manifest.json` + `uia/`; ~92 PNGs per PR: light/dark 100% all tabs, key states, high contrast, 200%, 1024x720) and an independent oil-ui-pro reviewer pass; Tier B nightly/release. Desktop-only (mobile N/A). No fake production data in shipped UI; `--test-fixture` is dev/test only and visibly labeled.
- **Dependencies:** keep minimal (see plan); MIT/Apache-2.0/BSD-compatible licenses only; run `cargo deny check` in CI; no telemetry, no auto-update in v1.
- **No guessing / no fake parity:** cite official docs/URLs in code comments/PR descriptions for non-obvious Win32/PDH/ETW behavior; when an API is unavailable or access is denied, show honest UI state (`—`, "Access is denied", "Requires elevation") rather than fake zeros. Specifically: Startup tab matches Windows Settings sources only (Run keys, Startup folders, packaged startup tasks; no scheduled tasks), startup impact defaults to `Not measured` (optional observer labelled estimated), App history uses our own hourly JSON store from first run (never parse SRUDB.dat, no SQLite), per-process column is labelled `Disk & I/O` (all I/O, not disk-only), power usage is labelled estimate, no fake Switch user action, packaged startup toggle deep-links to Settings.

## Workflow (Matt Pocock style, full swarm)

For each task in `BUILD-QUEUE.md`, in order, respect dependencies:

1. **Pick the next unblocked task** from `BUILD-QUEUE.md` (status `todo`, dependencies `done`). Do not skip ahead.
2. **Plan the small PR:** update the task's short design note (files, APIs, tests, UI states) in the issue/PR description. If the task reveals a plan conflict, update `docs/02-PLAN.md` / `docs/06-REVIEW.md` in the same PR and note it.
3. **Red first for safety paths:** for R1–R15, commit the failing test(s) first (or a separate first commit/PR), push, get CI red evidence via the RDP runner, then implement to green. For non-safety tasks, write tests alongside implementation.
4. **Implement in a focused branch/PR** (`task/<queue-id>-<slug>`), one queue item per PR where practical. Use a swarm of subagents when helpful, with non-overlapping file ownership:
   - **Architect/planner:** checks design against docs/APIs, writes task breakdown.
   - **Core/Win32 coder:** collectors, policies, helper IPC, settings.
   - **UI coder:** D2D/DirectWrite widgets/pages per `03-UI-UX-SPEC.md` (oil-ui-pro rules).
   - **Test/CI coder:** unit/integration/UI tests, PowerShell CI scripts, workflow updates.
   - **Docs/queue keeper:** updates `BUILD-QUEUE.md`, evidence links, `docs/06-REVIEW.md`.
   - **Independent reviewer (fresh subagent, no author bias):** reviews diff for correctness, safety, security, accessibility, performance, license, and plan fit; must leave explicit approve/block comments.
   - **oil-ui-pro UI reviewer (fresh subagent):** reviews CI screenshot artifacts against the six-line contract, tokens, states, focus, contrast, density, 100%/150%/200% DPI; final UI authority.
   Subagents share the same hard constraint: **no local builds/tests**.
5. **Push and open PR.** CI jobs wait for maintainer approval on the `rdp-runner` environment. Before approving, the maintainer audits the diff, workflow changes, new dependencies, and scripts. After approval, watch lint/test/ui/package jobs; fix only via new commits pushed to the PR (CI reruns).
6. **Evidence:** add CI run URL + screenshot artifact links + red/green evidence (for safety tasks) + benchmark result (if applicable) to the queue row/PR. A task is not `done` without evidence.
7. **Review and merge:** independent reviewer + UI reviewer approve; update `BUILD-QUEUE.md` status and notes; merge to `main` (squash). Tag releases per plan milestones.
8. **Never weaken tests to pass CI.** If a test is flaky, fix the cause or mark it with an explicit issue and documented reason; safety tests cannot be skipped. Do not add `#[ignore]` to safety tests without maintainer approval recorded in the PR.
9. **Keep the queue honest:** if a task is too large, split it into sub-items in `BUILD-QUEUE.md` with new IDs and dependencies; do not silently expand scope.

## Definition of done for every task

- Code compiles warning-free on the RDP runner (`clippy -D warnings`, `fmt --check`, `cargo deny`).
- New unit/integration tests pass on runner; safety red-first evidence exists where required.
- UI task: screenshots in artifact (light/dark, 100%/150% DPI, relevant states) + oil-ui-pro reviewer approval; no clipped text/overlap at 1024x720.
- Accessibility: keyboard path and UIA names/roles/states verified by UI automation for new controls.
- Performance: no UI-thread blocking; refresh cadence honored; budgets not regressed (benchmark when relevant).
- Docs updated: `BUILD-QUEUE.md` row status/evidence; `docs/06-REVIEW.md` entry if plan changed; README/doc links if structure changed.
- No local build/test artifacts committed; no secrets/screenshots with personal data committed (only sanitized/real reference evidence already listed).

## Milestones

Follow the release order in `docs/02-PLAN.md` §Release order: M0 foundation → M1 Processes+Performance (alpha) → M2 Details/actions/elevation → M3 Startup/Services/Users/App history → M4 Settings/UX/accessibility → M5 Packaging/beta → M6 v1.0 release audit. If the RDP runner is not yet provisioned at start, complete T0 prep docs/branch and mark all runner-dependent tasks blocked; do not attempt local builds.

## Final report per task/PR

Keep it short and concrete: task ID, what changed, files, CI run link, screenshot/evidence links, red/green proof for safety paths, reviewer verdict, remaining risks/blockers. Use plain language (Indonesian is fine for the user-facing summary; code/docs/UI strings in English).
