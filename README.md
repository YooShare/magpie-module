# Magpie Module

Android ARM64 的 Magpie 模块发布仓库，供支持通用模块更新格式的 **KernelSU / Magisk / APatch** 使用。
本仓库是模块封装与分发工程，不是 [Magpie 上游项目](https://github.com/yetone/magpie) 的官方仓库。

## 下载和安装

- [最新正式发布](https://github.com/YooShare/magpie-module/releases/latest)
- 当前模块 **2.0.6 / 20006**，Magpie 核心 **0.1.5831**，Bun **1.4.5**。
- 从 Releases 下载完整模块 ZIP，在所用 Root 管理器中确认安装，并按管理器提示重启。
- 仅适用于 Android ARM64；原管理器 WebUI 与浏览器 Action 入口保留。

## 本版变化

- Magpie 核心更新至官方 **0.1.5831**。
- xingchi-guard 的 `PROVIDER_IDS` 新增精确值 `xingchi`。原四个 ID、`onRequest` 模型匹配范围及其余算法保持原样。

## 在线更新

```text
https://raw.githubusercontent.com/YooShare/magpie-module/main/update.json
```

管理器读取四字段清单并比较 `versionCode`，由用户在管理器中确认下载和安装；不提供后台静默刷入。1.0.12 及更早版本需要先手动安装 1.0.13 或更新版本一次。

## 本版验证范围

维护者已明确授权本轮不进行 Android 原生验证而直接发布。本版完成 69 项本地检查；Android ARM64 核心/Bun、core/moejs、完整安装器原生回归和实机管理器验证本轮均为 **NOT_RUN**。旧版测试不计入本轮，不能把这些本地检查解读为 Android 原生或实机兼容保证。完整记录见 [release-info.json](release-info.json)。

## 完整性和安全

- 完整 ZIP 的 SHA256 见 [SHA256SUMS](SHA256SUMS)，压缩载荷和安装后原始载荷的双哈希检查保留。
- 包以 Root 权限安装，请核对仓库归属及对应 Release；HTTPS 与 SHA256 不替代独立发布者签名。
- 本仓库不存放用户配置、账号、聊天记录、设备日志或认证令牌。
- [第三方组件与来源](THIRD_PARTY.md)及 [licenses](licenses)保留各自权利，不把整包统一声明为 MIT。
