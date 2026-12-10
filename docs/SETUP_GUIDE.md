# WinXcode Setup Guide

> Status: draft. Steps marked **[VERIFY]** depend on upstream projects (`xtool`, `vphone-windows`)
> and must be checked against the versions pinned in `vendor/` before this guide is published.

## Legal & Licensing Responsibility (read first)

- WinXcode does not bundle, host, or redistribute any Apple software, SDKs, or firmware.
- You download `Xcode.xip` from Apple under your own Apple Developer account. `vphone-windows` fetches the iOS firmware (IPSW) from Apple's CDN on your machine.
- Apple's Xcode/SDK agreement limits Xcode and SDKs to Apple-branded products running macOS, and Apple's iOS license covers iOS on Apple-branded hardware. Using the SDK in WSL2/Linux and booting iOS in QEMU on Windows falls outside those standard grants. You are solely responsible for compliance with those agreements and with applicable local law. This is not legal advice; consult a lawyer if unsure.
- Generated `Disk.img` phone folders contain Apple firmware components. Never share or commit them.
- Any app for the App Store or TestFlight must still be signed with valid Apple certificates and provisioning profiles.
- For `xtool` authentication, prefer a secondary Apple ID or an App Store Connect API key over password sign-in.

## 1. Requirements

| Item | Requirement |
|---|---|
| OS | Windows 10 (2004+) or Windows 11 with virtualization enabled in BIOS/UEFI |
| CPU/RAM/Disk | 8+ cores, 16 GB RAM minimum (32 GB recommended), ~100 GB free disk **[VERIFY]** |
| GPU | Vulkan 1.2+ capable GPU with current drivers |
| Software | VS Code, Git, Python 3.11+, WSL2 |
| Apple downloads (yours) | `Xcode_27.x.xip` from your Apple Developer account. The iOS IPSW is fetched automatically by vphone-windows (supported: iOS 27.0.1, iOS 27.1). |

## 2. Clone the Repository

```powershell
git clone --recurse-submodules <your-winxcode-repo-url> winxcode
cd winxcode
```

If you cloned without submodules:

```powershell
git submodule update --init --recursive
```

Submodules land in `vendor/xtool` and `vendor/vphone-windows`. Do not edit them.

## 3. Install WSL2

```powershell
wsl --install -d Ubuntu
```

Reboot if prompted, then open Ubuntu once to create your Linux user. Confirm WSL version 2:

```powershell
wsl -l -v
```

## 4. Set Up the Toolchain in WSL2

Run the helper (it is idempotent and safe to re-run):

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup-wsl.ps1
```

It is expected to:
1. Install Swift for Linux and required system packages.
2. Install `xtool` **2.0.0-beta.2 or newer** (from the submodule or a release build). **[VERIFY]**
3. Install `sourcekit-lsp` if not bundled with the Swift toolchain. `xload` is **not** part of `xtool`; its source and install steps are unresolved and only needed from Phase 3.

**Swift version:** use Swift **6.4 or newer** on WSL2 with Xcode 27 SDKs (6.2 is only the minimum to build `xtool`). Check with `swift --version` inside WSL2.

### 4.1 Provide the iOS SDK (your `Xcode.xip`)
Place your `Xcode.xip` somewhere reachable from WSL2, preferably on the Linux filesystem for speed:

```bash
mkdir -p ~/downloads && cp /mnt/c/Users/<you>/Downloads/Xcode.xip ~/downloads/
xtool setup
```

`xtool setup` prompts for the `.xip` and extracts the SDK locally. The SDK stays on your machine and is
ignored by git. **[VERIFY exact prompts/flags]**

## 5. Set Up `vphone-windows`

Follow the upstream instructions in `vendor/vphone-windows/` to install it. **[VERIFY]**

1. Install the Windows prerequisites upstream lists (QEMU runtime, Vulkan drivers, SDL3 runtime).
2. Use upstream's "Make a phone folder..." step. It starts a temporary Ubuntu 26.04 WSL2 instance (`vphone-make`), downloads the matching IPSW from Apple's CDN and builds `Disk.img`. You only supply an IPSW yourself if you override the defaults.
3. Pick a profile: iOS 27.0.1 (default iPhone 16) or iOS 27.1 (foldable iPhone Duo, needs vphone-windows v0.5.3+).
4. Boot the VM and wait for the home screen. Expect about 60-95 seconds before the guest daemon is ready. Confirm with a health check on the guest daemon (`GET /v1/health`), which the doctor script performs.

Keep the generated phone folder and `Disk.img` outside the repo or in git-ignored paths.

## 6. Install the Bridge

```powershell
cd bridge
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e .
```

## 7. Run the Doctor

```powershell
python -m winxcode_bridge doctor
```

(or `python scripts\doctor.py`). It checks:

| Check | Pass condition |
|---|---|
| WSL2 | Distro installed and running as version 2 |
| Swift | `swift --version` works in WSL2 |
| xtool SDK | `xtool setup` completed; SDK present |
| Python | 3.11+ |
| Vulkan | Compatible driver/device detected |
| vphone-windows | Phone folder/`Disk.img` present; `GET /v1/health` on the guest daemon succeeds when the VM is booted |

Every failure prints the exact command to fix it. Do not continue until all checks pass.

## 8. Install the VS Code Extension (Phase 2)

Until the extension is published, run it from source:

```powershell
cd extension
npm install
npm run compile
```

Then press `F5` in VS Code with the `extension/` folder open to launch an Extension Development Host.

## 9. First Run (Phase 1 acceptance test)

```powershell
python -m winxcode_bridge build-deploy --project path\to\SampleCounterApp
```

Under the hood this runs `xtool dev build --ipa` in WSL2, then `vphoned.py install <ipa> --launch <bundle-id>`.

Expected result: the app builds in WSL2, installs into the VM, launches, and appears in the
`vphone-windows` window with no manual file copying.

## 10. Add PreviewKit to Your App (Phase 3)

In your app's `Package.swift` (or Xcode-style project via xtool), add the local or remote
`WinXcodePreviewKit` dependency and use it only in debug builds:

```swift
#if DEBUG
import WinXcodePreviewKit
#endif
```

Details will be finalized when Phase 3 lands.

## 11. Git Hygiene

The repo `.gitignore` must block at least:

```gitignore
*.ipsw
*.xip
*.ipa
*.sdk
.sdk/
*.qcow2
*.img
*.raw
*.p12
*.mobileprovision
node_modules/
.venv/
```

Never commit Apple binaries, VM disks, or signing material.

## 12. Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `wsl` not recognized | WSL not installed; run `wsl --install`, reboot |
| Doctor: Vulkan missing | Update GPU driver from the vendor, not Windows Update |
| Build is slow | Project is on `/mnt/c`; move the project or build dir into the WSL2 filesystem |
| Health check times out | VM still booting (allow up to ~95 s), or the daemon is not running; check VM console |
| Health check returns 403 | Request has an `Origin` header or a non-local `Host`; the bridge must send `Host: vphoned` and no `Origin` |
| `dlopen` fails for a hot-reload dylib | Dylib not ad-hoc signed; sign with `ldid -S` before upload |
| Path errors with spaces | Report a bug; all paths should go through the path mapper |
| `xtool build` says unknown command | The command is `xtool dev build` |
| Build output is a folder, not an `.ipa` | Add `--ipa` |
| Hot reload does nothing | App not built with PreviewKit in `DEBUG`, or guest `tmp/` not writable |

## 13. Legal Note

See "Legal & Licensing Responsibility" at the top of this guide.