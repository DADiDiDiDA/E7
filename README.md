# 第七史诗 · 日常挂机

[![Release](https://img.shields.io/github/v/release/DADiDiDiDA/E7?label=release)](https://github.com/DADiDiDiDA/E7/releases/latest)
[![License](https://img.shields.io/github/license/DADiDiDiDA/E7?label=license)](LICENSE)
[![MaaFramework](https://img.shields.io/badge/framework-MaaFramework-blueviolet)](https://github.com/MaaXYZ/MaaFramework)
![Platform](https://img.shields.io/badge/platform-Android%20(ADB)-3ddc84)

> 个人自用存档：基于 [MaaFramework](https://github.com/MaaXYZ/MaaFramework) 把《第七史诗》的日常任务自动化。
> 任务逻辑都写在 `assets/` 里，欢迎直接 copy 改造，无需询问，也无需另行告知。
> 仅在 MuMu 模拟器上测试过。

## 它能做什么

基于 `assets/interface.json` 共提供 **10 项任务**，**默认全部勾选**；在 MAA 启动器（MFAAvalonia）的任务列表中勾选 / 取消对应项，即可自定义要运行的任务。

| 任务 | 说明 | 默认勾选 | 相关选项 |
| --- | --- | --- | --- |
| **🎮 进入游戏** | 启动并进入游戏主界面，可在选项中跳过启动 | 是 | 启动模式 |
| **🌿 圣域精灵之森照料** | 进入圣域照料精灵之森（依次点击企鹅、泉水、植物并照料） | 是 | — |
| **📧 邮件奖励领取** | 一键领取邮箱内的全部奖励 | 是 | — |
| **🛒 商店购买每日物品** | 只购买商店中的每日免费礼包 | 是 | — |
| **⚔️ 刷体力** | 按选项刷取指定的讨伐副本，只刷地狱级难度 | 是 | 讨伐关卡选择 |
| **🏟️ 竞技场10次** | 只刷人机竞技场；快速战斗或挑战次数不足时自动退出 | 是 | — |
| **⚔️ 骑士团签到并请求资源** | 完成骑士团签到并请求经验精灵，不赠送资源 | 是 | — |
| **🎁 领取活跃度奖励** | 只领取活跃度达到 100 时的奖励 | 是 | — |
| **🎪 活动奖励处理** | 自动检测并领取活动界面的可领取奖励，各项活动可单独开关 | 是 | 周年每日 20 抽、xx 日记、免费召唤使用、xx 之路日常领取 |
| **⏹️ 退出游戏** | 退出游戏；也可改用启动器设置里的「任务完成后退出」 | 是 | — |

## 任务选项

| 适用任务 | 选项 | 可选值 | 默认 |
| --- | --- | --- | --- |
| 🎮 进入游戏 | 启动模式 | 🚀正常启动 / 📋跳过启动 | 🚀正常启动 |
| ⚔️ 刷体力 | 讨伐关卡选择 | 双足飞龙 / 魔像 / 报丧妖 / 阿吉玛纳克 / 卡戴斯 | 双足飞龙 |
| 🎪 活动奖励处理 | 周年领取每日20抽 | 开启 / 关闭 | 开启 |
| 🎪 活动奖励处理 | 活动：xx日记 | 开启 / 关闭 | 开启 |
| 🎪 活动奖励处理 | 免费召唤使用 | 开启 / 关闭 | 开启 |
| 🎪 活动奖励处理 | xx之路日常领取 | 开启 / 关闭 | 开启 |

- **🚀正常启动**：正常启动游戏客户端；**📋跳过启动**：不启动游戏，直接开始任务（适用于已用模拟器启动游戏的情况）。
- **讨伐关卡掉落**：双足飞龙（暴击 / 命中 / 速度）、魔像（攻击 / 生命 / 防御 / 守护）、报丧妖（抵抗 / 吸血 / 爆伤 / 反击）、阿吉玛纳克（夹攻 / 免疫 / 愤怒）、卡戴斯（憎恨 / 伤口 / 穿透 / 激流）。

## 使用前准备

- **控制器**：安卓端（ADB），`display_short_side: 720`
- **模拟器**：MuMu 模拟器，分辨率建议 **1920 × 1080**
- 刷体力只打地狱级难度；竞技场只刷人机；骑士团只请求经验精灵；活跃度只领 100 档奖励（详见各任务说明）

## 安装与运行

### 下载发布包（推荐）

1. 前往 [Releases](https://github.com/DADiDiDiDA/E7/releases/latest)，按操作系统与架构下载对应压缩包：
    - Windows 通常选择 `E7-win-x86_64-v*.zip`（ARM 设备选 `aarch64`）
    - macOS / Linux / Android 同理，按 `<os>-<arch>` 选择
2. 解压后运行目录中的 MFAAvalonia 启动器（Windows 为 `MFAAvalonia.exe`）。
    - 启动器为非自包含发布，若提示缺少运行时，请先安装 [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)
    - Android 平台压缩包不含桌面启动器，仅包含 MaaFramework 资源文件
3. 按「使用前准备」完成模拟器与游戏设置，在启动器中勾选任务后开始运行

### 从源码运行与打包

本仓库基于 [MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate) 模板：本地调试与构建流程见 [开发文档](docs/zh_cn/develop/how_to_develop.md)；推送 `v*` 标签后由 [install 工作流](.github/workflows/install.yml) 自动打包并发布 Release。

## 项目结构

```text
assets/
├── interface.json      # 任务、选项与控制器定义（Project Interface V2）
└── resource/
    ├── pipeline/       # 任务流水线
    ├── image/          # 图像模板
    └── model/          # OCR 等模型
agent/                  # Python 自定义动作 / 识别器
docs/zh_cn/develop/     # 开发与打包说明
```

## 说明

- 自用稳定，日常够用；遇到问题会更新修复。
- 长期不更新，即视为弃坑。
- 本项目以 [MIT License](LICENSE) 开源，仅供学习与个人使用；请遵守游戏用户协议，使用脚本产生的账号风险由使用者自行承担。
