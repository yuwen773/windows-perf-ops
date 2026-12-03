# Changelog

All notable changes to `windows-perf-ops` are documented in this file.

## [1.0.0] - 2026-12-03

### Added
- **6-Phase Zero-Admin Read-Only Auditor (`scripts/perf-audit.ps1`)**:
  - Locale-independent memory breakdown via `psapi.dll` `GetPerformanceInfo` (Physical RAM, Commit/Peak, Kernel Paged/Non-Paged, Ghost RAM delta).
  - Zero-WDK, non-admin Kernel Non-Paged Pool Tag attribution via `ntdll.dll` `NtQuerySystemInformation(22)`.
  - Power Mode Overlay GUID resolution, locale-independent `powercfg /q` AC/DC timeout parsing, `S0ix` & `wake_armed` audit, non-admin `powercfg /batteryreport /xml` fallback, `SecurityCenter2` AV detection, and provider-scoped Event Log signals (`Kernel-Power` 507, `Kernel-Processor-Power` 37).
- **Split-Privilege Reversible Remediation Engine (`scripts/invoke-perf-plan.ps1`)**:
  - Default Dry-Run preview + dual-switch authorization gate (`-Execute -ConfirmedByUser`).
  - Code-level Anti-Snake-Oil and Protected Service safety guards.
  - User-mode plane (`HKCU StartupApproved\Run`, `.wslconfig`) with `undo.ps1`.
  - Single UAC admin launcher (`scripts/new-admin-launcher.ps1`) handling `powercfg /export` backup, Win11-safe `powrprof.dll` `PowerSetActiveOverlayScheme`, `powercfg` AC/DC timeouts and wake-device disarming, `sc.exe config start= demand` + stop, Scheduled Tasks, optional read-only `sleepstudy`/`requests`/`waketimers`/`thermals` deep audit, and LIFO `undo_admin.ps1`.
- **12-Metric Before/After Comparator (`scripts/compare-perf.ps1`)**.
- **Verification & Packaging Gates (`scripts/verify-skill.ps1`, `scripts/build_skill.py`, `.github/workflows/ci.yml`)**.
- **Playbook, Plan Schema & Live-Host Anonymized Case Study (`references/`, `examples/`)**.
