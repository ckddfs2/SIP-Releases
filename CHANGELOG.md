# 变更记录

## 1.7 — 2026-12-04

### 修复 / 改进

- **换机器自动发现并确认 Polyspace / TESSY**：`SIP.exe` 在别的电脑上运行时，自动扫描 C–F 盘的 MATLAB / Polyspace / Razorcat 安装，列出候选路径与版本（如 `R2018b` / `R2023b` / `TESSY 5.1`），由工程师确认后写入 `02_Build/tool_paths.json`；首次运行、工程来自另一台机器（`_host` 不一致）、记录失效或 `--setup` 时触发确认，同一台机器不重复询问；CI / 管道输入保持静默。
- **生成工程跟随确认结果**：`SipPathConfig` 优先读取 `tool_paths.json` 与 `_env.bat` 导出的 `POLYSPACE_EXE` / `TESSY_EXE` / `MLXIDE_EXE`，不再静默回落到开发机的 `C:\Program Files\MATLAB\R2018b`。
- **修复 `_env.bat` 工具路径导出**：原 `for /f` 解析 `tool_paths.json` 时引号与 `%` 被 cmd 二次处理，`SIP_TOOL_*` / `POLYSPACE_EXE` / `TESSY_EXE` / `MLXIDE_EXE` 实际从未导出。

### 验证

- MLX81113：45/45 编译，0 error；`Application.hex` MD5 `7b9a62a4a54a8f0f75714cc9e780355b` 与厂商一致。
- 自动发现 / 确认 / 同机不重复提示 / 异机再确认 / 非交互不阻塞 / `SipPathConfig` 路径优先级均有单元测试覆盖。

### 分发

- `SIP.exe` 112,012,592 B（约 106.8 MB），SHA-256 `decb3f2d6753b75bcad851e1558093055ae860e372c89f9d19a59f6e5ed85a84`。

## 1.6 — 2026-12-03

### 新增

- **MLX81113（Melexis 81113xBB / mlx16-gcc）**：Melexis 芯片从 `Makefile.configure.mk` 的 `PRODUCT` + `CHIP_REVISION` 推导；make 表达式按 `ifeq/ifneq` 只解析生效分支，宏与 include 顺序对齐厂商 include 链，对象顺序按厂商 `SRCS_APP`；补复制 `derivedlibs.mk` 恢复 `-DFW_SYS_SERVICES`；主链接脚本优先 Demo 自带 `code/src/<chip>.ld`；工具链优先 Melexis IDE 自带编译器，复现厂商系统头顺序。
- **新工程接入 Skill**：新增 `.claude/skills/sip-new-project`，把“分析 → 核对抽取 → 补规则 → 隔离生成 → 原厂对比”的流程和只读 probe 固化下来。

### 验证

- MLX81113：45/45 编译，0 error；`Application.hex` 与厂商镜像逐字节一致；`.flash_data` 185 条输入段一致；全局符号 diff=0。
- 回归 BSG（81118xAA）：64/64 编译，hex 与改动前一致。
- Web UI / CLI / 详设 / RP / 代码审查抽测通过；Polyspace 全工程 41/41 文件，18 defects / 807 MISRA。

### 分发

- `SIP.exe` 112,006,887 B（约 106.8 MB），SHA-256 `f63a8c85bb180fbc910faaca8b1e79cf382bc69c4e7b76f54e7d37625e466ffc`。

## 1.5 — 2026-12-03

### 新增

- **Telink RISC-V（TL721X / TL7218）**：新增 `telink-riscv-gcc` 预设与 Telink 适配器；支持 `.cproject` 多具名配置选择、`--demo-project` 指定配置；`Algorithm` 拆为独立头文件模块，Bootloader 支持顶层模块与 AUTOSAR 再分层。
- **IM908 / PDLC（Keil MDK AC6）**：识别 `.scf` scatter 文件；armlink 入口按 Demo `.lnp` 决定，未指定时保持默认入口；IM90 按文件职责分类；修正 Cortex-M0+ 识别与逗号分隔的 `<Define>` 解析。
- **Blanc AUTOSAR（IAR / YTM32B1ME0 / Cortex-M33）**：扁平 AUTOSAR 目录按目录即模块；`project.yaml` 新增 `include_order` 保持 `.ewp` 的 `-I` 顺序；按 CMSIS 设备头推断内核；IAR `.S` 使用 iasmarm 汇编并修正链接 `--cpu`。

### 修复

- **Polyspace include 顺序（v1.5.2）**：`include_order` 同时应用于分析 scope、编译参数文件与 `.psprj`，避免同名头文件选中错误版本；预检失败时仍阻止全量分析，防止静默漏文件。

### 分发

- `SIP.exe` 111,978,258 B（约 106.8 MB），SHA-256 `7e8c10025767e8d94f6886aa1b8dab1205784f95456ef6cc3ec720cb3fb5b776`。

## 1.4 — 2026-11-03

### 新增

- **测试结果统计（Web UI + CLI）**：按模块汇总详细设计、Polyspace、TESSY、代码评审与配置评审结果，生成 `DEV_SW_Testprotocol.xlsx`。
  - Web 左侧新增「测试结果统计 Statistics」页：最左列固定为模块，负责人 / 评审人可直接编辑，逐项显示状态与计数，并可查看文档路径、测试结果路径与备注。
  - CLI 新增 `--testprotocol` 系列参数；生成工程自带的 `setup_dev_env.bat` 新增 `[S] Statistics` 菜单（非交互模式 `testprotocol`）。
  - 工作簿含 `Project` / `Components` / `Artifacts` / `Owners` / `Legend` 五页；状态码沿用 FA / CA / NA / NP / NN / NE。
- **详设作者与邮箱**：面板生成模块详设时可填写作者与邮箱，同步写入 §1.3 联系人表与导出 PDF 封面。

### 分发

- `SIP.exe` 111,858,361 B（约 106.7 MB），SHA-256 `4ff531b814053430e6130b50a1c71a1b5573228639056815e3bcd312d81ff66f`。

## 1.3 — 2026-10-29

### 修复

- **Web UI 导出详设 PDF 报 `No module named 'PIL'`**：打包配置误把 Pillow 排除，而内置 reportlab 5.0.1 在 `reportlab/lib/utils.py` 顶层无条件 `from PIL import Image`，导致冻结版 exe 的所有 PDF 导出在导入阶段失败（Markdown 仍能保存）。现已在 exe 中带上 Pillow，详设 PDF（含 PlantUML 图）恢复生成。

### 分发

- `SIP.exe` 体积由 105,501,559 B 增至 111,764,377 B（约 +6.0 MB），SHA-256 `681ea0e1a12284544a9de7402e3dfb4c151773cdf45eb300878cb4be523c4124`。

## 1.2 — 2026-10-28

首个公开发布版本。

### 工具接入

- **TESSY 宿主测试**：使用 TESSY 自带的 x86 GNU GCC 在主机上运行，不依赖 Keil / IAR / 调试器；自动生成 `tessy_compat.h`，把固件通过绝对地址访问的 SFR 映射到 `VirtualAlloc` 内存，并自动为驱动写入 `-include`。
- **Polyspace 预检与自动 shim**：分析前先做 `-to compile` 纯编译预检，失败即中止，避免“静默跳过编译失败文件”的假成功；IAR 工程自动生成 `ps_compat` 影子头并注入关键字空宏，只影响分析侧，不改 `01_Sources`。
- **需求页三页签**：SRS 拆分 → 单元需求 → 绑定与追溯（函数绑定、用例链接、XLSX / PDF 导出）。

### 日常开发入口

- 生成的工程自带 `02_Build\setup_dev_env.bat` v2.0.3：17 项交互菜单、21 种非交互模式，覆盖 discover / modules / toolchain / gen / build / clean / Eclipse / TESSY / Polyspace 等。

### 修复

- TESSY 宿主测试全部 `notexecuted`、`TC/C=0`、无覆盖率：修复 SFR 绝对地址访问崩溃与驱动 `-include` 缺失。
- Polyspace 静默漏分析：改为预检不通过即中止。

### 文档

- 中英文档、PDF 与介绍 PPT 刷新到 1.2；架构与流程示意图改用 PlantUML 绘制。

### 分发

- `SIP.exe`（约 100.6 MB）超出仓库单文件限制，改由 GitHub Releases 分发。
