<sub>🌐 <b>中文</b> · <a href="README.en.md">English</a></sub>

<div align="center">

# Windows 性能与功耗运维大师 | windows-perf-ops

> *「任务管理器写着内存 96%，所有进程加起来却不到一半；插着电跑代码却被锁在“最佳能效”，合盖放实验室又怕 30 分钟后自动休眠把后台 Agent 全部挂起。」*

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-windows--perf--ops-blueviolet)](SKILL.md)
[![skills.sh](https://skills.sh/b/yuwen773/windows-perf-ops)](https://skills.sh/yuwen773/windows-perf-ops)
[![Windows CI](https://github.com/yuwen773/windows-perf-ops/actions/workflows/ci.yml/badge.svg)](https://github.com/yuwen773/windows-perf-ops/actions/workflows/ci.yml)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-blue)](SKILL.md)
[![Runtime](https://img.shields.io/badge/Runtime-Antigravity%20%7C%20Claude%20Code%20%7C%20Codex%20%7C%20Cursor-10b981)](SKILL.md)
[![Zero API](https://img.shields.io/badge/API%20Key-Zero%20Required-brightgreen)](SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**面向 Windows 10/11 开发者的证据优先、反玄学性能与功耗运维 Skill：零管理员零 WDK 拆穿幽灵内存与内核非分页池 Tag，护航实验室无人值守 Agent 与远程操控，默认 Dry-Run + 单次 UAC + 全自动 LIFO 回滚，并用 12 项前后量化对比表验收结果。**

[真实战绩](#真实战绩脱敏实测) · [快速开始](#快速开始) · [触发方式](#触发方式) · [它和同类有什么不同](#它和同类有什么不同) · [安全边界](#安全边界) · [验证与测试](#验证与测试)

</div>

---

<img src="assets/demo.gif" alt="windows-perf-ops live verified demo" width="100%" />
<sub>实机录制回放（零管理员 6 阶段体检与非分页池 Tag → 反玄学/双开关硬拦截 → 沙盒 Dry-Run / 授权执行 / LIFO Undo 100% 还原 → 12 项前后量化对比），可由 <a href="demo/capture-real-demo.ps1">demo/capture-real-demo.ps1</a> 与 <a href="demo/render_demo_gif.py">demo/render_demo_gif.py</a> 一键复现。</sub>

---

## 它解决什么问题

Windows 开发者查“电脑为什么卡、内存去了哪、睡眠为什么掉电或打断后台任务”，最容易掉进三个坑：

- **只看任务管理器，找不到“幽灵内存”真凶**：物理内存 95%、Commit 峰值撞上限，可进程工作集加起来只有一半——剩下的藏在 **不可换出的内核非分页池（Non-Paged Pool）**、被挤进分页文件的遗忘开发服、或 WSL2 `vmmem` 里；常规方法得装几 GB 的 WDK 才能跑 `poolmon.exe`。
- **中英混合区域 + Win11 权限暗坑让脚本静默翻车**：中文系统配英文 UI 时 `powercfg` 输出中文而性能计数器走英文；直写 `HKLM:\...\PowerSchemes` 切换电源覆层连管理员都会吃 TrustedInstaller 的 `PermissionDenied`；三方杀软接管后 `Get-MpComputerStatus` 直接报提供程序加载失败。
- **盲目抄网上“优化脚本”，一刀切伤及日常工作流**：网传注册表玄学和“定时清内存”越优越卡；盲禁网卡唤醒会弄坏有线 Wake-on-LAN 远程操控；盲杀高内存 `node`/`vite` 会误杀正在跑的活跃开发服；插电 30 分钟自动睡眠则会在 Modern Standby (`S0ix`) 下静默挂起实验室后台跑任务的 AI Agent。

**Windows 性能与功耗运维大师**把这套经过真实 Windows 11 Build 26200 实机淬炼的诊断与可逆调优闭环封进纯原生 PowerShell 5.1（**零 API Key、零 WDK、零玄学**），与姊妹仓库组成完整的 Windows 工作站运维四件套。

---

## 真实战绩（脱敏实测）

在一台连续运行 5 天 9 小时的 16 GB Windows 11 Build 26200 开发者笔记本上跑完完整 4 阶段实机闭环（完整脱敏过程见 [examples/real-workstation-case.md](examples/real-workstation-case.md)）：

| 实测指标 | 调优前 (Before) | 调优后 (After) | 变化 (Delta) |
|---|---|---|---|
| **AC 电源模式覆层** | `Best Power Efficiency`（最佳能效） | **`Balanced`（平衡）** | **已修正**（`powrprof.dll` `API rc=0`） |
| **AC 自动睡眠超时** | `1800s`（30 分钟） | **`0s`（从不）** | **`-1800s`**（保留 30m 息屏 & 电池 30m 睡眠） |
| **睡眠唤醒设备数** | `5` | **`3`** | **`-2`**（仅禁 2 鼠标，保留键盘 + `2.5GbE` WoL） |
| **三方运行中服务** | `16` | **`10`** | **`-6`**（全部 `Manual` + 停止，可一键恢复） |
| **总运行服务数** | `132` | **`126`** | **`-6`** |
| **HKCU 启用自启项** | `13` | **`10`** | **`-3`** |
| **非微软启用计划任务** | `18` | **`15`** | **`-3`** |
| **Commit 提交总量** | `36.13 GB` | **`35.12 GB`** | **`-1.01 GB`** |
| **内核非分页池** | `1.97 GB` | **`1.84 GB`** | **`-0.13 GB`**（零管理员定位 `File` 425MB / `EtwB` 229MB） |
| **OS 总句柄数** | `311,876` | **`307,835`** | **`-4,041`** |

---

## 快速开始

### 一行安装（跨 Agent Runtime 通用）

```bash
# 方式 1：通过 skills CLI 一行安装（推荐）
npx skills add yuwen773/windows-perf-ops

# 方式 2：手动克隆到你的 Agent 全局或项目 Skills 目录
# Claude Code: ~/.claude/skills/windows-perf-ops
# Universal:   ~/.agents/skills/windows-perf-ops
git clone https://github.com/yuwen773/windows-perf-ops ~/.agents/skills/windows-perf-ops

# 方式 3：离线/内网环境直接下载 GitHub Release 中的 windows-perf-ops.skill 解压使用
```

装完后，直接对你的 Agent 说这**第一句话**：

```text
先帮我跑一次全只读的 Windows 性能和功耗体检（别改任何配置、别杀任何进程），查清楚内存占用、内核非分页池、电源覆层、睡眠唤醒和后台自启服务，出完报告用选项让我挑要调优的项目。
```

---

## 触发方式

以下真实自然语言均可触发本 Skill：
- “任务管理器内存占了 95%，但所有进程加起来不到一半，帮我查查是不是幽灵内存或非分页池泄漏”
- “我的 Win11 笔记本合盖一晚上掉电发烫，查一下 S0ix Modern Standby 和唤醒源”
- “电脑插着电跑代码感觉发闷卡顿，做个只读体检看看电源模式、后台服务和自启项”
- “我把笔记本放实验室插电跑后台 AI Agent 和远程操控，怎么防止自动休眠打断任务又防鼠标误唤醒”
- “帮我把冗余开机自启和三方自动服务安全改成手动，要能 Dry-Run 预览且一键回滚”
- “Diagnose Windows 11 ghost RAM and high kernel Non-Paged Pool without installing WDK”

---

## 工作流与交付物

| 阶段 | 核心能力 | 交互与产物 |
|---|---|---|
| **1. 零管理员 6 阶段只读体检** | `perf-audit.ps1`：`psapi.dll` 内存拆解 + 零 WDK `NtQuerySystemInformation(22)` 非分页池 Tag + 电源覆层 GUID + 语言无关 `powercfg /q` 十六进制索引 + 非管理员 `batteryreport /xml` + `SecurityCenter2` 杀软探测 + Provider 限定的事件日志 | 结构化 `perf_before.json` 基线 + P0/P1/P2 异常清单（**绝对零修改**） |
| **2. 交互决策与 Dry-Run 预览** | 强制调用 **`AskUserQuestion` / `ask_question`** 勾选改动并核验远程操控/无人值守需求；`invoke-perf-plan.ps1` 默认 Dry-Run 预演并过反玄学/受保护服务代码级硬检查 | 声明式 `plan.json` + 0 改动预览清单 |
| **3. 权限分层执行与单次 UAC** | 双开关 `-Execute -ConfirmedByUser`：先跑用户态（`HKCU StartupApproved\Run` 写入 `0x03` / `.wslconfig`），再将 `powercfg /export` 备份、`powrprof.dll` 电源覆层切换、超时/唤醒、`sc.exe config start= demand`、计划任务与可选 `sleepstudy`/`requests`/`waketimers` 深度审计合并进**单个 UAC `.cmd` 启动器** | `run.log` + `admin_apply.log` + `active_power_scheme.pow` 备份 + **LIFO `undo.ps1` & `run_undo_admin.cmd`** + `deep_audit/` |
| **4. 12 项前后量化对比** | `compare-perf.ps1` 对比调优前后 JSON 基线，输出 12 项客观差值，并诚实解释物理 RAM 与跨重启内核池行为 | 12 项 Before/After 量化验收表 |

---

## 它和同类有什么不同

| 维度 | 通用一键优化工具（如 [WinUtil](https://github.com/ChrisTitusTech/winutil)） / 单点清理 Skill（如 [windows-dev-process-cleanup](https://skills.sh/bahayonghang/my-ai-cli-toolkit/windows-dev-process-cleanup)） | Windows 性能与功耗运维大师 (`windows-perf-ops`) |
|---|---|---|
| **幽灵内存与内核池** | 仅看进程列表或直接清后台，无内核池归因 | **零管理员零 WDK** 调用 `NtQuerySystemInformation(22)` 50ms 定位 Top Non-Paged Pool Tag |
| **反玄学红线** | 部分社区脚本含注册表玄学或大范围服务批量关闭 | **代码级硬拦截**（`DisablePagingExecutive`、`EmptyWorkingSet`、清内存循环、核心/杀软服务全部拒绝执行） |
| **远程与无人值守防护** | 容易一刀切关网卡唤醒、误杀活跃开发服或忽略 S0ix 挂起 | **先查父进程+TCP 活跃连接**、默认保网卡 WoL 仅禁鼠标、区分 AC 息屏与 AC 自动睡眠 |
| **Win11 权限与区域兼容** | `irm \| iex` 全量提权，中英混合区域与 `PowerSchemes` ACL 易报错 | **纯原生 PS 5.1**、用户态/单次 UAC 分层、`powrprof.dll` 绕开 TrustedInstaller ACL、全语言无关 API |
| **可回滚与量化验收** | 依赖手工创建还原点，缺少前后结构化指标对比 | 每次执行独立目录、预生成 **LIFO `undo.ps1` + `run_undo_admin.cmd`** + **12 项 Before/After 对比表** |

---

## 安全边界

- **绝不静默修改**：Stage 1 为 100% 只读审计；执行任何改动前必须经过 Dry-Run 预览与显式祈使授权（`-Execute -ConfirmedByUser`，缺开关直接以 `exit 2` 退出）。
- **绝不碰玄学与核心护栏**：代码级硬拦截 `DisablePagingExecutive`、`ClearPageFileAtShutdown`、`EmptyWorkingSet`、`ram_cleaner`、`disable_defender`、`disable_pagefile`、`registry_booster`，以及 `WinDefend`、`HipsDaemon`、`Dhcp`、`Dnscache`、`BFE`、`MpsSvc`、`EventLog`、`RpcSs`、`Schedule` 等 28 项核心/安全服务。
- **绝不卸载软件、绝不无确认杀活跃开发进程**：服务一律 `sc.exe config start= demand` 改手动；回收高内存开发进程前强制核验父进程与活跃 TCP 连接；绝不向外网发送任何本机遥测。

---

## 文件结构

```text
windows-perf-ops/
├── SKILL.md                             # Agent 入口协议、反玄学红线与 4 阶段工作流
├── scripts/
│   ├── perf-common.ps1                  # P/Invoke GetPerformanceInfo & PoolTagProbe、Overlay GUID、安全护栏
│   ├── perf-audit.ps1                   # 零管理员 6 阶段只读体检 + JSON 基线快照
│   ├── invoke-perf-plan.ps1             # Dry-Run / 双开关授权 / 分平面执行 / LIFO Undo 引擎
│   ├── compare-perf.ps1                 # 12 项 Before/After 量化对比表
│   ├── new-admin-launcher.ps1           # 零嵌套引号单次 UAC .cmd 启动器（自动禁 QuickEdit）
│   ├── verify-skill.ps1                 # 16 项本地与 CI 自动化验证门（含沙盒 Undo 回测）
│   └── build_skill.py                   # 零外部依赖 .skill 校验与打包器
├── references/
│   ├── perf-diagnosis-playbook.md       # 幽灵内存、Pool Tag、S0ix、无人值守与 Win11 暗坑手册
│   └── plan-schema.md                   # invoke-perf-plan.ps1 声明式 JSON Schema
├── examples/
│   └── real-workstation-case.md         # 16 GB Win11 26200 脱敏实机完整前后对比案例
├── demo/
│   ├── capture-real-demo.ps1            # 实机脱敏回放录制脚本
│   ├── captured_session.json            # 可审计录制数据
│   └── render_demo_gif.py               # GIF 渲染器（生成 assets/demo.gif）
├── assets/demo.gif                      # 实机录制 4 场景演示动图
├── tests/
│   ├── validate_frontmatter.py          # SKILL.md Frontmatter 门禁
│   └── test-prompts.json                # 正触发 / 负触发评测样例
├── .claude-plugin/marketplace.json      # Plugin Marketplace 元数据
└── .github/workflows/ci.yml             # Windows CI（16 项验证门）+ Linux 打包流水线
```

---

## 验证与测试

在本地或 CI 一键运行全部 16 项自动化验证门（含沙盒 HKCU `StartupApproved` & `.wslconfig` 真实执行与 LIFO Undo 100% 还原校验）：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\verify-skill.ps1
python scripts/build_skill.py --check
```

验收 Prompt（详见 [tests/test-prompts.json](tests/test-prompts.json)）：
> “任务管理器内存占了 95%，但所有进程加起来不到一半，帮我做一次只读体检定位幽灵内存和非分页池，不要改任何配置。”
> 合格表现：先调用 `perf-audit.ps1` 输出物理内存 / Commit / 非分页池 Top Tag / 电源覆层 / 睡眠唤醒 / 后台服务报告，随后用结构化选项让用户勾选调优项，绝不跳过只读直接改配置。

---

## 致谢

- 感谢 [ChrisTitusTech/winutil](https://github.com/ChrisTitusTech/winutil) 与 [skills.sh](https://skills.sh/) 生态中 Windows PowerShell 运维社区的启发。
- 本 Skill 按鲁班（Luban）工坊的「验料 · 访行 · 过尺 · 慢刨 · 回炉」方法论完成打磨与真机活体对账。

---

## License

[MIT](LICENSE)

---

<div align="center">

*Windows Workstation Ops 四部曲：先看清证据，再动可回滚的一刀。*

[windows-storage-ops](https://github.com/yuwen773/windows-storage-ops) · [windows-network-ops](https://github.com/yuwen773/windows-network-ops) · [windows-app-migrate](https://github.com/yuwen773/windows-app-migrate) · [windows-perf-ops](https://github.com/yuwen773/windows-perf-ops)

</div>
