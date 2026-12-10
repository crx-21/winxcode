# WinXcode Architecture

> Status: design baseline derived from `PRD.md`. Items marked **[VERIFY]** depend on upstream
> behavior that must be confirmed against the pinned submodule versions before coding against them.

## 1. Goals and Non-Goals

**Goals**
- Build, install, run, and live-preview SwiftUI/UIKit apps from a Windows PC with no Mac and no USB device.
- Keep WinXcode an independent work: all upstream interaction is via CLI, sockets, or submodules.

**Non-Goals**
- Shipping, generating, or redistributing Apple SDKs, IPSWs, `.xip` files, system dylibs, or signing certificates.
- Forking or vendoring source from `xtool` or `vphone-windows`.
- Supporting macOS or Linux hosts as primary targets (WSL2 is an implementation detail, not a target).

## 2. Execution Environments

| Environment | Hosts | Why |
|---|---|---|
| **WSL2 (Ubuntu/Debian)** | `swift`, `xtool`, `sourcekit-lsp`, `xload` | The Swift/xtool toolchain is Linux-native. |
| **Windows host** | VS Code + extension, `vphone-windows` (QEMU TCG, `reims-vgpu`, `metal2vulkan`, SDL3 window), bridge CLI | GPU access (Vulkan) and window management need native Windows. |
| **iOS guest (QEMU)** | `vphoned` daemon, the user's app, `WinXcodePreviewKit` | The runtime target: iOS booted by `vphone-windows`. Per research notes: iOS 27.0.1 (default iPhone 16 profile) and iOS 27.1 (foldable profile, vphone-windows v0.5.3+). See section 10.5. |

## 3. Component Overview

```text
VS Code (extension/)
   |  child_process / commands
   v
Bridge CLI (bridge/winxcode_bridge)  --- wsl.exe ---> WSL2: xtool build / xload
   |  subprocess + sockets
   v
vphone-windows (vphone-ctl.ps1, vphoned.py) --- virtio-vsock ---> Guest: vphoned
```

### 3.1 `extension/` (TypeScript, VS Code)
| Module | Responsibility |
|---|---|
| `extension.ts` | Activation, command and keybinding registration. |
| `config/settings.ts` | WSL distro name, paths to xtool, vphone-windows, SDK. |
| `wsl/runner.ts` | Spawn `wsl.exe` commands, stream stdout/stderr, support cancellation. |
| `wsl/pathMapper.ts` | Windows <-> WSL path conversion (delegates to `wslpath`). |
| `simulator/vphoneClient.ts` | Thin wrapper over `vphoned.py` and `vphone-ctl.ps1`. |
| `simulator/sidebarProvider.ts` | TreeView for VM state, controls, log channel. |
| `simulator/windowSnapper.ts` | Invokes `scripts/dock-simulator.ps1` to snap the SDL3 window. |
| `preview/previewWatcher.ts` | `onDidSaveTextDocument` -> hot-reload pipeline. |
| `preview/astParser.ts` | Locate `#Preview` block or enclosing `View` struct at cursor. |
| `diagnostics/swiftParser.ts` | Parse `swiftc`/`xtool` output into `DiagnosticCollection`. |

The extension contains **no business logic for build/deploy**. It calls the bridge CLI so that
every workflow is scriptable and testable outside VS Code.

### 3.2 `bridge/` (Python 3.11+)
| Module | Responsibility |
|---|---|
| `cli.py` | Entry point: `build-deploy`, `hot-reload`, `doctor`. |
| `deploy.py` | Run `xtool dev build --ipa` in WSL2, locate the `.ipa`, install and launch it in the guest. |
| `vphoned_client.py` (new, not in the PRD tree) | HTTP/1.1 client for the guest daemon: health, file push, logs, events. Needed because `vphoned.py` does not expose these (section 10.2). |
| `usbmuxd_shim.py` | Phase 4: usbmuxd protocol proxy to vsock. |

Bridge conventions:
- Machine-readable output via `--json` (one JSON object per line) so the extension can parse progress and errors.
- Stable exit codes: `0` ok, `2` environment problem, `3` build failure, `4` VM unreachable, `5` install/launch failure.
- No global state; every invocation takes explicit `--project`, `--distro`, `--staging` arguments or reads one config file.

### 3.3 `preview-kit/` (Swift package, iOS 16+, MIT)
| File | Responsibility |
|---|---|
| `PreviewHostView.swift` | Root container that can display a swapped-in view. |
| `DylibLoader.swift` | Watches guest `tmp/` for new dylibs, `dlopen`s them, triggers replacement. |

Everything is wrapped in `#if DEBUG` and is opt-in per app.

## 4. Key Flows

### 4.1 Build & Run
1. User triggers `WinXcode: Build & Run` (`Ctrl+R`).
2. Extension calls `winxcode build-deploy --project <dir> --json`.
3. Bridge converts the project path with `wslpath` and runs `xtool dev build --ipa` in WSL2 (the top-level `xtool build` does not exist; see section 10). The resulting `.ipa` is copied to the shared staging dir.
4. Bridge polls `GET /v1/health` on the guest daemon. If the VM is down it signals the extension to prompt for boot, then keeps polling until the daemon answers (graceful degradation, PRD section 6). Expect roughly 60-95 s between QEMU start and a ready daemon.
5. Bridge runs `vphoned.py install <ipa> --launch <bundle-id>`. Launch is a flag of `install`, not a separate subcommand.
6. Compiler diagnostics from step 3 are emitted as structured events and mapped into the Problems panel.

### 4.2 Save-Triggered Hot Reload
1. `onDidSaveTextDocument` fires for a `.swift` file.
2. Extension calls `winxcode hot-reload --file <path>`.
3. Bridge has `xtool` (>= 2.0.0-beta.2, which integrates `xload` + InjectionLite) incrementally recompile the changed file and takes the emitted `arm64-apple-ios` `.dylib` from the build products directory. **[VERIFY]** the exact invocation that produces the dylib without a USB device, and its output path.
4. Bridge ad-hoc signs the dylib with `ldid -S` in WSL2. Unsigned dylibs fail `dlopen` on the guest (section 10.2).
5. Bridge uploads it with `PUT /v1/files/content?path=/tmp/winxcode_preview_<ts>.dylib`.
6. Bridge notifies the app so `DylibLoader` calls `dlopen` and the replacement takes effect. **[VERIFY]** whether `DylibLoader` watches `tmp/` or is signalled through the guest daemon.
- Budget: under 3 seconds end to end (target 2.5s). Each stage logs its own timing so regressions are attributable.
- Note: xtool 2.0's built-in injector expects a physical device over usbmuxd. The Phase 4 usbmuxd shim could let xtool drive injection natively and make steps 5-6 unnecessary. Until then the bridge performs them itself.

### 4.3 Isolated `#Preview`
1. `astParser.ts` extracts the `#Preview { ... }` block or `View` struct at the cursor.
2. Extension/bridge generates an ephemeral shim binding `PreviewHostView` to that view.
3. The shim goes through the same compile -> push -> load path as 4.2.

### 4.4 Virtual usbmuxd (Phase 4)
`usbmuxd_shim.py` exposes a local TCP/Unix socket speaking the usbmuxd protocol and forwards to the vphoned vsock port, so `xtool devices` and CodeLLDB see the VM as a device. **[VERIFY]** which usbmuxd messages `xtool` and `lldb` actually require.

## 5. Cross-Boundary Concerns

**Paths.** Every path crossing WSL2/Windows goes through `pathMapper.ts` (TypeScript) or the Python equivalent, both of which call `wslpath`. No string concatenation of `/mnt/c/` anywhere else. Paths with spaces and non-ASCII characters must have tests.

**Process model.** Long-running processes (VM, log stream) are owned by the extension or a bridge subcommand with explicit start/stop. Orphan cleanup on extension deactivate is required.

**vphoned wire rules (from research notes, **[VERIFY]** against the pinned submodule).** Send `Host: vphoned` (or `localhost`) and never an `Origin` header, or the daemon returns HTTP 403. Never half-close the socket (`shutdown(SHUT_WR)`) after sending a request, or the daemon aborts and returns an empty response. The `vphoned_client.py` module must enforce both.

**Shared staging directory.** One directory visible to both sides (e.g. under the user's Windows profile, reached from WSL2 via `/mnt/c/...`). Build artifacts and dylibs are written there. Note that `/mnt/c` I/O from WSL2 is slower than the Linux filesystem; prefer building in the WSL2 filesystem and copying only the final artifacts to staging. **[VERIFY]** impact on incremental build time.

**Configuration.** A single settings source (`winxcode.*` in VS Code, mirrored to `winxcode.toml` for CLI use).

## 6. Licensing and Isolation Rules

| Rule | Enforcement |
|---|---|
| No source copied from upstream into `extension/`, `bridge/`, `preview-kit/` | Code review checklist; CI check that fails if files under those dirs match vendored paths. |
| `vphone-windows` (LGPL-3.0, builds on QEMU) used only across process/IPC boundaries | Bridge calls `vphone-ctl.ps1` / `vphoned.py` via subprocess or sockets; no imports of upstream Python modules. |
| `xtool` (MIT) used via CLI and submodule | Same as above. |
| No Apple binaries in git | `.gitignore` for `*.ipsw`, `*.xip`, `*.ipa`, `*.sdk`, `.sdk/`, VM disk images (`*.qcow2`, `*.img`, `*.raw`); CI scan for these extensions and for common certificate/key formats (`*.p12`, `*.mobileprovision`). |
| Attribution | `THIRD_PARTY_NOTICES.md` lists each upstream, version, and license. |
| End-user Apple licensing | `SETUP_GUIDE.md` opens with a licensing notice; WinXcode distributes no Apple software. See section 11. |

## 7. Error Handling and Observability
- Each bridge stage (`wsl-build`, `ipa-locate`, `vm-ping`, `install`, `launch`) emits start/end events with duration.
- Errors carry: stage, exit code, actionable hint, and a pointer to the full log file.
- `winxcode doctor` is the first thing users are told to run; every failed check prints the exact fix command.

## 8. Testing Strategy
| Layer | Approach |
|---|---|
| Path mapping | Unit tests with fixture paths (spaces, unicode, UNC, drive letters). |
| Swift diagnostics parser | Golden-file tests from real `swiftc` output samples. |
| Bridge CLI | Unit tests with subprocess mocked; integration tests behind a flag requiring WSL2 + VM. |
| astParser | Fixture Swift files covering `#Preview`, nested views, multiple structs. |
| Acceptance | Per-phase criteria from the PRD (counter app, error highlighting, under-3s hot reload, `xtool devices`). |

## 9. Open Questions
1. **xtool hot-reload invocation.** Which `xtool` command emits the incremental dylib without a USB device, and where does it write it? Is `xload` consumed only through xtool, or does the bridge need it directly?
2. **Host-side endpoint for the guest daemon.** The research says the guest listens on vsock port 1339 behind QEMU's `virtio-vsock-user-pci` local TCP relay. What host address/port does the relay use, and how does the bridge discover it? **[VERIFY]**
3. **App notification after upload.** Does `DylibLoader` watch `tmp/`, or is it signalled via the daemon (RPC or event)?
4. **Docking implementation language.** Section 10.6 needs `SetWinEventHook`, which requires a thread with a message loop. A plain PowerShell script may not be a good fit; consider a small compiled helper or Python `ctypes`. Prototype before committing to `dock-simulator.ps1`.
5. **Host CLI inventory discrepancy.** `progress.md` lists `install`, `screenshot`, `apps`; the later research lists `install`, `apps`, `location`, `top`, `services`, `methods`. Read the actual `vphoned.py` parser to reconcile.
6. **Confirm the research against pinned sources.** The notes cite upstream docs (`vphoned_http_api.md`, `TOOLS.md`) and secondary sites. Re-check every endpoint, version and flag against the submodule commits we pin.
7. **Legal.** Unresolved by design; see section 11. Requires review by qualified counsel.

## 10. Verified Upstream Interfaces

Sources: your direct reads of the `xtool` repository (10.3) and research notes on `vphone-windows`/`vphoned` (everything else). Treat the second group as **[VERIFY]** until confirmed against pinned submodules. Re-verify whenever pins change.

### 10.1 `vphoned.py` (host CLI wrapper in vphone-windows)

| Subcommand | Syntax | Notes |
|---|---|---|
| `install` | `vphoned.py install APP.ipa [--launch BUNDLE_ID]` | `--launch` starts the app after install. No standalone `launch`. |
| `screenshot` | `vphoned.py screenshot OUTPUT_FILENAME` | Listed in `progress.md` only (see open question 5). |
| `apps` | `vphoned.py apps` | Lists installed apps. |
| `location`, `top`, `services`, `methods` | not documented | Listed in later research only. |

### 10.2 Guest `vphoned` daemon API

`vphoned.py` is a thin client over HTTP/1.1 + JSON-RPC to the guest daemon (vsock port 1339, via a local TCP relay). The bridge should speak this API directly for anything the CLI lacks.

| Capability | Endpoint | Notes |
|---|---|---|
| Health / readiness | `GET /v1/health` | HTTP 200 with JSON containing the boot instance UUID. Poll for readiness; a changed UUID means the guest rebooted, so re-initialize PreviewKit state. |
| Push file | `PUT /v1/files/content?path=/tmp/<name>` | Raw bytes, `Content-Type: application/octet-stream`, no size cap, atomic `rename()` on EOF. |
| Push small file | `POST /v1/rpc` method `files.write` | JSON body capped at 1 MiB. |
| Logs | `POST /v1/rpc` method `logs.syslog` | Params `process`, `subsystem`, `seconds`. |
| Crash logs | `POST /v1/rpc` method `logs.crashes` | |
| Events | `WS /v1/events` | `connected`, `device.state`, `operation.completed`. |
| Run process | `POST /v1/rpc` method `proc.run` | Alternative to host-side signing (`ldid -S` in guest). |
| Install app | `POST /v1/rpc` method `apps.install` | The daemon ad-hoc signs the bundle. |

**Code signing.** Even with AMFI/TXM patched and Team-ID library validation bypassed, iOS 27's `dyld` expects an `LC_CODE_SIGNATURE` (ad-hoc is enough) on loaded libraries. `apps.install` signs for you; the raw file `PUT` does not. Hot-reload dylibs must be ad-hoc signed (`ldid -S` in WSL2, or `proc.run` in the guest) before `dlopen`. Note `codesign` does not exist on Linux, so use `ldid`.

**Wire rules.** See section 5.

### 10.3 `xtool` (read directly from source)

- Real command is `xtool dev build`. Default output is a `.app`; `--ipa` zips it into an `.ipa`. The bridge calls `xtool dev build --ipa`.
- Swift 6.2 minimum to build; Swift 6.4+ for Linux SDK fixes and `xtool dev build-server`.
- Per research notes, `xtool >= 2.0.0-beta.2` is the pin (hot reload built in; `ld64.lld` linking for `arm64e` fixed for Xcode 27 SDKs).

### 10.4 `xload`

Separate MIT-licensed repo at `github.com/xtool-org/xload` ("Runtime support for Apple hot reloading"), paired with `xtool-org/InjectionLite`. From xtool 2.0.0-beta.2 it is used under the hood by xtool. SwiftUI views need no source annotations. Pin the commit SHA via `vendor/` or SwiftPM in `preview-kit/`.

### 10.5 Supported iOS versions and IPSW acquisition

- iOS 27.0.1: default iPhone 16 (`iPhone17,3`) profile, 2x scale.
- iOS 27.1: foldable iPhone Duo (`iPhone19,4`) profile, 3x scale, vphone-windows v0.5.3+.
- Users normally do not download an IPSW. During "Make a phone folder...", vphone-windows starts a temporary Ubuntu 26.04 WSL2 instance (`vphone-make`) that fetches the IPSW from Apple's CDN and builds `Disk.img`.
- Pair with `Xcode_27.x.xip` and Swift 6.4+.

### 10.6 Window docking design (Windows)

1. Immediate probe: `EnumWindows` for visible top-level windows whose process image is `qemu-system-aarch64.exe` or `vphone*.exe` (`QueryFullProcessImageNameW`), excluding console and message-only windows. Snap if found.
2. Deferred: `SetWinEventHook` (`WINEVENT_OUTOFCONTEXT`) on `EVENT_OBJECT_SHOW`, filtered to `OBJID_WINDOW` / `CHILDID_SELF`, with a 45 s timeout.
3. Snap: `MonitorFromWindow(vscodeHwnd, MONITOR_DEFAULTTONEAREST)` -> `GetMonitorInfoW` `rcWork`; VS Code takes the left 65-70%, the SDL3 window the right 30-35% via `SetWindowPos(..., SWP_NOACTIVATE | SWP_SHOWWINDOW)`.
4. Unhook after the first show; optionally hook `EVENT_OBJECT_LOCATIONCHANGE` on VS Code to keep them docked.

## 11. End-User Licensing Exposure

This is a risk statement, not legal advice; qualified counsel must review it. Per the research notes:

- **Xcode / SDK agreement:** restricts Xcode and extracted SDKs to Apple-branded products running macOS. Using an extracted iOS SDK in WSL2/Linux is outside the standard grant.
- **iOS software license:** permits running iOS only on Apple-branded hardware (with virtualized guests on Apple Silicon Macs via Virtualization.framework). Booting an IPSW in QEMU on x86-64 Windows is outside it.
- **Apple ID authentication in `xtool`:** password auth uses private Apple endpoints; xtool-org recommends a secondary Apple ID or an App Store Connect API key.
- **Repository posture:** WinXcode ships no Apple code, firmware, headers or SDKs, so the repo itself does not redistribute them. That does not change the end user's exposure.
- **Generated `Disk.img` folders** contain Apple firmware components and must never be redistributed or committed.
- **Distribution builds** for App Store/TestFlight must still be signed with valid Apple certificates and provisioning profiles.

The setup guide must put this notice before step 1.