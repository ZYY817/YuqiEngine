<div align="center">
  <img src="./assets/current/yuqi-logo.png" width="92" alt="宇奇引擎 Logo">

# 宇奇引擎 · Yuqi Engine

**面向 Windows 10 / 11 的模块化系统优化、检测、恢复与诊断工具**

**简体中文** · [English](./README_EN.md)

[![最新版本](https://img.shields.io/github/v/release/ZYY817/YuqiEngine?include_prereleases&style=flat-square&label=最新版本&color=0f9f92)](https://github.com/ZYY817/YuqiEngine/releases)
[![下载量](https://img.shields.io/github/downloads/ZYY817/YuqiEngine/total?style=flat-square&label=下载量&color=22c55e)](https://github.com/ZYY817/YuqiEngine/releases)
[![平台](https://img.shields.io/badge/平台-Windows%20x64-1677ff?style=flat-square)](#系统要求)
[![许可证](https://img.shields.io/badge/许可证-MIT-7c4dff?style=flat-square)](./LICENSE)

<img src="./assets/current/startup-current.gif" width="800" alt="宇奇引擎启动动画">
</div>

---

## 关于作者

宇奇引擎由我个人独立开发和维护，工作之余的大部分时间都投入在开发、设计、测试和发布上。开发中使用 AI 辅助提升效率，但功能规划、代码整合、实机测试、问题修复和最终发布均由我本人完成。个人测试设备有限，难免存在兼容性问题，感谢每一位使用和反馈的朋友。

## ☕ 请作者喝杯咖啡

如果宇奇引擎对你有帮助，欢迎请作者喝杯咖啡。

<div align="center">
  <img src="./assets/image/zhiyu微信赞赏 (1).jpg" width="220" alt="微信赞赏码">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="./assets/image/zhiyu支付宝赞赏.jpg" width="220" alt="支付宝赞赏码">
  <br>
  <sub>微信 / 支付宝</sub>
</div>

## 🚧 项目状态

> [!IMPORTANT]
> **全新版本正在制作中。**
> - 本仓库目前公开的是早期源码（v0.1.x），供学习和参考；
> - 新版本正在全面重构，将带来更强的性能和更完整的功能，发布后会第一时间在 [Releases](https://github.com/ZYY817/YuqiEngine/releases) 更新。

## 这是什么

宇奇引擎把分散在 Windows 各处的优化、诊断和恢复入口整合到一个界面里。它会先读取真实系统状态，告诉你当前设置是什么、是否适用、改了有什么作用和风险、如何恢复，再由你自己决定是否应用。

**先理解，再选择；可验证，也可恢复。** 它不是“一键提速”，也不承诺固定的 FPS 提升。

## 主要功能

| 范围 | 能力 |
|---|---|
| 游戏与性能 | 内存、音频、性能、CPU、显卡、网络、外设优化，电竞模式 |
| Windows 设置 | 隐私保护、系统调校、桌面体验、计划任务、系统服务、系统清理、Appx 应用清理 |
| 工具与恢复 | 硬件信息、网络测试、备份管理、系统还原点、修复中心、CPU 核心管理、电源方案编辑 |
| 安全机制 | 修改前保存恢复材料，修改后回读确认；无法确认时不会假装成功 |

<details>
<summary><strong>界面预览</strong></summary>

<br>
<img src="./assets/current/overview-v0.1.1.png" width="100%" alt="系统概览">
<img src="./assets/current/game-optimization-v0.1.1.png" width="100%" alt="游戏优化中心">
</details>

## 下载安装

前往 **[GitHub Releases](https://github.com/ZYY817/YuqiEngine/releases)** 下载，国内用户也可使用 **[夸克网盘](https://pan.quark.cn/s/432600ae9d8d)**。提供安装版和 ZIP 免安装版，软件内可切换中文 / English。

下载后可核对 SHA-256（与 Release 中提供的值一致即可）：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\下载的文件名.exe'
```

> 当前版本未购买代码签名证书，Windows 可能提示“未知发布者”，请只从上述官方渠道下载。

## 系统要求

| 项目 | 要求 |
|---|---|
| 系统 | Windows 10 2004（Build 19041）及以上 / Windows 11，64 位 |
| 内存 | 4 GB 以上，建议 8 GB |
| 磁盘 | 预留约 1 GB，用于程序、日志和备份 |
| 权限 | 检测功能无需管理员；修改系统设置时需要 |

## 使用建议

1. **先备份**：应用修改前，先创建宇奇引擎备份和 Windows 系统还原点（软件备份不包含个人文件）。
2. **少量应用**：只启用你了解的项目，不要一次全开。
3. **复测保留**：用自己的游戏和场景验证，没有改善就恢复。

## 问题反馈

遇到问题时，在软件中点击 **生成问题包**，会在本地生成一个已脱敏的排查 ZIP（不会自动上传）。把它和截图、操作步骤一起提交到 [GitHub Issues](https://github.com/ZYY817/YuqiEngine/issues)，或通过抖音 / B 站私信发给作者。

<details>
<summary><strong>反馈模板</strong></summary>

```text
宇奇引擎版本：
Windows 版本：
CPU / GPU：
问题模块：
操作步骤：
实际结果：
期望结果：
能否稳定复现：
问题包：已附上 / 无法生成
```
</details>

<details>
<summary><strong>常见问题</strong></summary>

**能保证提升 FPS 吗？**
不能。效果取决于硬件、驱动、系统和游戏本身，请以实际复测为准。

**为什么有些项目显示“待确认”或“不可用”？**
软件没有拿到可靠状态，或当前权限、系统版本、硬件条件不满足。展开详情可以看到具体原因。

**杀毒软件提示风险怎么办？**
先确认下载渠道和 SHA-256。不要直接关闭安全软件；如仍被拦截，请附上检测名称、文件哈希和问题包反馈。
</details>

## 许可证与官方渠道

本仓库源码基于 [MIT 协议](./LICENSE) 开源，欢迎学习、修改和二次开发。

宇奇引擎官方版本**永久免费**，仅通过以下渠道发布；任何收费获取的版本均非官方，请勿购买。

- **GitHub**：[ZYY817/YuqiEngine](https://github.com/ZYY817/YuqiEngine)
- **抖音**：[智宇](https://www.douyin.com/user/MS4wLjABAAAAtudWpqXWwZXYdkSk0YT36zpHEPiS2YuFsQL21ihiUxI)（抖音号 `35071658`）
- **Bilibili**：[智宇丶817](https://space.bilibili.com/41173761)（UID `41173761`）
- **夸克网盘**：[备用下载](https://pan.quark.cn/s/432600ae9d8d)

---

<div align="center">
  <strong>宇奇引擎 · Yuqi Engine</strong><br>
  <sub>先理解，再选择；可验证，也可恢复。</sub>
</div>
