# Magpie 1.0.13 / 10013

- 为 KernelSU / Magisk / APatch 支持的通用模块更新格式加入 GitHub `updateJson` 更新源。
- 更新源仓库：https://github.com/YooShare/magpie-module。
- 从 1.0.12 升级：ZIP 仍为 33 个条目，仅 `module.prop` 的版本和更新地址变化，其余 32 项内容与全部权限不变。
- 核心仍为 **0.1.5564**，Bun **1.4.5**；不升级其他组件或改动运行策略。
- 旧版没有更新源，首次请手动安装此完整 ZIP。后续更高版本由管理器检查并由用户确认安装。
- 本轮针对性验证 72 项通过；未在手机管理器实机刷入，未做电池 A/B 或真实 Xingchi 服务联调。

## 完整性

- 文件：`magpie-1.0.13-core-0.1.5564.zip`
- 大小：66,161,506 字节
- SHA256：`fbaa10ec5c9efacf03efaf965ac4d982b0ea6162c042d0c29d39ce594fb94df4`

保留包内已有第三方许可证。版本号表示模块封装版本，不表示上游 Magpie 核心版本。
