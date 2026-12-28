# Task Manager RS

Native Rust rewrite of Windows Task Manager for **Windows 11 22H2+** — Win32 + `windows-rs` + Direct2D/DirectWrite, desktop only.

> **Status:** planning phase. This repository currently contains the audit, research, plan, UI/UX spec, test/CI plan, megaprompt, and build queue. No application code has been built or tested yet. All builds, tests, lint, packaging, and UI screenshots will run only on the self-hosted Windows RDP runner via GitHub Actions — never locally.

## Decisions locked

| Topic | Decision |
| --- | --- |
| Source | Greenfield public repo `fazulfi/taskmgr-rs` |
| Target | Windows 11 22H2+ (baseline measured on Windows 11 build 26100) |
| Stack | Native Win32, `windows-rs`, Direct2D/DirectWrite |
| Scope | Full Task Manager parity: Processes, Performance, App history, Startup apps, Users, Details, Services, Settings + command bar actions |
| App identity | Standalone `Task Manager RS`; optional documented shortcut to become default for Ctrl+Shift+Esc |
| Privilege | Standard user by default; UAC elevation on demand for privileged actions |
| UI | English only; light/dark follows Windows; desktop 1920x1080 primary, high-DPI aware; no mobile viewport |
| Tests / CI | GitHub Actions self-hosted Windows RDP runner only; zero local test/build commands |
| Security | Public repo: external/fork PRs require manual approval before touching the RDP runner |
| Packaging | Portable ZIP + MSI installer |
| License | MIT |

## Documents

- [docs/00-AUDIT.md](docs/00-AUDIT.md) — greenfield baseline, real read-only machine measurements, reference UI screenshot evidence
- [docs/01-RESEARCH.md](docs/01-RESEARCH.md) — official Windows APIs, competitor products, standards, direct read-only checks
- [docs/02-PLAN.md](docs/02-PLAN.md) — complete implementation plan, architecture, changes, migration, release order, risks
- [docs/03-UI-UX-SPEC.md](docs/03-UI-UX-SPEC.md) — oil-ui-pro design direction, screens, tokens, interaction, accessibility
- [docs/04-TEST-PLAN-CI.md](docs/04-TEST-PLAN-CI.md) — test pyramid, red-first safety paths, CI workflow on RDP runner
- [docs/05-MEGAPROMPT.md](docs/05-MEGAPROMPT.md) — build megaprompt for the next agent/swarm
- [docs/06-REVIEW.md](docs/06-REVIEW.md) — plan audit against repo/code/data and fixes
- [BUILD-QUEUE.md](BUILD-QUEUE.md) — ordered build queue with dependencies and evidence

## Evidence

- [assets/audit/taskmgr-processes-cropped.png](assets/audit/taskmgr-processes-cropped.png) — real Windows Task Manager (10.0.26100.7462) Processes tab captured on the audit machine, 974x875 crop
