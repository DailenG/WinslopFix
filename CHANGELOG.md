# Changelog

All notable changes to WinslopFix will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-06-04

### Added

- **Memory-threshold-based process management** replacing the original blind 60-second timer
- **High-Performance Architecture (V2)**: Uses raw `.NET` classes (`[System.Diagnostics.Process]`) instead of `Get-Process` to eliminate PowerShell pipeline GC pressure, and monitors `PrivateMemorySize64` instead of `WorkingSet64` to prevent killing instances for shared AI models.
- **Daemon Self-Management**: The persistent monitor manually invokes `[System.GC]::Collect()` to guarantee zero memory bloat over weeks of uptime.
- **Three termination strategies**: `MemoryThreshold`, `Timer`, `All`
- **SYSTEM-level Scheduled Task** deployment — no UAC prompts on login
- **Granular Copilot AI feature controls**: `Disable-CopilotAIFeature` / `Enable-CopilotAIFeature` with per-feature targeting (Recall, ClickToDo, WindowsAI)
- **Proper PowerShell module architecture**: `.psd1` manifest, `.psm1` loader, Public/Private folder structure
- **Structured `PSCustomObject` output** on all functions for RMM/pipeline consumption
- **Full `SupportsShouldProcess`** (`-WhatIf` / `-Confirm`) on all mutating functions
- **Windows Event Log integration** with structured EventID schema (1000-9999)
- **`Get-WorkloadSessionStatus`**: Real-time process diagnostics with memory/CPU/age metrics
- **`Get-WinslopFixLog`**: Query event log with category and date filtering
- **`Test-CopilotPlatform`**: Detects NPU hardware, AI services, and platform readiness
- **Automatic cleanup** of legacy SafeAutentic/WorkloadManager artifacts during install
- **JSON configuration file** with merge-over-defaults loading
- **Pester test suite** covering module integrity, function behavior, and parameter validation
- **PSScriptAnalyzer compliance**
- **Comment-based help** on every public function with examples

### Changed

- Renamed from WorkloadManager to WinslopFix
- All output localized to English (original was Spanish)
- Uninstaller targets only the WinslopFix Scheduled Task (original killed all PowerShell processes)
- AI feature management separated from installation (opt-in via `-DisableAIFeatures`)

### Attribution

Originally inspired by [WorkloadManager by Dante/SafeAutentic](https://github.com/DANTEROMEO-M/-WorkloadsSessionHost-RAM).
