# Third-party components and provenance

This module packages and distributes separate components; it does not grant a new common license for every bundled file.

- **Magpie core 0.1.5831** — official [yetone/magpie Android ARM64 asset](https://github.com/yetone/magpie/releases/tag/v0.1.5831), with the corresponding MIT notice preserved in [Magpie-LICENSE](licenses/Magpie-LICENSE).
- **Bun Android ARM64 1.4.5** — inherited hash-pinned Android payload. [Bun-LICENSE.md](licenses/Bun-LICENSE.md) includes MIT and separately licensed dependencies, including JavaScriptCore. [Bun source](https://github.com/oven-sh/bun/tree/bun-v1.4.5) and [WebKit](https://github.com/oven-sh/WebKit) give upstream information, but do not establish this inherited binary's exact build provenance or satisfy any applicable source/relinking obligations by themselves.
- **KernelSU JavaScript WebUI bridge** — [tiann/KernelSU](https://github.com/tiann/KernelSU), Apache-2.0, with full text in [KernelSU-JS-Apache-2.0.txt](licenses/KernelSU-JS-Apache-2.0.txt).
- **xingchi-guard 0.8.0** — based on the preserved user-supplied original package. The bundled middleware adds only the exact `xingchi` provider ID to `PROVIDER_IDS`. The source archive, README and package.json are unchanged; source and installed middleware hashes are recorded separately. Its metadata declares MIT. No additional copyright identity or license grant is invented here.

Existing notices are preserved. The inherited Bun provenance limitations remain recorded and are not represented as a completed redistribution/legal audit.
