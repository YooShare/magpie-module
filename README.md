# Magpie Module

Android ARM64 的 Magpie 模块发布仓库，供支持通用模块更新格式的 **KernelSU / Magisk / APatch** 使用。
本仓库是模块封装与分发工程；[Magpie 上游项目](https://github.com/yetone/magpie)提供官方核心。

## 下载和安装

- [最新正式发布](https://github.com/YooShare/magpie-module/releases/latest)
- 当前模块 **2.1.10 / 20110**，Magpie 核心 **0.1.8073**，Bun **1.4.5**。
- 从 Releases 下载完整模块 ZIP，在所用 Root 管理器中确认安装，并按管理器提示重启。
- 仅适用于 Android ARM64；保留原管理器 WebUI 和浏览器 Action 入口。

## 本版变化

- Magpie 核心更新至官方 **0.1.8073**。
- 上游本版更新内容：[Magpie v0.1.8073 官方发布说明](https://github.com/yetone/magpie/releases/tag/v0.1.8073)；[官方最新发布页](https://github.com/yetone/magpie-releases/releases/latest)。

## 插件统计

内置 xingchi-guard 0.8.0 通过 `onRequest`、`onProvider` 接入核心统计；在承接请求的核心 WebUI 的 Plugins → Installed 卡片中查看调用次数与平均耗时。

调用次数是 hook 执行总数，一次请求可能触发多个 hook；平均值为 hook 执行耗时。计数保存在当前核心进程中，重启或插件重载后清零。官方卡片会在加载、操作或返回页面时刷新；具体更新频率由官方核心决定。

## 在线更新

```text
https://raw.githubusercontent.com/YooShare/magpie-module/main/update.json
```

管理器读取四字段清单并比较 `versionCode`，下载和安装由用户在管理器中确认。1.0.12 及更早版本需先手动安装 1.0.13 或更新版本。

## 本版验证范围

本轮已通过 85 项定向检查，覆盖官方核心来源与摘要、插件来源和处理逻辑、更新契约、32 项安装包逐条目比较及可复现构建；具体结果按本轮验证记录。

本轮经用户明确确认，Android 原生验证无法执行时可按 NOT_RUN 记录并继续。本轮 Android ARM64 核心 / Bun、完整 Android 安装器和实机管理器安装验证均为 **NOT_RUN**。Linux 结果不替代 Android 或实机验证；历史测试未计入本轮。详见 [release-info.json](release-info.json)。

## 完整性和来源

- 完整 ZIP 的 SHA256 见 [SHA256SUMS](SHA256SUMS)。保留压缩载荷与安装后原始载荷双哈希检查。
- 公开仓库仅存放发布文件；本机配置、账号、聊天记录、日志和认证令牌均不上传。
- 各组件的许可证及来源见 [THIRD_PARTY.md](THIRD_PARTY.md)和 [licenses](licenses)。
