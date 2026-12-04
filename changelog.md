# Magpie 2.0.0 / 20000

- 从 Magpie 1.0.13 升级官方 Android ARM64 核心至 **0.1.5648**。
- 版本递增至 **2.0.0 / 20000**；稳定 `updateJson` 地址保持不变：https://raw.githubusercontent.com/YooShare/magpie-module/main/update.json。
- 与上一版对比 ZIP 仍为 33 个条目；仅 customize.sh、module.prop、两份载荷哈希清单和核心 XZ 共 5 项变化，其余 28 项内容与全部权限不变。
- Bun **1.4.5**、代理、插件和运行策略不变。后续更高版本由管理器检查并由用户确认安装。
- 本轮针对性验证 73 项通过；未在手机管理器实机刷入，未做电池 A/B 或真实 Xingchi 服务联调。

## 完整性

- 文件：`magpie-2.0.0-core-0.1.5648.zip`
- 大小：66,424,827 字节
- SHA256：`2d74200d1dd2723db24eea2722ad9cd9a1c98284628f2efc945d3942dd44abf8`

保留包内已有第三方许可证。版本号表示模块封装版本，不表示上游 Magpie 核心版本。
