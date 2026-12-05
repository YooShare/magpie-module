# Magpie Module

Android ARM64 的 Magpie 模块发布仓库，供支持通用模块更新格式的 **KernelSU / Magisk / APatch** 使用。
这是 Android 模块封装与分发仓库，不是 [Magpie 上游项目](https://github.com/yetone/magpie) 的官方仓库。

## 下载和安装

- [最新正式发布](https://github.com/YooShare/magpie-module/releases/latest)
- 当前模块 **2.0.5 / 20005**，核心 **0.1.5773**，Bun **1.4.5**。
- 从 Releases 下载完整模块 ZIP，在所用 Root 管理器中确认安装，按管理器提示重启。
- 仅适用于 Android ARM64；不提供 Root 获取或内核刷写功能。
- 原管理器 WebUI 与浏览器 Action 入口保留；入口呈现取决于管理器版本。

## 在线更新

模块使用通用 `updateJson`：

```text
https://raw.githubusercontent.com/YooShare/magpie-module/main/update.json
```

管理器读取该清单、比较 `versionCode`，发现新版后按其界面提示下载、安装。
这不是 GitHub 实时强推，也不是后台静默刷入。检查频率、提示方式和兼容性取决于管理器版本及网络。
**1.0.12 及更早版本没有该地址，需要先手动安装 1.0.13 或更新版本一次**，之后才能通过此源检查后续模块版本。
仅发布 GitHub Release 不会改变手机：发布者还必须完成包验证并同步稳定更新清单。

本版原样重新内置用户提供的 xingchi-guard 0.8.0，安装时自动部署并注册，安装步骤显示“安装内置插件”和“内置插件xingchi-guard已注册”。升级仍仅静默退役能以精确模块路径、私有归属记录和固定历史 SHA 证明由本模块管理的未修改 xingchi-window；用户修改和未知内容保持原样。原 WebUI、Action、Bun、网关恢复及 MAGPIE_WEB_KEY 认证保留。核心保持 0.1.5773。
未在三个管理器中执行实机刷入验证，不把元数据兼容声明当作实机测试。

## 完整性和安全

- 完整 ZIP 的 SHA256 见 [SHA256SUMS](SHA256SUMS) 与对应 Release；清单不指向上游裸 CLI。
- 压缩载荷与安装后原始载荷的双哈希检查继续保留。
- 本仓库不存放用户配置、账号、聊天记录、设备日志或认证令牌。
- 更新包以 Root 权限安装。请核对仓库归属和发布说明；HTTPS 与 SHA256 不能替代独立的签名信任。
- 本仓库不含自动追踪上游并静默发布/安装的定时任务。

## 第三方组件

许可证和来源说明见 [THIRD_PARTY.md](THIRD_PARTY.md) 与 [licenses](licenses)。
各组件依各自许可证提供；不把整个打包模块统一声明为 MIT，也不改变原组件权利。
