# ResetGoogle

一个轻量级 Python 工具，通过修改 Google Chrome 的本地配置文件，为非美国用户解锁 Gemini 侧边栏 功能。

## 开发动机

Chrome 内置的 Gemini 侧边栏是一个非常实用的 AI 助手，但由于地区限制，该功能目前仅对美国用户开放。要启用该功能，需要同时满足以下条件：挂上美国节点的 VPN、将 Google 账号语言设置为 English (United States)、并将地区改为 United States。然而即便如此，Chrome 本地的功能资格标志仍可能未被激活，导致侧边栏依然无法显示。本工具正是为了解决这最后一步——通过直接修改 Chrome 的本地配置文件，将相关资格标志强制设为已激活状态，配合上述设置共同完成解锁。

## 实现原理

Chrome 将用户偏好设置和功能资格标志存储在本地一个名为 `Local State` 的 JSON 文件中。本脚本会修改其中三个关键字段：

1. `is_glic_eligible` — 将所有出现的该字段设为 `true`，使当前配置文件具备 Gemini/AI 功能资格。
2. `variations_country` — 将国家设为 `us`，让 Chrome 的功能开关系统将你识别为美国用户。
3. `variations_permanent_consistency_country` — 将地区锁定为 `us`，确保在 Chrome 更新后依然保持一致。

脚本会自动完成整个流程：关闭 Chrome → 修改配置 → 重新启动 Chrome，一键完成。

## 功能特性

- 跨平台支持：兼容 Windows、macOS 和 Linux
- 自动检测已安装的 Chrome 及其用户数据路径
- 自动关闭并重启 Chrome，使修改立即生效
- 安全无损：仅修改必要字段，其余配置保持不变

## 依赖条件

- Python 3.6+
- [`psutil`](https://pypi.org/project/psutil/)

安装依赖：

bash:
pip install psutil

## 使用方法

1. 克隆或下载本仓库
2. 安装依赖（见上方）
3. 运行脚本：

bash:
python resetgoogle.py

脚本执行流程：
- 自动检测本机 Chrome 安装版本
- 关闭所有正在运行的 Chrome 进程
- 修改 `Local State` 配置文件
- 自动重新启动 Chrome

> 注意： Chrome 更新后可能会重置相关标志，届时重新运行脚本即可。

## 平台支持

| 平台    | 稳定版 | Canary | Dev | Beta |
|-------- |--------|--------|-----|------|
| Windows | ✅     | ✅     | ✅  | ✅   |
| macOS   | ✅     | ✅     | ✅  | ✅   |
| Linux   | ✅     | ✅     | ✅  | ✅   |

## 开源协议

MIT


## 后续操作 启用 Gemini sidebar
1.在运行本文件后会自动进入chrome，在chrome网页打开开发者工具
2.打开devtool中的 Setting (点击齿轮状图标，通常在屏幕右上角)
3.点击AI innovation ， 启用 Gemini sidebar