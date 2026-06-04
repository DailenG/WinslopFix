# WinslopFix Architecture & Logic

This document serves as a detailed breakdown of the architectural decisions, methodologies, and logic that govern the `WinslopFix` module. As a tool designed primarily for IT departments and Managed Service Providers (MSPs), it has been subjected to rigorous scrutiny to ensure it meets enterprise standards.

---

## The Problem Statement

Microsoft's `WorkloadsSessionHost.exe` (part of Windows AI and Copilot features) is known to hoard memory. When multiple instances run, they can severely degrade system performance. 

The initial community solution was a brute-force PowerShell script that simply killed *all* instances every 60 seconds. While effective, it lacked intelligence, finesse, and any consideration for actual memory usage.

`WinslopFix` was built to replace that blunt instrument with an intelligent, highly optimized, and enterprise-ready background daemon.

---

## Architectural Debate: Execution Context

When designing a background daemon to save memory, building it in PowerShell is inherently contradictory. A persistent `powershell.exe` process consumes between 50MB and 100MB of RAM simply by idling. 

### Why Not a C# Windows Service?
A Native AOT (Ahead-of-Time) compiled C# Windows Service would consume less than 15MB of RAM, run completely headless, and integrate seamlessly with the Windows Service Control Manager (SCM). 

However, MSP environments thrive on transparency. Deploying an opaque `.exe` or `.dll` often triggers Endpoint Detection and Response (EDR) heuristics (like SentinelOne or CrowdStrike) because the binary is unsigned or unrecognized. PowerShell scripts, conversely, are natively trusted by RMM tools (NinjaOne, Datto, etc.), perfectly auditable by any sysadmin, and trivially customizable without recompiling code.

**Verdict:** PowerShell remains the best tool for the MSP deployment ecosystem, but only if the script is ruthlessly optimized to mitigate the typical PowerShell memory footprint.

---

## Architectural Debate: The V2 Optimization

To achieve C#-like efficiency within a PowerShell context, we executed a "V2" architectural refactor.

### 1. The Observation Method: Raw .NET vs Cmdlets
The standard PowerShell approach is to use `Get-Process`. However, `Get-Process` is a heavy abstraction. It wraps underlying classes, emits rich objects, formats data through the pipeline, and generates massive .NET Garbage Collection (GC) pressure. Calling it every 10 seconds in an infinite loop causes `powershell.exe` to bloat over time.

**The Fix:** We completely stripped `Get-Process` from the hot path. 
Instead, `WinslopFix` uses `[System.Diagnostics.Process]::GetProcessesByName()`. This bypasses the PowerShell pipeline entirely, querying process data at raw C# speeds without inflating the daemon's memory.

### 2. The Target Metric: Private Bytes vs Working Set
Initially, memory evaluation relied on `WorkingSet64`. "Working Set" includes memory that a process *shares* with other processes (e.g., Memory Mapped Files). 

In AI workloads like Copilot+, massive language models (e.g., 2GB SLMs) are loaded into RAM once and mapped across multiple `WorkloadsSessionHost` instances. If 5 instances share a 2GB model, killing one instance might only free 20MB of exclusive memory, despite the Working Set reporting 2GB.

**The Fix:** `WinslopFix` evaluates `PrivateMemorySize64` (Private Bytes). This represents the memory allocated *exclusively* to that process. By targeting Private Bytes, we ensure we only kill instances that are truly hoarding exclusive memory, leaving instances that are just safely mapping shared AI models completely alone.

### 3. Daemon Self-Management (Zero Memory Bloat)
Any persistent PowerShell script will eventually leak memory due to pipeline caching and array allocations.

**The Fix:** At the end of every 10-second evaluation loop, the monitor forces aggressive garbage collection:
```powershell
$currentProcs = $null
$results = $null
[System.GC]::Collect()
[System.GC]::WaitForPendingFinalizers()
```
This guarantees that `WinslopFix` can run for weeks or months without its own footprint creeping upwards.

---

## The Termination Strategies

`WinslopFix` allows administrators to configure exactly how and when processes are culled.

1. **MemoryThreshold (Default)**: Intelligently kills only the specific instances whose `PrivateMemorySize64` exceeds the `PerProcessThresholdMB` (default 512MB). If the *aggregate* memory of all instances exceeds `AggregateThresholdMB` (default 2GB), it begins terminating the highest consumers until the system is back under budget.
2. **Timer**: Kills any instance that has been alive longer than `TimerSeconds`. (Included for parity with the original legacy script).
3. **All**: An immediate, indiscriminate termination of all instances.

---

## Conclusion

By treating PowerShell strictly as a vehicle to execute raw `.NET` logic, `WinslopFix` strikes the perfect balance. It provides the transparency, ease of deployment, and auditability required by MSPs, while delivering the ultra-low overhead, GC-optimized performance characteristic of compiled enterprise software. 
