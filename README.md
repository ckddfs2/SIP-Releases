# SIP — 软件集成平台 · 发布页

SIP（Software Integration Platform）把厂商的 MCU 工程自动转换成标准化、可一键编译的工程。

**本仓库只提供发布产物与变更记录，不含源码。**

## 下载

| 版本 | 发布日期 | 产物 |
|---|---|---|
| **1.7** | 2026-12-04 | [SIP.exe](https://github.com/ckddfs2/SIP-Releases/releases/download/v1.7/SIP.exe) |
| 1.6 | 2026-12-03 | [SIP.exe](https://github.com/ckddfs2/SIP-Releases/releases/download/v1.6/SIP.exe) |
| 1.5 | 2026-12-03 | [SIP.exe](https://github.com/ckddfs2/SIP-Releases/releases/download/v1.5/SIP.exe) |
| 1.4 | 2026-11-03 | [SIP.exe](https://github.com/ckddfs2/SIP-Releases/releases/download/v1.4/SIP.exe) |
| 1.3 | 2026-10-29 | [SIP.exe](https://github.com/ckddfs2/SIP-Releases/releases/download/v1.3/SIP.exe) |

- 单文件、自带运行时（Python + JRE + PlantUML），**无需安装，下载后双击运行**。
- 平台：Windows 64 位。
- 文件大小约 106.8 MB；SHA-256 `decb3f2d6753b75bcad851e1558093055ae860e372c89f9d19a59f6e5ed85a84`。
- 1.7 新增换机器自动发现并确认 Polyspace / TESSY 路径与版本；1.6 新增 MLX81113（Melexis 81113xBB）工程支持与新工程接入 Skill；1.5 新增 Telink RISC-V、IM908 / PDLC（Keil AC6）与 Blanc AUTOSAR（IAR Cortex-M33）工程支持，并修复 Polyspace include 顺序；1.4 新增「测试结果统计」工作簿与 Web 页面，并支持详设作者 / 邮箱。

## 变更记录

见 [CHANGELOG.md](CHANGELOG.md)，或各版本 Release 的说明。

## 说明

- Releases 由维护者在版本发布时更新，每个版本附带对应的 `SIP.exe`。
- 页面上自动生成的 “Source code” 压缩包只是本仓库（说明 + 变更记录）的快照，**不包含 SIP 源码**。
