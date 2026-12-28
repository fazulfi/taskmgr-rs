# 03 — Rust Ecosystem, CI on the Self-Hosted Windows RDP Runner, Testing, Packaging & Public-Repo Security

> **Status:** research draft for the swarm planning a greenfield Rust rewrite of Windows Task Manager (`fazulfi/taskmgr-rs`, MIT, native Win32 + `windows-rs` + Direct2D, Windows 11 22H2+, portable ZIP + MSI).
> **Research date:** 2026-12-28. Versions move quickly; pin everything in `Cargo.lock`, `rust-toolchain.toml`, workflow SHAs, and installer tooling.
> **No-local-execution constraint:** this draft was produced using web research and read-only file inspection only. **No local build, test, `cargo`, lint, or executable was run.** The YAML in §9 is a template, was **not** placed in `.github/workflows`, and was **not** validated with `actionlint` or a live Actions run.
> **Evidence tags:** `[V]` = verified against a primary source (linked as `[S#]` in §11); `[U]` = unverified / needs a spike on the actual runner; `[P]` = project recommendation or proposed budget, not an upstream fact.

---

## 0. Decisions at a glance

| Area | Recommended decision | Why | Evidence |
|---|---|---|---|
| UI stack | Native Win32 + Direct2D/DirectWrite via `windows` 0.101; no WebView, no cross-platform GUI framework | Lowest runtime footprint and closest Windows 11 behavior; Task Manager is a system-monitoring utility, not a web app | `[V]` `[S1]` `[S3]` `[S7]`; tradeoff `[P]` |
| Toolchain | Rust **1.101.0**, target `x86_64-pc-windows-msvc`, MSVC Build Tools + Windows SDK | Current stable as of 2026-12-24; MSVC ABI is the recommended Windows target | `[V]` `[S19]` `[S20]` `[S21]` |
| Runtime deps | `windows`, optional `windows-numerics`, `serde`, `serde_json`, `thiserror`, `tracing`, `tracing-subscriber`; build-dep `embed-resource` | Small, direct, no async runtime; `serde`/`serde_json` for settings, `tracing` for diagnostics | `[V]` versions in §1; selection `[P]` |
| Async runtime | **Do not add Tokio or another async runtime** for MVP | Sampling is periodic blocking Win32 work; a sampler thread + channel/atomics + GUI message loop is simpler and smaller | `[P]`; Win32 message model `[S39]` |
| Service crate | **None** for MVP. If a background service is later justified, evaluate Microsoft `windows-services` 0.101.0 vs Mullvad `windows-service` 0.8.1 | Task Manager is an interactive GUI; services cannot directly interact with the user since Windows Vista | `[V]` `[S17]` `[S18]` `[S64]` |
| CI shape | **Two-tier:** `build-test` on GitHub-hosted `windows-latest` for untrusted compile/unit/integration; `rdp-ui-smoke` on self-hosted `[self-hosted, windows, x64, taskmgr-rdp]` only after manual approval for fork/Dependabot PRs | Keeps untrusted code off the persistent RDP VM until a human approves; UI and MSI smoke tests still run on the interactive runner | `[P]`; basis `[S59]` `[S71]` `[S74]` |
| Runner mode | **Interactive session** via `run.cmd` under a logged-in user; **not** as a Windows service | Session 0 isolation means a service cannot show/capture the interactive desktop | `[V]` `[S64]` `[S65]` `[S66]` `[S69]` |
| Public-repo security | Enable repository setting **“Require approval for all external contributors”**, add environment required reviewers, no secrets on the runner, read-only `GITHUB_TOKEN`, `persist-credentials: false`, SHA-pinned actions, CODEOWNERS, branch protection, Dependabot | GitHub explicitly warns self-hosted runners “should almost never be used for public repositories”; approval and isolation are damage control, not a sandbox | `[V]` `[S59]` `[S60]` `[S71]` `[S72]` |
| Packaging | **WiX Toolset 7.0.1** MSI (`Scope="perUser"` where possible) + portable ZIP; `cargo-wix` not preferred | WiX 7.0.1 is current; `cargo-wix` 0.3.9 is older and its README warns that `windows-latest` only ships legacy WiX v3.14.1, so modern WiX needs extra tooling | `[V]` `[S91]` `[S92]` `[S94]` |
| Signing | Ship unsigned first release only with explicit SmartScreen caveat; plan Azure Artifact Signing (formerly Trusted Signing) or an OV certificate; sign every PE and the MSI with SHA-256 + RFC 3161 timestamp | Unsigned/self-signed files trigger warnings and cannot inherit reputation; even signed new binaries may warn until reputation accumulates | `[V]` `[S102]` `[S103]` `[S104]` `[S106]` |
| UI testability | Implement a real UI Automation provider (or use AccessKit) for custom Direct2D-drawn controls; assert via UIA, not pixel coordinates; screenshots as diagnostic artifacts | Custom-drawn controls without a provider are “largely opaque” to UIA, so both screen readers and UIA tests see only the top-level HWND | `[V]` `[S49]` `[S50]` `[S51]` |
| Performance | In-app/bench-harness telemetry (QPC, `GetProcessMemoryInfo`, `DwmFlush`), baselines from `main` only, dashboards on trusted triggers only | RDP VM timing is noisy; compare against a recorded baseline and never let PRs write benchmark history | `[V]` measurement APIs `[S109]` `[S110]` `[S112]`; policy `[P]` |

---

## 1. Rust crates and versions

### 1.1 `windows-rs` family (verified 2026-12-28)

The `windows` crate is now on the **0.101** generation: `windows` 0.101.0 was published **2026-11-30**, requires **Rust 1.85**, and is licensed MIT OR Apache-2.0. The previous stable line was 0.62.2 (2025-10-06). `[V]` `[S1]` `[S3]`

In 0.101, **all `windows-rs` crates share the same version**. The release notes state that `windows` and `windows-sys` retain the previous metadata baseline while newer header-generated metadata ships in `windows-default`; `windows` 0.101 still provides typed Win32/COM/WinRT bindings behind feature flags. `[V]` `[S3]`

| Crate | Latest verified | Published | Notes | Source |
|---|---|---|---|---|
| `windows` | **0.101.0** | 2026-11-30 | Typed Win32, COM, WinRT bindings; MSRV 1.85; MIT OR Apache-2.0; features gate every namespace/API | `[V]` `[S1]` `[S3]` |
| `windows-core` | **0.101.0** | 2026-11-30 | COM/WinRT core types, interface ownership, apartment initialization, authoring macros. 0.101 adds `init_sta`, `create_instance`, borrowed `as_interface`; `Weak` is no longer `Send`/`Sync` | `[V]` `[S4]` `[S3]` |
| `windows-numerics` | **0.101.0** | 2026-11-30 | `Vector2/3/4`, `Matrix3x2`, `Matrix4x4`, `Rect` used by Windows graphics APIs; 0.101 adds edge-based `Rect` | `[V]` `[S5]` `[S6]` `[S3]` |
| `windows-text` | **0.101.0** | 2026-11-30 | First functional release; DirectWrite font loading, layout, measurement, hit testing, glyph rasterization; does **not** draw — use `windows-canvas` or your own renderer. Optional, new; verify maturity before depending on it | `[V]` `[S8]` `[S3]` |
| `windows-services` | **0.101.0** | 2026-11-30 | Microsoft service-process crate in the `windows-rs` family; updated bindings, no major public API changes in 0.101 | `[V]` `[S17]` `[S3]` |
| `windows-service` | **0.8.1** | 2026-05-08 | Mullvad’s independent service crate; depends on `windows-sys ^0.61`, MSRV 1.71 | `[V]` `[S18]` |

**Recommendation `[P]`:** depend on `windows` 0.101 directly. Use `windows::core` (the re-export of `windows-core`) unless a separate crate needs COM authoring types without depending on the umbrella `windows` crate; then add `windows-core = "0.101"`. Add `windows-numerics = "0.101"` only if renderer code names `Vector2`, `Matrix3x2`, `Rect`, etc. directly. `windows-text` is optional and should be evaluated in a spike rather than assumed for the first milestone. `[P]` based on `[S3]` `[S4]` `[S6]` `[S8]`.

#### Feature flags for the Win32 surface

Feature names follow namespaces, and enabling a feature pulls its parent feature(s); supporting types may require additional features. Feature availability does **not** guarantee the API exists on the running OS, so runtime checks are still required for anything newer than the 22H2 baseline. `[V]` `[S1]` `[S2]`

| Feature | Use in `taskmgr-rs` | Source |
|---|---|---|
| `Win32_Foundation` | `HWND`, `HANDLE`, `RECT`, `FILETIME`, `WIN32_ERROR`, `CloseHandle`, base types | `[V]` `[S2]` |
| `Win32_System_Com` | `CoInitializeEx`, `CoCreateInstance`, COM for Direct2D/UIA | `[V]` `[S2]` `[S40]` |
| `Win32_UI_WindowsAndMessaging` | `CreateWindowExW`, message loop, window messages, monitors, `PrintWindow`/window metrics | `[V]` `[S2]` `[S54]` |
| `Win32_UI_Input_KeyboardAndMouse` | Keyboard/mouse handling, hotkeys, `SendInput` for tests | `[V]` `[S2]` |
| `Win32_UI_HiDpi` | Per-monitor DPI awareness and DPI changes | `[V]` `[S2]` `[S56]` |
| `Win32_Graphics_Direct2D` | Direct2D factories, render targets, brushes, geometries, `EndDraw` | `[V]` `[S2]` `[S7]` |
| `Win32_Graphics_Direct2D_Common` | Common D2D types/helpers; feature graph enables `Win32_Graphics_Direct2D` | `[V]` `[S2]` |
| `Win32_Graphics_DirectWrite` | DirectWrite text formats/layout when not using `windows-text` | `[V]` `[S2]` `[S7]` |
| `Win32_Graphics_Dwm` | `DwmFlush`, composition timing; frame pacing/measurement | `[V]` `[S2]` `[S112]` |
| `Win32_Graphics_Dxgi`, `Win32_Graphics_Dxgi_Common` | Only if using a DXGI swap chain for D2D presentation instead of `ID2D1HwndRenderTarget` | `[V]` `[S2]` `[S7]` |
| `Win32_Graphics_Gdi` | Screenshot capture (`BitBlt`, `GetDIBits`), fallback rendering/interop | `[V]` `[S2]` `[S56]` |
| `Win32_System_Threading` | `GetProcessTimes`, `GetSystemTimes`, `OpenProcess`, sampler thread/process APIs | `[V]` `[S2]` `[S127]` `[S128]` |
| `Win32_System_ProcessStatus` | `GetProcessMemoryInfo`, `PROCESS_MEMORY_COUNTERS_EX` | `[V]` `[S2]` `[S110]` `[S111]` |
| `Win32_System_Diagnostics_ToolHelp` | `CreateToolhelp32Snapshot`, `Process32FirstW/NextW` | `[V]` `[S2]` |
| `Win32_System_Performance` | `QueryPerformanceCounter`, `QueryPerformanceFrequency`; PDH if used later | `[V]` `[S2]` `[S109]` |
| `Win32_System_SystemInformation` | System/processor information | `[V]` `[S2]` |
| `Win32_UI_Accessibility` | UIA client **and** provider interfaces (`IUIAutomation`, `IRawElementProviderSimple`, `UiaReturnRawElementProvider`, etc.) | `[V]` `[S2]` `[S39]` `[S51]` |
| `Win32_Security` | Token/elevation checks and access-control helpers | `[V]` `[S2]` |
| `Win32_System_Registry` | Theme/registry reads if needed; settings should stay in JSON | `[V]` `[S2]` |

**Direct2D/DirectWrite notes.** The official `windows-rs` Direct2D sample uses `Foundation_Numerics`, `Win32_System_Com`, `Win32_Foundation`, `Win32_Graphics_Direct2D`, `Win32_Graphics_Direct3D11`, `Win32_Graphics_Dxgi`, `Win32_System_Performance`, and `Win32_UI_Animation`; it renders Direct2D into a DXGI swap-chain surface backed by Direct3D 11. `[V]` `[S7]` For a Task Manager-like app, `ID2D1HwndRenderTarget` is a simpler starting point, while the DXGI swap-chain route gives more control over composition and frame pacing; choose after a rendering spike. `[P]` based on `[S7]`. `windows-text` 0.101 can replace hand-rolled DirectWrite layout if its new API holds up; it requires Windows 10 1703+ and interoperates with Direct2D/DirectWrite through `as_interface`/`to_interface`. `[V]` `[S8]`

**Do not mistake preview crates for stable foundations.** The 0.101 release notes describe `windows-reactor` as still a preview and shipping new `windows-text`/`windows-canvas` crates. `[V]` `[S3]` `[P]`: avoid `windows-reactor` for the first release; keep the app on direct Win32 + `windows` 0.101 bindings.

### 1.2 Alternatives and why not (brief)

| Option | Current version (2026-12-28) | Pros | Cons for this project | Source |
|---|---|---|---|---|
| **Native Win32 + Direct2D/DirectWrite** (chosen) | `windows` 0.101.0 | Minimal runtime, native window/tray/input behavior, direct control of sampling, rendering, and accessibility; no WebView | More `unsafe`/COM code; custom UIA provider, layout, text, hit-testing, animation must be built; manual DPI/theme handling | `[V]` `[S1]` `[S49]` `[S50]`; tradeoff `[P]` |
| **eframe/egui** | `eframe` **0.38.1**, `egui` **0.38.1** (2026-12-15); MSRV **1.95** | Fast UI iteration, immediate-mode, cross-platform; good for developer tools | Not Win32-native look/behavior; different accessibility path; pulls a larger graphics/windowing dependency graph; MSRV 1.95 is newer than the Windows stack’s 1.85 | `[V]` `[S9]` `[S10]` `[S1]`; fit `[P]` |
| **Tauri** | Stable **2.13.1** (2026-12-12); **3.0.0-alpha.7** pre-release; MSRV **1.92** | Web frontend, strong app bundling/plugin ecosystem | WebView2 runtime and multi-process web engine are poor fit for a low-memory, always-on system monitor; larger attack surface; Windows integration via webview | `[V]` `[S11]`; fit `[P]` |
| **`windows-reactor` / Windows App SDK** | Preview in `windows-rs` 0.101 | Higher-level WinUI-style controls, but preview | Preview API and Windows App Runtime dependency; churn risk | `[V]` `[S3]`; fit `[P]` |

**Decision `[P]`:** native Win32 + Direct2D/DirectWrite. If schedule risk dominates, eframe is the fallback; Tauri is not recommended for this workload. `[P]` based on `[S9]` `[S11]` `[S49]`.

### 1.3 Utility crates (verified versions)

| Crate | Latest verified | Published | Role / recommendation | Source |
|---|---|---|---|---|
| `serde` | **1.0.230** | 2026-12-08 | Settings serialization; enable `derive`; MSRV 1.71 | `[V]` `[S12]` |
| `serde_json` | **1.0.157** | 2026-12-07 | Human-readable, versioned settings file; MSRV 1.71 | `[V]` `[S13]` |
| `thiserror` | **2.0.27** | 2026-12-28 | Typed error enums for core/domain code; MSRV 1.77. Very fresh release; pin via lockfile | `[V]` `[S14]` |
| `tracing` | **0.1.45** | 2026-12-14 | Structured spans/events; no async runtime required; MSRV 1.71 | `[V]` `[S15]` |
| `tracing-subscriber` | **0.3.24** | 2026-12-14 | `fmt`/env-filter subscriber for stderr/file logs; MSRV 1.71 | `[V]` `[S16]` |
| `windows-service` | **0.8.1** | 2026-05-08 | Optional only if a real Windows service is later needed; not a GUI dependency | `[V]` `[S18]` |
| `windows-services` | **0.101.0** | 2026-11-30 | Microsoft alternative for service processes, version-aligned with `windows` 0.101 | `[V]` `[S17]` |
| `embed-resource` | **3.0.12** | 2026-10-06 | Build-script resource compiler for icon/manifest/`VERSIONINFO`; MIT, MSRV 1.76 | `[V]` `[S98]` |
| `winresource` | **0.1.34** | 2026-10-12 | Alternative for PE metadata/icons; fork of unmaintained `winres`; needs `rc.exe` on MSVC | `[V]` `[S99]` |
| `winres` | 0.1.12 | 2021-09-28 | **Avoid:** unmaintained; `winresource` README says it no longer works on Rust 1.61+ | `[V]` `[S99]` |
| `uiautomation` | **0.26.0** | 2026-12-12 | Dev-only UIA test helper; wraps `windows`/`windows-core` 0.101; optional `screenshot` feature | `[V]` `[S42]` `[S43]` |
| `criterion` | **0.8.2** | 2026-02-04 | Dev-only microbenchmarks for pure logic; MSRV 1.86; last three stable Rust releases supported | `[V]` `[S113]` |
| `accesskit_windows` | **0.35.3** | 2026-12-06 | Optional accessibility adapter exposing an AccessKit tree through UIA; currently depends on `windows ^0.62` / `windows-core ^0.62`, so it would duplicate the 0.101 `windows` stack unless/until updated | `[V]` `[S52]` `[S1]` |

**Why these utility crates `[P]`:**

- **`serde` + `serde_json`:** settings are small and user-editable; JSON plus a schema/version field is easy to inspect and migrate. Use `#[serde(default)]`, validate ranges, and write atomically (temp file + replace) rather than truncating in place. `[P]`; crate facts `[S12]` `[S13]`.
- **`thiserror`:** domain/core APIs return typed errors (`Win32`, `Io`, `Settings`, `AccessDenied`); convert HRESULT/Win32 errors at the boundary and preserve context. `[P]`; crate facts `[S14]`.
- **`tracing` + `tracing-subscriber`:** production code uses structured telemetry, not `println!`; Microsoft’s Pragmatic Rust Guidelines explicitly prefer telemetry in production (`M-LOG-NOT-PRINT`). `[V]` `[S117]`; crate facts `[S15]` `[S16]`.
- **No `anyhow` in core:** keep typed errors in the reusable core; if the binary wants ergonomic error aggregation, that is a separate choice. `[P]`; ANSSI warns universal error wrappers should not replace contextual error types in libraries/complex systems `[V]` `[S118]`.
- **No `tokio`:** sampling is a periodic blocking loop (`OpenProcess`/`GetProcessTimes`/`GetProcessMemoryInfo` + sleep/wait), rendering must happen on the Win32 UI thread, and there is no network I/O. A dedicated sampler thread with `std::sync::mpsc`/atomics plus `PostMessageW`/`WM_TIMER` avoids a runtime dependency and makes shutdown deterministic. `[P]`; Win32 message loop/UI Automation model `[S39]` `[S40]`.
- **No `windows-service`/`windows-services` in the GUI binary:** Task Manager should run as a normal user app. If a background collector is later required for history when the UI is closed, isolate it in a separate least-privilege service and evaluate `windows-services` 0.101.0 for version alignment or `windows-service` 0.8.1 for its independent API. `[P]`; crate facts `[S17]` `[S18]`; service/UI isolation guidance `[V]` `[S64]` `[S121]`.

### 1.4 Sketch `Cargo.toml` (not compiled; template)

```toml
[package]
name = "taskmgr-rs"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"          # windows 0.101 MSRV; CI pins 1.101.0
license = "MIT"
repository = "https://github.com/fazulfi/taskmgr-rs"
description = "Native Windows Task Manager rewrite in Rust"

[dependencies]
windows = { version = "0.101", features = [
  "Win32_Foundation",
  "Win32_System_Com",
  "Win32_UI_WindowsAndMessaging",
  "Win32_UI_Input_KeyboardAndMouse",
  "Win32_UI_HiDpi",
  "Win32_UI_Accessibility",
  "Win32_Graphics_Direct2D",
  "Win32_Graphics_Direct2D_Common",
  "Win32_Graphics_DirectWrite",
  "Win32_Graphics_Dwm",
  "Win32_Graphics_Dxgi",
  "Win32_Graphics_Dxgi_Common",
  "Win32_Graphics_Gdi",
  "Win32_System_Threading",
  "Win32_System_ProcessStatus",
  "Win32_System_Diagnostics_ToolHelp",
  "Win32_System_Performance",
  "Win32_System_SystemInformation",
  "Win32_Security",
] }
# Add windows-core = "0.101" only if implementing COM interfaces directly.
# Add windows-numerics = "0.101" only if naming Vector2/Matrix3x2/Rect directly.
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
thiserror = "2.0.27"
tracing = "0.1.45"
tracing-subscriber = { version = "0.3.24", features = ["env-filter"] }

[build-dependencies]
embed-resource = "3.0.12"

[dev-dependencies]
uiautomation = "0.26.0"
criterion = "0.8.2"

[[bench]]
name = "sampling"
harness = false

[profile.release]
lto = "thin"
codegen-units = 1
panic = "abort"   # app binary only; do not expose Rust unwinding across FFI
```

> **Template warning `[U]`:** this `Cargo.toml` is an uncompiled sketch. Feature names are easy to misspell and some features imply others; confirm every feature/API pair against docs.rs and `cargo check` in CI before freezing it. `[V]` feature naming rules `[S1]` `[S2]`.

---

## 2. Toolchain, lint, supply chain, and CI commands

### 2.1 MSVC toolchain on Windows 11

- Rust **1.101.0** is the current stable release (2026-12-24). `[V]` `[S19]`
- `x86_64-pc-windows-msvc` is a **Tier 1 with host tools** target. `[V]` `[S21]`
- MSVC targets require a linker, libraries, and Windows API import libraries from Visual Studio/MSVC Build Tools; the rustup book recommends “Desktop development with C++” or the individual components **MSVC v143 x64/x86 build tools** and **Windows 11 SDK**. `[V]` `[S20]`
- `rustup` on Windows defaults to the MSVC ABI; add the explicit target with `rustup target add x86_64-pc-windows-msvc`. `[V]` `[S20]`
- **Smart App Control caveat:** Microsoft’s Rust setup page warns that the Rust toolchain for Windows is not Authenticode-signed, so on a device with Smart App Control enabled, `cargo`, `rustc`, and build-script binaries can be blocked (`Application Control policy has blocked this file`). Dedicated CI runner images must account for this (e.g., Smart App Control off on the isolated runner VM, or a documented exception), and this should be treated as a security tradeoff. `[V]` `[S22]`; operational mitigation `[P]`.
- **Runner OS:** 22H2 is the app’s minimum API baseline, not a good CI OS image. Windows 11 **22H2 reached end of servicing on 2025-10-14** for all editions. `[V]` `[S107]` Run the CI VM on a currently supported Windows 11 release (25H2/26H2 as of late 2026) and keep it patched. `[V]` `[S108]`; policy `[P]`.

**`rust-toolchain.toml` (template):**

```toml
[toolchain]
channel = "1.101.0"
profile = "minimal"
components = ["rustfmt", "clippy"]
targets = ["x86_64-pc-windows-msvc"]
```

`rust-toolchain.toml` is the rustup toolchain override file; `RUSTUP_TOOLCHAIN` can override it for a job without mutating machine-global rustup settings. `[V]` `[S125]`

### 2.2 Caching with `Swatinem/rust-cache`

- Latest verified: **v2.9.3** (2026-10-20), tag commit `d1527c8f67ef9af357290475d4af4b0fab8f12e0`. `[V]` `[S24]`
- It caches `~/.cargo` (installed binaries, registry, git deps) and `./target` dependency artifacts, keyed by job id, rustc version/host/hash, `Cargo.lock`/`Cargo.toml`/`rust-toolchain`/`.cargo/config.toml`, and selected env vars. `[V]` `[S23]`
- It only caches dependencies, cleans unused dependencies/incremental artifacts, and is more effective with a committed `Cargo.lock`. `[V]` `[S23]`
- **Self-hosted caveat:** the README’s “Known issues” says cache cleaning removes files in `~/.cargo/bin` that existed before the action ran, which can break long-running self-hosted runners; set `cache-bin: "false"` if the runner’s toolchain must survive. `[V]` `[S23]`
- Cache limits: GitHub caches are limited to 10 GB total; base-branch caches are available to PRs but not across unrelated branches. `[V]` `[S23]`
- **Recommendation `[P]`:** save caches only from `refs/heads/main` (`save-if`), set `cache-bin: "false"`, and treat caches as untrusted inputs to the extent they can be restored from PR-scoped keys. `[P]`; basis `[S23]`.

### 2.3 Test and supply-chain tools

| Tool | Latest verified | Notes for this repo | Source |
|---|---|---|---|
| `cargo-nextest` | **0.9.154** (2026-12-14), MSRV 1.91 | Process-per-test runner; supports test groups, retries, JUnit, filtersets. **Does not run doctests**; add a separate `cargo test --doc`. | `[V]` `[S25]` `[S26]` `[S27]` `[S28]` `[S29]` `[S30]` |
| `cargo-deny` | **0.22.3** (2026-12-03) | License/bans/advisories/sources checks; `--all-features check`; needs `Cargo.lock`/`deny.toml`. | `[V]` `[S31]` `[S32]` |
| `EmbarkStudios/cargo-deny-action` | v2.1.5 (bundles cargo-deny 0.22.2) | **Docker action** (`runs.using: docker`). Self-hosted reference says Docker container actions require a Linux machine + Docker, so do **not** use this action on the Windows runner. | `[V]` `[S33]` `[S61]` |
| `taiki-e/install-action` | **v2.91.11** (2026-12-27), tag commit `b36b4e6350e00acc48a8ae693c5e5a637a0b4786` | Installs prebuilt `cargo-nextest`/`cargo-deny` on Windows, verifies checksums/attestations, supports `fallback: none`; pin the action by full SHA, not the tool alias tag. | `[V]` `[S34]` `[S35]` `[S36]` |

**Nextest configuration sketch (`.config/nextest.toml`, template; validate on CI `[U]`):**

```toml
[profile.ci]
fail-fast = false
retries = 0
flaky-result = "fail"

[profile.ci.junit]
path = "junit.xml"

[test-groups]
ui-desktop = { max-threads = 1 }

[[profile.ci.overrides]]
filter = 'binary(ui_smoke)'
test-group = 'ui-desktop'
# Optional once flake data exists: retries = 1 (keep flaky-result = "fail" to surface flakes)
```

Nextest test groups provide a mutex with `max-threads = 1`, which is appropriate for tests that own the interactive desktop. `[V]` `[S27]` The `binary(name)` filterset selects the integration-test binary `tests/ui_smoke.rs`. `[V]` `[S30]` JUnit is written to `target/nextest/ci/junit.xml` when `--profile ci` is selected and `[profile.ci.junit] path` is configured. `[V]` `[S28]`

**CI command set (all executed only on CI):**

```powershell
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo deny --all-features check
cargo nextest run --workspace --all-features --locked --profile ci --no-fail-fast -E 'not binary(ui_smoke)'
cargo test --doc --workspace --all-features --locked
# On the interactive RDP runner only:
cargo nextest run --workspace --all-features --locked --profile ci --no-fail-fast -E 'binary(ui_smoke)'
```

- `cargo deny --all-features check` argument order matches cargo-deny’s documented pre-commit invocation (`--all-features`, then `check`). `[V]` `[S32]`
- Nextest does not support doctests; run them separately with `cargo test --doc`. `[V]` `[S26]`
- **Advisory-check caveat `[P]`:** a newly published RustSec advisory can turn `main` or an old PR red without a code change. Consider running `cargo deny --all-features check bans licenses sources` as the PR gate and `cargo deny check advisories` on a schedule/main job, or accept the occasional advisory failure with a documented exception process. Basis: cargo-deny supports individual checks (`check licenses`, `check bans`, `check advisories`, `check sources`) `[V]` `[S32]`; policy `[P]`.
- **`deny.toml`:** initialize with `cargo deny init`, allow only permissive licenses compatible with MIT distribution (at minimum MIT and Apache-2.0; add Unicode-3.0/BSD/ISC only as actual dependency output requires), deny unknown registries/git sources, and review duplicate crate versions. `[P]`; cargo-deny workflow `[S32]`.
- **`cargo fmt` / Clippy:** Microsoft’s Pragmatic Rust Guidelines call for static verification (compiler lints, Clippy, rustfmt, `cargo-audit`, etc.) as check-in gates. `[V]` `[S117]`

---

## 3. Testing strategy and UI automation for native Win32

### 3.1 Test pyramid

| Layer | Runs on | Scope and examples | Rules |
|---|---|---|---|
| **1. Pure logic unit tests** | GitHub-hosted `windows-latest` (fast) | CPU% delta math (remember `GetSystemTimes` kernel time **includes idle**), memory formatting, sort/filter/search, settings serde round-trip/migration, sampling scheduler with fake clock, graph scaling, PID identity validation | No Win32 calls; deterministic; inject clocks/providers; run in parallel |
| **2. Win32 integration tests** | GitHub-hosted `windows-latest` | Spawn helper child processes; `CreateToolhelp32Snapshot`/`Process32FirstW`/`Process32NextW`; `OpenProcess` + `GetProcessTimes`/`GetProcessMemoryInfo`; handle cleanup; access-denied paths; PID reuse guard (creation time); DPI/registry/theme helpers | Serialize tests that touch global state with nextest test groups; close handles in RAII; no desktop assumptions |
| **3. UI smoke tests** | Self-hosted RDP runner only, after approval | Launch real exe; wait for main window; assert UIA tree (AutomationIds, ControlTypes, Names, patterns); invoke tabs/buttons; verify graph/list updates; capture screenshot on failure; assert non-blank/region invariants | Serialized (`ui-desktop` group); event-based waits; fixed DPI/theme/resolution; kill process tree on drop; artifacts on failure |
| **4. Packaging smoke tests** | Self-hosted RDP runner only, after approval | Portable ZIP: extract, launch, close, delete. MSI: `msiexec /i ... /qn /norestart /L*V`, verify install + launch + uninstall + cleanup; check file version/ARP entry | Per-user MSI to avoid UAC; fail on unexpected exit codes; always uninstall in `finally` |

**Evidence:** UIA is specifically designed for automated testing and exposes control patterns/properties across Win32/WPF/WinForms `[V]` `[S37]` `[S38]`; `GetSystemTimes` kernel time includes idle `[V]` `[S127]`; `GetProcessTimes` requires query rights and returns 100 ns FILETIME units `[V]` `[S128]`; `GetProcessMemoryInfo` fills `PROCESS_MEMORY_COUNTERS`/`_EX` `[V]` `[S110]` `[S111]`; `msiexec /i`, `/x`, `/qn`, `/norestart`, logging options `[V]` `[S97]`; nextest test groups `[V]` `[S27]`.

### 3.2 UI Automation: the critical architectural prerequisite

**If the UI is custom-drawn with Direct2D (no real child HWND controls), Windows UI Automation does not automatically see the controls.** Microsoft states:

- Standard Win32/Windows Forms/WPF controls have built-in UIA providers; **custom controls require you to implement UIA providers** to be accessible to assistive technology. `[V]` `[S49]`
- Without a provider/proxy, a custom control “is largely opaque to UI Automation, which can supply only basic information available from the window handle (HWND), such as the control location.” `[V]` `[S49]`
- A server-side provider handles `WM_GETOBJECT` with `UiaRootObjectId` and returns `IRawElementProviderSimple` through `UiaReturnRawElementProvider`; complex controls implement `IRawElementProviderFragment`/`FragmentRoot`, control patterns (e.g., Invoke), and events. `[V]` `[S50]` `[S51]`

**Implication `[P]`:** choose one of these before UI tests are written:

1. **Real HWND child controls where practical** (e.g., standard buttons/tabs/list views) and custom-draw only the graph/canvas. This gets baseline UIA for free. `[P]` based on `[S49]`.
2. **Implement a UIA provider for custom controls** using `windows` 0.101 (`Win32_UI_Accessibility`, `#[implement]`, `IRawElementProviderSimple`/`Fragment`/patterns, `UiaReturnRawElementProvider`). This is required anyway for screen-reader accessibility, not just tests. `[V]` interfaces `[S50]` `[S51]`; effort `[P]`.
3. **AccessKit** (`accesskit_windows` 0.35.3) exposes an AccessKit tree through UIA and is designed for immediate-mode/custom-rendered UI. Caveat: as of 2026-12-28 it depends on `windows ^0.62`/`windows-core ^0.62`, so it would duplicate the 0.101 stack (compile time/binary size) unless updated. `[V]` `[S52]` `[S53]` `[S1]`

**Design for testability `[P]`:**

- Give every interactive/assertable element a **stable `AutomationId`** (e.g., `Processes.Tab`, `Processes.SearchBox`, `Processes.List`, `Performance.Cpu.Graph`, `Processes.EndTask.Button`). Microsoft notes `AutomationId` is language-independent and unique among siblings, but is **not guaranteed stable across application releases** — since we own the app, treat IDs as a public contract and version them. `[V]` `[S37]`; contract policy `[P]`.
- Prefer `AutomationId` + `ControlType` + supported patterns over localized `Name`; `Name` is localized and not unique. `[V]` `[S37]`
- Expose `Invoke`, `SelectionItem`, `Toggle`, `RangeValue`, `ExpandCollapse`, `Grid`/`Table`/`List` patterns where semantically appropriate; tests call patterns instead of clicking coordinates. `[V]` `[S37]` `[S50]`
- Raise structure/property events when rows/values change so UIA clients can wait instead of sleeping. `[V]` `[S50]`
- Respect high contrast/system colors; custom-drawn UI should follow Windows accessibility best practices (programmatic access, no hard-coded colors, system contrast settings). `[V]` `[S123]`

### 3.3 UIA client options in Rust

**Option A (recommended): raw `windows` crate** — `CoInitializeEx`, `CoCreateInstance(&CUIAutomation, None, CLSCTX_INPROC_SERVER)`, `ElementFromHandle(hwnd)`, `FindFirst/FindAll` with property conditions, tree walkers, pattern interfaces. `[V]` `[S39]` `[S41]`; official sample uses `Win32_System_Com`, `Win32_UI_Accessibility`, and WinRT `UI_UIAutomation` `[V]` `[S40]`.

**Option B: `uiautomation` 0.26.0 wrapper** — depends on `windows` 0.101, initializes COM MTA, provides `UIAutomation`, `UIElement`, matchers, patterns, optional screenshot feature. `[V]` `[S42]` `[S43]` Use as a dev-dependency for tests to reduce unsafe COM boilerplate; keep the production app free of it.

Sketch (not compiled; API names per docs `[U]` until CI compiles):

```rust
// tests/ui_smoke.rs — template only
use uiautomation::UIAutomation;

#[test]
fn main_window_exposes_processes_tab() {
    // Launch the app under test via std::process::Command / CreateProcessW,
    // wait for its main window HWND with a bounded timeout.
    let hwnd = launch_and_wait_for_main_window(/* ... */);

    let automation = UIAutomation::new().expect("COM/UIA init");
    let window = automation.element_from_handle(hwnd.into()).expect("UIA root");

    let tab = automation
        .create_matcher()
        .from_ref(&window)
        .depth(4)
        .automation_id("Processes.Tab")
        .timeout(5_000)
        .find_first()
        .expect("Processes tab exposed via UIA");

    // Prefer control patterns over mouse coordinates.
    // tab.get_pattern::<InvokePattern>()?.invoke()?;
    assert!(tab.get_name().is_ok());
}
```

**FlaUI / WinAppDriver / Appium:**

| Tool | Status (2026-12-28) | Verdict |
|---|---|---|
| **FlaUI** | .NET wrapper over UIA2/UIA3; latest GitHub release **v5.0.0** (2025-02-25); a 6.0.0 changelog entry exists but no 6.0.0 package/release was observed (secondary source) `[V]` `[S44]` `[U]` `[S45]` | Good if the test team is C#/.NET; adds a second language/toolchain. Not needed for a Rust repo. |
| **WinAppDriver** | Microsoft’s WebDriver server; last stable release 1.2.1 (2020) / 1.3 RC (2021); Appium’s Windows driver README says WinAppDriver “has not been maintained by Microsoft for years” `[V]` `[S46]` `[S47]` | Do not build new tests on it. |
| **Appium Windows Driver** | Archived/deprecated; incompatible with Appium 4; points to Appium WinCore Driver `[V]` `[S47]` | Do not use. |
| **Appium WinCore Driver** | New Appium driver using Windows UIA APIs (created 2026-03) `[V]` `[S48]` | Only if Appium ecosystem is a hard requirement; otherwise in-repo Rust UIA tests are simpler. |

**Recommendation `[P]`:** in-repo Rust UIA smoke tests using `uiautomation` 0.26.0 (or raw `windows` 0.101 for lower-level control). Do not introduce WinAppDriver; only consider FlaUI if a C# test suite is independently justified. `[P]` based on `[S44]` `[S46]` `[S47]`.

### 3.4 Screenshots and visual smoke checks

- **`PrintWindow`** copies a window into a DC; it is synchronous/blocking and the target app handles `WM_PRINT`/`WM_PRINTCLIENT`. Official docs document `PW_CLIENTONLY`; `PW_RENDERFULLCONTENT` (`0x2`) is present in headers and used by Chromium to capture DirectComposition content starting Windows 8.1, but it is not described on the official `PrintWindow` page. `[V]` `[S54]` `[S55]` Treat full-content capture of a Direct2D window as **[U] needs a spike on the runner**; test both `PW_CLIENTONLY | PW_RENDERFULLCONTENT` and screen `BitBlt`.
- A Rust crate (`win-screenshot`) shows the standard pattern: `PrintWindow(hwnd, dc, PW_CLIENTONLY | PW_RENDERFULLCONTENT)` plus `GetDIBits`, or `BitBlt` from the window/screen DC. `[V]` `[S56]`
- **`BitBlt` from the screen** only works in an interactive, unlocked desktop; it is a last-resort fallback and may capture overlapping windows. `[P]`; interactive-session requirement `[V]` `[S64]` `[S65]`.
- **`Windows.Graphics.Capture`** is the modern WinRT/D3D11 capture path and can capture GPU-rendered content; the documented flow uses the system picker/consent UI and draws a capture border. `[V]` `[S57]` `[S58]` Using it headlessly in CI may require a picker substitute or `TryCreateFromWindowId` and access/consent handling; **[U] spike**, not a first-milestone dependency.
- **Visual smoke policy `[P]`:**
  - Gate on **structural/UIA assertions** plus coarse visual invariants: non-blank image, expected client dimensions, expected background/theme color in known regions, graph canvas contains non-background pixels after data arrives, selected row highlight exists.
  - Save full-window PNGs for **every UI test failure** (and optionally a small passing set) as artifacts; review golden images manually when UI changes.
  - If doing golden-image diffs, pin theme (light/dark), DPI (100%), resolution, font scaling, and GPU/WARP mode; use a perceptual/tolerant diff and a small region (not full-window exact match) because RDP/GPU/font antialiasing varies. `[P]`
  - Prefer `GetWindowRect`/client-area crop and `PW_CLIENTONLY` for stable dimensions. `[V]` `[S54]` `[S56]`

### 3.5 Flake control and cleanup

- Wait on events/UIA conditions/window messages with bounded timeouts; never use fixed sleeps as the primary synchronization. `[P]`; UIA events exist for this `[V]` `[S50]`.
- Every UI test launches with an isolated settings directory (e.g., `TASKMRG_SETTINGS_DIR` temp dir), fixed window size, animations disabled, and a unique process; `Drop` kills the process tree if the test panics. `[P]`
- Serialize UI tests with nextest’s `ui-desktop` test group (`max-threads = 1`). `[V]` `[S27]`
- Do not hide flakes: nextest supports retries and `flaky-result = "fail"`; use retries only for diagnostics, not to turn a red gate green. `[V]` `[S29]`
- Upload `target/nextest/ci/junit.xml` and screenshots/logs with `if: ${{ !cancelled() }}` / `if: failure()`; artifacts are immutable per upload and default retention is 90 days, so set a shorter `retention-days`. `[V]` `[S28]` `[S85]`; pattern `[P]`.

---

## 4. Self-hosted Windows RDP runner on GitHub Actions

### 4.1 Interactive desktop requirement (Session 0 problem)

- **Windows services cannot directly interact with a user as of Windows Vista.** `[V]` `[S64]`
- Services run in a non-interactive window station (Session 0); processes created by a service cannot display a UI. `[V]` `[S65]` `[S64]`
- The GitHub Actions runner on Windows can be installed as a service or run interactively. `config.cmd --help` documents `run.cmd` as “Runs the runner interactively”; the service option is `--runasservice`. `[V]` `[S69]` `[S63]`
- Community reports confirm the failure mode: with the runner as a service, Notepad launches but is invisible; running `run.cmd` in the logged-in user session shows the UI. `[V]` `[S67]`
- An RDP/console session can host UI tests, but the session must stay interactive/unlocked; an SEP field report found that keeping the RDP session alive for the test run was required for reliable screenshots, and a disconnected session produced blank screenshots. `[V]` (secondary field report) `[S66]`; exact behavior on our VM **[U]**.
- UIA does **not** enable communication between processes started by different users. `[V]` `[S124]` The test process, app under test, and runner must run as the same logged-in user/session.

**Rule `[P]`:** the `taskmgr-rdp` runner must run in an interactive desktop session under a dedicated logged-in user. Do not use `--runasservice` for the UI runner.

### 4.2 Runner setup runbook (recommended `[P]`)

1. **Dedicated VM:** Windows 11 x64, currently supported release (25H2/26H2), fully patched; no personal accounts, SSH keys, cloud tokens, signing keys, or repository secrets. `[V]` 22H2 EOL `[S107]`; isolation `[V]` `[S59]`.
2. **Dedicated local user** (standard user if possible; per-user MSI avoids admin needs). Use a unique strong password. If auto-logon is used, protect the VM disk (BitLocker) and restrict console/RDP access. `[P]`
3. **Interactive logon:** either (a) auto-logon to the console session and start the runner at logon via Task Scheduler, or (b) keep an RDP session logged in and start the runner there. Do not close/disconnect the session while jobs can run. `[P]`; auto-logon/console approach described in field report `[V]` (secondary) `[S66]`.
4. **Start the runner interactively:** register without `--runasservice`, then run `run.cmd` from the logged-in session (or a Task Scheduler “At log on” task in that user’s context). `[V]` `[S69]` `[S63]`; scheduled-task wrapper `[P]`.
5. **Labels:** default labels are `self-hosted`, `windows`, `x64`; pass `--labels taskmgr-rdp` to add the custom label so the exact tuple `[self-hosted, windows, x64, taskmgr-rdp]` matches. `[V]` `[S61]` `[S62]`.
6. **Display/desktop stability:** fixed resolution and 100% DPI, screensaver off, lock screen disabled for the runner user, sleep/display-off disabled, fixed light/dark theme, animations off, fixed power plan. `[P]`; DPI awareness APIs exist (`Win32_UI_HiDpi`) `[V]` `[S2]`.
7. **Smart App Control / Defender:** account for Smart App Control blocking unsigned `rustc`/`cargo` (`[V]` `[S22]`); do not add broad Defender exclusions on a runner exposed to untrusted code. `[P]`
8. **RDP exposure:** restrict TCP 3389 to a VPN/admin network; enable NLA; do not expose RDP to the public internet; use a separate admin account; audit logons. `[P]`; least-privilege guidance `[V]` `[S59]` `[S122]`.
9. **Runner updates:** keep `actions/runner` current; GitHub stops assigning jobs if a runner is not updated within 63 days of a newer version. Latest verified **v2.339.1** (2026-12-16), which also fixes a Windows `--runasservice` issue. `[V]` `[S61]` `[S68]` `upload-artifact` v6+ requires runner ≥ 2.327.1; v2.339.1 satisfies that. `[V]` `[S129]`
10. **Optional split:** run a second, service-mode runner labeled `taskmgr-build` for non-UI jobs, and keep `taskmgr-rdp` interactive only for UI/packaging smoke. `[P]`; not required for MVP.

Registration sketch (run on the VM; registration token is short-lived, never commit it):

```powershell
# Example only — do not run from this planning machine.
mkdir C:\actions-runner; cd C:\actions-runner
# Download/extract the runner zip from the GitHub "New self-hosted runner" page.
.\config.cmd --unattended `
  --url https://github.com/fazulfi/taskmgr-rs `
  --token $env:RUNNER_REGISTRATION_TOKEN `
  --name taskmgr-rdp-01 `
  --work C:\actions-runner\_work `
  --labels taskmgr-rdp
# Interactive mode for UI tests:
.\run.cmd
```

`config.cmd` on Windows asks whether to install as a service; choose **No** for the interactive runner. `[V]` `[S60]` `[S63]` `[S69]`

### 4.3 Labels, `runs-on`, concurrency, permissions, timeouts, artifacts

- **Labels are cumulative:** a job with `runs-on: [self-hosted, ...]` is wrong; use `[self-hosted, windows, x64, taskmgr-rdp]`; the runner must have **all** labels, and `self-hosted` should be first. `[V]` `[S62]` `[S78]`
- **Routing:** GitHub assigns an online idle matching runner; if not picked up within 60 s the job is re-queued; if no runner matches, the job queues up to 24 h. `[V]` `[S61]`
- **Concurrency:** `concurrency.group` serializes workflows sharing the group; `cancel-in-progress: false` prevents a new run from killing a running UI job on the single persistent runner. `[V]` `[S80]` Use a global group (`taskmgr-rdp-runner`) for the self-hosted job. `[P]`
- **Timeouts:** job `timeout-minutes` defaults to 360 min; set an explicit smaller value (e.g., 30 for build-test, 45 for RDP UI/packaging) so a hung UI test cannot hold the only runner for hours. `[V]` `[S78]`; values `[P]`.
- **Permissions:** top-level `permissions: {}` and job-level `contents: read` is stricter than `permissions: read-all`; see §5.3. `[V]` `[S78]`; policy `[P]`.
- **Artifacts:** `actions/upload-artifact@v7.0.2` (tag SHA `cf430e030ddbb5b0abf93d22962f4752f3646cd9`); artifacts are immutable, names must be unique per job/upload, `if-no-files-found` controls missing evidence, `retention-days` 1–90. `[V]` `[S85]`
- **Screenshots as artifacts:** upload UI screenshots/logs on failure with `if: failure()`, and JUnit/packaging logs on `!cancelled()`; use names containing `github.run_id` and `github.run_attempt` so reruns are unambiguous. `[P]`; semantics `[V]` `[S85]`.

### 4.4 Manual approval gate for fork PRs: design and honest limits

**The layered design `[P]`:**

1. **Repository-level workflow approval (mandatory outer gate):** Settings → Actions → General → “Approval for running fork pull request workflows from contributors” → **“Require approval for all external contributors”**. A maintainer with write access must approve the workflow run before any job executes; runs awaiting approval expire after 30 days. `[V]` `[S72]` `[S73]`
   - Do **not** rely on “first-time contributors” only: GitHub warns that someone who has had any commit/PR merged no longer needs approval, so an innocuous typo PR can bypass it. `[V]` `[S72]`
2. **Environment required reviewers (second gate for the self-hosted job):** create environment `taskmgr-rdp-fork-pr` with required reviewers (up to 6 users/teams, at least read access; one approval suffices), **Prevent self-review**, disallow admin bypass, and **no environment secrets**. A job referencing an environment does not start until all protection rules pass; this happens before the job is sent to a runner. `[V]` `[S74]` `[S76]` `[S77]`
   - **Deployment branch rule:** required-reviewer environments restrict which `GITHUB_REF` may use them. If `taskmgr-rdp-fork-pr` is restricted to `main`/protected branches, PR jobs (`refs/pull/N/merge`) cannot run. GitHub docs explicitly say adding `refs/pull/*/merge` allows pull-request workflows to use the environment. Configure `taskmgr-rdp-fork-pr` with **No restriction** or a rule that includes `refs/pull/*/merge`. `[V]` `[S74]`
   - `deployment: false` on the job avoids creating deployment objects but **still enforces required reviewers** and wait timers. `[V]` `[S74]` `[S75]`
3. **Dynamic environment selection:** a small `classify` job computes `is_untrusted` from event metadata (fork or `dependabot[bot]`) and outputs `environment = taskmgr-rdp-fork-pr` for untrusted PRs, `taskmgr-rdp-internal` otherwise. `jobs.<job_id>.environment` supports the `needs` context, so the `rdp-ui-smoke` job can use `environment.name: ${{ needs.classify.outputs.environment }}`. `[V]` context availability `[S79]`; workflow syntax not executed here **[U]**.
4. **Separate internal environment:** `taskmgr-rdp-internal` has no required reviewers and is restricted to `main`/release tags; trusted pushes and internal PRs proceed automatically. `[P]`; env rules `[V]` `[S74]`.
5. **Label gating is optional UX, not the security boundary:** a maintainer-applied label (e.g., `rdp-approved`) can be tested with a job condition such as `contains(github.event.pull_request.labels.*.name, 'rdp-approved')`, and `pull_request` activity types include `labeled`/`unlabeled` if you need label events to re-trigger. `[V]` `[S70]` `[S134]` However, labels are mutable metadata and a fork can edit workflow conditions, so **do not rely on a label as the only gate**; keep environment required reviewers (server-enforced before the job is sent to the runner) as the enforcement layer. `[V]` `[S71]` `[S74]`; policy `[P]`.

**Critical caveat — why the environment gate alone is not enough `[V]` `[P]`:**

- `pull_request` workflows run the workflow file from the **PR merge commit**, which a fork controls; `pull_request_target` runs the base-branch workflow but is a privileged trigger. `[V]` `[S71]`
- Therefore a malicious fork PR can **edit `.github/workflows/ci.yml` and delete the `environment:` key** (or change the environment name). The environment reviewer gate in the template is then bypassed. The repository-level **“Require approval for all external contributors”** setting is what stops that modified workflow from running before a maintainer approves it. `[V]` workflow source `[S71]`; approval setting `[S72]`; inference `[P]`.
- GitHub’s own docs warn that environment approvals/secrets on self-hosted runners do **not** make the runner isolated: “these workflows are not run in an isolated environment and are still susceptible to the same risks when run on a self-hosted runner.” `[V]` `[S59]`
- **Operational rule `[P]`:** when reviewing a fork PR’s workflow approval, inspect `.github/workflows/**` and any action/script it invokes. If the PR changes workflow files, do not approve it on the normal path; require a maintainer to land the workflow change separately, or use the trusted-workflow pattern below.
- **Stronger alternative (recommended for high-assurance, more complex):** keep a tiny default-branch workflow triggered by `workflow_run` (which always runs base-branch workflow code) and put the self-hosted job behind `taskmgr-rdp-fork-pr` required reviewers there. `workflow_run` is privileged and can access secrets/write tokens, so keep `permissions` read-only, no secrets, treat upstream artifacts as untrusted data, and still isolate the runner. `[V]` `workflow_run` warning `[S70]`; privilege separation guidance `[S71]` `[S82]`; design `[P]`.
- **Do not use `pull_request_target` to “run PR code with secrets.”** It gets the base repo’s write token and secrets; GitHub’s default policy blocks `pull_request_target` on public repos (enforcement began 2026-12-02), and `actions/checkout` v7 refuses to fetch fork PR code in `pull_request_target`/`workflow_run` workflows unless `allow-unsafe-pr-checkout: true` is explicitly set (intentionally easy to spot in review). `[V]` `[S71]` `[S131]` `[S132]`

### 4.5 Runner security hardening checklist

| Control | Action | Source |
|---|---|---|
| Scope | Repository-level runner or runner group restricted to this repository only; do not share with other repos | `[V]` `[S59]` `[S61]` |
| Ephemeral | Prefer just-in-time/ephemeral runners; if using a persistent RDP VM, reimage/snapshot-restore on a schedule and after any approved fork run | `[V]` `[S59]` `[S61]`; policy `[P]` |
| Secrets | No repository/org/environment secrets on the runner VM; no cloud CLI credentials, SSH keys, browser profiles, signing certs, PATs | `[V]` `[S59]`; policy `[P]` |
| Network | Restrict outbound to required GitHub domains and package/tool sources; block access to internal LAN/metadata services; no inbound except admin RDP over VPN | `[V]` required domains `[S61]`; policy `[P]` |
| Account | Dedicated low-privilege local user; no interactive admin day-to-day; separate admin account | `[V]` `[S122]`; policy `[P]` |
| OS/tools | Patch Windows, runner, Rust, Node actions; runner updated within 63 days; remove unused software | `[V]` `[S61]`; policy `[P]` |
| Caches/workspace | Clean workspace and `target` between jobs or use a fresh clone; do not let PR jobs write caches (`save-if` main only) | `[P]`; cache behavior `[V]` `[S23]` |
| Logs | Forward runner diagnostic logs off-box; do not log environment dumps/tokens | `[V]` `[S61]` (ephemeral logging recommendation); policy `[P]` |
| Signing | Never sign on the PR/RDP runner; use a separate tag-triggered workflow and protected `release-signing` environment on a separate runner/GitHub-hosted job | `[P]`; environment protection `[V]` `[S74]` |

---

## 5. Public-repository security

### 5.1 Threat model

A fork PR can cause **arbitrary code execution** on the self-hosted runner (via build scripts, tests, `build.rs`, proc macros, dependencies, or modified workflows). On a persistent VM, that code can persist, read anything accessible to the runner user, poison caches/workspaces, and attack later jobs. GitHub’s guidance:

- Self-hosted runners “should almost never be used for public repositories on GitHub, because any user can open pull requests against the repository and compromise the environment.” `[V]` `[S59]`
- Adding self-hosted runners docs repeat the warning: forks can run dangerous code by creating a PR that executes workflow code. `[V]` `[S60]`
- GitHub-hosted runners are ephemeral/clean VMs; self-hosted runners have no such guarantee. `[V]` `[S59]`
- OWASP recommends `Require approval for all external contributors`, ephemeral runners, no sensitive data, and network restrictions if self-hosted runners must be used with public repos. `[V]` `[S81]`
- GitHub Learn goes further: “Never use self-hosted runners with public repositories.” `[V]` `[S82]`

**Decision `[P]`:** for `fazulfi/taskmgr-rs`, either (a) accept the documented risk with the two-tier design + mandatory approval + isolated RDP VM, or (b) if maintainers cannot commit to the operational burden, move all fork-PR CI to GitHub-hosted `windows-latest` and run self-hosted UI tests only for trusted `push`/`workflow_dispatch` on `main`. Option (b) is the only design that follows GitHub’s “never” guidance. `[P]` based on `[S59]` `[S81]` `[S82]`.

### 5.2 `pull_request` vs `pull_request_target`

| Trigger | Workflow code source | Token/secrets for fork PR | Use for this repo |
|---|---|---|---|
| `pull_request` | PR merge commit (attacker can modify workflow file) `[V]` `[S71]` | Read-only `GITHUB_TOKEN`; no secrets other than token `[V]` `[S70]` `[S71]` | **Use this.** Safe on GitHub-hosted runners; on self-hosted, only behind mandatory workflow approval + environment reviewers + isolated VM `[P]` |
| `pull_request_target` | Base repository default branch `[V]` `[S71]` | Base repo write token + repo/org secrets `[V]` `[S71]` | **Avoid.** Default policy blocks it on public repos; only for metadata/label/comment automation that never checks out/runs fork code. Never use it to run PR code with secrets `[V]` `[S71]` |
| `workflow_run` | Default branch `[V]` `[S70]` | Can access secrets/write tokens even if triggering workflow could not `[V]` `[S70]` | Optional trusted-workflow pattern for approved self-hosted runs; treat artifacts as untrusted and keep no secrets `[P]` |

Additional facts:

- `actions/checkout` in a `pull_request` workflow checks out the PR merge commit by default; for `pull_request_target` it checks out the base branch. `[V]` `[S71]`
- A “pwn request” occurs when a privileged workflow checks out or downloads fork code and then builds/tests/runs it; common shapes include `ref: github.event.pull_request.head.sha`, checking out the fork repository, or downloading a fork artifact. `[V]` `[S71]`
- `actions/checkout` v7 (v7.0.1, SHA `3d3c42e5aac5ba805825da76410c181273ba90b1`) is current; v6.1.0 backported the safer `pull_request_target` defaults. `[V]` `[S83]` `[S84]`

### 5.3 Permissions and credentials

- `GITHUB_TOKEN` can be scoped with `permissions`; if any permission is specified, unspecified scopes are set to `none`; `permissions: read-all` grants read to every available scope; `permissions: {}` disables all. `[V]` `[S78]`
- For `pull_request` from a fork, write permissions are downgraded to read-only (unless an admin enabled “Send write tokens to workflows from pull requests”); secrets other than `GITHUB_TOKEN` are not passed. `[V]` `[S70]` `[S71]` `[S78]`
- Best practice: set default permission to read-only and grant minimum required scopes per job. `[V]` `[S59]` `[S78]`
- **Template choice `[P]`:** `permissions: {}` at workflow level, `contents: read` at each job; this is stricter than `permissions: read-all`. If a reviewer prefers `permissions: read-all`, it works but grants read access to security-events, actions, etc., which CI does not need. `[V]` semantics `[S78]`; choice `[P]`.
- **`persist-credentials: false`:** `actions/checkout` persists the auth token by default (v6 stores it in a separate file under `$RUNNER_TEMP` instead of `.git/config`; `persist-credentials: false` opts out). OWASP recommends `persist-credentials: false` unless later authenticated git operations are needed. `[V]` `[S84]` `[S81]`
- **No secrets on untrusted PRs `[P]`:** no repository secrets in the workflow, no environment secrets on `taskmgr-rdp-fork-pr`, no PATs, no signing keys, no cloud credentials on the RDP VM. Even `GITHUB_TOKEN` should be read-only. `[V]` rationale `[S59]` `[S71]`.

### 5.4 CODEOWNERS, branch protection, required checks

**CODEOWNERS `[V]` `[S86]`:**

- Place `.github/CODEOWNERS`; the last matching pattern wins; owners must have write access.
- For fork PRs, GitHub uses the `CODEOWNERS` from the **base branch**.
- Enable “Require review from Code Owners” in branch protection to make it enforcing.
- Protect `CODEOWNERS` itself (and `.github/` broadly) by assigning the repo owner as code owner; otherwise it can be edited to remove protection.

Example `[P]`:

```text
# .github/CODEOWNERS
*                         @fazulfi
/.github/                 @fazulfi
/.github/workflows/       @fazulfi
/Cargo.toml               @fazulfi
/Cargo.lock               @fazulfi
/deny.toml                @fazulfi
/.config/nextest.toml     @fazulfi
/scripts/ci/              @fazulfi
/installer/               @fazulfi
```

**Branch protection on `main` `[P]` (features verified `[V]` `[S87]`):**

- Require a pull request before merging; require at least 1 approval; dismiss stale approvals on new commits; require approval of the most recent reviewable push if feasible.
- Require review from Code Owners.
- Require status checks to pass: `build-test` and `rdp-ui-smoke` (use unique job names across workflows; duplicate names can make required checks ambiguous). `[V]` `[S87]`
- Require conversation resolution.
- Do not allow force pushes or deletions; apply rules to administrators (“Do not allow bypassing the above settings”).
- Optionally require signed commits and linear history.
- A required `rdp-ui-smoke` check will remain waiting until the environment reviewer approves; do not merge before it is green. `[P]`; environment wait behavior `[V]` `[S74]` `[S77]`.

### 5.5 Dependabot

- Enable Dependabot **version updates** via `.github/dependabot.yml` for `cargo` and `github-actions`; Dependabot opens PRs for outdated dependencies and updates action references (including SHA-pinned references with version comments). `[V]` `[S88]`
- Default cooldown for version updates is **3 days**; security updates are exempt. `[V]` `[S88]`
- Enable Dependabot **security updates/alerts**; note GitHub Learn warns Dependabot only creates alerts for vulnerable actions that use semantic versioning and **not** for actions pinned to SHAs; SHA-pinned actions still get version updates. `[V]` `[S82]`
- Dependabot-triggered PR workflows are treated as untrusted (read-only `GITHUB_TOKEN`; repository secrets are not available to Dependabot PRs — Dependabot has separate secrets); treat them as untrusted for self-hosted execution. `[V]` `[S89]`; policy `[P]`. The template classifies `dependabot[bot]` as untrusted so its `rdp-ui-smoke` job needs `taskmgr-rdp-fork-pr` approval. `[P]`
- Do not auto-approve/auto-merge Dependabot PRs that touch workflows, build scripts, `Cargo.lock`, or packaging; require review. `[P]`

Example `[P]`:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: cargo
    directory: "/"
    schedule:
      interval: weekly
    groups:
      rust-deps:
        patterns: ["*"]
  - package-ecosystem: github-actions
    directory: "/"
    schedule:
      interval: weekly
    groups:
      actions:
        patterns: ["*"]
```

### 5.6 Action pinning and workflow supply chain

- Pin every third-party action to a **full-length commit SHA** with a version comment; verify the SHA comes from the action’s official repository, not a fork. Tags are mutable. `[V]` `[S59]` `[S82]`
- Dependabot version updates can keep SHA pins updated; Dependabot security alerts do not fire for SHA-only action refs. `[V]` `[S82]`
- Enable the repository/org setting **“Require actions to be pinned to a full-length commit SHA”** where available. `[V]` `[S82]` `[S78]`
- **Workflow dependency lockfiles** (generally available October 2026) keep readable tags while locking exact commits and transitive dependencies via `.github/workflows/actions.lock` and `gh actions-lock`; they do not cover reusable workflows called at job level (`jobs.<job_id>.uses`), which must be SHA-pinned. `[V]` `[S90]` `[S82]` For MVP, SHA pinning + Dependabot is sufficient; evaluate lockfiles once the workflow set stabilizes. `[P]`
- Avoid actions with mutable dependencies (unpinned containers, scripts downloading code without verification). `[V]` `[S82]`
- Enable CodeQL for GitHub Actions to catch injection/unpinned patterns; GitHub docs recommend it for `pull_request_target` hardening and workflow security. `[V]` `[S71]`; optional `[P]`.

---

## 6. Packaging, versioning, and signing

### 6.1 MSI tooling: WiX 7.0.1, not `cargo-wix` (recommended)

| Tool | Current status | Verdict |
|---|---|---|
| **WiX Toolset v7.0.1** | Published **2026-10-26**; v7.0.0 published 2026-04-06; v6.0.2 published 2025-08-28; v5.0.2 published 2024-10-05 `[V]` `[S91]` `[S92]` | **Recommended.** Use `WixToolset.Sdk/7.0.1` MSBuild SDK or the `wix` .NET tool 7.0.1; `wix build -o product.msi product.wxs`; `Heat` removed in v7, use `Files`/`Payloads`. `[V]` `[S91]` |
| **WiX v6/v7 licensing** | WiX v6 introduced the Open Source Maintenance Fee (OSMF); v7.0.1 uses OSMF EULA v1.1, which “avoids requiring a fee until you make at least US$10,000 a year from your projects that use WiX” and requires explicit acceptance. `[V]` `[S91]` | For a free MIT project below the threshold, likely no fee, but the EULA must be accepted and legal should confirm. **[U] legal review**. `[P]` |
| **`cargo-wix`** | Latest **0.3.9** (2025-03-13); README warning (Apr 2026) says `windows-latest` still only contains legacy WiX v3.14.1; v4+ requires newer tooling `[V]` `[S94]` | Not preferred for greenfield. Its generator defaults and docs are oriented to WiX v3-era setups; using WiX 7 directly avoids the legacy path. `[P]` |
| **WiX v5.0.2** | Last pre-OSMF release (2024-10-05) `[V]` `[S91]` | Possible fallback if OSMF terms are unacceptable, but older and less future-proof. `[P]` |

**MSI authoring notes `[P]`:**

- Use a **per-user MSI** (`Scope="perUser"` on `Package`) for the CI smoke path so install/uninstall does not require elevation/UAC; the default WiX `Scope` is `per-machine`. `[V]` `[S93]`
- `Package/@Version` sets `ProductVersion`; Windows Installer uses only the first three fields (`major.minor.build`), with maxima `255.255.65535`; a fourth field is ignored. `[V]` `[S95]`
- Use a stable upgrade identity (`Package/@Id` in WiX v6+ or `UpgradeCode` for compatibility) and a major-upgrade strategy; `MajorUpgrade` blocks downgrades by default and `AllowSameVersionUpgrades` has caveats. `[V]` `[S93]` `[S96]`
- Keep MSI ProductVersion and PE `FILEVERSION`/`PRODUCTVERSION` derived from one source (`Cargo.toml` package version / git tag). For prereleases, map semver to valid MSI fields and set `VS_FF_PRERELEASE` in the PE resource. `[V]` version rules `[S95]` `[S100]` `[S101]`; single-source policy `[P]`.
- Build with the `.NET SDK` (WiX 7 package targets .NET 8); `windows-latest` currently includes .NET SDK 8/10, but the self-hosted runner must have a compatible .NET SDK installed. `[V]` `[S92]` `[S126]`; runner prerequisite `[P]`.

### 6.2 Portable ZIP

- Build `cargo build --release --locked`; stage `taskmgr-rs.exe`, `LICENSE`, `README.md`, and optionally a `THIRD_PARTY_NOTICES`/SBOM; zip with `Compress-Archive` or 7-Zip. `[P]`
- Sign the **exe before zipping**; Authenticode signs PE files, not ZIP archives. `[P]`; signing scope `[V]` `[S104]`.
- Smoke test: extract to a fresh temp directory, launch exe, wait for main window, close gracefully, delete directory; ensure no registry/installer dependency. `[P]`
- Publish SHA-256 checksums for ZIP and MSI; optionally GitHub artifact attestations/build provenance for release assets (not a substitute for Authenticode). `[P]`

### 6.3 PE version information

- Embed a `VERSIONINFO` resource in the exe with `FILEVERSION`, `PRODUCTVERSION`, `CompanyName`, `FileDescription`, `FileVersion`, `InternalName`, `OriginalFilename`, `ProductName`, `ProductVersion`, and legal/copyright strings. `[V]` required string fields per Microsoft docs `[S100]`.
- `FILEVERSION`/`PRODUCTVERSION` are four 16-bit integers (`VS_FIXEDFILEINFO` stores 64-bit file/product versions split across MS/LS). `[V]` `[S100]` `[S101]`
- Use `embed-resource` 3.0.12 or `winresource` 0.1.34 in `build.rs` to compile the `.rc` and link it. `[V]` `[S98]` `[S99]`
- Add a CI check using `GetFileVersionInfoW` + `VerQueryValueW` (or `FileVersionInfo` in PowerShell) to assert exe version equals the tag/MSI version. `[P]`; APIs `[V]` `[S133]` `[S100]`.

### 6.4 Authenticode signing and SmartScreen

**If/when a certificate is available `[P]`:**

- Sign **all** executable artifacts: exe, MSI, any DLL/helper/uninstaller; Microsoft recommends signing all components, not just the installer. `[V]` `[S121]` `[S104]`
- Use SHA-256 for file digest and timestamp digest, and RFC 3161 timestamping; without a timestamp, signatures become invalid when the certificate expires. `[V]` `[S103]`
- Example from Microsoft docs:

```console
signtool sign /a /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 MyApplication.exe
signtool verify /pa /v MyApplication.exe
```

`[V]` `[S102]` (Use the CA’s/Artifact Signing’s documented timestamp endpoint; `/pa` selects the default Authenticode verification policy, not the driver policy.) `[V]` `[S102]` `[S104]`
- Treat `signtool` exit code `2` (completed with warnings) as failure in release automation unless explicitly reviewed; exit codes are 0 success, 1 failure, 2 warnings. `[V]` `[S102]`
- Signing order: sign exe(s) → build MSI containing signed exe(s) → sign MSI → verify both → build ZIP of signed exe → checksum/sign release assets. `[P]`

**Azure Artifact Signing (formerly Trusted Signing):**

- Rebranded from Trusted Signing to Artifact Signing; Microsoft’s recommended code-signing service for non-Store distribution. `[V]` `[S104]` (GA announcement dated Jan 2026 appeared in a Microsoft Community Hub search result, but the primary announcement was not re-fetched; `[U]` exact GA date.)
- Pricing: Basic **$9.99/month**, 5,000 signatures/month, 1 of each certificate profile; Premium **$99.99/month**, 100,000 signatures/month, 10 of each profile; **$0.005/signature** over quota; billing starts when the account is created and is not pro-rated. `[V]` `[S105]`
- Identity validation is required; Microsoft’s current code-signing options page lists organizations in the **USA, Canada, EU, and UK**, and individual developers in the **USA and Canada only**. Some secondary sources list additional countries; treat the official page as authoritative and re-check at signup. `[V]` `[S104]`; discrepancy `[U]`.
- No hardware token is required and it integrates directly with CI/CD pipelines. `[V]` `[S104]` The exact GitHub Actions authentication wiring (e.g., service principal/federated credential) is `[U]` until implemented.
- **SmartScreen behavior:** signing does **not** guarantee instant trust. New signed files can show “unrecognized app” warnings until publisher/file reputation accumulates (weeks and hundreds of clean installs); using a consistent publisher identity lets reputation accrue across releases. `[V]` `[S106]` `[S104]`
- **EV certificates no longer bypass SmartScreen**; EV and OV now both build reputation. `[V]` `[S106]` `[S104]`

**Without a certificate (likely initial state) `[P]`:**

- Unsigned files trigger “Windows protected your PC”; users must choose “Run anyway”, and enterprise policy can block continuation. Self-signed certificates behave like unsigned for public users. `[V]` `[S106]`
- Unsigned releases build reputation from zero **per file/version**; there is no transfer across versions. `[V]` `[S106]`
- Ship SHA-256 checksums and release notes explaining the warning and how to verify the download; keep the door open for signing when eligibility/budget allows. `[P]`
- Do not ask users to disable SmartScreen/Defender; do not use a self-signed cert for public releases. `[P]`; behavior `[V]` `[S106]`.

### 6.5 Packaging smoke script outline (template; not executed)

```powershell
# scripts/ci/package-smoke.ps1 — TEMPLATE, validate in CI only.
param(
  [Parameter(Mandatory)] [string]$MsiPath,
  [Parameter(Mandatory)] [string]$ExePath,
  [Parameter(Mandatory)] [string]$LogDir
)
$ErrorActionPreference = 'Stop'
New-Item -ItemType Directory -Force -Path $LogDir | Out-Null

function Invoke-Msi([string[]]$MsiArgs, [string]$LogName) {
  $p = Start-Process msiexec.exe -ArgumentList $MsiArgs -Wait -PassThru
  if ($p.ExitCode -ne 0) {
    throw "msiexec failed ($($p.ExitCode)); see $LogDir\$LogName"
  }
}

$installLog = Join-Path $LogDir 'install.log'
$uninstallLog = Join-Path $LogDir 'uninstall.log'
try {
  Invoke-Msi @('/i', "`"$MsiPath`"", '/qn', '/norestart', '/L*V', "`"$installLog`"") 'install.log'
  if (-not (Test-Path $ExePath)) { throw "Installed exe not found: $ExePath" }

  $app = Start-Process $ExePath -PassThru
  try {
    # Wait for main window with a bounded timeout, then assert via UIA.
    if (-not $app.WaitForInputIdle(15_000)) { throw 'App did not become input-idle' }
    # TODO: UIA helper asserts main window + Processes tab exist.
  } finally {
    if (-not $app.HasExited) { $app.CloseMainWindow() | Out-Null; if (-not $app.WaitForExit(10_000)) { $app.Kill($true) } }
  }
} finally {
  # Always attempt uninstall and verify removal; log everything.
  $p = Start-Process msiexec.exe -ArgumentList @('/x', "`"$MsiPath`"", '/qn', '/norestart', '/L*V', "`"$uninstallLog`"") -Wait -PassThru
  if ($p.ExitCode -ne 0) { Write-Error "Uninstall failed ($($p.ExitCode))" }
}
```

- `msiexec` supports `/i`, `/x`, `/qn`, `/norestart`, `/L*V` logging; it returns system error codes. `[V]` `[S97]`
- A return code of `3010` means success-but-reboot-required; for CI, treat it as failure (the package should not require a reboot for a per-user app install) or explicitly fail with a clear message. `[P]`; 3010 semantics are standard Windows Installer behavior (not re-fetched; **[U]** exact doc URL).
- `Start-Process -Wait`/exit-code checking and `finally` cleanup are PowerShell patterns, not verified here because no local execution is allowed. `[U]`

---

## 7. Performance targets and benchmarking on CI

### 7.1 Measurement primitives (verified)

- **`QueryPerformanceCounter`/`QueryPerformanceFrequency`:** high-resolution (<1 µs) timestamps for intervals on the same machine; query frequency once and cache; QPC does not go backward. `[V]` `[S109]`
- **`GetProcessMemoryInfo`:** fills `PROCESS_MEMORY_COUNTERS`, `_EX`, or `_EX2`; `_EX` includes `PrivateUsage`; `_EX2` adds `PrivateWorkingSetSize` and `SharedCommitUsage` and requires Windows 11 22H2 + Sept 2023 CU or later. `[V]` `[S110]` `[S111]`
- **`DwmFlush`:** blocks until the next Present when queued DirectX surface updates are drawn; useful for frame pacing and measuring presented-frame cadence, but it includes vsync wait and does not flush the whole session. `[V]` `[S112]`
- **`GetProcessTimes`/`GetSystemTimes`:** 100 ns FILETIME CPU accounting; system kernel time includes idle. `[V]` `[S127]` `[S128]`

### 7.2 Metrics, definitions, and proposed initial budgets

All budgets below are **proposed `[P]`** and must be calibrated from the first ~10 runs on the actual RDP runner before becoming merge gates.

| Metric | Definition / how to measure | Initial budget `[P]` | Baseline/gate |
|---|---|---|---|
| **Warm startup** | `CreateProcessW` timestamp → app-emitted “first frame presented” QPC event (via `TASKMRG_BENCH=1` telemetry), 5 runs; also record `WaitForInputIdle`/main-window-visible time | p95 ≤ **400 ms** warm; ≤ **800 ms** cold (first launch after reboot) | Store median + p95 in `benchmarks/baseline.json`; gate at +20% after stable |
| **Idle memory** | `GetProcessMemoryInfo` on self after 60 s idle: `WorkingSetSize`, `PrivateUsage` (commit), `PrivateWorkingSetSize`; sample every 5 s for 30 min | Working set ≤ **80 MiB**; private commit ≤ **150 MiB**; 30-min growth after warm-up ≤ **5%** | Absolute budget + regression vs baseline |
| **UI frame cost** | QPC around main-thread layout + D2D draw + `EndDraw`/Present submission, excluding vsync wait; sample each frame during a scripted scroll/tab-switch scenario | p95 CPU frame work ≤ **4 ms**; p99 ≤ **8 ms** | Baseline +10–15% alert; not a hard PR gate initially |
| **Frame interval / smoothness** | QPC between presented frames (or `DwmFlush` return times) under a 10 s scripted scroll/graph-refresh scenario; count frames > 33 ms | At 60 Hz target, p95 interval ≤ **18 ms**; dropped-frame ratio < **1%** | Baseline; compare same VM/display refresh |
| **Refresh cadence** | Sampler thread timestamps each 1,000 ms tick with QPC; compute mean interval error, p95/p99 jitter, missed ticks over 10 min; measure CPU time delta via `GetProcessTimes` | 1 Hz target; mean error ≤ **1%**; p99 jitter ≤ **50 ms**; **0** missed ticks/10 min; idle CPU ≤ **1%** of one core | Baseline + threshold |
| **Handles/resources** | `GetProcessHandleCount` + `GetGuiResources` if available; sample after warm-up and after 30 min | No monotonic growth beyond noise | Soak diagnostic `[U]` API availability |

**Why budgets are loose `[P]`:** the RDP VM is virtualized, may use WARP/basic display, and shares hardware with other jobs; startup and frame timing vary with OS build, Defender, GPU driver, and RDP state. Calibrate, record environment metadata, and reset baselines whenever the runner image/GPU/OS build changes. `[P]`; QPC same-machine limitation `[V]` `[S109]`.

### 7.3 How to run and store baselines without local runs

1. **Add a benchmark/telemetry mode** (feature- or env-gated, not a UI-visible debug panel): app writes JSON lines or a JSON report with `first_frame_presented`, per-frame CPU ms, presented-frame intervals, sampler tick timestamps, and process counters; `TASKMRG_BENCH=1` enables it. The harness (`cargo run --release --bin bench-harness` or a test binary) launches the app, waits for the ready signal, drives a fixed scenario via UIA (scroll process list, switch tabs, wait 60 s idle), then reads the report. `[P]`
2. **Use a dedicated workflow/job on trusted triggers only** (`push` to `main`, `workflow_dispatch`): no PR jobs, no fork code, environment `benchmark` if desired. `[P]`; benchmark-action README warns not to run its write step on PRs. `[V]` `[S114]`
3. **Keep raw results as artifacts** (`benchmarks/results/<sha>.json` + environment metadata: runner name, Windows build, CPU/RAM, GPU/WARP, DPI, power plan, Rust version). `[P]`
4. **Maintain `benchmarks/baseline.json` in git on `main`**: update via a maintainer-approved PR or a trusted workflow commit; only after ≥5–10 samples; use median and p95; reset on hardware/OS changes. `[P]`
5. **Dashboard history:** `benchmark-action/github-action-benchmark` **v1.22.2** (SHA `4322e5726e6334590d251fc4f92bec0efafc45dc`) supports `customSmallerIsBetter` JSON entries (`name`, `unit`, `value`, optional `range`, `extra`), stores history in `gh-pages`, and can alert/fail on thresholds. `[V]` `[S114]` `[S115]` Run it only on trusted triggers with `contents: write`; never on PRs. `[V]` `[S114]`; policy `[P]`.
   - JSON example shape: `[{"name":"startup_warm_p95_ms","unit":"ms","value":312.0,"range":"18.0","extra":"commit=...; runner=..."}]`. `[V]` schema `[S114]`
   - Initial `alert-threshold: "120%"`, `fail-on-alert: false`, `summary-always: true`; tighten to `fail-on-alert: true` only after variance is understood. `[P]`
6. **Microbenchmarks:** `criterion` 0.8.2 for pure logic (sampling math over 10k synthetic process records, sort/filter, JSON settings parse), run on trusted `main`/schedule, upload `target/criterion` artifact; do not use Criterion for UI/startup timing. `[V]` `[S113]`; split `[P]`.
7. **PR checks:** run functional UI smoke and (optionally) a lightweight smoke benchmark; compare to baseline with a loose informational summary, no write access. Do not gate PRs on absolute timings from a noisy VM. `[P]`

---

## 8. Standards, guidelines, and secure-coding checklist

### 8.1 Rust standards and guidelines

- **Rust API Guidelines checklist:** naming, conversions, common traits, error types, documentation (`C-FAILURE` requires Errors/Panics/Safety sections; `C-GOOD-ERR`; `C-VALIDATE`; `C-METADATA`; `C-PERMISSIVE`). `[V]` `[S116]`
- **Microsoft Pragmatic Rust Guidelines (version 2026.6):** static verification (`M-STATIC-VERIFICATION`), `#[expect]` lint overrides, unsafe needs reason (`M-UNSAFE`), all code must be sound (`M-UNSOUND`), mockable syscalls (`M-MOCKABLE-SYSCALLS`), integration tests under `tests/` (`M-INTEGRATION-TESTS`), production telemetry not `println!` (`M-LOG-NOT-PRINT`), FFI only translates (`M-FFI-TRANSLATES`), MSRV conservatively updated (`M-MSRV`), test utilities feature-gated (`M-TEST-UTIL`). `[V]` `[S117]`
- **ANSSI Secure Rust Guidelines:** stable toolchain, track `Cargo.lock`, use rustfmt/Clippy, validate third-party dependencies, check advisories, limit panics/unwrap, no undefined behavior, encapsulate unsafe, safe FFI wrappers, check foreign pointers, justify `Send`/`Sync`, no panics in `Drop`. `[V]` `[S118]`
- **CERT mapping:** SEI’s CERT Secure Coding wiki lists C, C++, Java, Perl, and Android standards; I did **not** find an official SEI CERT Rust Coding Standard as of 2026-12-28 (**[U]** absence). The Safety-Critical Rust Consortium publishes a **Rust cross-reference with CERT-C 2016** mapping general rules (safe Rust) and unsafe-code rules (e.g., MEM30 use-after-free, EXP34 null deref, EXP33 uninitialized memory, CON43 data races, ARR36 pointer comparisons). `[V]` `[S120]` `[S119]`
- **Apply CERT-style discipline at the FFI boundary:** every `unsafe` call into `windows` is a trust boundary; keep raw calls in small safe wrappers, validate handles/pointers/lengths, document `// SAFETY:` invariants, close handles with RAII, avoid `unwrap` on OS results, and test error paths. `[P]` based on `[S118]` `[S119]`; Windows-rs types/features `[S1]`.
- **SEI’s own Rust assessment:** Rust’s borrow checker covers memory/concurrency safety, not logic bugs, injection, or all CWE Top 25 classes; treat process names, paths, command lines, settings, and file data as untrusted input. `[V]` `[S120]` (SEI blog) `[S121]`.

### 8.2 Windows application security and accessibility

- **Microsoft Windows app best practices:** follow Security Development Lifecycle/threat modeling; use memory-safe languages such as Rust for risky parsing; do not require admin to install or run; separate privileged features into their own process; sign all EXE/DLL/installer components; keep dependencies current; secure defaults; use platform credential stores; no secrets in source/config/logs. `[V]` `[S121]`
- **Security API best practices:** least privilege, threat models, code scanning/review, use CNG for cryptography (not custom crypto), authenticated encryption, no hardcoded keys, `SecureZeroMemory` for secrets, SHA-256+, `BCryptGenRandom`. `[V]` `[S122]`
- **UIA accessibility best practices:** expose all UI elements programmatically; don’t disable system accessibility settings; don’t hard-code colors; support high contrast/system display attributes; custom controls need providers. `[V]` `[S123]` `[S49]`
- **Task Manager-specific checklist `[P]`:**
  - Main UI runs as standard user; only “End task”/priority/affinity actions that require elevation are delegated to a small, signed, separately launched elevated helper with a narrow, validated command surface. `[P]`; least-privilege/separate-process guidance `[V]` `[S121]`.
  - Never pass process names/paths/command lines to `cmd.exe`/PowerShell; use direct Win32 process APIs. `[P]`; injection limits of Rust `[V]` `[S120]`.
  - Open processes with `PROCESS_QUERY_LIMITED_INFORMATION` where sufficient; handle `ERROR_ACCESS_DENIED` gracefully; verify PID identity with creation time from `GetProcessTimes` before terminating (PID reuse). `[V]` API rights `[S128]`; design `[P]`.
  - Treat settings JSON as untrusted: bounds-check sizes/ranges, reject unknown enum values, write atomically, limit file size. `[P]`
  - Do not log full command lines or user names by default; redact paths if telemetry is exported. `[P]`
  - Keep the app’s own attack surface minimal: no network listeners, no auto-update in MVP, and avoid loading DLLs from user-writable directories (evaluate `SetDefaultDllDirectories`/`LOAD_LIBRARY_SEARCH_SYSTEM32`; standard Windows secure-loading practice, not re-fetched here). `[P]` `[U]`
  - Run `cargo deny` + Dependabot + CodeQL/secret scanning; sign releases once signing is available. `[V]` tools `[S31]` `[S88]`; policy `[P]`.

---

## 9. Draft GitHub Actions workflow (template only — do NOT save under `.github/workflows` until §9.2 is done)

> **Template status:** not placed in `.github/workflows`, not run, not actionlint-validated. `[U]` Syntax follows GitHub workflow docs `[S78]` `[S79]` `[S80]` and action SHAs verified in §11. Replace placeholder scripts (`scripts/ci/package.ps1`, `scripts/ci/package-smoke.ps1`) with real implementations and validate on a throwaway branch with a maintainer-approved run. `[P]`

```yaml
# TEMPLATE ONLY — copy to .github/workflows/ci.yml after completing §9.2.
# Two-tier CI:
#   build-test   : GitHub-hosted, ephemeral, safe for untrusted PR code
#   rdp-ui-smoke : self-hosted interactive RDP runner, behind environment approval
#                  for fork PRs and Dependabot PRs
name: ci

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  workflow_dispatch:

# Deny all token scopes by default; jobs request only contents: read.
permissions: {}

# One persistent RDP runner: serialize jobs; never cancel a running UI job.
concurrency:
  group: taskmgr-rdp-runner
  cancel-in-progress: false

env:
  CARGO_TERM_COLOR: always
  RUST_BACKTRACE: "1"
  # Overrides rust-toolchain.toml without mutating machine-global rustup state.
  RUSTUP_TOOLCHAIN: "1.101.0"

jobs:
  classify:
    name: classify-trust
    runs-on: ubuntu-latest
    timeout-minutes: 5
    permissions:
      contents: read
    outputs:
      environment: ${{ steps.route.outputs.environment }}
      is_untrusted: ${{ steps.route.outputs.is_untrusted }}
    steps:
      - name: Route untrusted PRs to the protected environment
        id: route
        shell: bash
        env:
          EVENT_NAME: ${{ github.event_name }}
          IS_FORK: ${{ github.event_name == 'pull_request' && github.event.pull_request.head.repo.full_name != github.repository }}
          PR_AUTHOR: ${{ github.event.pull_request.user.login }}
        run: |
          set -euo pipefail
          if [ "$EVENT_NAME" = "pull_request" ] && { [ "$IS_FORK" = "true" ] || [ "$PR_AUTHOR" = "dependabot[bot]" ]; }; then
            echo "is_untrusted=true" >> "$GITHUB_OUTPUT"
            echo "environment=taskmgr-rdp-fork-pr" >> "$GITHUB_OUTPUT"
          else
            echo "is_untrusted=false" >> "$GITHUB_OUTPUT"
            echo "environment=taskmgr-rdp-internal" >> "$GITHUB_OUTPUT"
          fi

  build-test:
    name: build-test
    needs: classify
    runs-on: windows-latest
    timeout-minutes: 30
    permissions:
      contents: read
    steps:
      - name: Checkout
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
          fetch-depth: 1

      - name: Install pinned Rust toolchain
        shell: pwsh
        run: |
          rustup toolchain install 1.101.0 --profile minimal --target x86_64-pc-windows-msvc
          rustup component add --toolchain 1.101.0 rustfmt clippy
          rustup show active-toolchain
          rustc --version
          cargo --version

      - name: Cache Rust dependencies and build artifacts
        uses: Swatinem/rust-cache@d1527c8f67ef9af357290475d4af4b0fab8f12e0 # v2.9.3
        with:
          shared-key: windows-msvc
          workspaces: ". -> target"
          cache-bin: "false"
          save-if: ${{ github.ref == 'refs/heads/main' }}

      - name: Install cargo-nextest and cargo-deny
        uses: taiki-e/install-action@b36b4e6350e00acc48a8ae693c5e5a637a0b4786 # v2.91.11
        with:
          tool: cargo-nextest@0.9.154, cargo-deny@0.22.3
          fallback: none

      - name: Check formatting
        shell: pwsh
        run: cargo fmt --all -- --check

      - name: Clippy
        shell: pwsh
        run: cargo clippy --workspace --all-targets --all-features --locked -- -D warnings

      - name: Dependency policy
        shell: pwsh
        run: cargo deny --all-features check

      - name: Unit and Win32 integration tests (no UI desktop needed)
        shell: pwsh
        run: cargo nextest run --workspace --all-features --locked --profile ci --no-fail-fast -E 'not binary(ui_smoke)'

      - name: Doctests (cargo-nextest does not run them)
        shell: pwsh
        run: cargo test --doc --workspace --all-features --locked

      - name: Upload JUnit report
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: build-test-reports-${{ github.run_id }}-${{ github.run_attempt }}
          path: target/nextest/ci/junit.xml
          if-no-files-found: warn
          retention-days: 14

  rdp-ui-smoke:
    name: rdp-ui-smoke
    needs: [classify, build-test]
    # For fork PRs and Dependabot PRs, needs.classify.outputs.environment resolves
    # to taskmgr-rdp-fork-pr (required reviewers, prevent self-review, no secrets).
    # For trusted pushes/internal PRs, it resolves to taskmgr-rdp-internal.
    # `deployment: false` avoids deployment objects but still enforces reviewers.
    environment:
      name: ${{ needs.classify.outputs.environment }}
      deployment: false
    runs-on: [self-hosted, windows, x64, taskmgr-rdp]
    timeout-minutes: 45
    permissions:
      contents: read
    steps:
      - name: Checkout
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
          fetch-depth: 1

      - name: Install pinned Rust toolchain
        shell: pwsh
        run: |
          rustup toolchain install 1.101.0 --profile minimal --target x86_64-pc-windows-msvc
          rustup component add --toolchain 1.101.0 rustfmt clippy
          rustup show active-toolchain
          rustc --version
          cargo --version

      - name: Cache Rust dependencies and build artifacts
        uses: Swatinem/rust-cache@d1527c8f67ef9af357290475d4af4b0fab8f12e0 # v2.9.3
        with:
          shared-key: windows-msvc-rdp
          workspaces: ". -> target"
          cache-bin: "false"
          save-if: ${{ github.ref == 'refs/heads/main' }}

      - name: Install cargo-nextest
        uses: taiki-e/install-action@b36b4e6350e00acc48a8ae693c5e5a637a0b4786 # v2.91.11
        with:
          tool: cargo-nextest@0.9.154
          fallback: none

      - name: Build release binary
        shell: pwsh
        run: cargo build --workspace --all-features --locked --release

      - name: UI smoke tests (interactive desktop; serialized by nextest group)
        shell: pwsh
        env:
          TASKMRG_BENCH: "1"
          TASKMRG_UI_ARTIFACT_DIR: ${{ github.workspace }}\artifacts\ui
        run: cargo nextest run --workspace --all-features --locked --profile ci --no-fail-fast -E 'binary(ui_smoke)'

      - name: Package portable ZIP and per-user MSI (WiX 7.0.1)
        shell: pwsh
        # CI smoke version; the separate release workflow passes the real tag version.
        run: ./scripts/ci/package.ps1 -Version "0.0.0-ci"

      - name: Packaging smoke test (install, launch, uninstall)
        shell: pwsh
        run: ./scripts/ci/package-smoke.ps1 -MsiPath ./dist/taskmgr-rs.msi -ExePath ./dist/stage/taskmgr-rs.exe -LogDir ./artifacts/msi

      - name: Upload test reports and packaging logs
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: rdp-reports-${{ github.run_id }}-${{ github.run_attempt }}
          path: |
            target/nextest/ci/junit.xml
            artifacts/msi/
          if-no-files-found: warn
          retention-days: 14

      - name: Upload UI screenshots and diagnostics
        if: ${{ failure() }}
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: ui-evidence-${{ github.run_id }}-${{ github.run_attempt }}
          path: artifacts/ui/
          if-no-files-found: ignore
          retention-days: 14

      - name: Upload unsigned release artifacts (main/tags only; signing is separate)
        if: ${{ github.ref == 'refs/heads/main' }}
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: unsigned-packages-${{ github.run_id }}-${{ github.run_attempt }}
          path: |
            dist/*.zip
            dist/*.msi
          if-no-files-found: warn
          retention-days: 7
```

### 9.1 Template notes and caveats

- **Manual approval gate:** for fork PRs (and Dependabot PRs), `classify` outputs `taskmgr-rdp-fork-pr`; `rdp-ui-smoke` will not be sent to the runner until required reviewers approve. `[V]` behavior `[S74]`; `[U]` exact YAML expression not run here.
- **Outer gate is mandatory:** the environment gate can be removed by a fork-modified workflow; enable “Require approval for all external contributors” and inspect workflow diffs before approving. `[V]` `[S71]` `[S72]`; policy `[P]`.
- **All-self-hosted variant:** if maintainers insist on running `build-test` on the RDP runner too, **merge its steps into `rdp-ui-smoke`** (or give `build-test` the same dynamic environment) so every line of untrusted code on the self-hosted VM is behind approval. Do not put an un-gated self-hosted `build-test` job in the workflow. `[P]`
- **`concurrency` group is global:** a queued run from any branch can cancel another *pending* run in the same group (default queue behavior), but `cancel-in-progress: false` protects a running job. If many PRs queue, consider per-ref groups for `build-test` and keep a separate global group only on the RDP job. `[V]` queue semantics `[S80]`; policy `[P]`.
- **`environment` deployment branches:** configure `taskmgr-rdp-fork-pr` to allow `refs/pull/*/merge` (or “No restriction”); otherwise PR jobs will not be able to use the environment. `[V]` `[S74]`.
- **Job names:** `build-test` and `rdp-ui-smoke` are intended as required status checks; keep them unique across workflows. `[V]` `[S87]`.
- **Placeholder scripts:** `scripts/ci/package.ps1` must run `dotnet build` for the WiX 7.0.1 project (or `wix build`) and produce `dist/taskmgr-rs.msi`, `dist/taskmgr-rs.zip`, and `dist/stage/taskmgr-rs.exe`; `package-smoke.ps1` must install/uninstall per-user and clean up. These are not implemented here and were not executed. `[U]` The `-Version "0.0.0-ci"` value is only for CI smoke builds; the separate release workflow must pass the real tag version. `[P]` The `rdp-ui-smoke` nextest filter assumes `tests/ui_smoke.rs` exists; add at least one test there before enabling the job. `[P]`
- **`upload-artifact` v7.0.2** requires a current runner; `v2.339.1` satisfies the v6+ minimum runner version (2.327.1). `[V]` `[S129]` `[S68]`.
- **`windows-latest`** currently maps to the Windows Server 2025 image; Rust 1.100.1 is preinstalled but the template installs pinned 1.101.0. `[V]` `[S126]` `[S130]`.

### 9.2 One-time repository/environment setup before enabling the template

- [ ] Settings → Actions → General → **Require approval for all external contributors**. `[V]` `[S72]`
- [ ] Create environment **`taskmgr-rdp-fork-pr`**: required reviewers (maintainers), **Prevent self-review**, disallow admin bypass, no secrets, deployment branches = No restriction or include `refs/pull/*/merge`. `[V]` `[S74]` `[S76]`
- [ ] Create environment **`taskmgr-rdp-internal`**: no required reviewers, restrict to `main` and release tags. `[P]`
- [ ] Register the runner with labels `taskmgr-rdp` (plus automatic `self-hosted`, `windows`, `x64`) and run it interactively via `run.cmd`. `[V]` `[S61]` `[S69]`
- [ ] Install/verify on the runner: MSVC Build Tools + Windows 11 SDK, .NET SDK 8+, Git, PowerShell 7, current `actions/runner`. `[V]` `[S20]` `[S92]` `[S68]`
- [ ] Add `.github/CODEOWNERS`, enable “Require review from Code Owners”. `[V]` `[S86]` `[S87]`
- [ ] Protect `main`: required PR review, required checks `build-test` + `rdp-ui-smoke`, dismiss stale approvals, require conversation resolution, block force push/deletion, apply to admins. `[V]` `[S87]`
- [ ] Add `.github/dependabot.yml` for `cargo` and `github-actions`; treat Dependabot PRs as untrusted. `[V]` `[S88]`; policy `[P]`
- [ ] Enable “Require actions to be pinned to a full-length commit SHA” at repo/org level if available. `[V]` `[S82]`
- [ ] Confirm runner VM has no secrets/credentials and RDP is restricted to VPN/admin network. `[P]` `[S59]`
- [ ] Create a separate tag-triggered release/signing workflow with a protected `release-signing` environment; never sign on the PR/RDP runner. `[P]` `[S74]`

---

## 10. Open questions and spikes (all `[U]` until verified on CI)

| Item | Why it matters | Suggested spike | Basis |
|---|---|---|---|
| `PrintWindow(PW_CLIENTONLY \| PW_RENDERFULLCONTENT)` vs `BitBlt` vs `Windows.Graphics.Capture` on the actual Direct2D window | Screenshot smoke tests may be blank on GPU/DirectComposition content | On the RDP runner, capture the same window with each method; compare non-background pixel ratios; fallback policy | `[S54]` `[S55]` `[S56]` `[S57]` |
| Which interactive setup is reliable: auto-logon console vs persistent RDP session | Disconnected/locked sessions can break UI tests and screenshots | Run a 20-iteration launch/UIA/screenshot loop under both; monitor lock/disconnect events | `[S64]` `[S65]` `[S66]` |
| Dynamic `environment.name` expression and fork PR behavior | Template depends on `needs.classify.outputs.environment` | On a throwaway repo, open a fork PR, confirm job waits for environment reviewers and does not land on runner before approval | `[S79]` `[S74]` |
| Dependabot PR classification | Dependabot may use same-repo branches; need gate | Open a Dependabot PR, confirm `classify` outputs `taskmgr-rdp-fork-pr` and job waits | `[S88]` `[S89]` |
| AccessKit vs hand-written UIA provider | Custom Direct2D controls need UIA for accessibility and tests | Prototype one tab/list with AccessKit 0.35.3 (duplicate `windows 0.62`) vs `windows` 0.101 provider; measure effort/binary size | `[S49]` `[S50]` `[S52]` |
| WiX 7.0.1 OSMF EULA applicability to this MIT project | Legal/compliance gate | Maintainer/legal review of OSMF EULA v1.1 before enabling installer build | `[S91]` `[S92]` |
| Azure Artifact Signing eligibility/country list discrepancy | Determines signing path for maintainer | Check Azure portal eligibility and official quickstart at signup time | `[S104]` `[S105]` |
| Per-user MSI install/uninstall under the runner account | UAC would break unattended smoke test | Build per-user MSI, run `package-smoke.ps1` on RDP runner; verify no elevation prompt and no leftover files/ARP entry | `[S93]` `[S97]` |
| `signtool` exit code 2 / timestamp endpoint | Release automation must fail closed | Sign a test exe/MSI in a trusted workflow and verify `/pa /v`; treat warnings as failures | `[S102]` `[S103]` |
| Startup/frame/memory budgets | Proposed numbers are guesses until measured | Collect 10 main runs on the actual VM; set baseline and alert thresholds | `[S109]` `[S110]` `[S112]` |
| `cargo deny` exact config schema for 0.22.3 | Config keys change across versions | Generate with `cargo deny init`, run in CI, commit reviewed config | `[S32]` |
| `TASKMRG_BENCH` telemetry hooks | Must not leak into normal UX or weaken security | Feature-gate or env-gate; ensure no remote listener; test that release without env var emits nothing | `[P]` |

---

## 11. Sources

All URLs were accessed during research on 2026-12-28. Version numbers are as displayed by the source on that date.

- `[S1]` crates.io — `windows` 0.101.0: https://crates.io/crates/windows
- `[S2]` docs.rs — `windows` 0.101.0 feature flags: https://docs.rs/crate/windows/latest/features
- `[S3]` windows-rs release 101 (2026-11-30): https://github.com/microsoft/windows-rs/releases/tag/101
- `[S4]` crates.io — `windows-core` 0.101.0: https://crates.io/crates/windows-core
- `[S5]` crates.io — `windows-numerics` 0.101.0: https://crates.io/crates/windows-numerics
- `[S6]` docs.rs — `windows-numerics` 0.101.0: https://docs.rs/crate/windows-numerics/latest
- `[S7]` windows-rs Direct2D sample: https://github.com/microsoft/windows-rs/tree/master/crates/samples/windows/direct2d
- `[S8]` windows-rs `windows-text` README: https://github.com/microsoft/windows-rs/blob/master/crates/libs/text/readme.md
- `[S9]` crates.io — `eframe` 0.38.1: https://crates.io/crates/eframe
- `[S10]` crates.io — `egui` 0.38.1: https://crates.io/crates/egui
- `[S11]` crates.io — `tauri` (2.13.1 stable; 3.0.0-alpha.7): https://crates.io/crates/tauri
- `[S12]` crates.io — `serde` 1.0.230: https://crates.io/crates/serde
- `[S13]` crates.io — `serde_json` 1.0.157: https://crates.io/crates/serde_json
- `[S14]` crates.io — `thiserror` 2.0.27: https://crates.io/crates/thiserror
- `[S15]` crates.io — `tracing` 0.1.45: https://crates.io/crates/tracing
- `[S16]` crates.io — `tracing-subscriber` 0.3.24: https://crates.io/crates/tracing-subscriber
- `[S17]` crates.io — `windows-services` 0.101.0: https://crates.io/crates/windows-services
- `[S18]` crates.io — `windows-service` 0.8.1: https://crates.io/crates/windows-service
- `[S19]` Rust Blog — Announcing Rust 1.101.0 (2026-12-24): https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/
- `[S20]` The rustup book — MSVC prerequisites: https://rust-lang.github.io/rustup/installation/windows-msvc.html
- `[S21]` The rustc book — `*-pc-windows-msvc`: https://doc.rust-lang.org/rustc/platform-support/windows-msvc.html
- `[S22]` Microsoft Learn — Set up your dev environment on Windows for Rust (Smart App Control warning): https://learn.microsoft.com/en-us/windows/dev-environment/rust/setup
- `[S23]` Rust Cache action README/marketplace (v2.9.3): https://github.com/marketplace/actions/rust-cache
- `[S24]` Swatinem/rust-cache tags (v2.9.3 SHA): https://github.com/Swatinem/rust-cache/tags
- `[S25]` crates.io — `cargo-nextest` 0.9.154: https://crates.io/crates/cargo-nextest
- `[S26]` cargo-nextest — Running tests (doctest limitation): https://nexte.st/docs/running/
- `[S27]` cargo-nextest — Test groups for mutual exclusion: https://nexte.st/docs/configuration/test-groups/
- `[S28]` cargo-nextest — JUnit support: https://nexte.st/docs/machine-readable/junit/
- `[S29]` cargo-nextest — Retries and flaky tests: https://nexte.st/docs/features/retries/
- `[S30]` cargo-nextest — Filterset DSL reference: https://nexte.st/docs/filtersets/reference/
- `[S31]` cargo-deny releases (0.22.3): https://github.com/EmbarkStudios/cargo-deny/releases
- `[S32]` cargo-deny README: https://github.com/EmbarkStudios/cargo-deny
- `[S33]` cargo-deny-action v2.1.5 `action.yml` (Docker action): https://raw.githubusercontent.com/EmbarkStudios/cargo-deny-action/v2.1.5/action.yml
- `[S34]` taiki-e/install-action README: https://github.com/taiki-e/install-action
- `[S35]` taiki-e/install-action release v2.91.11: https://github.com/taiki-e/install-action/releases/tag/v2.91.11
- `[S36]` taiki-e/install-action supported tools list: https://github.com/taiki-e/install-action/blob/main/TOOLS.md
- `[S37]` Microsoft Learn — Using UI Automation for Automated Testing: https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-usefortesting
- `[S38]` Microsoft Learn — UI Automation Overview: https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-uiautomationoverview
- `[S39]` Microsoft Learn — IUIAutomation interface: https://learn.microsoft.com/en-us/windows/win32/api/uiautomationclient/nn-uiautomationclient-iuiautomation
- `[S40]` windows-rs UIAutomation sample: https://github.com/microsoft/windows-rs/blob/master/crates/samples/windows/uiautomation/src/main.rs
- `[S41]` windows-docs-rs — `IUIAutomation`: https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/UI/Accessibility/struct.IUIAutomation.html
- `[S42]` crates.io — `uiautomation` 0.26.0: https://crates.io/crates/uiautomation
- `[S43]` docs.rs — `uiautomation` 0.26.0: https://docs.rs/uiautomation/latest/uiautomation/
- `[S44]` FlaUI releases (v5.0.0): https://github.com/FlaUI/FlaUI/releases
- `[S45]` QApick — FlaUI review (secondary; 5.0 latest, 6.0 changelog only): https://qapick.com/reviews/flaui
- `[S46]` microsoft/WinAppDriver repository: https://github.com/microsoft/WinAppDriver
- `[S47]` appium/appium-windows-driver README (archived/deprecated): https://github.com/appium/appium-windows-driver
- `[S48]` appium/appium-wincore-driver: https://github.com/appium/appium-wincore-driver
- `[S49]` Microsoft Learn — UI Automation Providers Overview: https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-providersoverview
- `[S50]` Microsoft Learn — Implement a Server-Side UI Automation Provider: https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-serversideprovider
- `[S51]` Microsoft Learn — UiaReturnRawElementProvider: https://learn.microsoft.com/en-us/windows/win32/api/uiautomationcoreapi/nf-uiautomationcoreapi-uiareturnrawelementprovider
- `[S52]` crates.io — `accesskit_windows` 0.35.3: https://crates.io/crates/accesskit_windows
- `[S53]` AccessKit — How it works: https://accesskit.dev/how-it-works/
- `[S54]` Microsoft Learn — PrintWindow function: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-printwindow
- `[S55]` Chromium `snapshot_win.cc` (PW_RENDERFULLCONTENT usage): https://chromium.googlesource.com/chromium/src/+/refs/heads/main/ui/snapshot/snapshot_win.cc
- `[S56]` `win-screenshot` source (PrintWindow/BitBlt/GetDIBits pattern): https://docs.rs/win-screenshot/latest/src/win_screenshot/capture.rs.html
- `[S57]` Microsoft Learn — Screen capture (`Windows.Graphics.Capture`): https://learn.microsoft.com/en-us/windows/apps/develop/media-authoring-processing/screen-capture
- `[S58]` windows-docs-rs — `windows::Graphics::Capture`: https://microsoft.github.io/windows-docs-rs/doc/windows/Graphics/Capture/index.html
- `[S59]` GitHub Docs — Secure use reference (self-hosted hardening): https://docs.github.com/en/actions/reference/security/secure-use
- `[S60]` GitHub Docs — Adding self-hosted runners (public-repo warning): https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners
- `[S61]` GitHub Docs — Self-hosted runners reference: https://docs.github.com/en/actions/reference/runners/self-hosted-runners
- `[S62]` GitHub Docs — Using self-hosted runners in a workflow: https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/use-in-a-workflow
- `[S63]` GitHub Docs — Configuring the self-hosted runner application as a service: https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/configure-the-application
- `[S64]` Microsoft Learn — Interactive Services: https://learn.microsoft.com/en-us/windows/win32/services/interactive-services
- `[S65]` Microsoft Learn — Window Station and Desktop Creation: https://learn.microsoft.com/en-us/windows/win32/winstation/window-station-and-desktop-creation
- `[S66]` SEP — Executing Windows Desktop App System Tests in CI: https://sep.com/blog/executing-windows-desktop-app-system-tests-in-ci/
- `[S67]` Stack Overflow — How to run UI application using actions on Windows self-hosted runner: https://stackoverflow.com/questions/77101683/how-to-run-ui-application-using-actions-on-windows-self-hosted-runner
- `[S68]` actions/runner v2.339.1 release: https://github.com/actions/runner/releases/tag/v2.339.1
- `[S69]` actions/runner issue #323 — `config.cmd --help` (`run.cmd` interactive): https://github.com/actions/runner/issues/323
- `[S70]` GitHub Docs — Events that trigger workflows: https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows
- `[S71]` GitHub Docs — Securely using `pull_request_target`: https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target
- `[S72]` GitHub Docs — Managing GitHub Actions settings for a repository (fork approval policy): https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository
- `[S73]` GitHub Docs — Approving workflow runs from forks: https://docs.github.com/en/actions/how-tos/manage-workflow-runs/approve-runs-from-forks
- `[S74]` GitHub Docs — Deployments and environments (required reviewers, deployment branches): https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments
- `[S75]` GitHub Docs — Deploying to a specific environment: https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/deploy-to-environment
- `[S76]` GitHub Docs — Managing environments for deployment: https://docs.github.com/en/enterprise-cloud@latest/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments
- `[S77]` GitHub Docs — Reviewing deployments: https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments
- `[S78]` GitHub Docs — Workflow syntax for GitHub Actions: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
- `[S79]` GitHub Docs — Contexts reference (context availability): https://docs.github.com/en/actions/reference/workflows-and-actions/contexts
- `[S80]` GitHub Docs — Control the concurrency of workflows and jobs: https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency
- `[S81]` OWASP Cheat Sheet Series — GitHub Actions Security: https://cheatsheetseries.owasp.org/cheatsheets/GitHub_Actions_Security_Cheat_Sheet.html
- `[S82]` GitHub Learn — Securing GitHub Actions Workflows: https://learn.github.com/well-architected/application-security/recommendations/actions-security/
- `[S83]` actions/checkout tags (v7.0.1 SHA): https://github.com/actions/checkout/tags
- `[S84]` actions/checkout README: https://github.com/actions/checkout
- `[S85]` actions/upload-artifact tags (v7.0.2 SHA; v6 Node 24/runner requirement): https://github.com/actions/upload-artifact/tags
- `[S86]` GitHub Docs — About code owners: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners
- `[S87]` GitHub Docs — About protected branches: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
- `[S88]` GitHub Docs — Dependabot version updates: https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/about-dependabot-version-updates
- `[S89]` GitHub Docs — Automating Dependabot with GitHub Actions: https://docs.github.com/en/code-security/dependabot/working-with-dependabot/automating-dependabot-with-github-actions
- `[S90]` GitHub Docs — Workflow dependency lockfiles: https://docs.github.com/en/enterprise-cloud@latest/actions/concepts/security/workflow-dependency-lockfiles
- `[S91]` FireGiant Docs — WiX release notes (v7.0.1, v6, OSMF): https://docs.firegiant.com/wix/whatsnew/releasenotes/
- `[S92]` NuGet — WiX 7.0.1: https://www.nuget.org/packages/WiX/
- `[S93]` FireGiant Docs — WiX `Package` element (`Scope`, `Version`, `Id`): https://docs.firegiant.com/wix/schema/wxs/package/
- `[S94]` crates.io — `cargo-wix` 0.3.9: https://crates.io/crates/cargo-wix
- `[S95]` Microsoft Learn — ProductVersion property: https://learn.microsoft.com/en-us/windows/win32/msi/productversion
- `[S96]` FireGiant Docs — MajorUpgrade element: https://docs.firegiant.com/wix/schema/wxs/majorupgrade/
- `[S97]` Microsoft Learn — msiexec: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/msiexec
- `[S98]` crates.io — `embed-resource` 3.0.12: https://crates.io/crates/embed-resource
- `[S99]` crates.io — `winresource` 0.1.34 (and `winres` status): https://crates.io/crates/winresource
- `[S100]` Microsoft Learn — VERSIONINFO resource: https://learn.microsoft.com/en-us/windows/win32/menurc/versioninfo-resource
- `[S101]` Microsoft Learn — VS_FIXEDFILEINFO: https://learn.microsoft.com/en-us/windows/win32/api/verrsrc/ns-verrsrc-vs_fixedfileinfo
- `[S102]` Microsoft Learn — Use SignTool to sign a file: https://learn.microsoft.com/en-us/windows/win32/seccrypto/using-signtool-to-sign-a-file
- `[S103]` Microsoft Learn — Time Stamping Authenticode Signatures: https://learn.microsoft.com/en-us/windows/win32/seccrypto/time-stamping-authenticode-signatures
- `[S104]` Microsoft Learn — Code signing options for Windows app developers: https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options
- `[S105]` Microsoft Azure — Artifact Signing pricing: https://azure.microsoft.com/en-us/pricing/details/artifact-signing/
- `[S106]` Microsoft Learn — SmartScreen reputation for Windows app developers: https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation
- `[S107]` Microsoft Support — End of servicing statement (Windows 11 22H2, 2025-10-14): https://support.microsoft.com/en-us/servicing/os/windows-11/2025/11/end-of-servicing-statement
- `[S108]` Microsoft Learn — Windows 11 release information: https://learn.microsoft.com/en-us/windows/release-health/windows11-release-information
- `[S109]` Microsoft Learn — Acquiring high-resolution time stamps (QPC): https://learn.microsoft.com/en-us/windows/win32/sysinfo/acquiring-high-resolution-time-stamps
- `[S110]` Microsoft Learn — GetProcessMemoryInfo: https://learn.microsoft.com/en-us/windows/win32/api/psapi/nf-psapi-getprocessmemoryinfo
- `[S111]` Microsoft Learn — PROCESS_MEMORY_COUNTERS_EX / _EX2: https://learn.microsoft.com/en-us/windows/win32/api/psapi/ns-psapi-process_memory_counters_ex
- `[S112]` Microsoft Learn — DwmFlush: https://learn.microsoft.com/en-us/windows/win32/api/dwmapi/nf-dwmapi-dwmflush
- `[S113]` crates.io — `criterion` 0.8.2: https://crates.io/crates/criterion
- `[S114]` benchmark-action/github-action-benchmark README: https://github.com/benchmark-action/github-action-benchmark
- `[S115]` benchmark-action tags (v1.22.2 SHA): https://github.com/benchmark-action/github-action-benchmark/tags
- `[S116]` Rust API Guidelines checklist: https://rust-lang.github.io/api-guidelines/checklist.html
- `[S117]` Microsoft Pragmatic Rust Guidelines (2026.6): https://microsoft.github.io/rust-guidelines/
- `[S118]` ANSSI Secure Rust Guidelines: https://anssi-fr.github.io/rust-guide/
- `[S119]` Safety-Critical Rust Coding Guidelines — Rust cross-reference with CERT-C 2016: https://coding-guidelines.arewesafetycriticalyet.org/appendices/standards-matrices/cert-c-2016-mapping.html
- `[S120]` SEI CERT Coding Standards wiki: https://wiki.sei.cmu.edu/confluence/display/seccode ; SEI blog “Rust Software Security: A Current State Assessment”: https://www.sei.cmu.edu/blog/rust-software-security-a-current-state-assessment/
- `[S121]` Microsoft Learn — Windows app development best practices: https://learn.microsoft.com/en-us/windows/apps/get-started/best-practices
- `[S122]` Microsoft Learn — Best Practices for the Security APIs: https://learn.microsoft.com/en-us/windows/win32/secbp/best-practices-for-the-security-apis
- `[S123]` Microsoft Learn — Accessibility Best Practices: https://learn.microsoft.com/en-us/windows/win32/winauto/accessibility-best-practices
- `[S124]` Microsoft Learn — UI Automation Overview (cross-user limitation): https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-uiautomationoverview
- `[S125]` The rustup book — Overrides / `rust-toolchain.toml`: https://rust-lang.github.io/rustup/overrides.html
- `[S126]` actions/runner-images — Windows Server 2025 readme: https://github.com/actions/runner-images/blob/main/images/windows/Windows2025-Readme.md
- `[S127]` Microsoft Learn — GetSystemTimes: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getsystemtimes
- `[S128]` Microsoft Learn — GetProcessTimes: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getprocesstimes
- `[S129]` actions/upload-artifact v6.0.0 release notes (Node 24 / runner 2.327.1 minimum): https://github.com/actions/upload-artifact/releases/tag/v6.0.0
- `[S130]` actions/runner-images README (image labels / `windows-latest`): https://github.com/actions/runner-images/blob/main/README.md
- `[S131]` GitHub Changelog (2026-06-18) — Safer `pull_request_target` defaults for `actions/checkout`: https://github.blog/changelog/2026-06-18-safer-pull_request_target-defaults-for-github-actions-checkout/
- `[S132]` GitHub Changelog (2026-12-02) — `pull_request_target` enforcement begins: https://github.blog/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/
- `[S133]` Microsoft Learn — GetFileVersionInfoW: https://learn.microsoft.com/en-us/windows/win32/api/winver/nf-winver-getfileversioninfow
- `[S134]` GitHub Docs — Evaluate expressions in workflows and actions (`contains`, etc.): https://docs.github.com/en/actions/reference/workflows-and-actions/expressions

> **Source URL hygiene:** run a link checker on CI (e.g., `lychee`) before publishing this research externally; docs URLs and versions can move. `[U]`

---

## 12. Constraint compliance note

This file was created as a research draft only. No source code, `.github/workflows` file, build script, or configuration outside this `research/` directory was created or modified. No local build, test, `cargo`, lint, formatter, installer, or executable was run. All verification and validation of the YAML, commands, and scripts in this document must happen on the CI runner(s) described above.
