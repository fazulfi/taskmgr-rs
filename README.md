# Task Manager RS

A native Rust rewrite of the Windows 11 Task Manager (full parity across Processes, Performance, App history, Startup apps, Users, Details, Services, Settings) using Win32, `windows-rs`, Direct2D and DirectWrite.

**Status:** planning complete — no application code yet. All builds, tests, UI automation and packaging run only on a self-hosted Windows RDP GitHub Actions runner; zero local verification.

## Locked decisions

| Topic | Decision |
| --- | --- |
| Source | Greenfield, public repo `fazulfi/taskmgr-rs`, default branch `main` |
| Product | Standalone "Task Manager RS"; optional documented Ctrl+Shift+Esc path; never replaces protected `taskmgr.exe` |
| Scope | Full Windows 11 Task Manager parity: 8 tabs + command bar + dialogs |
| Stack | Native Win32 + `windows-rs` + Direct2D/DirectWrite; English UI; desktop only; light/dark follows Windows |
| OS | Windows 11 22H2+ (CI baseline 24H2 build 26100+), x64, Per-Monitor V2 DPI |
| Privilege | Standard user; UAC elevation on demand through a hardened allowlisted helper |
| CI | GitHub Actions self-hosted Windows RDP runner only (`[self-hosted, windows, x64, taskmgr-rdp]`, env `rdp-runner`); repo-level approval for external contributors; **no local tests/builds** |
| Distribution | Portable ZIP + MSI (WiX 7.0.1); MIT license |
| UI authority | `oil-ui-pro` — Quiet instrument direction; see `docs/03-UI-UX-SPEC.md` |
| Data honesty | No fake parity: own App history since first run, startup impact `Not measured`, `Disk & I/O` label, power usage estimate, no fake Switch user |

## Documentation

- [docs/00-AUDIT.md](docs/00-AUDIT.md) — real read-only baseline audit (machine data + reference Task Manager screenshot)
- [docs/01-RESEARCH.md](docs/01-RESEARCH.md) — research synthesis (Windows APIs, competitors, Rust/CI, UI/UX) with full appendix in [`research/`](research/)
- [docs/02-PLAN.md](docs/02-PLAN.md) — architecture, data-source contract, helper security, settings/storage/migration, packaging, changes map, risks
- [docs/03-UI-UX-SPEC.md](docs/03-UI-UX-SPEC.md) — binding UI/UX contract (tokens, layout, all 8 screens, dialogs, keyboard, UIA, screenshot matrix)
- [docs/04-TEST-PLAN-CI.md](docs/04-TEST-PLAN-CI.md) — test strategy, red-first safety tests R1–R15, RDP CI workflow contract, runner runbook
- [docs/05-MEGAPROMPT.md](docs/05-MEGAPROMPT.md) — execution brief for the build swarm
- [docs/06-REVIEW.md](docs/06-REVIEW.md) — plan audit, contradictions fixed, open verification items, accepted tradeoffs
- [BUILD-QUEUE.md](BUILD-QUEUE.md) — ordered build queue T0–T10 with evidence requirements

Research appendix: [01-windows-apis.md](research/01-windows-apis.md), [02-competitors.md](research/02-competitors.md), [03-rust-ci.md](research/03-rust-ci.md), [04-ui-ux.md](research/04-ui-ux.md).

Evidence: [assets/audit/taskmgr-processes-cropped.png](assets/audit/taskmgr-processes-cropped.png) (real Windows 11 24H2 Task Manager, dark theme, Processes tab; sanitized crop).

## Build queue

See [`BUILD-QUEUE.md`](BUILD-QUEUE.md) and tracking issue [#1](https://github.com/fazulfi/taskmgr-rs/issues/1). T0 (runner provisioning) is blocked until the RDP runner is provided; every task requires CI evidence on the runner and no task may run tests or builds locally.

## License

[MIT](LICENSE)
