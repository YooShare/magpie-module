# Third-party components and provenance

This release is a module packaging/distribution project, not a new license grant for every bundled component.
The original per-component notices remain in the ZIP and are mirrored here without modification.

- **Magpie core 0.1.5648** — [yetone/magpie](https://github.com/yetone/magpie), official Android ARM64 release asset; MIT copyright and license in [Magpie-LICENSE](licenses/Magpie-LICENSE).
- **Bun Android ARM64 1.4.5** — inherited, hash-pinned Android payload from the original module. The bundled [Bun-LICENSE.md](licenses/Bun-LICENSE.md) identifies MIT and separately licensed dependencies including LGPL JavaScriptCore. [Bun source at bun-v1.4.5](https://github.com/oven-sh/bun/tree/bun-v1.4.5) and [WebKit](https://github.com/oven-sh/WebKit) provide upstream source/build information; these links do not establish the exact build provenance or substitute for any applicable source/relinking obligations of this inherited binary.
- **KernelSU JavaScript WebUI bridge** — [tiann/KernelSU](https://github.com/tiann/KernelSU), Apache-2.0; full text in [KernelSU-JS-Apache-2.0.txt](licenses/KernelSU-JS-Apache-2.0.txt).
- **xingchi-guard 0.8.0** — adapted from the original xingchi-window module; its package metadata declares MIT. No additional copyright identity or license grant is invented by this repository.
- **DNS/CONNECT proxy** — unchanged, hash-pinned payload inherited from the original module; an independent upstream version, source repository and separate license were not identified in the inherited release records.

The last two provenance limitations and the inherited Bun build provenance are explicitly recorded, not represented as a completed redistribution/legal audit. Do not assume all packaged files share the Magpie core's MIT license. Existing notices are preserved; rights not granted by their holders are not granted here.
