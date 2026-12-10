# Third-Party Notices & Attributions

WinXcode is an independent orchestration layer and developer tooling suite designed to interoperate with external open-source projects. WinXcode is **not affiliated with, endorsed by, or sponsored by Apple Inc., xtool-org, or atomsprout**.

WinXcode interacts with upstream dependencies strictly via external process execution, IPC sockets, and read-only Git submodules without modifying or relicensing upstream source code.

---

## 1. xtool (`xtool-org/xtool`)

* **Repository:** https://github.com/xtool-org/xtool
* **License:** MIT License
* **Usage in WinXcode:** Invoked externally inside WSL2 to compile Swift/SwiftUI/UIKit projects against user-supplied iOS SDKs, package `.ipa` bundles, provide Build Server Protocol (`.bsp`) metadata for `sourcekit-lsp`, and perform `.dylib` hot-reloading via `xload`.

### Upstream License Text (MIT)

> Copyright (c) xtool-org contributors
>
> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.

---

## 2. vphone-windows (`atomsprout/vphone-windows`)

* **Repository:** https://github.com/atomsprout/vphone-windows
* **License:** GNU Lesser General Public License v3.0 (LGPL-3.0) / GNU General Public License v2.0 (QEMU components)
* **Usage in WinXcode:** Executed as an isolated external process on Windows to run virtualized ARM64 environments with Vulkan/SDL3 graphics translation. WinXcode communicates with `vphone-windows` exclusively over process boundaries (`vphone-ctl.ps1`, `vphoned.py`, QMP sockets, and `virtio-vsock`).
* **Compliance Note:** Users retain full rights under the LGPL-3.0 / GPL-2.0 to inspect, modify, rebuild, and replace the underlying QEMU and `vphone-windows` components used alongside WinXcode. Full source code for `vphone-windows` is available at its upstream repository linked above.

---

## 3. Apple SDKs, Xcode & iOS Firmware Images

* **Copyright:** Apple Inc.
* **Notice:** WinXcode does **not** distribute, host, or bundle `Xcode.xip`, iOS SDKs, iOS `.ipsw` restore images, or any Apple proprietary binaries. Users must obtain these files independently from official Apple channels and comply with Apple's applicable software license agreements.