# Third-party components and provenance

The module packages separate components under their respective licenses. Existing notices are preserved.

- **Magpie core 0.1.7092** — official [yetone/magpie Android ARM64 asset](https://github.com/yetone/magpie-releases/releases/tag/v0.1.7092); the asset digest and SHA256SUMS both match. MIT notice in [Magpie-LICENSE](licenses/Magpie-LICENSE).
- **Bun Android ARM64 1.4.5** — inherited, hash-pinned Android payload. [Bun-LICENSE.md](licenses/Bun-LICENSE.md) covers MIT and separately licensed dependencies including JavaScriptCore. [Bun source](https://github.com/oven-sh/bun/tree/bun-v1.4.5) and [WebKit](https://github.com/oven-sh/WebKit) provide upstream information; these links do not establish the inherited binary's exact build provenance or substitute for applicable source/relinking obligations.
- **KernelSU JavaScript WebUI bridge** — [tiann/KernelSU](https://github.com/tiann/KernelSU), Apache-2.0; full text in [KernelSU-JS-Apache-2.0.txt](licenses/KernelSU-JS-Apache-2.0.txt).
- **xingchi-guard 0.8.0** — adapted from the user-supplied xingchi-window 0.8.0 ZIP. Only the plugin identity text, manifest entry and precise `xingchi` provider ID are adapted; the source processing algorithm and onRequest model regex are retained. An explanatory README is added. Source and installed SHA256 values are recorded separately. The source manifest declares MIT; no additional copyright identity or license grant is invented.

The inherited Bun provenance limitation remains recorded. This document does not represent a completed redistribution/legal audit or assign a common license to all files.
