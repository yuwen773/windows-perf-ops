<sub>🌐 <a href="README.md">中文</a> · <b>English</b></sub>

<div align="center">

# Windows Perf Ops

> *"Task Manager says 96% RAM in use while visible processes add up to half; your AC-plugged laptop is silently throttled to Best Power Efficiency, and Modern Standby threatens to freeze overnight background agents."*

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-windows--perf--ops-blueviolet)](SKILL.md)
[![skills.sh](https://skills.sh/b/yuwen773/windows-perf-ops)](https://skills.sh/yuwen773/windows-perf-ops)
[![Windows CI](https://github.com/yuwen773/windows-perf-ops/actions/workflows/ci.yml/badge.svg)](https://github.com/yuwen773/windows-perf-ops/actions/workflows/ci.yml)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-blue)](SKILL.md)
[![Runtime](https://img.shields.io/badge/Runtime-Antigravity%20%7C%20Claude%20Code%20%7C%20Codex%20%7C%20Cursor-10b981)](SKILL.md)
[![Zero API](https://img.shields.io/badge/API%20Key-Zero%20Required-brightgreen)](SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**An evidence-first, anti-snake-oil Windows 10/11 performance & power operations skill: zero-admin, zero-WDK Ghost RAM & Non-Paged Pool attribution, unattended-agent & WoL guardrails, default Dry-Run + single-UAC LIFO rollback, and a 12-metric before/after verification table.**

[Verified Case](#verified-live-host-case-anonymized) · [Quick Start](#quick-start) · [Triggers](#triggers) · [Comparison](#how-it-differs) · [Safety Boundaries](#safety-boundaries) · [Verification](#verification--tests)

</div>

---

<img src="assets/demo.gif" alt="windows-perf-ops live verified demo" width="100%" />
<sub>Live anonymized replay (Zero-Admin 6-Phase Audit & Pool Tags → Anti-Snake-Oil & Auth Gate → Sandbox Dry-Run / Execute / 100% LIFO Undo → 12-Metric Delta), reproducible via <a href="demo/capture-real-demo.ps1">demo/capture-real-demo.ps1</a> and <a href="demo/render_demo_gif.py">demo/render_demo_gif.py</a>.</sub>

---

## The Problem It Solves

Diagnosing sluggishness, mystery RAM consumption, or Modern Standby (`S0ix`) wakeups on a Windows developer workstation usually breaks in three places:

- **Ghost RAM hides behind Task Manager**: Physical RAM hits 95% and Commit Peak hits the ceiling, yet visible process Working Sets total barely half — the rest lives in **unpageable Kernel Non-Paged Pool**, paged-out dev servers, or WSL2 `vmmem`. Normally you need multi-GB WDK tools just to run `poolmon.exe`.
- **Win11 ACL & Hybrid-Locale Traps**: On mixed-locale Windows (`System=zh-CN` + `UI=en-US`), `powercfg` speaks Chinese while counters speak English; raw writes to `HKLM:\...\PowerSchemes` fail with TrustedInstaller `PermissionDenied` even as Admin; third-party AV causes `Get-MpComputerStatus` to crash.
- **Cargo-Cult Scripts Break Real Workflows**: "RAM cleaners" cause page-fault storms; blanket wake disarming kills Ethernet Wake-on-LAN remote control; blindly killing high-memory `node`/`vite` kills active dev servers; and AC sleep timeouts silently suspend overnight background coding agents under `S0ix`.

**Windows Perf Ops** encodes a real-host-verified, pure PowerShell 5.1 workflow (**zero API keys, zero WDK, zero snake oil**) into the Windows Workstation Ops Quartet.

---

## Verified Live-Host Case (Anonymized)

Full 4-stage run on a 16 GB Windows 11 Build 26200 developer laptop at 5d 9h uptime (see [examples/real-workstation-case.md](examples/real-workstation-case.md)):

| Metric | Before | After | Delta |
|---|---|---|---|
| **AC Power Mode Overlay** | `Best Power Efficiency` | **`Balanced`** | **CHANGED** (`powrprof.dll` `API rc=0`) |
| **AC Sleep Timeout** | `1800s` (30m) | **`0s` (Never)** | **`-1800s`** (30m screen-off & DC sleep kept) |
| **Wake-Armed Devices** | `5` | **`3`** | **`-2`** (mice disarmed; keyboards + `2.5GbE` kept) |
| **3rd-Party Running Services** | `16` | **`10`** | **`-6`** (set to `Manual`, fully reversible) |
| **HKCU Enabled Startup Items** | `13` | **`10`** | **`-3`** |
| **Non-MS Enabled Tasks** | `18` | **`15`** | **`-3`** |
| **Commit Charge Total** | `36.13 GB` | **`35.12 GB`** | **`-1.01 GB`** |
| **Kernel Non-Paged Pool** | `1.97 GB` | **`1.84 GB`** | **`-0.13 GB`** (`File` 425 MB / `EtwB` 229 MB traced) |
| **OS Total Handles** | `311,876` | **`307,835`** | **`-4,041`** |

---

## Quick Start

```bash
# Install across Claude Code / Codex / Cursor / Antigravity
npx skills add yuwen773/windows-perf-ops
```

First prompt to try right after installing:

```text
Run a read-only Windows performance and power audit (change nothing, kill nothing). Break down Ghost RAM, kernel Non-Paged Pool tags, AC power overlay, S0ix wake sources, and background services, then ask me which reversible tweaks to apply.
```

---

## Triggers

- *"Task Manager shows 95% RAM used but processes sum to half — check for ghost RAM or a Non-Paged Pool leak."*
- *"My Windows 11 laptop drains battery in Modern Standby (S0ix); audit wake sources and sleep states."*
- *"I leave my laptop plugged in overnight for AI coding agents and remote desktop — prevent AC sleep suspension without breaking WoL."*
- *"Audit startup bloat and third-party services with Dry-Run preview and reversible LIFO rollback."*

---

## How It Differs

| Dimension | General Tweakers ([WinUtil](https://github.com/ChrisTitusTech/winutil)) / Single-Purpose Cleanup ([windows-dev-process-cleanup](https://skills.sh/bahayonghang/my-ai-cli-toolkit/windows-dev-process-cleanup)) | Windows Perf Ops (`windows-perf-ops`) |
|---|---|---|
| **Kernel Pool Attribution** | Process-level only | **Zero-admin, zero-WDK** `NtQuerySystemInformation(22)` Top Non-Paged Pool Tags in 50ms |
| **Anti-Snake-Oil Guard** | Broad tweak menus | **Code-level hard refusal** of registry myths, RAM cleaners, pagefile disabling, and core/AV service tampering |
| **Unattended & WoL Safety** | Easy to break remote wake or active dev servers | Inspects parent PID + TCP `Established` sockets; preserves Ethernet WoL & remote services; separates AC screen-off from AC sleep |
| **Win11 ACL & Locale Safety** | Full-admin `irm \| iex` or localized parsing | Pure PS 5.1, split user/single-UAC planes, `powrprof.dll` `PowerSetActiveOverlayScheme`, locale-independent APIs |
| **Rollback & Proof** | Manual restore point | Per-run `powercfg /export` + **LIFO `undo.ps1` / `run_undo_admin.cmd`** + **12-metric Before/After table** |

---

## Safety Boundaries

- **Read-only discovery first**: `perf-audit.ps1` mutates zero bytes.
- **Dual-switch auth gate**: `invoke-perf-plan.ps1` defaults to Dry-Run; `-Execute` without `-ConfirmedByUser` exits `2` with `0` mutations.
- **Hard-refused red lines**: `DisablePagingExecutive`, `ClearPageFileAtShutdown`, `EmptyWorkingSet`, `ram_cleaner`, `disable_defender`, `disable_pagefile`, `registry_booster`, and 28 protected OS/network/AV services.

---

## Verification & Tests

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\verify-skill.ps1
python scripts/build_skill.py --check
```

---

## License

[MIT](LICENSE)

---

<div align="center">

*Windows Workstation Ops Quartet — Evidence first, reversible mutations only.*

[windows-storage-ops](https://github.com/yuwen773/windows-storage-ops) · [windows-network-ops](https://github.com/yuwen773/windows-network-ops) · [windows-app-migrate](https://github.com/yuwen773/windows-app-migrate) · [windows-perf-ops](https://github.com/yuwen773/windows-perf-ops)

</div>
