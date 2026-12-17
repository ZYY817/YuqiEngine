<div align="center">
  <img src="./assets/current/yuqi-logo.png" width="92" alt="Yuqi Engine Logo">

# Yuqi Engine

**A modular Windows 10 / 11 tool for system optimization, status checks, recovery, and diagnostics**

[简体中文](./README.md) · **English**

[![Latest Release](https://img.shields.io/github/v/release/ZYY817/YuqiEngine?include_prereleases&style=flat-square&label=Latest&color=0f9f92)](https://github.com/ZYY817/YuqiEngine/releases)
[![Downloads](https://img.shields.io/github/downloads/ZYY817/YuqiEngine/total?style=flat-square&label=Downloads&color=22c55e)](https://github.com/ZYY817/YuqiEngine/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-1677ff?style=flat-square)](#system-requirements)
[![License](https://img.shields.io/badge/License-MIT-7c4dff?style=flat-square)](./LICENSE)

<img src="./assets/current/startup-current.gif" width="800" alt="Yuqi Engine startup animation">
</div>

---

## About the Author

Yuqi Engine is independently developed and maintained by one person, with most spare time outside work going into development, design, testing, and releases. AI is used as an assistant to work more efficiently, but feature planning, code integration, hands-on testing, bug fixes, and final releases are all done by the author. Testing devices are limited, so compatibility issues may exist — thank you to everyone who uses the software and sends feedback.

## ☕ Buy the Author a Coffee

If Yuqi Engine helps you, feel free to buy the author a coffee.

<div align="center">
  <img src="./assets/image/zhiyu微信赞赏 (1).jpg" width="220" alt="WeChat Pay QR code">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="./assets/image/zhiyu支付宝赞赏.jpg" width="220" alt="Alipay QR code">
  <br>
  <sub>WeChat Pay / Alipay</sub>
</div>

## 🚧 Project Status

> [!IMPORTANT]
> **A brand-new version is in development.**
> - The source currently published in this repository is an early version (v0.1.x), shared for learning and reference;
> - The new version is a full rebuild with better performance and more complete features. It will be published on [Releases](https://github.com/ZYY817/YuqiEngine/releases) as soon as it is ready.

## What It Is

Yuqi Engine brings Windows optimization, diagnostics, and recovery into one interface. It reads the real system state first, then explains the current setting, whether it applies to your PC, what a change does, its risks, and how to undo it — and lets you decide.

**Understand first, then choose. Verifiable and recoverable.** It is not a one-click speed-up tool and does not promise a fixed FPS gain.

## Features

| Area | Capabilities |
|---|---|
| Gaming & performance | Memory, audio, performance, CPU, graphics, network, and peripheral tuning; esports mode |
| Windows settings | Privacy, system tweaks, desktop experience, scheduled tasks, services, system cleanup, Appx cleanup |
| Tools & recovery | Hardware info, network test, backup manager, restore points, repair center, CPU core management, power plan editor |
| Safety | Saves recovery data before changes and reads back after; never reports success it cannot confirm |

<details>
<summary><strong>Screenshots</strong></summary>

<br>
<img src="./assets/current/overview-v0.1.1.png" width="100%" alt="System overview">
<img src="./assets/current/game-optimization-v0.1.1.png" width="100%" alt="Game optimization center">
</details>

## Download

Download from **[GitHub Releases](https://github.com/ZYY817/YuqiEngine/releases)** (users in China can also use **[Quark Drive](https://pan.quark.cn/s/432600ae9d8d)**). Both an installer and a portable ZIP are provided; the UI can be switched between Chinese and English.

Verify the SHA-256 against the value published in the release:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\downloaded-file.exe'
```

> The current build is not code-signed, so Windows may show "Unknown publisher". Only download from the official channels listed below.

## System Requirements

| Item | Requirement |
|---|---|
| OS | Windows 10 2004 (Build 19041) or later / Windows 11, 64-bit |
| Memory | 4 GB or more, 8 GB recommended |
| Disk | About 1 GB free for the app, logs, and backups |
| Permissions | Checks run without admin; changing system settings requires admin |

## Recommendations

1. **Back up first**: create a Yuqi Engine backup and a Windows restore point before applying changes (the app backup does not include personal files).
2. **Apply a few at a time**: only enable items you understand.
3. **Retest**: verify with your own games and workloads; revert anything that doesn't help.

## Report an Issue

In the app, click **Generate problem package**. It creates a local, anonymized troubleshooting ZIP (nothing is uploaded automatically). Submit it with screenshots and steps to [GitHub Issues](https://github.com/ZYY817/YuqiEngine/issues), or send it to the author on Douyin / Bilibili.

<details>
<summary><strong>Report template</strong></summary>

```text
Yuqi Engine version:
Windows version:
CPU / GPU:
Module:
Steps:
Actual result:
Expected result:
Reproducible:
Issue package: attached / could not generate
```
</details>

<details>
<summary><strong>FAQ</strong></summary>

**Does it guarantee higher FPS?**
No. Results depend on hardware, drivers, Windows version, and the game. Measure on your own setup.

**Why are some items "Pending" or "Unavailable"?**
The app could not get a reliable state, or permissions, Windows version, or hardware requirements are not met. Expand the details to see why.

**My antivirus flags it. What should I do?**
Check the download source and SHA-256 first. Don't disable your security software; if it is still blocked, report the detection name, file hash, and an issue package.
</details>

## License & Official Channels

The source in this repository is released under the [MIT License](./LICENSE). You are welcome to study, modify, and build on it.

The official Yuqi Engine is **free forever** and is only published through the channels below. Any paid copy is unofficial — please don't buy it.

- **GitHub**: [ZYY817/YuqiEngine](https://github.com/ZYY817/YuqiEngine)
- **Douyin**: [智宇](https://www.douyin.com/user/MS4wLjABAAAAtudWpqXWwZXYdkSk0YT36zpHEPiS2YuFsQL21ihiUxI) (ID `35071658`)
- **Bilibili**: [智宇丶817](https://space.bilibili.com/41173761) (UID `41173761`)
- **Quark Drive**: [Mirror download](https://pan.quark.cn/s/432600ae9d8d)

---

<div align="center">
  <strong>Yuqi Engine</strong><br>
  <sub>Understand first, then choose. Verifiable and recoverable.</sub>
</div>
