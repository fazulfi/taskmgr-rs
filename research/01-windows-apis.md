# 01 — Windows APIs & Platform Research for a Full-Parity Task Manager Rewrite

> **Draft status:** research draft for the swarm. No local build, test, `cargo`, lint, or executable test was run on this machine. All findings below are from web research and read-only inspection.
>
> **Target:** native Win32 + `windows-rs` + Direct2D/DirectWrite, Windows 11 22H2 (build 22621) and later, desktop only, English UI, standalone app, theme follows Windows. **Hard constraint:** no Windows App SDK / WinUI 3 dependency; WinUI 3 is compared only in §5.5.

## 0. How to read this document

### 0.1 Evidence labels

- **[OFFICIAL]** — stated by Microsoft Learn, Microsoft Support, a Microsoft-owned engineering blog, or a W3C specification.
- **[COMMUNITY-OBSERVED]** — stated in Microsoft Q&A answers, Microsoft-owned sample code, or reputable third-party research, but **not** a contractual Microsoft Learn statement.
- **[UNDOCUMENTED]** — relies on native/private layout, registry format, or behavior that Microsoft does not document as a public contract.
- **[DERIVED]** — an implementation recommendation derived from the cited facts; not a Microsoft-prescribed algorithm.
- **[UNVERIFIED]** — a plausible inference or third-party observation that could not be confirmed against a primary Microsoft document in this research pass; validate before relying on it.
- **[GAP]** — no documented public API or contract for the feature was identified; a fallback or omission is required.

### 0.2 Baseline and naming corrections

- The baseline is **Windows 11 22H2, build 22621**, because `DWMWA_SYSTEMBACKDROP_TYPE` and Mica require build 22621, while `DWMWA_USE_IMMERSIVE_DARK_MODE` and rounded corners require build 22000. [MS-DWMEnum] [MS-DWMSystemBackdrop] [MS-DWMCorner]
- The API named in the task brief as `QueryFullProcessName` is actually **`QueryFullProcessImageNameW`**. [MS-QueryFullProcessImageNameW]
- **DWM attribute 20 is the documented dark-title-bar attribute.** Attribute **19 is absent from the current official `DWMWINDOWATTRIBUTE` enum and must not be used**; 38 is **`DWMWA_SYSTEMBACKDROP_TYPE`** (backdrop material), not a dark-mode flag. [MS-DWMEnum] [MS-DWMSystemBackdrop]
- Task Manager itself is documented as using “different data sources in Windows and private APIs”; exact parity of every column is therefore not guaranteed through public APIs alone. [MS-TM-Troubleshoot]

---

## 1. Process enumeration and metrics

### 1.1 Enumeration and process identity

| Mechanism | What it gives | Minimum OS | Caveats | Recommendation |
|---|---|---|---|---|
| **`NtQuerySystemInformation(SystemProcessInformation, ...)`** via `LoadLibraryW(L"ntdll.dll")` + `GetProcAddress` | One buffer containing a linked array of `SYSTEM_PROCESS_INFORMATION` plus inline `SYSTEM_THREAD_INFORMATION` entries; includes image name, PID, parent PID, thread count, base priority, handle count, session ID, working-set/commit counters. [MS-NtQSI] | Present since NT-era Windows; documented in `winternl.h` for desktop apps. [MS-NtQSI] | Microsoft warns it “may be altered or unavailable in future versions” and that the structures are “internal … subject to change”; use run-time dynamic linking, never a static import. The public header hides time/I/O/cycle fields behind `Reserved*` bytes, so their layout is **[UNDOCUMENTED]**. [MS-NtQSI] | **Primary one-call snapshot source.** Load dynamically; retry on `STATUS_INFO_LENGTH_MISMATCH` with returned length; validate every `NextEntryOffset`; treat hidden fields as optional and cross-check documented per-process APIs before displaying. [MS-NtQSI] [DERIVED] |
| `NtQuerySystemInformation(SystemBasicProcessInformation, ...)` | Lightweight `SYSTEM_BASICPROCESS_INFORMATION`: `NextEntryOffset`, `UniqueProcessId`, `InheritedFromUniqueProcessId`, `SequenceNumber`, `ImageName`; `SequenceNumber` detects PID reuse without `CreateTime`. [MS-NtQSI] | **Windows 11 build 26100.4770 only**; not available on the 22H2 baseline. [MS-NtQSI] | Must not be required for 22H2+. [MS-NtQSI] | Optional fast path behind a build check; never the only path. [DERIVED] |
| **`EnumProcesses`** (`K32EnumProcesses` when `PSAPI_VERSION >= 2`) | Array of PIDs. [MS-EnumProcesses] | Windows XP / Server 2003. [MS-EnumProcesses] | No indication when buffer is too small; if `lpcbNeeded == cb`, retry with a larger buffer. Then call `OpenProcess` for each PID. [MS-EnumProcesses] | Use as a fallback PID list or cross-check; not sufficient for a single consistent snapshot. [DERIVED] |
| **`CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS \| TH32CS_SNAPTHREAD, 0)`** + `Process32First/Next`, `Thread32First/Next` | Process entries (`TH32CS_SNAPPROCESS`) and system threads (`TH32CS_SNAPTHREAD`), including parent PID and thread owner PID. [MS-ToolhelpSnapshot] | Windows XP / Server 2003. [MS-ToolhelpSnapshot] | Fails with `ERROR_ACCESS_DENIED` for Idle and CSRSS; a 32-bit caller cannot snapshot a 64-bit process (`ERROR_PARTIAL_COPY`); module snapshots can fail with `ERROR_BAD_LENGTH` during load/unload churn. [MS-ToolhelpSnapshot] | Use for thread enumeration and parent/child fallback; use `QueryFullProcessImageNameW` for image paths. [DERIVED] |
| **`WTSEnumerateProcessesExW`** | Active processes per session or all sessions (`WTS_ANY_SESSION`), with `WTS_PROCESS_INFO_EX`. [MS-WTSEnumerateProcessesEx] | Windows 7 / Server 2008 R2. [MS-WTSEnumerateProcessesEx] | Caller must be in Administrators to enumerate processes in another user’s session. [MS-WTSEnumerateProcessesEx] | Use only for the Users tab / cross-session enrichment; not as the primary source. [DERIVED] |
| **`QueryFullProcessImageNameW(hProcess, 0, buf, &len)`** | Full Win32 path of the executable image. [MS-QueryFullProcessImageNameW] | Windows Vista / Server 2008. [MS-QueryFullProcessImageNameW] | Handle needs `PROCESS_QUERY_INFORMATION` or `PROCESS_QUERY_LIMITED_INFORMATION`; `PROCESS_NAME_NATIVE` returns native path format; works for 32- and 64-bit targets from a 32-bit caller. [MS-QueryFullProcessImageNameW] [MS-ToolhelpSnapshot] | Canonical way to resolve image paths; hold a process handle while querying so PID reuse cannot swap the target. [DERIVED] |

**Identity rules**

- PID is unique only until the process terminates and may be reused; use `GetProcessId` on a held handle for the lifetime of the handle. [MS-GetProcessId]
- `Win32_Process` documents the same reuse hazard and recommends comparing creation time to validate a parent/child link. [MS-Win32-Process]
- **[DERIVED]** Internally key rows by `(PID, creation_time)` (or `(PID, SequenceNumber)` when available) and keep a `HANDLE` with the minimum required rights for actions; never re-open by PID alone between confirmation and action.

### 1.2 Access rights, handles, and what happens when access is denied

- Request only the rights needed: `PROCESS_QUERY_LIMITED_INFORMATION` for image path, exit code, priority class, and limited queries; `PROCESS_QUERY_INFORMATION` for token queries and `QueryWorkingSetEx`; `PROCESS_VM_READ` for `MiniDumpWriteDump` and `ReadProcessMemory`; `PROCESS_TERMINATE` for `TerminateProcess`; `PROCESS_SET_INFORMATION` for priority/affinity/EcoQoS; `SYNCHRONIZE` for waiting. [MS-ProcessSecurity]
- `PROCESS_ALL_ACCESS` is “all possible access rights” and is not a least-privilege request; a process with `PROCESS_DUP_HANDLE` can use it to gain other rights. [MS-ProcessSecurity]
- Full access to another process requires enabling **`SeDebugPrivilege`**; most read paths do not need it. [MS-ProcessSecurity]
- `QueryFullProcessImageNameW`, `GetProcessTimes`, `GetProcessMemoryInfo`, `GetProcessHandleCount`, `GetProcessIoCounters`, `GetPriorityClass`, and `GetProcessAffinityMask` accept `PROCESS_QUERY_LIMITED_INFORMATION` or `PROCESS_QUERY_INFORMATION` (with older-OS exceptions). [MS-QueryFullProcessImageNameW] [MS-GetProcessTimes] [MS-GetProcessMemoryInfo] [MS-GetProcessHandleCount] [MS-GetProcessIoCounters] [MS-GetPriorityClass] [MS-GetProcessAffinityMask]
- **Protected processes** deny `PROCESS_QUERY_INFORMATION`, `PROCESS_SET_INFORMATION`, `PROCESS_VM_READ`, `PROCESS_DUP_HANDLE`, `PROCESS_TERMINATE`, etc., even to elevated callers. `PROCESS_QUERY_LIMITED_INFORMATION` exists to allow a subset of queries. [MS-ProcessSecurity]
- **[DERIVED]** If `OpenProcess` fails, still display the snapshot row (name/PID/PPID/threads if available) and mark restricted columns/actions as unavailable; never silently drop the process. Distinguish `ERROR_ACCESS_DENIED` (permission/protected) from process-exited races (`ERROR_INVALID_PARAMETER`) and retry the snapshot once.

### 1.3 CPU utilization

**Documented facts**

- `GetProcessTimes` returns creation, exit, kernel, and user times as `FILETIME` 100-nanosecond counts; kernel/user times are sums across all threads and can exceed wall-clock time on multi-core systems. It requires `PROCESS_QUERY_INFORMATION` or `PROCESS_QUERY_LIMITED_INFORMATION`. [MS-GetProcessTimes]
- `GetSystemTimes` returns idle, kernel, and user “ticks” summed across all processors when the system has ≤64 logical processors; **kernel time includes idle time**. On >64-processor systems it returns only the calling thread’s primary processor group. [MS-GetSystemTimes]
- On a multi-processor system, a thread consuming 100% of one logical processor appears as `100 / (number of logical processors)` percent of total CPU. [MS-WPT-CPU]
- Current Task Manager uses “standard metrics” consistently across Processes, Performance, and Users pages, aligned with industry/third-party tools; the older Processes-page value remains available as an optional **CPU Utility** column on Details. [MS-TM-CPU-Insider] [MS-TM-CPU-KB]
- The exact legacy “CPU Utility” formula is not documented by Microsoft; Task Manager’s own data sources include private APIs. [MS-TM-Troubleshoot] **[UNDOCUMENTED]**

**Recommended calculation [DERIVED from the facts above]**

- Sample at a fixed cadence (Task Manager-style 1 s) using `QueryPerformanceCounter` for elapsed time and the held process handle for `GetProcessTimes`.
- Per-process share of total machine capacity:
  `cpu_pct = 100 * (Δ(user + kernel) / (Δelapsed_qpc * logical_processor_count))`, clamped to `[0, 100]`.
- System total: `100 * (1 - Δidle / Δ(kernel + user))` using `GetSystemTimes`, where `kernel + user` already includes idle; show the kernel/user split using `kernel - idle` for kernel. [MS-GetSystemTimes]
- Use `GetLogicalProcessorInformationEx(RelationAll, ...)` (or `RelationGroup`) to get active logical-processor counts and topology, including >64-processor groups. [MS-GetLogicalProcessorInfoEx] [MS-ProcessorGroups]
- On >64 logical processors, `GetSystemTimes` alone is insufficient; query per-group processor performance or use PDH `\Processor(*)\% Processor Time` and aggregate. [MS-GetSystemTimes] [MS-ProcessorGroups] [DERIVED]
- Do **not** claim legacy CPU Utility parity. Omit it, or mark any approximation as legacy-compatible; the public formula above is the current documented standard. [MS-TM-CPU-KB] [DERIVED]
- CPU model/speed: read `ProcessorNameString` and `~MHz` from `HKLM\HARDWARE\DESCRIPTION\System\CentralProcessor\0` for the display name/nominal clock; `CallNtPowerInformation(ProcessorInformation)` returns one `PROCESSOR_POWER_INFORMATION` per processor with `CurrentMhz`, but community reports say `CurrentMhz` can equal `MaxMhz` on modern/hybrid CPUs, so label it nominal if it does not vary. [MS-CallNtPowerInformation] [MS-ProcessorPowerInfo] [MS-PowerInfo-QA] [COMMUNITY-OBSERVED]

### 1.4 Memory: working set vs private working set vs commit

| Metric | Documented source | Meaning | Caveats |
|---|---|---|---|
| **Working set** | `PROCESS_MEMORY_COUNTERS_EX2.WorkingSetSize` or `PROCESS_MEMORY_COUNTERS_EX.WorkingSetSize` via `GetProcessMemoryInfo`. [MS-PMC-EX2] [MS-PMC-EX] | Current resident physical pages of the process, including shareable pages. [MS-PMC-EX2] [MS-PMC-EX] | Summing working sets across processes double-counts shared pages; not the “Memory” column Task Manager shows for processes. [DERIVED] |
| **Private working set** | `PROCESS_MEMORY_COUNTERS_EX2.PrivateWorkingSetSize` via `GetProcessMemoryInfo` with the EX2 structure. [MS-PMC-EX2] [MS-GetProcessMemoryInfo] | Current private resident bytes; excludes shareable pages. [MS-PMC-EX2] | **EX2 minimum:** Windows 10 22H2 with September 2023 CU **or** Windows 11 22H2 with September 2023 CU. 22H2 GA may lack it, so feature-detect and fall back. [MS-PMC-EX2] [DERIVED] |
| **Commit charge / private bytes** | `PROCESS_MEMORY_COUNTERS_EX2.PagefileUsage` / `PrivateUsage`; `PROCESS_MEMORY_COUNTERS_EX.PagefileUsage` / `PrivateUsage`. [MS-PMC-EX2] [MS-PMC-EX] | Total private memory the memory manager has committed for the process. [MS-PMC-EX2] [MS-PMC-EX] | Not the same as resident memory; Task Manager’s “Commit size” maps to `PagefileUsage`/`PrivateUsage` in Microsoft’s historical mapping. [MS-MemoryPerfInfo] |
| **Shared commit** | `PROCESS_MEMORY_COUNTERS_EX2.SharedCommitUsage`. [MS-PMC-EX2] | Current shared commit usage in bytes. [MS-PMC-EX2] | EX2-only. [MS-PMC-EX2] |
| **Peak working set / page faults / pool quotas** | `PeakWorkingSetSize`, `PageFaultCount`, `QuotaPagedPoolUsage`, `QuotaNonPagedPoolUsage`, etc. [MS-PMC-EX2] | Lifetime peaks and pool quotas. [MS-PMC-EX2] | Pool values are quota charges, not necessarily physical pool usage. [DERIVED] |
| **System memory** | `GetPerformanceInfo` → `PERFORMANCE_INFORMATION` (`CommitTotal`, `CommitLimit`, `CommitPeak`, `PhysicalTotal`, `PhysicalAvailable`, `SystemCache`, `KernelPaged`, `KernelNonpaged`, `PageSize`, `HandleCount`, `ProcessCount`, `ThreadCount`). [MS-PerfInfo] [MS-GetPerformanceInfo] | Values are in **pages**; multiply by `PageSize`. `PhysicalAvailable` is standby+free+zero lists. `CommitLimit` is soft if page files can grow. [MS-PerfInfo] | Use this for the Memory performance page and status bar totals. [DERIVED] |
| **Physical memory for processes** | `GlobalMemoryStatusEx` → `MEMORYSTATUSEX` (`dwMemoryLoad`, `ullTotalPhys`, `ullAvailPhys`, etc.). [MS-GlobalMemoryStatusEx] [MS-MemoryStatusEx] | `ullTotalPhys` is OS-usable physical memory; `ullTotalPageFile` is the smaller of system/process commit limit; use `GetPerformanceInfo` for system-wide commit limit. [MS-MemoryStatusEx] | Values are volatile between calls. [MS-GlobalMemoryStatusEx] |
| **Installed RAM** | `GetPhysicallyInstalledSystemMemory`. [MS-GetPhysicallyInstalled] | SMBIOS installed RAM in KB; can exceed OS-usable memory because firmware/drivers reserve regions. [MS-GetPhysicallyInstalled] | May fail with malformed SMBIOS (`ERROR_INVALID_DATA`). [MS-GetPhysicallyInstalled] |

**Fallbacks and caveats**

- If EX2 is unavailable, `PROCESS_MEMORY_COUNTERS_EX` still gives commit, working set, and pool quotas, but not private working set. [MS-PMC-EX] For private working set on older builds: use `QueryWorkingSetEx` page-by-page (`PROCESS_QUERY_INFORMATION`) and sum private resident pages, accepting high cost, or use `NtQuerySystemInformation`’s undocumented `WorkingSetPrivateSize` with clear labeling. [MS-QueryWorkingSetEx] [MS-NtQSI] **[UNDOCUMENTED for NtQSI field]**
- Microsoft’s memory mapping doc maps Task Manager “Working Set (Memory)” to `WorkingSetSize`, “Commit Size” to `PrivateUsage`/`PagefileUsage`, and “Private Working Set” to a separate performance counter; EX2 now exposes that private-working-set value directly. [MS-MemoryPerfInfo] [MS-PMC-EX2]
- `PROCESS_MEMORY_COUNTERS_EX2` extends EX; pass `cb = sizeof(PROCESS_MEMORY_COUNTERS_EX2)` to `GetProcessMemoryInfo`. [MS-GetProcessMemoryInfo] [MS-PMC-EX2]
- System memory pressure in the Memory page should show **In use (Compressed)**, **Available**, **Committed**, **Cached**, **Paged pool**, **Non-paged pool**, and hardware-reserved RAM. `MEMORYSTATUSEX` and `PERFORMANCE_INFORMATION` cover most; compressed memory and hardware-reserved need additional undocumented/private counters or WMI, so mark unavailable if not sourced. [MS-PerfInfo] [MS-MemoryStatusEx] [DERIVED]

### 1.5 Threads, handles, priority, affinity, I/O

- **Thread count:** from the `SystemProcessInformation` snapshot (`NumberOfThreads`) or by counting `TH32CS_SNAPTHREAD` entries per owner PID. [MS-NtQSI] [MS-ToolhelpSnapshot]
- **Handle count:** `GetProcessHandleCount`; handle needs `PROCESS_QUERY_INFORMATION` or `PROCESS_QUERY_LIMITED_INFORMATION`. [MS-GetProcessHandleCount]
- **Priority class:** `GetPriorityClass`; values include `IDLE_PRIORITY_CLASS`, `BELOW_NORMAL_PRIORITY_CLASS`, `NORMAL_PRIORITY_CLASS`, `ABOVE_NORMAL_PRIORITY_CLASS`, `HIGH_PRIORITY_CLASS`, `REALTIME_PRIORITY_CLASS`; `SetPriorityClass` requires `PROCESS_SET_INFORMATION`. [MS-GetPriorityClass] [MS-SetPriorityClass]
- **Affinity:** `GetProcessAffinityMask` returns process and system masks; `SetProcessAffinityMask` requires `PROCESS_SET_INFORMATION`, and the process mask must be a subset of the system mask. On >64 processors, a process mask must be within a single processor group; on Windows 11/Server 2022 default affinities span groups, and `SetProcessAffinityMask` fails with `ERROR_INVALID_PARAMETER` if threads were explicitly affinitized outside the primary group. Use CPU Sets for multi-group control. [MS-GetProcessAffinityMask] [MS-SetProcessAffinityMask] [MS-ProcessorGroups]
- **I/O counters:** `GetProcessIoCounters` → `IO_COUNTERS`: `ReadOperationCount`, `WriteOperationCount`, `OtherOperationCount`, `ReadTransferCount`, `WriteTransferCount`, `OtherTransferCount`. [MS-GetProcessIoCounters] It accounts for **all** I/O operations, not disk only; see §1.7. [MS-GetProcessIoCounters] [DERIVED]
- **Priority warnings:** Microsoft explicitly warns that `HIGH_PRIORITY_CLASS` can consume nearly all CPU and `REALTIME_PRIORITY_CLASS` can starve OS tasks, disk cache flushing, and input; `REALTIME` should not be offered without a strong warning/advanced mode. [MS-SetPriorityClass]
- **System power status** (battery/AC/charge/saver) for status UI: `GetSystemPowerStatus`. [MS-GetSystemPowerStatus]

### 1.6 GPU: adapters, engines, memory, per-process attribution

**Adapter inventory**

- Use `CreateDXGIFactory1` + `IDXGIFactory1::EnumAdapters1` and `IDXGIAdapter1::GetDesc1` for adapter name, vendor/device IDs, dedicated video/system/shared memory, and `AdapterLuid`. [MS-DXGI-Adapters] [MS-DXGI-AdapterDesc1] Enumeration order is primary-output adapter first, then other adapters with outputs, then adapters without outputs. [MS-DXGI-Adapters]
- Use **DXCore** (`DXCoreCreateAdapterFactory`, `IDXCoreAdapterFactory::CreateAdapterList`, hardware-type attributes `DXCORE_HARDWARE_TYPE_ATTRIBUTE_GPU`, `..._COMPUTE_ACCELERATOR`, `..._NPU`, `..._MEDIA_ACCELERATOR`) to enumerate MCDM devices and NPUs that DXGI does not expose; `InstanceLuid` maps a DXCore adapter to PDH/DXGI LUIDs. [MS-DXCore-Enum]
- Task Manager’s GPU data comes from the WDDM graphics kernel (`VidSch`, `VidMm`) and requires a **WDDM 2.0+** driver; older WDDM 1.x systems show no GPU data. [MS-GPU-TM-Blog]

**Counters (PDH is the practical source)**

| Counter path (English) | Meaning | Notes |
|---|---|---|
| `\GPU Engine(*)\Utilization Percentage` | Per-engine, per-process utilization percentage. [MS-PowerToys-GPUStats] [MS-GPU-Counter-QA] | Instance names encode `pid`, `luid`, `phys`, `eng`, `engtype` (e.g. `pid_1234_luid_0x00000000_0x0001766D_phys_0_eng_0_engtype_3D`). This format is **not formally documented on Learn**; treat as **[COMMUNITY-OBSERVED]** from Microsoft PowerToys code and Q&A. Enumerate instances with `PdhExpandWildCardPath` / `PdhGetFormattedCounterArrayW`; do not hard-code the format. [MS-PowerToys-GPUStats] [MS-PdhAddEnglishCounterW] [MS-PdhGetFormattedCounterArrayW] [MS-GPU-Counter-QA] |
| `\GPU Adapter Memory(*)\Dedicated Usage`, `\Shared Usage`, `\Total Committed` | Adapter-wide memory usage in bytes. [MS-PowerToys-GPUStats] [MS-GPU-WMI-Repo] | Adapter instance names include `luid_..._phys_N`; match LUID to DXGI/DXCore adapter. [MS-PowerToys-GPUStats] [COMMUNITY-OBSERVED] |
| `\GPU Process Memory(*)\Dedicated Usage`, `\Shared Usage`, `\Total Committed` | Per-process GPU memory. [MS-PowerToys-GPUStats] [MS-WinML-Perf] | Known issue: on some Windows 10 systems `GPU Process Memory`/Details “Dedicated GPU memory” can over-report after low-resource-mode cache flush; Performance-pane/WPR/WPA values are recommended there. [MS-GPU-Mem-Troubleshoot] |

**Aggregation rules (from the DirectX team)**

- GPU utilization is the utilization of a **GPU engine** (independent schedulable unit such as 3D, Copy, VideoDecode, VideoEncode), not GPU cores. [MS-GPU-TM-Blog]
- The Performance page’s overall GPU percentage is the **busiest engine’s** percentage, not the average across engines. [MS-GPU-TM-Blog]
- A process’s GPU percentage is its busiest engine across all GPUs; also show which GPU/engine that value came from. The Processes-column summary is the maximum across GPUs. [MS-GPU-TM-Blog]
- GPU memory is dedicated (VRAM or reserved system memory) and shared (system DRAM usable by GPU/CPU). Per-process dedicated+shared memory double-counts cross-process shared surfaces (notably `dwm.exe`, `csrss.exe`, and UWP visual trees), so per-process sums can exceed adapter totals; use adapter-level counters for the Performance page. [MS-GPU-TM-Blog]
- Windows ML’s own perf tool notes that missing GPU counters are **unknown, not zero**; an absent PDH instance does not prove a process never used the GPU. [MS-WinML-Perf] **[DERIVED]** Treat `PDH_CSTATUS_NO_INSTANCE`/no data as “—”, not 0%.

**Minimum OS / rollout**

- GPU Engine/Adapter Memory counter sets are tied to WDDM 2.0+ and Windows 10 1709+ in practice. [MS-GPU-TM-Blog] [COMMUNITY-OBSERVED from PowerToys/Q&A]
- Feature-detect by enumerating the `GPU Engine` and `GPU Adapter Memory` objects; if absent, hide the GPU page/columns or show “GPU data unavailable on this driver”. [DERIVED]

### 1.7 Disk: system performance vs per-process attribution

**System / Performance page**

- Use PDH (or WMI formatted classes) for physical/logical disk: `PercentDiskTime`, `PercentIdleTime`, `DiskReadBytesPerSec`, `DiskWriteBytesPerSec`, `DiskReadsPerSec`, `DiskWritesPerSec`, `CurrentDiskQueueLength`, `AvgDiskQueueLength`, `AvgDiskSecPerRead`, `AvgDiskSecPerWrite`, `AvgDiskSecPerTransfer`. [MS-PerfFormatted-PhysicalDisk] [MS-DiskCounters]
- **Caveat:** Microsoft’s storage guidance says `% Disk Time` is effectively `Avg. Disk Queue Length * 100` and can overstate utilization; compare against `% Idle Time` (or use `100 - % Idle Time`) for a more accurate busy picture. [MS-DiskCounters] [MS-DiskTime-Limitations] `% Disk Time` is capped at 100% by default while Avg Queue Length has no defined maximum. [MS-DiskTime-Limitations]
- Capacity/free space: `GetDiskFreeSpaceExW` gives bytes available to caller, total bytes, and total free bytes; values are 64-bit and must not be truncated. [MS-GetDiskFreeSpaceExW]
- Physical-disk counters are sums of their logical disks; use `\PhysicalDisk(_Total)` for the machine-wide disk graph and per-instance names for individual disks. [MS-PerfFormatted-PhysicalDisk]

**Per-process disk**

- There is no single documented Win32 call that returns per-process **disk-only** bytes; `GetProcessIoCounters` returns all I/O (file, device, network, etc.) for the process. [MS-GetProcessIoCounters] [DERIVED]
- Task Manager’s disk column is historically expensive: Microsoft’s Windows 8/Server 2012 Task Manager blog notes the disk counter was removed from the Server Performance tab because querying each Disk I/O for each process/thread had significant overhead, and pointed users to Resource Monitor. [MS-TM-New]
- **[COMMUNITY-OBSERVED]** Microsoft Q&A and ETW documentation list `Microsoft-Windows-Kernel-Disk` (and `Microsoft-Windows-Kernel-File`) as the kernel providers for per-process disk/file activity. [MS-KernelProviders-QA] The event schema and keyword details are **not documented on Microsoft Learn**; validate event IDs and payloads from the installed provider manifest before relying on them. **[UNDOCUMENTED]**
- **Safe fallback:** Show `GetProcessIoCounters` deltas as **“I/O”** (or “Disk & I/O”) rather than claiming disk-only parity, and show system disk graphs from PDH. If an ETW spike later validates `Kernel-Disk`, add it as an optional enhanced mode with an explicit note. [DERIVED]

### 1.8 Network: interface counters, per-process ETW, and admin constraints

**Interface/system counters**

- `GetIfTable2` returns a `MIB_IF_TABLE2` of `MIB_IF_ROW2` entries with `Alias`, `Description`, `Type`, `OperStatus`, `MediaConnectState`, `TransmitLinkSpeed`, `ReceiveLinkSpeed`, `InOctets`, `OutOctets`, and error/discard counters. [MS-GetIfTable2] [MS-MIB_IF_ROW2] Memory is owned by the API and freed with `FreeMibTable`. [MS-GetIfTable2]
- `InOctets`/`OutOctets` count octets received/transmitted without errors, including unicast/broadcast/multicast. [MS-MIB_IF_ROW2]
- PDH `\Network Interface(*)\Bytes Total/sec`, `Bytes Received/sec`, `Bytes Sent/sec`, `Current Bandwidth`, `Output Queue Length`, packet/error counters are the System Monitor/WMI equivalent (`Win32_PerfFormattedData_Tcpip_NetworkInterface`). [MS-PerfFormatted-NetworkInterface]
- **[DERIVED]** Poll cumulative octets and compute per-second rates; show link speed from `TransmitLinkSpeed`/`ReceiveLinkSpeed`; label Wi-Fi/Ethernet/VPN using `Type`/`PhysicalMediumType`. [MS-MIB_IF_ROW2]

**Per-process network**

- **ETW provider `Microsoft-Windows-Kernel-Network`** (`{7DD42A49-5329-4832-8DFD-43D979153A88}`) is listed by Microsoft’s DTrace ETW documentation alongside Kernel-Memory, Kernel-PnP, Kernel-Power, Kernel-Prefetch, and Kernel-Process. [MS-ETW-DTrace]
- Its manifest-based events carry `PID`, byte `size`, addresses/ports, sequence and connection IDs; commonly used events are TCPv4 Data sent (10), Data received (11), connection attempted/accepted (12/15), UDP sent/received (42/43), with IPv6 variants (26/27, 58/59). [MS-Tx-KernelNetwork] [MS-KernelNetwork-Manifest] **[COMMUNITY-OBSERVED from OS manifest/tooling; not documented on Learn as a stable schema]**
- **Permission constraint:** Starting an ETW trace session (`StartTraceW`) and enabling a provider on a cross-process session (`EnableTraceEx2`) requires administrative privileges, membership in **Performance Log Users**, or a LocalSystem/LocalService/NetworkService service. Real-time consumption via `OpenTraceW` has the same restriction. [MS-ETW-StartTraceW] [MS-ETW-EnableTraceEx2] [MS-ETW-OpenTraceW]
- **`GetPerTcpConnectionEStats`** is not a workaround for standard users: extended TCP stats must first be enabled with `SetPerTcpConnectionEStats`, which only an Administrators-group caller can do (and UAC elevation may be required); `GetPerTcpConnectionEStats` itself is designed for diagnostics and returns undefined data if collection was not enabled. [MS-GetPerTcpConnectionEStats]
- `GetTcpTable2` and `GetUdpTable` return connection/listener tables including owning PID for TCP, but **no byte counters**. [MS-GetTcpTable2] [MS-GetUdpTable]

**Recommended approach [DERIVED]**

1. Always show system/interface throughput from `GetIfTable2`/PDH (works without elevation).
2. For per-process network bytes, run a **single minimal real-time ETW session** for `Microsoft-Windows-Kernel-Network` with IPv4+IPv6 keywords, either in the app when it is elevated/Performance Log Users or via the hardened elevated helper; aggregate `size` deltas per PID and direction. [MS-ETW-StartTraceW] [MS-ETW-EnableTraceEx2] [MS-ETW-DTrace]
3. If ETW is unavailable, show per-process **connections** from `GetTcpTable2`/`GetUdpTable` and mark network bytes as unavailable; do **not** call `GetPerTcpConnectionEStats` from a non-elevated app. [MS-GetTcpTable2] [MS-GetUdpTable] [MS-GetPerTcpConnectionEStats]
4. Validate ETW event IDs and payload offsets at runtime with TDH or against the installed manifest; event IDs above are observed, not a Learn-documented contract. [MS-ETW-ConsumingEvents] [MS-Tx-KernelNetwork] **[COMMUNITY-OBSERVED]**

### 1.9 NPU

- Windows 11 Task Manager shows NPU resource usage on devices with an NPU. [MS-NPU-Guide]
- NPUs are exposed through **MCDM** (Microsoft Compute Driver Model), a compute-only subset of WDDM available since Windows 10 1903 (WDDM 2.6); MCDM devices appear in DXCore via the NPU hardware-type attribute and can be enumerated with `CreateAdapterList` (including devices without a Direct3D user-mode driver). [MS-MCDM] [MS-DXCore-Enum]
- Microsoft Q&A (accepted answer by MSFT staff) states Task Manager obtains NPU perf-counter data via PDH using the DXCore-enumerated adapter/LUID and the `GPU Engine` counters, then classifies running-time data by physical ID. [MS-NPU-QA]
- Per-process NPU and NPU-engine columns, plus dedicated/shared NPU memory, are rolling out on newer Windows 11 builds/devices; labels can appear as “NPU – Compute” or “NPU – Neural” depending on processor/driver, and GPU neural engines appear as “GPU – Neural”. [MS-NPU-TM-Blog]
- WPR’s **Neural Processing** profile records MCDM interactions; WPA exposes NPU utilization, processes, and call stacks. [MS-NPU-Guide] [MS-WPT-NPU]
- Windows ML CLI `perf --monitor` records NPU/GPU utilization, CPU usage, and device memory; it notes monitoring can add PDH polling overhead and that report fields vary by runtime/provider/driver. [MS-WinML-Perf]

**Recommended approach [DERIVED]**

- Feature-detect NPU via DXCore hardware type + `InstanceLuid`; collect `GPU Engine` instances whose LUID matches the NPU and aggregate the busiest engine. [MS-DXCore-Enum] [MS-NPU-QA]
- Treat engine-type strings as vendor/driver-dependent; map known strings (`3D`, `Copy`, `VideoDecode`, `VideoEncode`, `Compute`, `Neural`) to friendly labels and show unknown types verbatim. [MS-PowerToys-GPUStats] [MS-NPU-TM-Blog] [COMMUNITY-OBSERVED]
- If no NPU is present or the OS/counters do not expose it, hide the NPU page/columns. On 22H2 baseline, per-process NPU columns may not exist; do not promise them. [MS-NPU-TM-Blog] [MS-NPU-Guide]

### 1.10 Grouping processes into apps, background processes, and Windows processes

- **Package identity:** `GetApplicationUserModelId(hProcess, ...)` returns an AUMID or `APPMODEL_ERROR_NO_APPLICATION` for desktop processes; `GetPackageFamilyName` returns the PFN or `APPMODEL_ERROR_NO_PACKAGE`. Both accept `PROCESS_QUERY_LIMITED_INFORMATION` handles. [MS-GetApplicationUserModelId] [MS-GetPackageFamilyName]
- `GetPackageFullName` is also available for a process handle. [MS-GetPackageFullName]
- `ApplicationFrameHost.exe` is a shared frame host for UWP apps; UWP processes run under Process Lifetime Management (PLM) in an app container and can be suspended/resumed/terminated by the Runtime Broker. [MS-UWP-PLM] [MS-ApplicationFrameHost-QA] **[COMMUNITY-OBSERVED for frame-host behavior]**
- `EnumWindows` enumerates only top-level windows of desktop apps on Windows 8+; UWP windows are not ordinary desktop top-level windows in the same way. [MS-EnumWindows] Use `IApplicationActivationManager::ActivateApplication` with an AUMID to launch/activate a packaged app and get a PID. [MS-ActivateApplication]
- **Grouping algorithm [DERIVED]:**
  1. If a process has a package family name/AUMID, group by package identity + user/SID; merge the ApplicationFrameHost frame with the hosted app only when the frame can be associated reliably (e.g. via window/package heuristics) and mark ambiguous groups.
  2. Else group desktop processes by normalized image path (and user), with child-process tree attachment by `(parent PID, parent creation time)`.
  3. Group services hosted in the same process by SCM service PID (see §3.1).
  4. Never rely on PID alone for parent/child; compare creation times. [MS-Win32-Process]
- **Limitation:** exact Task Manager app grouping is private and may use internal app-model relationships; treat grouping as a heuristic with a “Details” escape hatch. [MS-TM-Troubleshoot] **[DERIVED]**

---

## 2. Performance counters, ETW, WMI, and history

### 2.1 PDH (Performance Data Helper)

**Canonical flow**

1. `PdhOpenQueryW(NULL, 0, &hQuery)` — `NULL` data source means real-time. [MS-PdhOpenQueryW]
2. `PdhAddEnglishCounterW(hQuery, path, 0, &hCounter)` — locale-neutral counter paths; recommended over localized `PdhAddCounter`. [MS-PdhAddEnglishCounterW] [MS-PDH-CreateQuery]
3. `PdhCollectQueryData(hQuery)` — collect raw data; rate/percentage counters need **two samples**. [MS-PdhCollectQueryData] [MS-PdhGetFormattedCounterArrayW]
4. `PdhGetFormattedCounterArrayW(hCounter, PDH_FMT_DOUBLE, &size, &count, buffer)` — two-call pattern: first with `buffer=NULL`, `size=0` → `PDH_MORE_DATA`, allocate, call again. [MS-PdhGetFormattedCounterArrayW]
5. `PdhCloseQuery(hQuery)` — closes counter handles and query. [MS-PDH-CreateQuery]

**Caveats**

- `PdhAddEnglishCounterW` returns `ERROR_SUCCESS` for a not-yet-existing instance; the instance may appear later. Check each value’s `CStatus`/return rather than trusting the collect call. [MS-PdhAddEnglishCounterW] [MS-PdhCollectQueryData]
- `PdhCollectQueryData` can return `PDH_NO_DATA` when the query has no counters or the user is not elevated; per-process/high-privilege counters may be missing. [MS-PdhCollectQueryData]
- Only administrators or users in **Performance Logs Users** can log counter data; any interactive-logon user can **view** counter data, while non-interactive sessions require Performance Monitoring Users. [MS-PDH-LimitedUser]
- PDH is a high-level abstraction over V1/V2 providers, handling query parsing, metadata caching, instance matching, formatting, and logs; **prefer PDH over PerfLib V2** unless writing a OneCore app, because PerfLib V2 is harder and V2-only. [MS-PDH-Consume] [MS-PDH-Functions]
- Wildcards: non-wildcard parts are localized but wildcards are not expanded on add; use `PdhExpandWildCardPath` or `PdhGetFormattedCounterArrayW`. [MS-PdhAddEnglishCounterW] [MS-PdhGetFormattedCounterArrayW]
- For dynamic per-process GPU/network/disk instances, prefer wildcard query + formatted array and match instance names, rather than rebuilding query strings every tick. [MS-PdhGetFormattedCounterArrayW] [DERIVED]

**Recommended counter map [DERIVED from the cited counter docs]**

| Area | Counters / objects |
|---|---|
| CPU | `\Processor(*)\% Processor Time`, `\Processor Information(_Total)\% Processor Performance`, `\System\Processor Queue Length` [MS-WPT-CPU] [MS-PdhGetFormattedCounterArrayW] |
| Memory | `Win32_PerfFormattedData_PerfOS_Memory` / `\Memory\*`: `Available MBytes`, `Committed Bytes`, `Commit Limit`, `Pages/sec`, `Page Reads/sec`, `Page Writes/sec`, `Pool Paged Bytes`, `Pool Nonpaged Bytes`, `Cache Bytes` [MS-WMI-MonitoringPerf] [MS-PerfInfo] |
| Disk | `\PhysicalDisk(*)\*` / `\LogicalDisk(*)\*`: `% Idle Time`, `% Disk Time`, `Disk Read Bytes/sec`, `Disk Write Bytes/sec`, `Avg. Disk Queue Length`, `Avg. Disk sec/Transfer` [MS-PerfFormatted-PhysicalDisk] [MS-DiskCounters] |
| Network | `\Network Interface(*)\Bytes Total/sec`, `Bytes Received/sec`, `Bytes Sent/sec`, `Current Bandwidth` [MS-PerfFormatted-NetworkInterface] |
| GPU | `\GPU Engine(*)\Utilization Percentage`, `\GPU Adapter Memory(*)\Dedicated Usage`, `\GPU Adapter Memory(*)\Shared Usage`, `\GPU Process Memory(*)\*` [MS-PowerToys-GPUStats] [MS-GPU-TM-Blog] |

### 2.2 ETW (Event Tracing for Windows)

**Core API sequence**

- **Controller:** `StartTraceW(&traceHandle, sessionName, properties)` starts a session. Set `EVENT_TRACE_PROPERTIES.Wnode.BufferSize`, `Wnode.Flags = WNODE_FLAG_TRACED_GUID`, `Wnode.ClientContext` (QPC recommended), `LogFileMode` (e.g. `EVENT_TRACE_REAL_TIME_MODE`), `LoggerNameOffset`, `LogFileNameOffset`; memory must include the session name and log file name after the struct. [MS-ETW-StartTraceW] [MS-ETW-EventTraceProperties]
- **Enable provider:** `EnableTraceEx2(sessionHandle, &providerGuid, EVENT_CONTROL_CODE_ENABLE_PROVIDER, level, matchAnyKeyword, matchAllKeyword, timeout, &enableParams)`. [MS-ETW-EnableTraceEx2]
- **Stop/cleanup:** `ControlTraceW(sessionHandle, NULL, properties, EVENT_TRACE_CONTROL_STOP)`; `CloseTrace` for consumer handle. [MS-ETW-StartTraceW] [MS-ETW-OpenTraceW]
- **Consumer:** `OpenTraceW(&EVENT_TRACE_LOGFILEW)` → `ProcessTrace(handles, count, start, end)` → callbacks (`EventRecordCallback` / `EventCallback`, `BufferCallback`) → `CloseTrace`. `ProcessTrace` blocks until processing ends. [MS-ETW-OpenTraceW] [MS-ETW-ProcessTrace] [MS-ETW-ConsumingEvents]
- **One real-time session per `ProcessTrace` call**; file sessions up to 64 handles. [MS-ETW-ProcessTrace] [MS-ETW-ConsumingEvents]

**Limits and operational caveats**

- Cross-process ETW sessions are a limited system resource; Microsoft says avoid starting sessions on customer machines, use as few as possible, prefer **in-process-only** private logger mode (`EVENT_TRACE_PRIVATE_LOGGER_MODE | EVENT_TRACE_PRIVATE_IN_PROC`), start only when collecting, stop promptly, limit buffers, and filter strictly. [MS-ETW-StartTraceW]
- System logger limit is 8; normal logger cap is 64 on most systems (registry `EtwMaxLoggers`, 32–256, reboot required, must not be changed automatically by a program). [MS-ETW-StartTraceW]
- Starting/enabling/real-time consuming a cross-process session requires admin, Performance Log Users, or LocalSystem/LocalService/NetworkService. [MS-ETW-StartTraceW] [MS-ETW-EnableTraceEx2] [MS-ETW-OpenTraceW]
- Up to 8 sessions can enable the same modern provider, but only 1 for a legacy provider; enabling a legacy provider in a second session steals it from the first. [MS-ETW-EnableTraceEx2]
- Buffer size is in KB, min 4 KB, max 16 MB; Microsoft recommends 64 KB or less for most sessions; events cannot exceed 64 KB; large buffers waste memory/disk and are diagnostic-only. [MS-ETW-EventTraceProperties]
- Real-time session `FlushTimer`: 0 selects a default 1-second timeout; Microsoft recommends starting at 5–10 seconds for most real-time traces to reduce overhead. [MS-ETW-EventTraceProperties]
- `EventsLost`, `LogBuffersLost`, and `RealTimeBuffersLost` report dropped data; check them via `ControlTrace(EVENT_TRACE_CONTROL_QUERY)` and surface a health warning. [MS-ETW-EventTraceProperties]
- QPC clock avoids backwards-time reorder problems; `ProcessTrace` can still deliver same-timestamp or corrupted-timestamp events out of order. [MS-ETW-ProcessTrace]

**Provider plan for this app [DERIVED]**

| Need | Provider / mechanism | Status |
|---|---|---|
| Process start/stop, image/command line events | `Microsoft-Windows-Kernel-Process` (`{22FB2CD6-0E7B-422B-A0C7-2FAD1FD0E716}`) [MS-ETW-DTrace] | Provider GUID official in DTrace docs; event schema must be validated via TDH/manifest. [MS-ETW-ConsumingEvents] |
| Per-process network bytes | `Microsoft-Windows-Kernel-Network` (`{7DD42A49-5329-4832-8DFD-43D979153A88}`), IPv4+IPv6 keywords [MS-ETW-DTrace] [MS-Tx-KernelNetwork] | Event IDs/payloads community-observed; real-time collection needs privilege. |
| Per-process disk (enhanced) | `Microsoft-Windows-Kernel-Disk` / `-File` [MS-KernelProviders-QA] | Not verified on Learn; research spike required before shipping. |
| Power/energy | Energy Estimation Engine / SRUM via WPT or `powercfg /srumutil` [MS-E3-DevBlog] [MS-Powercfg] | Not a live per-process ETW stream in the public docs; see §2.6. |

### 2.3 WMI/CIM

- `Win32_PerfFormattedData` is an abstract base for “preinstalled, calculated data classes” in `root\cimv2`; concrete classes are dynamic and may have undocumented properties. [MS-Win32-PerfFormattedData] [MS-WMI-RetrievingPerfDocs]
- Formatted classes are “cooked” values; raw classes (`Win32_PerfRawData`) require the caller to compute values like PerfMon. Both are designed to be used with a refresher object. [MS-WMI-MonitoringPerf] [MS-Win32-PerfRawData]
- The old “Cooked Counter Provider” is unavailable; use the WmiPerfInst provider backing `Win32_PerfFormattedData`. [MS-WMI-FormattedProvider]
- `Win32_Process` exposes `CommandLine`, `ExecutablePath` (requires `SeDebugPrivilege`), `ParentProcessId`, `CreationDate`, `WorkingSetSize`, `PageFileUsage`, `ReadTransferCount`, etc.; its remarks also require `SeRestorePrivilege` for the class. [MS-Win32-Process]
- `Win32_Service` exposes service state, start mode, path, start name, PID, etc.; it is backed by SCM data. [MS-Win32-Service]
- `Win32_StartupCommand` enumerates autostart commands and **requires `SE_RESTORE_NAME`** privilege on the computer; its documented locations include Run/RunOnce, HKU, and Startup folders. [MS-Win32-StartupCommand]
- `Win32_Processor` exposes `Name`, `NumberOfCores`, `NumberOfLogicalProcessors`, `MaxClockSpeed`, `CurrentClockSpeed`, `L2/L3CacheSize`, `VirtualizationFirmwareEnabled`, `VMMonitorModeExtensions`. [MS-Win32-Processor]

**Recommendation [DERIVED]:** Use WMI/CIM for **slow-changing metadata** (services, startup commands, CPU topology, system model) and as a cross-check. Do **not** poll `Win32_Process` or `Win32_PerfFormattedData` every second for the live process list; use native snapshot + PDH + ETW. COM setup (`CoInitializeEx`, `CoInitializeSecurity`, `CoCreateInstance(CLSID_WbemLocator)`, `ConnectServer`, `ExecQuery`) is required for C++/Rust WMI clients. [MS-WMI-RemoteConnect] [DERIVED]

### 2.4 App history

- Microsoft’s Windows 8 Task Manager description says App History shows total resources used by individual apps **since Windows was installed, or since usage history was last cleared**, and offers “Delete usage history”. [MS-TM-New]
- The official Task Manager troubleshooting article states Task Manager tables/charts are populated from different data sources and **private APIs**. [MS-TM-Troubleshoot]
- **[COMMUNITY-OBSERVED / UNDOCUMENTED]** The backend commonly identified for App History is the **System Resource Usage Monitor (SRUM)**: an ESE database at `%SystemRoot%\System32\sru\SRUDB.dat`; forensic research says it records per-app CPU, disk, network, and energy data, is flushed about hourly and at shutdown, and typically retains ~30–60 days. [MS-SRUM-SANS] [MS-SRUM-Libyal] [MS-SRUM-Velociraptor] There is no documented public Win32 API for querying SRUM per-app rows; `powercfg /srumutil` dumps SRUM energy data to CSV/XML. [MS-Powercfg] [MS-E3-DevBlog]
- **Gap:** if SRUM retention is ~30–60 days, Task Manager’s “since Windows installed” claim likely relies on additional private aggregation/history beyond raw SRUM retention; this is not documented. [MS-TM-New] [MS-SRUM-SANS] **[UNVERIFIED]**
- **Safe fallback [DERIVED]:** implement our own persistent history store (e.g., SQLite) keyed by app identity (AUMID/PFN or normalized image path) + user SID; aggregate sampled per-process CPU time, disk I/O bytes, network bytes (if available), and energy (if available) into hourly buckets; offer “Delete usage history”. Show history **since first run** and clearly label that pre-existing Windows history is unavailable. Do not parse `SRUDB.dat` in the shipping app.

### 2.5 Startup impact

- Official thresholds (Windows 8 compatibility cookbook): **High** = >1 s CPU time or >3 MB disk I/O at startup; **Medium** = 300–1000 ms CPU or 300 KB–3 MB disk; **Low** = <300 ms CPU and <300 KB disk. [MS-StartupApps-Compat]
- Microsoft Support’s current wording: **None** = disabled; **Not Measured** = no data available, app enabled; **Low** = <300 ms CPU and <292 KB disk; **Medium** = <1 s CPU and >300 ms, or <3 MB disk and >292 KB; **High** = >1 s CPU or >3 MB disk. [MS-StartupApps-Support] The 292 KB vs 300 KB discrepancy is present in Microsoft’s own docs; prefer the Support thresholds and document the source. [DERIVED]
- The measurement is based on CPU and disk usage at startup; Microsoft’s Windows 8 blog says impact is assessed from startup performance data and shows “Not measured” until sufficient data is collected. [MS-StartupApps-Compat] [MS-TM-New]
- No public API to query Task Manager’s startup-impact rating was identified in this research. **[GAP]**
- **Safe fallback [DERIVED]:** show **“Not measured”** unless our own optional startup observer measured the item during the last boot/logon; if we do measure, capture process CPU time and I/O deltas from process start (ETW Kernel-Process + process times/I/O) for a bounded window and label the rating “estimated by <app>, same thresholds as Task Manager”. Do not claim exact parity. [MS-StartupApps-Compat] [MS-StartupApps-Support]

### 2.6 Power usage and power usage trend

- Task Manager’s **Power usage** and **Power usage trend** columns are optional Processes-tab columns; power usage is an instantaneous view, and the trend is computed over roughly two minutes (blank until enough data). [MS-PowerUsage-HowToGeek] [MS-PowerUsage-Winaero] **[COMMUNITY-OBSERVED]**
- Values are qualitative buckets (e.g., Very low … Very high), not watts; the exact mapping is not documented by Microsoft. [MS-PowerUsage-HowToGeek] **[UNVERIFIED]**
- Windows’ **Energy Estimation Engine (E3)** attributes energy to applications; E3 can use Energy Meter Interface (EMI) measurements when available, otherwise software estimation. [MS-E3-DevBlog] [MS-EMI-Rails] [MS-EnergyTrace]
- `powercfg /srumutil` enumerates Energy Estimation data from SRUM into XML/CSV; E3 measurement capability is described as requiring a device with a battery, and `powercfg` usage is shown from an admin command prompt. [MS-Powercfg] [MS-E3-DevBlog] [MS-E3-Defrag]
- WPT/ETW can expose E3 summary data (`trace.UseEnergyEstimationData()` in .NET TraceProcessing maps to WPA’s “Energy Estimation Engine Summary (by Process)”). [MS-EnergyTrace]
- **Safe fallback [DERIVED]:** compute an internal qualitative estimate from CPU + GPU + disk activity over a 2-minute rolling window, label it clearly as an estimate, and show “Not available” on systems without a battery or when E3 data is absent. Do not promise Task Manager’s exact bucket thresholds. [MS-PowerUsage-HowToGeek] [MS-E3-DevBlog]

---

## 3. Services, startup apps, users, and sessions

### 3.1 Service Control Manager (SCM)

| API | Purpose | Required access / caveats | Minimum OS |
|---|---|---|---|
| **`OpenSCManagerW(NULL, SERVICES_ACTIVE_DATABASE, access)`** | Connect to the local SCM database. [MS-OpenSCManagerW] | `SC_MANAGER_CONNECT` is implicit. Use least access (`SC_MANAGER_CONNECT | SC_MANAGER_ENUMERATE_SERVICE` for enumeration, plus `SC_MANAGER_CONNECT` for create only when needed). Only administrators can open a database handle usable by `CreateService`. Close with `CloseServiceHandle`. [MS-OpenSCManagerW] | Windows XP / Server 2003. [MS-OpenSCManagerW] |
| **`EnumServicesStatusExW(..., SC_ENUM_PROCESS_INFO, SERVICE_WIN32, SERVICE_STATE_ALL, ...)`** | Enumerate services with `ENUM_SERVICE_STATUS_PROCESS` entries (name, display name, `SERVICE_STATUS_PROCESS`). [MS-EnumServicesStatusExW] | Needs `SC_MANAGER_ENUMERATE_SERVICE`; first call with `NULL/0` returns `ERROR_MORE_DATA` and required bytes; buffer max 256 KB; `lpResumeHandle` for continuation. Services for which the caller lacks `SERVICE_QUERY_STATUS` are **silently omitted**. [MS-EnumServicesStatusExW] | Windows XP / Server 2003. [MS-EnumServicesStatusExW] |
| **`OpenServiceW` + `QueryServiceStatusEx(SC_STATUS_PROCESS_INFO)`** | Current state, accepted controls, exit code, checkpoint/wait hint, PID, service flags. [MS-QueryServiceStatusEx] [MS-SERVICE_STATUS_PROCESS] | Needs `SERVICE_QUERY_STATUS`. PID is valid only in `SERVICE_RUNNING`, `SERVICE_PAUSE_PENDING`, `SERVICE_PAUSED`, `SERVICE_CONTINUE_PENDING`; not valid in start/stop-pending, and never valid when stopped. [MS-QueryServiceStatusEx] | Windows XP / Server 2003. [MS-QueryServiceStatusEx] |
| **`QueryServiceConfigW`** | `QUERY_SERVICE_CONFIGW`: service type, start type (`SERVICE_AUTO_START`, `SERVICE_DEMAND_START`, `SERVICE_DISABLED`, driver boot/system), error control, binary path, load-order group, tag, dependencies, start account, display name. [MS-QueryServiceConfigW] [MS-QUERY_SERVICE_CONFIGW] | Needs `SERVICE_QUERY_CONFIG`; retry on `ERROR_INSUFFICIENT_BUFFER` (max 8 KB). Running-service config reflects next-start configuration except `DisplayName`, which takes effect immediately. [MS-QueryServiceConfigW] | Windows XP / Server 2003. [MS-QueryServiceConfigW] |
| **`StartServiceW`** | Start a service. [MS-StartServiceW] | Needs `SERVICE_START`. Returns once SCM sees the service’s `ServiceMain` thread created—not when initialization finishes; state becomes `SERVICE_START_PENDING` with `WaitHint` 2 s, so poll status. Blocks up to 30 s if another service is busy handling a control. [MS-StartServiceW] | Windows XP / Server 2003. [MS-StartServiceW] |
| **`ControlService(hService, SERVICE_CONTROL_STOP/PAUSE/CONTINUE, &status)`** | Send stop/pause/continue/interrogate. [MS-ControlService] | Required access depends on control (`SERVICE_STOP` for stop, `SERVICE_PAUSE_CONTINUE` for pause/continue). SCM serializes controls and can block up to 30 s. Default service security allows LocalSystem, Administrators, and Power Users to start/stop. [MS-ControlService] | Windows XP / Server 2003. [MS-ControlService] |
| **`ChangeServiceConfigW`** | Change start type or other configuration. [MS-ChangeServiceConfigW] | Needs `SERVICE_CHANGE_CONFIG`. Changes to a running service (except display name) take effect when it stops/restarts. [MS-ChangeServiceConfigW] | Windows XP / Server 2003. [MS-ChangeServiceConfigW] |
| **`Win32_Service`** (WMI) | Read service list/state/PID/path/start mode/start name, and call WMI methods. [MS-Win32-Service] | `DelayedAutoStart` is supported on Windows 10/Server 2016+; WMI is slower than SCM. [MS-Win32-Service] | Windows Vista / Server 2008. [MS-Win32-Service] |

**Service tab model [DERIVED]**

- Columns: Name, PID (0/blank if stopped), Description, Status (Running/Stopped/Paused/Pending), Group (load-order group). [MS-QueryServiceStatusEx] [MS-QUERY_SERVICE_CONFIGW] [MS-TM-New]
- Expand a process row on Processes/Details to show services hosted in that PID: build `PID → [service names]` from `EnumServicesStatusExW`. [MS-EnumServicesStatusExW] [MS-TM-New]
- Actions: Start, Stop, Pause/Continue (only if `dwControlsAccepted` includes `SERVICE_ACCEPT_PAUSE_CONTINUE`), Restart (Stop → wait for `SERVICE_STOPPED` → Start), and “Open Services” (`services.msc`). Disable unavailable actions based on `dwControlsAccepted` and current state. [MS-SERVICE_STATUS_PROCESS] [MS-ControlService] [MS-StartServiceW]
- **Protected services:** non-protected processes—even administrators—cannot stop or reconfigure an anti-malware protected service; only the protected service itself can reconfigure/unregister itself. Surface “Protected service — action not permitted” instead of an unexplained error. [MS-ProtectingAntiMalware]
- **Restart caveat:** do not send `SERVICE_CONTROL_STOP` and immediately `StartService`; wait until `QueryServiceStatusEx` reports `SERVICE_STOPPED` and the PID is gone. [MS-ControlService] [MS-QueryServiceStatusEx] [DERIVED]

### 3.2 Startup sources

| Source | Locations / format | How to enumerate / toggle | Caveats |
|---|---|---|---|
| **Run / RunOnce keys** | `HKLM\Software\Microsoft\Windows\CurrentVersion\Run`, `...\RunOnce`, `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, `...\RunOnce`; command line value max 260 chars; order indeterminate. [MS-RunKeys] | Read `REG_SZ`/`REG_EXPAND_SZ` values. Toggle by adding/removing value (requires HKLM admin for machine keys). [MS-RunKeys] [MS-StartupApps-Support] | `HKLM\...\RunOnce` only runs when an Administrators-group member logs on after reboot; RunOnce value is deleted before execution unless prefixed `!`; Safe Mode ignores unless prefixed `*`. [MS-RunKeys] |
| **WOW64 Run nodes** | `HKLM\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Run` (32-bit view on 64-bit Windows). [MS-StartupApps-Support] | Read with `KEY_WOW64_32KEY` or explicit `Wow6432Node` path. [MS-StartupApps-Support] | Windows 8 startup-app classification explicitly includes “Run registry keys (HKLM, HKCU, wow64 nodes included)”. [MS-StartupApps-Compat] |
| **Startup folders** | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup` (current user); `%ProgramData%\Microsoft\Windows\Start Menu\Programs\Startup` (all users). [MS-StartupApps-Support] | Enumerate shortcuts/files; resolve `.lnk` target with `IShellLinkW`; toggle by moving/removing or via StartupApproved. [MS-StartupApps-Support] [DERIVED] | These are shell startup folders; shortcuts can be `.lnk`, scripts, or executables. [MS-StartupApps-Support] |
| **StartupApproved state** | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\{Run,Run32,StartupFolder}` and `HKLM\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\{Run,Run32,StartupFolder}`. [MS-StartupApproved-QA] [MS-StartupApproved-Forensics] **[COMMUNITY-OBSERVED]** | Task Manager/Settings write a `REG_BINARY` value named after the Run value or Startup-folder file. Observed 12-byte layout: first 4 bytes `0x02`/`0x06` = enabled, `0x03` = disabled; bytes 4–11 = FILETIME when disabled; absent value = enabled. [MS-StartupApproved-Forensics] [MS-StartupApproved-QA] | **Not officially documented.** HKLM approval writes need admin; disabling does not delete the Run value. Other first-DWORD values (e.g. `0x04`, `0x06`) are observed. Treat unknown values conservatively and test on 22H2/23H2/24H2/25H2. [MS-StartupApproved-Forensics] **[UNDOCUMENTED]** |
| **Packaged startup tasks** | App manifest `<Extension Category="windows.startupTask">` with `<uap5:StartupTask TaskId Enabled DisplayName>` or `<desktop:StartupTask ...>`; DisplayName appears in Task Manager. [MS-StartupTask-Manifest] [MS-DesktopStartupTask-Manifest] [MS-StartupTask-Class] | App itself uses `StartupTask.GetAsync(taskId)` / `GetForCurrentPackageAsync()` and `RequestEnableAsync()` / `Disable()`. `RequestEnableAsync` will **not** override a user’s Task Manager disable (`DisabledByUser`). [MS-StartupTask-Class] [MS-StartupTask-RequestEnable] | For **other** packages, there is no documented public API to enumerate/toggle their startup tasks; `GetForCurrentPackageAsync` is current-package only. [MS-StartupTask-Class] **[GAP]** Community research shows state under `HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\CurrentVersion\AppModel\SystemAppData\<PFN>\<TaskId>` (`State` DWORD mirrors `StartupTaskState`), but this is **[UNDOCUMENTED]**. [MS-PackagedStartup-Registry] |
| **Scheduled tasks (boot/logon triggers)** | Task Scheduler 2.0 tree; triggers include boot and user logon. [MS-TaskScheduler] | `ITaskService::Connect`, `GetFolder(L"\\")`, enumerate `IRegisteredTask`; `get_Enabled`/`put_Enabled`, `Run`, `Stop`. [MS-ITaskService-Connect] [MS-ITaskService-GetFolder] [MS-IRegisteredTask] [MS-IRegisteredTask-Enabled] [MS-IRegisteredTask-Run] | Task Manager’s Startup tab is documented as matching the Settings startup list (Run keys, Startup folders, packaged startup tasks); scheduled tasks and services are separate. [MS-StartupApps-Support] Do not silently mix them into the Startup tab; offer a separate optional “All startup sources” audit view if desired. [DERIVED] |
| **Services (auto-start)** | SCM database. [MS-OpenSCManagerW] | Enumerate via `EnumServicesStatusExW` and `QueryServiceConfigW` start type (`SERVICE_AUTO_START`, driver boot/system). [MS-EnumServicesStatusExW] [MS-QUERY_SERVICE_CONFIGW] | Services start before user logon; they belong in the Services tab, not the Startup apps tab. [MS-StartupApps-Support] [DERIVED] |

**Startup tab behavior [DERIVED]**

- Merge sources into a stable row key: `(source_kind, hive/scope, value_name_or_filename, command/target)`. Preserve duplicates across sources; do not dedupe by display name.
- Resolve command line to executable, icon, publisher/description (file version info), and StartupApproved state. For missing targets, show the broken path and offer “Open file location” only if it exists.
- Enable/Disable:
  - HKCU Run / user Startup folder: write HKCU StartupApproved value (no admin). [MS-StartupApproved-Forensics] [COMMUNITY-OBSERVED]
  - HKLM Run / common Startup folder: write HKLM StartupApproved (admin helper). [MS-StartupApproved-QA] [COMMUNITY-OBSERVED]
  - Packaged startup task: if it belongs to us, `StartupTask` API; otherwise write AppModel `State` (undocumented, high risk) or deep-link to **Settings > Apps > Startup**. [MS-StartupTask-Class] [MS-PackagedStartup-Registry] **[GAP]**
- **Startup impact:** show “Not measured” unless our optional observer has data; thresholds per §2.5. [MS-StartupApps-Support] [DERIVED]

### 3.3 Users and sessions

| API | Purpose | Caveats | Minimum OS |
|---|---|---|---|
| **`WTSEnumerateSessionsW(WTS_CURRENT_SERVER_HANDLE, 0, 1, &pSessions, &count)`** | List sessions: `WTS_SESSION_INFOW { SessionId, pWinStationName, State }`. [MS-WTSEnumerateSessions] [MS-WTS_SESSION_INFO] | `Reserved=0`, `Version=1`; free buffer with `WTSFreeMemory`; caller needs Query Information permission on the session. [MS-WTSEnumerateSessions] | Windows Vista / Server 2008. [MS-WTSEnumerateSessions] |
| **`WTSQuerySessionInformationW`** | Per-session strings/state: `WTSUserName`, `WTSDomainName`, `WTSConnectState`, `WTSClientName`, `WTSClientAddress`, `WTSClientDisplay`, `WTSClientProtocolType`, `WTSSessionInfoEx`, `WTSIsRemoteSession`. [MS-WTS_INFO_CLASS] | Needs Query Information permission for another user’s session. `WTSIdleTime`, `WTSLogonTime`, `WTSIncomingBytes`, etc. return `ERROR_NOT_SUPPORTED`; use `WTSINFO` fields such as `LastInputTime`/`LogonTime` via `WTSSessionInfo`/`WTSSessionInfoEx`. [MS-WTS_INFO_CLASS] | Windows Vista / Server 2008. [MS-WTSQuerySessionInfo] |
| **`WTSEnumerateProcessesExW(WTS_CURRENT_SERVER_HANDLE, &level, sessionId, &ppProcessInfo, &count)`** | Processes in one session or `WTS_ANY_SESSION`; `level=1` returns `WTS_PROCESS_INFO_EX`. [MS-WTSEnumerateProcessesEx] | Caller must be Administrators member to enumerate processes in another user session. Free with `WTSFreeMemoryEx`. [MS-WTSEnumerateProcessesEx] | Windows 7 / Server 2008 R2. [MS-WTSEnumerateProcessesEx] |
| **`WTSDisconnectSession(hServer, sessionId, bWait)`** | Disconnect client from session **without closing it**; apps keep running; user reconnects to same session. [MS-WTSDisconnectSession] | Needs Disconnect permission for another user’s session. [MS-WTSDisconnectSession] | Windows Vista / Server 2008. [MS-WTSDisconnectSession] |
| **`WTSLogoffSession(hServer, sessionId, bWait)`** | Sign out a session. [MS-WTSLogoffSession] | Needs Reset permission for another user’s session; `bWait=TRUE` waits for logoff. [MS-WTSLogoffSession] | Windows Vista / Server 2008. [MS-WTSLogoffSession] |
| **`WTSSendMessageW(hServer, sessionId, title, ..., msg, ..., style, timeout, &response, bWait)`** | Show a message box on a session’s desktop. [MS-WTSSendMessage] | Needs Message permission for another user’s session; timeout 0 waits indefinitely; `bWait=FALSE` returns `IDASYNC`. [MS-WTSSendMessage] | Windows Vista / Server 2008. [MS-WTSSendMessage] |

**Session model [DERIVED]**

- Enumerate sessions; filter out listener/idle/service sessions for the Users tab unless they have a user name or an active/disconnected user session. `WTS_CONNECTSTATE_CLASS` distinguishes `WTSActive`, `WTSConnected`, `WTSDisconnected`, `WTSListen`, etc. [MS-WTS_CONNECTSTATE]
- Aggregate per-user resource usage by joining session ID to `SystemProcessInformation.SessionId` (or `WTSEnumerateProcessesExW`), then summing process CPU/memory/disk/network deltas. [MS-NtQSI] [MS-WTSEnumerateProcessesEx]
- Users tab actions: **Expand** (show that session’s processes), **Disconnect** (`WTSDisconnectSession`), **Sign off** (`WTSLogoffSession`, destructive confirmation), **Send message** (`WTSSendMessageW`). [MS-WTSDisconnectSession] [MS-WTSLogoffSession] [MS-WTSSendMessage] [MS-TM-New]
- **Switch user** is not exposed as a simple documented WTS call in the sources reviewed; do not fake it with session APIs. Offer “Switch user” only if implemented via the documented shell/session UI path; otherwise omit. [DERIVED] **[GAP]**
- **Access failures:** non-admin users will fail to enumerate other-session processes or perform Disconnect/Sign off/Send message; disable those actions based on permissions and surface “Requires administrator”. [MS-WTSEnumerateProcessesEx] [MS-WTSDisconnectSession] [MS-WTSLogoffSession] [MS-WTSSendMessage] [DERIVED]

---

## 4. Actions: semantics, APIs, elevation, and security

### 4.1 Action matrix

| Action | Documented APIs | Key requirements / caveats | Recommended approach |
|---|---|---|---|
| **End task / End process** | `PostMessageW(WM_CLOSE)`; `TerminateProcess`; `IsProcessCritical`; `EnumWindows`/`GetWindowThreadProcessId`; `WaitForSingleObject`. [MS-WM_CLOSE] [MS-PostMessageW] [MS-TerminateProcess] [MS-IsProcessCritical] | `WM_CLOSE` is advisory; UIPI blocks posting to higher-integrity windows (`ERROR_ACCESS_DENIED`); `TerminateProcess` needs `PROCESS_TERMINATE`, is unconditional/asynchronous, bypasses DLL detach; critical processes must not be terminated. [MS-WM_CLOSE] [MS-PostMessageW] [MS-UIPI] [MS-TerminateProcess] [MS-IsProcessCritical] | Graceful first: post `WM_CLOSE` to top-level windows; bounded wait; if still alive, ask user and force terminate process tree; for elevated targets, do graceful close via elevated helper. [DERIVED] |
| **Restart** | No documented single API. Compose from `QueryFullProcessImageNameW`, command line (WMI/undocumented NtQueryInformationProcess), `CreateProcessW` / `ShellExecuteExW("runas")`, `TerminateProcess`. [MS-QueryFullProcessImageNameW] [MS-Win32-Process] [MS-CreateProcessW] [MS-ShellExecuteExW] | Command line is mutable/non-authoritative; working directory is not reliably exposed; UWP/packaged apps need AUMID activation; restarting may lose unsaved state. [MS-CommandLine-OldNewThing] [MS-ActivateApplication] | Start replacement first (same elevation or `runas`), confirm it started, then gracefully close old instance; if launch fails, leave old running. [DERIVED] |
| **Run new task** | `CreateProcessW`; `ShellExecuteExW("runas")`; `CreateProcessAsUserW` (not for ordinary apps). [MS-CreateProcessW] [MS-SHELLEXECUTEINFOW] [MS-CreateProcessAsUserW] | `CreateProcess` fails with `ERROR_ELEVATION_REQUIRED` when the target manifest requires elevation; `ShellExecuteEx` invokes the AppInfo service/UAC prompt; COM STA init needed for ShellExecuteEx. [MS-UAC-Arch] [MS-ShellExecuteExW] | Standard: `CreateProcessW` with explicit `lpApplicationName`. “Create with admin privileges”: `ShellExecuteExW` verb `runas`. [DERIVED] |
| **Efficiency mode** | `SetProcessInformation(ProcessPowerThrottling)`; `GetProcessInformation(ProcessPowerThrottling)`. [MS-SetProcessInformation] [MS-GetProcessInformation] | Needs `PROCESS_SET_INFORMATION`; `PROCESS_POWER_THROTTLING_EXECUTION_SPEED` → EcoQoS; EcoQoS is Windows 11+; not for foreground/performance-critical work. [MS-SetProcessInformation] [MS-ProcessPowerThrottlingState] [MS-QoS] | Toggle `ControlMask = StateMask = EXECUTION_SPEED` for on; `StateMask=0` for off; `ControlMask=0` to reset to system-managed. [MS-SetProcessInformation] |
| **Priority** | `SetPriorityClass` / `GetPriorityClass`. [MS-SetPriorityClass] [MS-GetPriorityClass] | Needs `PROCESS_SET_INFORMATION`; raising base priority requires `SeIncreaseBasePriorityPrivilege`; `HIGH`/`REALTIME` are dangerous. [MS-SetPriorityClass] [MS-PrivilegeConstants] | Offer Idle/Below normal/Normal/Above normal/High; put Realtime behind advanced confirmation; refresh value from `GetPriorityClass`. [DERIVED] |
| **Affinity** | `GetProcessAffinityMask` / `SetProcessAffinityMask`; CPU Sets for multi-group. [MS-GetProcessAffinityMask] [MS-SetProcessAffinityMask] [MS-ProcessorGroups] | Needs `PROCESS_SET_INFORMATION`; mask must be subset of system mask; >64 logical processors single-group restriction. [MS-SetProcessAffinityMask] | Present CPU checkboxes; “All processors” resets to system mask; disable on unsupported multi-group layouts. [DERIVED] |
| **Create dump** | `MiniDumpWriteDump` + `MINIDUMP_TYPE`. [MS-MiniDumpWriteDump] [MS-MiniDumpType] | Needs `PROCESS_QUERY_INFORMATION` + `PROCESS_VM_READ` (+ `PROCESS_DUP_HANDLE` for handle info, `THREAD_ALL_ACCESS` on threads); full dump can be huge. [MS-MiniDumpWriteDump] [MS-MiniDumpType] | Background thread, progress/cancel UI, write to user-selected folder, report path; default heap/full-memory dump similar to Task Manager. [DERIVED] |
| **Analyze wait chain** | `OpenThreadWaitChainSession`, `GetThreadWaitChain`, `CloseThreadWaitChainSession`; `RegisterWaitChainCOMCallback`. [MS-OpenThreadWaitChainSession] [MS-GetThreadWaitChain] [MS-UsingWCT] | Caller must have `SE_DEBUG_NAME`; otherwise first thread may fail or last node is `WctStatusNoAccess`; max 16 nodes (`WCT_MAX_NODE_COUNT`); suspended processes cannot be analyzed. [MS-GetThreadWaitChain] [MS-UsingWCT] [MS-TM-Troubleshoot] | Synchronous WCT per thread (or async for UI); display chain, mark cycles (`IsCycle`) as deadlock; allow ending a node process. [DERIVED] |
| **Switch to** | `EnumWindows`, `GetWindowThreadProcessId`, `ShowWindow(SW_RESTORE)`, `SetForegroundWindow`; `IApplicationActivationManager::ActivateApplication` for UWP. [MS-EnumWindows] [MS-GetWindowThreadProcessId] [MS-ShowWindow] [MS-SetForegroundWindow] [MS-ActivateApplication] | `SetForegroundWindow` is heavily restricted; may only flash taskbar; `EnumWindows` excludes UWP top-level windows on Win8+. [MS-SetForegroundWindow] [MS-EnumWindows] | Restore if minimized, call `SetForegroundWindow`; if denied, flash/notify; for packaged apps activate by AUMID. [DERIVED] |
| **Open file location** | `ILCreateFromPathW`, `SHOpenFolderAndSelectItems`; `ILFree`. [MS-ILCreateFromPathW] [MS-SHOpenFolderAndSelectItems] | `CoInitializeEx` required; `ILCreateFromPathW` path ≤ `MAX_PATH`; returns PIDL freed with `ILFree`. [MS-SHOpenFolderAndSelectItems] [MS-ILCreateFromPathW] | Select the image file in Explorer; if path is protected/inaccessible (e.g., WindowsApps), open the folder without selection or show an error. [DERIVED] |
| **Copy** | `OpenClipboard`, `EmptyClipboard`, `SetClipboardData(CF_UNICODETEXT)`, `CloseClipboard`. [MS-OpenClipboard] [MS-SetClipboardData] | Clipboard is a shared resource; `OpenClipboard` fails if another window holds it; `SetClipboardData` requires current clipboard owner; memory must be `GMEM_MOVEABLE`. [MS-OpenClipboard] [MS-SetClipboardData] | Retry `OpenClipboard` briefly; copy tab-separated text for selected rows/cells. [DERIVED] |
| **Properties** | `ShellExecuteExW` with `lpVerb="properties"`, `lpFile=path`, `SEE_MASK_INVOKEIDLIST`. [MS-ShellExecuteExW] [MS-SHELLEXECUTEINFOW] | COM STA init; multi-monitor positioning caveat when `hwnd` + “Properties”; properties verb depends on Shell handlers. [MS-ShellExecuteExW] | Open file properties for image path; fallback to a custom read-only details dialog if Shell fails. [DERIVED] |
| **Service actions** | SCM APIs in §3.1. | See §3.1. | Start/Stop/Restart via SCM, poll state. [DERIVED] |
| **User/session actions** | WTS APIs in §3.3. | See §3.3. | Disconnect/Sign off/Send message with confirmations. [DERIVED] |

### 4.2 End task, process trees, and restart

**End task semantics**

- Microsoft’s Raymond Chen: when a user clicks “End Task”, Windows first tries to shut the program down nicely by sending `WM_CLOSE` to GUI programs and `CTRL_CLOSE_EVENT` to console programs; `TerminateProcess` is the low-level kill that bypasses `DLL_PROCESS_DETACH` and cannot be trapped. [MS-OldNewThing-EndTask]
- `WM_CLOSE` is a signal that the window/application should terminate; the app may prompt or refuse by returning without calling `DestroyWindow`; `DefWindowProc` calls `DestroyWindow` by default. [MS-WM_CLOSE]
- `PostMessageW` is subject to UIPI since Vista: a process can post only to threads at lesser or equal integrity; blocked posts fail with `ERROR_ACCESS_DENIED` (5). [MS-PostMessageW] [MS-UIPI]
- `TerminateProcess` needs `PROCESS_TERMINATE`; it unconditionally stops all threads and requests I/O cancellation, is asynchronous (use `WaitForSingleObject` to confirm exit), and can compromise DLL global state. [MS-TerminateProcess]
- `IsProcessCritical` reports whether the process is critical (requires `PROCESS_QUERY_LIMITED_INFORMATION`); terminating a critical process can bugcheck the system. **Never offer End task for critical processes.** [MS-IsProcessCritical] [DERIVED]

**Recommended End task sequence [DERIVED]**

1. Check `IsProcessCritical`; if true, disable action and explain. [MS-IsProcessCritical]
2. If the target is a packaged app group, try activating/closing through its windows; otherwise enumerate top-level windows owned by the group’s PIDs (`EnumWindows` + `GetWindowThreadProcessId`, `IsWindowVisible`). [MS-EnumWindows] [MS-GetWindowThreadProcessId] [MS-IsWindowVisible]
3. Post `WM_CLOSE` to each eligible window with `PostMessageW` (non-blocking); if it fails with `ERROR_ACCESS_DENIED`, the target is likely higher integrity → route through the elevated helper or go to force-confirm. [MS-WM_CLOSE] [MS-PostMessageW] [MS-UIPI]
4. Wait bounded (e.g., 5 s, configurable) for the processes to exit using held `HANDLE`s + `WaitForSingleObject`/`WaitForMultipleObjects`. [MS-TerminateProcess] [DERIVED]
5. If still alive, show a clear confirmation (“<app> isn’t responding / didn’t close. End it now? Unsaved data may be lost.”) then force-terminate.
6. For a process tree: build descendants from snapshot by `(ParentProcessId, CreationDate)`; terminate leaves-to-root or root first depending on desired semantics. Re-check identity with held handles; do not terminate by PID alone. [MS-Win32-Process] [MS-NtQSI] [DERIVED]
7. For console programs: `GenerateConsoleCtrlEvent` only reaches processes sharing the caller’s console and cannot target arbitrary consoles; if graceful console close is required, the elevated helper may need to attach/close the console window or fall back to `TerminateProcess` after confirmation. [MS-GenerateConsoleCtrlEvent] [MS-OldNewThing-EndTask] [DERIVED]

**Process groups / jobs**

- Job objects group processes and can enforce limits or `TerminateJobObject` all associated processes; children of a job member are in the job by default unless breakaway is allowed; nested jobs are supported Windows 8+. [MS-JobObjects]
- Jobs are ideal when **our app launches** a process tree (`CreateProcess` + assign to job) but cannot reliably retroactively capture arbitrary existing trees, and job membership does not represent UWP app identity. [MS-JobObjects] [DERIVED]
- **App/UWP End task:** Task Manager groups app processes and may terminate the whole app. Use package identity grouping + all processes in the group; send `WM_CLOSE` to hosted frame/app windows, then terminate remaining group processes. Exact Task Manager behavior is private. [MS-GetPackageFamilyName] [MS-TM-Troubleshoot] [DERIVED]

**Restart [DERIVED; no single documented API]**

1. Resolve executable path with `QueryFullProcessImageNameW`. [MS-QueryFullProcessImageNameW]
2. Resolve command line: WMI `Win32_Process.CommandLine` [MS-Win32-Process] and/or `NtQueryInformationProcess(ProcessCommandLineInformation=60)` on Windows 8.1+ with `PROCESS_QUERY_LIMITED_INFORMATION` (undocumented; layout `UNICODE_STRING`, size probe/retry). [MS-NtQueryInformationProcess] [MS-NtQueryInfoProc-Cmdline] **[UNDOCUMENTED]** Command line is non-authoritative and can be modified by the target process. [MS-CommandLine-OldNewThing]
3. Launch replacement:
   - Standard desktop app: `CreateProcessW(imagePath, mutableCommandLine, ..., bInheritHandles=FALSE, ...)`; if it was elevated or its manifest requires elevation, use `ShellExecuteExW` with `runas`. [MS-CreateProcessW] [MS-SHELLEXECUTEINFOW] [MS-UAC-Arch]
   - Packaged/UWP app: `IApplicationActivationManager::ActivateApplication(aumid, ...)`; it returns the PID that fulfilled the launch. [MS-ActivateApplication]
   - Service: SCM Stop → wait stopped → Start (§3.1). [MS-ControlService] [MS-StartServiceW]
4. Verify new process is alive (handle from `CreateProcess`/`ShellExecuteEx` `hProcess` or activation PID). Only then gracefully close/terminate the old instance. If launch fails, leave old instance untouched and report the error. [MS-CreateProcessW] [MS-ShellExecuteExW] [MS-ActivateApplication] [DERIVED]
5. Warn: working directory is not reliably recoverable, command line may be stale/modified, and restarting may duplicate single-instance apps or lose state. [MS-CommandLine-OldNewThing] [DERIVED]

### 4.3 Run new task and UAC

- `CreateProcessW`:
  - Use non-`NULL` `lpApplicationName` whenever possible; otherwise `lpCommandLine`’s first whitespace-delimited token is the module name and Windows tries ambiguous interpretations (`C:\program.exe`, `C:\program files\sub.exe`, …), a known security risk. [MS-CreateProcessW]
  - `lpCommandLine` max 32,767 characters including null; `CreateProcessW` may modify the buffer, so never pass a string literal/read-only memory. [MS-CreateProcessW]
  - `bInheritHandles=FALSE` unless explicit handle list is used; set `CREATE_UNICODE_ENVIRONMENT` for Unicode environment blocks; `lpCurrentDirectory` sets working directory. [MS-CreateProcessW]
  - Prefer explicit full path for executable and avoid searching current directory/PATH for elevated launches. [MS-CreateProcessW] [MS-DynamicLinkLibrarySecurity]
- **Elevation:** `CreateProcess` does not elevate; if the manifest requests an execution level that does not match the token, it fails with `ERROR_ELEVATION_REQUIRED`. `ShellExecute` catches that error and calls the Application Information service, which creates the elevated process after consent/credentials. [MS-UAC-Arch]
- `ShellExecuteExW` with `lpVerb="runas"` launches as Administrator and triggers UAC consent or credential prompt. Initialize COM (`CoInitializeEx(NULL, COINIT_APARTMENTTHREADED | COINIT_DISABLE_OLE1DDE)`); do not call under loader lock. [MS-SHELLEXECUTEINFOW] [MS-ShellExecuteExW]
- `ShellExecuteExW` returns `hProcess` only when `SEE_MASK_NOCLOSEPROCESS` is set; even then it can be `NULL` if no new process was launched (e.g., an existing instance handled the request). [MS-SHELLEXECUTEINFOW]
- `CreateProcessAsUserW` is **not** the elevation API for an ordinary desktop app: it needs a primary token and typically `SE_INCREASE_QUOTA_NAME` and may require `SE_ASSIGNPRIMARYTOKEN_NAME`; `CreateProcessWithLogonW` needs no special privileges but requires the account to be allowed interactive logon. [MS-CreateProcessAsUserW]
- **Run new task dialog fields:** Program/command line, optional arguments, “Create this task with administrative privileges” checkbox. [DERIVED]
  - For unchecked: parse program vs arguments or pass command line to `CreateProcessW` with explicit `lpApplicationName`; if the user enters a document/URL/shell command, use `ShellExecuteExW` with default verb. [MS-CreateProcessW] [MS-SHELLEXECUTEINFOW] [DERIVED]
  - For checked: `ShellExecuteExW` `runas` with `lpFile=program`, `lpParameters=arguments`, `lpDirectory`, `SEE_MASK_NOCLOSEPROCESS | SEE_MASK_FLAG_LOG_USAGE` (user-initiated launch). [MS-SHELLEXECUTEINFOW] [DERIVED]
  - Do not log or persist the typed command line; it may contain secrets. [DERIVED]

### 4.4 Efficiency mode, priority, affinity

- **EcoQoS via `SetProcessInformation`**:
  - `hProcess` must have `PROCESS_SET_INFORMATION`. [MS-SetProcessInformation]
  - `ProcessInformationClass = ProcessPowerThrottling`, pointer to `PROCESS_POWER_THROTTLING_STATE { Version=PROCESS_POWER_THROTTLING_CURRENT_VERSION, ControlMask, StateMask }`, size `sizeof(...)`. [MS-SetProcessInformation] [MS-ProcessPowerThrottlingState]
  - Enable EcoQoS: `ControlMask = PROCESS_POWER_THROTTLING_EXECUTION_SPEED; StateMask = PROCESS_POWER_THROTTLING_EXECUTION_SPEED`. [MS-SetProcessInformation]
  - HighQoS/off: `ControlMask = PROCESS_POWER_THROTTLING_EXECUTION_SPEED; StateMask = 0`. [MS-SetProcessInformation]
  - Reset to system-managed: `ControlMask = 0; StateMask = 0`. [MS-SetProcessInformation]
  - Read current state with `GetProcessInformation(hProcess, ProcessPowerThrottling, &state, sizeof(state))`. [MS-GetProcessInformation]
  - When `PROCESS_POWER_THROTTLING_EXECUTION_SPEED` is enabled, process is classified as EcoQoS; system increases efficiency via lower frequency or efficient cores. Before Windows 11 this was labeled LowQoS. Do not use for foreground/performance-critical work. [MS-SetProcessInformation] [MS-QoS]
  - Per-thread equivalent: `SetThreadInformation(..., ThreadPowerThrottling, &THREAD_POWER_THROTTLING_STATE, ...)` with `THREAD_POWER_THROTTLING_EXECUTION_SPEED`. [MS-SetThreadInformation]
  - QoS table: High (foreground/focus/audible or explicit), Medium (visible not focused; battery inactivity lowering), Low (not visible/audible), Utility (background services, Win11 22H2+), Eco (explicit API, Windows 11), Media/Deadline (MMCSS). [MS-QoS]
- **Priority:**
  - `SetPriorityClass` supports `IDLE`, `BELOW_NORMAL`, `NORMAL`, `ABOVE_NORMAL`, `HIGH`, `REALTIME`; `PROCESS_MODE_BACKGROUND_BEGIN/END` only for current process and not a general priority replacement. [MS-SetPriorityClass]
  - Raising base priority requires `SeIncreaseBasePriorityPrivilege` (user right “Increase scheduling priority”). [MS-PrivilegeConstants] [MS-SetPriorityClass]
  - Microsoft warns `HIGH_PRIORITY_CLASS` can consume nearly all CPU time; `REALTIME_PRIORITY_CLASS` preempts OS tasks and can cause disk cache flush/mouse issues. [MS-SetPriorityClass]
- **Affinity:**
  - `SetProcessAffinityMask` mask must be subset of system affinity mask; otherwise `ERROR_INVALID_PARAMETER`. [MS-SetProcessAffinityMask]
  - Process affinity is inherited by child processes; do not call from a DLL. [MS-SetProcessAffinityMask]
  - On >64 CPUs, `SetProcessAffinityMask` only works for processes with threads in a single group; on Windows 11/Server 2022 default affinity spans groups, and it fails if any thread was explicitly set outside the primary group. Use CPU Sets for multi-group control. [MS-SetProcessAffinityMask] [MS-ProcessorGroups]

### 4.5 Create dump and analyze wait chain

**Create dump**

- `MiniDumpWriteDump(hProcess, ProcessId, hFile, DumpType, ExceptionParam, UserStreamParam, CallbackParam)`. [MS-MiniDumpWriteDump]
- Rights: `hProcess` needs `PROCESS_QUERY_INFORMATION` and `PROCESS_VM_READ`; `PROCESS_DUP_HANDLE` if handle information is collected; caller must be able to get `THREAD_ALL_ACCESS` on the process’s threads. [MS-MiniDumpWriteDump]
- `MINIDUMP_TYPE` flags: `MiniDumpNormal` (stack traces for all threads), `MiniDumpWithDataSegs`, `MiniDumpWithFullMemory` (all accessible memory; **very large**), `MiniDumpWithHandleData`, `MiniDumpWithThreadInfo`, etc. [MS-MiniDumpType]
- Task Manager’s dump feature (Vista+): always creates a dump with heap; does not include exception information if the app has already crashed. [MS-DumpBlog]
- Windows 11 adds **Create live memory dump file** for Processes/Details; for the **System** process it offers “Full live kernel memory dump” or “Kernel Stacks memory dump” (live kernel dump feature). [MS-CollectingUserModeDumps] [MS-TaskManagerLiveDump]
- **Implementation [DERIVED]:** ask for dump type (full vs default/heap), choose output folder via `IFileOpenDialog`/`SHBrowseForFolder` or default `%LOCALAPPDATA%\CrashDumps`/temp; create file with `CreateFileW`; run `MiniDumpWriteDump` on a worker thread; show progress and final path; never block UI; handle access denied for protected processes. [MS-MiniDumpWriteDump] [MS-MiniDumpType]

**Analyze wait chain**

- `OpenThreadWaitChainSession(0, NULL)` creates a synchronous session; `WCT_ASYNC_OPEN_FLAG` + callback for asynchronous. Close with `CloseThreadWaitChainSession`. [MS-OpenThreadWaitChainSession]
- `GetThreadWaitChain(wctHandle, NULL, WCTP_GETINFO_ALL_FLAGS, threadId, &nodeCount, nodeArray, &isCycle)`. [MS-UsingWCT] [MS-GetThreadWaitChain]
- Flags: `WCT_OUT_OF_PROC_FLAG` follows chain into other processes; `WCT_OUT_OF_PROC_COM_FLAG` enumerates all threads of an out-of-proc MTA COM server; `WCT_OUT_OF_PROC_CS_FLAG` retrieves critical-section info from other processes. [MS-GetThreadWaitChain]
- `NodeCount` input 1..`WCT_MAX_NODE_COUNT` (16 in sample); `ERROR_MORE_DATA` returns required count and valid partial chain; `ERROR_TOO_MANY_THREADS` when exceeding max; `IsCycle=TRUE` indicates deadlock. [MS-GetThreadWaitChain] [MS-UsingWCT]
- `WAITCHAIN_NODE_INFO` has `ObjectType` (CriticalSection, SendMessage, Mutex, Alpc, Com, ThreadWait, ProcessWait, Thread, ComActivation, Unknown), `ObjectStatus` (Running, Blocked, NoAccess, Abandoned, etc.), lock name, and thread object `{ProcessId, ThreadId, WaitTime, ContextSwitches}`. [MS-WaitChainNode]
- Requires `SE_DEBUG_NAME`; if caller lacks privilege and first thread cannot be accessed, call fails; otherwise last node’s `ObjectStatus` is `WctStatusNoAccess`. [MS-GetThreadWaitChain]
- COM: load `ole32.dll`, resolve `CoGetCallState` and `CoGetActivationState`, call `RegisterWaitChainCOMCallback` before WCT use, keep module loaded for session lifetime. [MS-UsingWCT]
- Task Manager requires process status “Running”; suspended processes cannot show wait chain. [MS-TM-Troubleshoot]
- **UI [DERIVED]:** enumerate threads for the selected process (`CreateToolhelp32Snapshot(TH32CS_SNAPTHREAD)`), run WCT per thread, build a tree/list; if `IsCycle`, show “Deadlock detected”; let user check a node process and End process. [MS-ToolhelpSnapshot] [MS-UsingWCT] [MS-TM-Troubleshoot]

### 4.6 Switch to, open file location, copy, properties

- **Switch to [DERIVED]:**
  1. For packaged apps, prefer `IApplicationActivationManager::ActivateApplication(aumid, NULL, AO_NONE, &pid)`; COM object via `CLSID_ApplicationActivationManager`; if the app is long-lived, object can be in-proc, if short-lived use `CLSCTX_LOCAL_SERVER`. [MS-ActivateApplication] [MS-IApplicationActivationManager]
  2. For desktop apps, find the main top-level window: `EnumWindows` (desktop top-level only on Win8+), `GetWindowThreadProcessId` to match PIDs, prefer visible unowned window with a title; cache HWND per `(PID, creation time)` and revalidate. [MS-EnumWindows] [MS-GetWindowThreadProcessId] [MS-IsWindowVisible]
  3. If minimized (`IsIconic`), `ShowWindow(hwnd, SW_RESTORE)`; then `SetForegroundWindow(hwnd)`. [MS-ShowWindow] [MS-SetForegroundWindow]
  4. `SetForegroundWindow` succeeds only if desktop app, no foreground lock/menu, and one of: foreground lock timeout expired, caller is foreground, caller started by foreground, no foreground window, caller received last input, or either process is debugged. It can still be denied; Windows may flash the taskbar button instead. [MS-SetForegroundWindow]
  5. Do **not** use `AttachThreadInput` or synthetic input to bypass foreground restrictions. If denied, show a non-modal “Couldn’t switch — click the taskbar button” notice. [MS-SetForegroundWindow] [DERIVED]
- **Open file location:** `ILCreateFromPathW(path)` → `PIDLIST_ABSOLUTE`; `SHOpenFolderAndSelectItems(pidl, 0, NULL, 0)` opens parent and selects the item; call `CoInitializeEx` first; free with `ILFree`. [MS-ILCreateFromPathW] [MS-SHOpenFolderAndSelectItems] For paths > `MAX_PATH`, use `SHParseDisplayName`/`IShellItem` (not covered by `ILCreateFromPathW`’s `MAX_PATH` limit). [MS-ILCreateFromPathW] [DERIVED]
- **Copy:** `OpenClipboard(hwnd)`, `EmptyClipboard()`, allocate `GlobalAlloc(GMEM_MOVEABLE, bytes)`, fill UTF-16 text, `SetClipboardData(CF_UNICODETEXT, hMem)` (system owns memory), `CloseClipboard()`. Retry `OpenClipboard` on failure; never free memory after successful `SetClipboardData`. [MS-OpenClipboard] [MS-SetClipboardData] Support Ctrl+C and context-menu Copy for selected rows/cells; TSV for multi-cell. [DERIVED]
- **Properties:** `SHELLEXECUTEINFOW` with `fMask = SEE_MASK_INVOKEIDLIST`, `lpVerb = L"properties"`, `lpFile = imagePath`, `nShow = SW_SHOW`, `hwnd = owner`; call `ShellExecuteExW` after COM STA init. `SEE_MASK_INVOKEIDLIST` invokes the item’s shortcut-menu handler and supports PIDLs/non-filesystem items. [MS-ShellExecuteExW] [MS-SHELLEXECUTEINFOW] Multi-monitor positioning caveat applies to “Properties” with an `HWND`. [MS-ShellExecuteExW]

### 4.7 UAC, elevation, UIPI, and the elevated helper

**Threat model**

- The main UI must run **`asInvoker`** (standard user token) so a compromised UI process does not already hold administrator rights; only elevate the specific operations that need it, via a separate helper. [MS-RunningAdmin] [MS-BestPractices]
- UIPI prevents lower-integrity processes from sending window messages to higher-integrity windows; `SendMessage`/`PostMessage` return success but silently drop the message, and blocked posts set `ERROR_ACCESS_DENIED` in the `PostMessage` case. [MS-UIPI] [MS-PostMessageW]
- UIPI also blocks thread hooks, journal hooks, and DLL injection from lower to higher integrity. [MS-UIPI]
- `ChangeWindowMessageFilterEx(hwnd, msg, MSGFLT_ALLOW, ...)` allows a specific message from lower integrity to a specific window; `MSGFLT_DISALLOW` blocks; `MSGFLT_RESET` restores defaults; messages below `WM_USER` always pass; processes at/below `SECURITY_MANDATORY_LOW_RID` cannot change the filter (`ERROR_ACCESS_DENIED`). [MS-ChangeWindowMessageFilterEx]
- **Do not use window messages as the privileged command channel.** A custom `WM_USER+` message to the elevated helper is brittle under UIPI and encourages dangerous allowlisting. Use a named pipe/RPC with authentication. [MS-UIPI] [MS-ChangeWindowMessageFilterEx] [DERIVED]

**Elevated helper design [DERIVED from the cited security docs]**

- **Launch:** user clicks a privileged action → main UI calls `ShellExecuteExW(verb="runas", lpFile=<absolute helper path>, lpParameters=<structured request>, SEE_MASK_NOCLOSEPROCESS)`; UAC consent/credential prompt is shown by the Application Information service. [MS-UAC-Arch] [MS-SHELLEXECUTEINFOW]
- **Prefer one-shot helper** for single actions (e.g., terminate a PID with expected creation time, change a service state, write HKLM StartupApproved): helper validates arguments, performs the single operation, returns a result via exit code or pipe, and exits. This minimizes the lifetime of the elevated attack surface. [MS-RunningAdmin] [DERIVED]
- **If a persistent helper is required** (e.g., continuous per-process network ETW), harden the IPC:
  - Named pipe created with explicit security descriptor (SDDL via `ConvertStringSecurityDescriptorToSecurityDescriptorW`) granting access only to `SYSTEM`, `Administrators`, and the interactive user/logon SID; **never** rely on the default DACL, which grants read access to Everyone/anonymous. [MS-NamedPipeSecurity] [MS-ConvertStringSD]
  - Use `PIPE_REJECT_REMOTE_CLIENTS`, `FILE_FLAG_FIRST_PIPE_INSTANCE`, message mode, bounded instances, and a session-local pipe name; named pipes are remotely accessible when the Server service runs unless denied. [MS-NamedPipes] [MS-CreateNamedPipeW]
  - After connect, call `GetNamedPipeClientProcessId` and verify the client PID’s image path/signature and session; do not trust a PID sent in the message. [MS-GetNamedPipeClientProcessId]
  - If using `ImpersonateNamedPipeClient`, **always check the return value**; on failure no impersonation occurs and requests would run as the privileged server. Call `RevertToSelf` promptly. [MS-ImpersonateNamedPipeClient]
  - Accept only a closed set of operations (no arbitrary executable paths/command lines, no arbitrary registry writes). Re-open target by PID and verify creation time/identity before acting. [MS-ProcessSecurity] [MS-Win32-Process] [DERIVED]
- **UIPI and End task:** a non-elevated UI cannot post `WM_CLOSE` to an elevated window; the helper can perform the graceful close and report back. [MS-PostMessageW] [MS-UIPI] [DERIVED]
- **CreateProcessAsUserW is not needed** for “Run new task as administrator”; use `ShellExecuteExW` `runas`. [MS-CreateProcessAsUserW] [MS-SHELLEXECUTEINFOW]
- **Token/integrity checks:** `OpenProcessToken` + `GetTokenInformation(TokenIntegrityLevel)` returns `TOKEN_MANDATORY_LABEL`; `TokenElevation` reports whether the token is elevated; integrity levels are how UAC/UIPI measure trust. [MS-GetTokenInformation] [MS-TOKEN_INFORMATION_CLASS] [MS-TOKEN_MANDATORY_LABEL] [MS-UAC-How]
- **Do not** enable `SeDebugPrivilege` in the main UI. If the elevated helper needs it, enable only for the narrow operation and disable immediately (or let the one-shot helper exit). [MS-ProcessSecurity] [MS-DebugPrivilege] [DERIVED]
- **Named pipe / helper test cases [DERIVED]:** non-elevated client rejected/accepted per DACL; remote client rejected; different-session user rejected; wrong image path/signature rejected; PID reuse (same PID, different creation time) rejected; malformed message lengths rejected; helper exits on parent exit or idle timeout.

### 4.8 Protected, critical, and PPL processes

- **Protected processes** restrict access even for administrators: prohibited rights include `PROCESS_TERMINATE`, `PROCESS_SET_INFORMATION`, `PROCESS_VM_READ`, `PROCESS_DUP_HANDLE`, `PROCESS_QUERY_INFORMATION`, `PROCESS_CREATE_THREAD`, etc.; `PROCESS_QUERY_LIMITED_INFORMATION` exists to permit limited queries. [MS-ProcessSecurity]
- **PPL (Protected Process Light):** Windows 8.1+ extends protected-process infrastructure to anti-malware and system components; non-protected processes—even administrators—cannot inject, write, stop, or reconfigure protected services; only the protected service itself can reconfigure/unregister. [MS-ProtectingAntiMalware]
- **Query protection level:** `GetProcessInformation(hProcess, ProcessProtectionLevelInfo, &PROCESS_PROTECTION_LEVEL_INFORMATION, sizeof(...))`; documented values include `PROTECTION_LEVEL_NONE`, `PROTECTION_LEVEL_PPL_APP` (third-party app using process protection), and several “for internal use only” levels. [MS-GetProcessInformation] [MS-ProcessProtectionInfo]
- **Critical processes:** `IsProcessCritical` (Windows 8.1+; `PROCESS_QUERY_LIMITED_INFORMATION`). [MS-IsProcessCritical] `NtQueryInformationProcess(ProcessBreakOnTermination=29)` is the legacy way; Microsoft says use `IsProcessCritical` from 8.1 onward. [MS-NtQueryInformationProcess]
- **UI policy [DERIVED]:** if `OpenProcess` fails with `ERROR_ACCESS_DENIED` or protection level is non-none, disable End task/Restart/Priority/Affinity/EcoQoS/dump/wait-chain as appropriate; show “Protected process” / “Access denied — run as administrator” with the specific reason. Never attempt to terminate a critical process.

---

## 5. UI stack: Win32 + Direct2D/DirectWrite + DWM

### 5.1 Rendering and threading architecture

**Recommended architecture [DERIVED from the API properties below]**

- **UI thread:** owns the top-level `HWND`, message loop, input/focus, accessibility providers, menus, and Direct2D/DirectWrite rendering. COM is initialized as STA for Shell/WinRT/UIA interactions. [MS-ShellExecuteExW] [MS-D2DCreateFactory] [MS-UIA-ServerSide]
- **Collector thread(s):** own the snapshot loop, PDH queries, ETW consumer, WMI calls, and history persistence; never block the UI thread on `ProcessTrace`, WMI, or dump I/O. Send immutable snapshots to UI via a bounded channel; coalesce/drop stale frames. [MS-ETW-ProcessTrace] [MS-PdhCollectQueryData] [DERIVED]
- **Render cadence:** render when data changes or on input; optional smooth graph animation only when system animations are enabled. Keep a 60-sample/60-second ring per graph, matching the 1 Hz Task Manager-style sample cadence. [DERIVED]
- **Direct2D device loss:** handle `D2DERR_RECREATE_TARGET` by discarding device-dependent resources and recreating them; handle `WM_SIZE`, `WM_DPICHANGED`, and `WM_DISPLAYCHANGE`. [MS-D2DOverview] [MS-D2DSetDpi] [DERIVED]
- **No per-row HWNDs:** a D2D-drawn virtualized table is required for thousands of rows; expose it to UIA through a server-side provider (§5.6). Use native `EDIT`/`BUTTON` or a small native dialog for text entry/IME where practical, because standard controls carry built-in UIA and input behavior. [MS-UIA-ProvidersOverview] [MS-BestPractices] [DERIVED]

### 5.2 Direct2D, DirectWrite, WIC

- **Direct2D** is a hardware-accelerated, immediate-mode 2-D API for geometry, bitmaps, and text; it interoperates with GDI, GDI+, Direct3D, and WIC, and falls back to software if the GPU lacks required features. [MS-D2DOverview] [MS-D2DText]
- **Factory:** `D2D1CreateFactory(D2D1_FACTORY_TYPE_SINGLE_THREADED, __uuidof(ID2D1Factory), NULL, &factory)`; resources created from one factory are generally used with that factory’s other resources. [MS-D2DCreateFactory]
- **Render target:** `ID2D1HwndRenderTarget` (via `ID2D1Factory::CreateHwndRenderTarget`) is the simple path; for D3D/DXGI swapchain integration or effects use a Direct2D 1.1 device context. [MS-D2DOverview] [MS-D2DText] [DERIVED]
- **Text:** Direct2D render targets provide `DrawText`, `DrawTextLayout`, and `DrawGlyphRun` for DirectWrite resources. [MS-D2DText]
- **WIC:** use `IWICImagingFactory` to decode PNG/JPEG/etc., then `ID2D1RenderTarget::CreateBitmapFromWicBitmap`; WIC is the documented imaging companion to Direct2D. [MS-D2DOverview] [DERIVED]
- **DirectWrite:** `DWriteCreateFactory(DWRITE_FACTORY_TYPE_SHARED, __uuidof(IDWriteFactory), ...)`; shared factory shares cached font state across components and is recommended in most cases. [MS-DWriteCreateFactory]
  - `IDWriteTextFormat` = one font/size/weight/style for a whole string; `IDWriteTextLayout` = text + per-range formatting and hit-testing/metrics. [MS-DWritePortal]
  - DirectWrite supports high-quality sub-pixel ClearType text, hardware acceleration when used with Direct2D, multi-format text, OpenType features, and GDI-compatible layout. [MS-DWritePortal]
  - **Font fallback:** use `IDWriteFactory2::GetSystemFontFallback` and `IDWriteTextLayout2::SetFontFallback`/`IDWriteTextFormat1::SetFontFallback`; if none is set, DirectWrite uses the default system fallback list. [MS-DWriteSystemFallback] [MS-DWriteFallbackLayout]
  - **Variable fonts:** `IDWriteFontFace5` exposes axis values and underlying `IDWriteFontResource`; create a specific instance with `IDWriteFontResource::CreateFontFace` and explicit `DWRITE_FONT_AXIS_VALUE` entries. [MS-DWriteFontFace5] [MS-DWriteFontResource] [MS-DWriteFontSelection]
- **DPI in D2D:** call `ID2D1RenderTarget::SetDpi(dpiX, dpiY)` whenever the window DPI changes; if both are 0, factory system DPI is used; default is system DPI for `ID2D1HwndRenderTarget` and 96 for other targets. [MS-D2DSetDpi] Layout in DIPs (1/96 inch) and pass `GetDpiForWindow(hwnd)`. [MS-D2DSetDpi] [MS-DPI-HighDPI] [DERIVED]

### 5.3 Typography and Fluent 2 tokens

- **Segoe UI Variable** is the Windows 11 system font; it is a variable font with `wght` axis 100–700 and automatic `opsz` axis 8–36 pt. [MS-Typography]
- Weights: Light 300, Semilight 350, Regular 400, Semibold 600, Bold 700. [MS-Typography]
- Windows 11 font list includes named optical families **Segoe UI Variable Display**, **Segoe UI Variable Text**, and **Segoe UI Variable Small**, all in `SegUIVar.ttf`. [MS-Win11Fonts]
- Type ramp (effective pixels): Caption 12/16, Body 14/20, Body Strong 14/20 Semibold, Body Large 18/24, Subtitle 20/28 Semibold, Title 28/36 Semibold, Title Large 40/52 Semibold, Display 68/92 Semibold. [MS-Typography]
- Windows 11 typography best practices: Regular for most text, Semibold for titles; minimum 14 px Semibold and 12 px Regular; sentence case for all UI text; ellipses/clipping for overflow; left align by default. [MS-Typography]
- Segoe UI Variable covers Latin, Greek, and Cyrillic; use fallback fonts for other scripts (e.g., Segoe UI for Arabic/Armenian/Georgian/Hebrew, Microsoft YaHei UI for Simplified Chinese, Malgun Gothic for Korean, Yu Gothic UI for Japanese, Nirmala UI for South Asian scripts). Process names, window titles, and user names can be in any script, so **font fallback is mandatory**. [MS-Typography]
- **Fluent 2 tokens:** two layers — global tokens (raw values: color, typography, radius, stroke, animation) and alias tokens (semantic meaning). Tokens are built for light, dark, high-contrast, and brand theming. [MS-FluentTokens]
- Fluent color aliases include `colorNeutralBackground1…6`, `colorNeutralForeground1…4`, `colorBrandForegroundLink`, etc., with distinct light/dark global values. [MS-FluentColor]
- Corner radii: None 0, Small 2 px, Medium 4 px (buttons/dropdowns), Large 8 px, X-Large 12 px; stroke thickness: Thin 1 px, Thick 2 px, Thicker 3 px, Thickest 4 px (web values). [MS-FluentShapes]
- **[DERIVED]** Implement tokens as a Rust theme struct resolved at startup and on theme/contrast change; never hard-code hex values in widgets. In high-contrast mode, replace token colors with `GetSysColor` pairs. [MS-HighContrast] [MS-FluentTokens]

### 5.4 DWM title bar, dark mode, backdrop, corners

- **Dark title bar:** `BOOL dark = TRUE; DwmSetWindowAttribute(hwnd, DWMWA_USE_IMMERSIVE_DARK_MODE, &dark, sizeof(dark));`. Windows gives Win32 windows a light title bar by default for compatibility; setting the attribute to `TRUE` makes the frame dark when the system is in dark mode; set `FALSE` for light mode. Supported Windows 11 build 22000+. [MS-DarkLight] [MS-DWMEnum]
- **Attribute 20 vs 19 vs 38:**
  - `DWMWA_USE_IMMERSIVE_DARK_MODE = 20` is the documented value. [MS-DWMEnum]
  - Value `19` is **not** in the current official enum; do not use it. [MS-DWMEnum]
  - `DWMWA_SYSTEMBACKDROP_TYPE = 38` selects a DWM-drawn backdrop material (`DWMSBT_AUTO`, `DWMSBT_NONE`, `DWMSBT_MAINWINDOW` = Mica for long-lived windows, `DWMSBT_TRANSIENTWINDOW` = Desktop Acrylic, `DWMSBT_TABBEDWINDOW` = Mica Alt), supported Windows 11 build 22621+. [MS-DWMEnum] [MS-DWMSystemBackdrop]
  - `DWMWA_WINDOW_CORNER_PREFERENCE = 33` sets rounded-corner preference (`DWMWCP_DEFAULT/DONOTROUND/ROUND/ROUNDSMALL`), supported build 22000+. [MS-DWMEnum] [MS-DWMCorner]
- **Backdrop caveat:** `DWMSBT_AUTO` applies backdrop material only just behind the default title bar; for backdrop behind the entire window choose a specific value such as `DWMSBT_MAINWINDOW`. [MS-DWMSystemBackdrop] **[DERIVED]** Set backdrop on the top-level window, keep content surfaces opaque or semi-opaque per Fluent layering, and fall back to a solid theme color if `DwmSetWindowAttribute` fails or the build is older.
- **Theme detection (official Win32 guidance):** use WinRT `Windows.UI.ViewManagement.UISettings`, `GetColorValue(UIColorType::Foreground)`, classify brightness (`((5*G + 2*R + B) > 8*128)` = light foreground → dark mode), and subscribe to `ColorValuesChanged` to update live. [MS-DarkLight]
  - `UISettings` is an OS WinRT API available without Windows App SDK; callable through `windows-rs` WinRT support. [MS-DarkLight] [MS-RustForWindows] [DERIVED]
  - Registry values `HKCU\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize\AppsUseLightTheme` and `SystemUsesLightTheme` are commonly used, but Microsoft’s own WinAppSDK issue describes them as undocumented and notes they may be absent until the user changes the setting. Use them only as a cache/fallback, not the sole contract. [MS-ThemeRegistry-Issue] **[COMMUNITY-OBSERVED / UNDOCUMENTED]**
  - Also handle `WM_SETTINGCHANGE` / `WM_THEMECHANGED` and re-query; high contrast overrides light/dark choices. [MS-HighContrast] [MS-HighContrastThemes] [DERIVED]
- **Apply to every top-level window** (main window, dialogs, owned popups), and re-apply after recreation. [MS-DarkLight] [DERIVED]

### 5.5 WinUI 3 comparison (not used, by constraint)

| Dimension | WinUI 3 | Win32 + D2D/DWrite (chosen) |
|---|---|---|
| Microsoft position | Recommended native UI framework for new general-purpose Windows desktop apps; part of Windows App SDK. [MS-WinUI3] [MS-DevFAQ] | Supported platform-native path; WinUI docs note it can be used alongside Win32 APIs. [MS-DevFAQ] |
| Runtime / deployment | Requires Windows App SDK runtime: framework-dependent apps need the Framework package and (packaged) Deployment API; unpackaged framework-dependent apps must initialize the bootstrapper or use self-contained deployment. [MS-WinAppSDK-Deploy] [MS-DevFAQ] | No Windows App SDK runtime; uses in-box Windows components (Direct2D, DirectWrite, DWM, UIAutomationCore, Shell, SCM). [MS-D2DOverview] [MS-UIA-ProvidersOverview] |
| OS floor | Windows 10 1809+ (WinUI 3); individual APIs can require newer OS. [MS-DevFAQ] | Target is Windows 11 22H2+; in-box APIs used here are present on 22H2. [MS-DWMEnum] [MS-DPI-Context] |
| Built-in UI | Fluent controls/styles, automatic light/dark theming, high-DPI, accessibility. [MS-WinUI3] [MS-BestPractices] | We implement controls, focus, UIA providers, theming, DPI, text editing, menus. [MS-UIA-ProvidersOverview] [MS-DPI-HighDPI] [DERIVED] |
| Custom rendering | XAML composition; custom drawing via interop. [MS-WinUI3] | Direct2D/DirectWrite gives immediate-mode control over dense virtualized tables, graphs, and 1 Hz redraws; D2D is hardware-accelerated with software fallback. [MS-D2DOverview] [MS-D2DText] |
| Constraint fit | Disallowed by “no Windows App SDK / standalone” constraint. [MS-DevFAQ] | Fits native Win32 + `windows-rs` + standalone constraint. [DERIVED] |

**Trade-off [DERIVED]:** choosing Win32 + D2D means we own the accessibility tree, focus order, IME handling, high-contrast rendering, and DPI invalidation. Budget explicit engineering for a UIA provider layer and keyboard model; do not ship a D2D canvas with only an `HWND` and no UIA tree.

### 5.6 UI Automation (UIA) accessibility

- **Standard Win32 controls** already have providers and are exposed to UIA automatically; custom controls require **server-side providers**. [MS-UIA-ProvidersOverview]
- **Minimum provider:** every provider element implements `IRawElementProviderSimple`; complex controls implement `IRawElementProviderFragment` for each element and `IRawElementProviderFragmentRoot` for the fragment root. [MS-UIA-ServerSide]
- **Hosting:** in `WM_GETOBJECT` with `lParam == UiaRootObjectId`, return the provider via `UiaReturnRawElementProvider(hwnd, wParam, lParam, pRootProvider)` and pass `wParam`/`lParam` through unfiltered; return its result from the window procedure. [MS-UIA-ReturnRaw] [MS-UIA-ServerSide]
- **Control patterns:** implement appropriate pattern providers (e.g., `IInvokeProvider`, `ISelectionProvider`/`ISelectionItemProvider`, `IExpandCollapseProvider`, `IValueProvider`, `IScrollProvider`, `IGridProvider`/`ITableProvider`, `IRangeValueProvider`) and return them from `IRawElementProviderSimple::GetPatternProvider`; follow the required tree/properties/patterns/events per UIA control type. [MS-UIA-ServerSide] [MS-UIA-ControlTypes]
- **Properties:** `GetPropertyValue` supplies names, control type, help text, states, values, etc.; window-hosted roots get some defaults from the host window provider, but fragment children must provide their own runtime IDs and navigation. [MS-UIA-ServerSide]
- **Navigation:** `IRawElementProviderFragment::Navigate` returns parent/sibling/child providers for each direction; fragment roots handle first/last child; child elements return `NULL` from `HostRawElementProvider`. [MS-UIA-ServerSide]
- **Events:** raise via `UiaRaiseAutomationEvent` (e.g., Invoked), `UiaRaiseAutomationPropertyChangedEvent`, `UiaRaiseStructureChangedEvent` (rows added/removed/reordered); `UiaRaiseNotificationEvent` announces status/progress messages without moving focus. [MS-UIA-ServerSide] [MS-UIA-Notification]
- **Performance:** check `UiaClientsAreListening` or implement `IRawElementProviderAdviseEvents` to avoid raising events when no AT client is listening. [MS-UIA-ServerSide]
- **Teardown:** call `UiaDisconnectProvider` for destroyed controls and `UiaDisconnectAllProviders` before shutdown. [MS-UIA-ServerSide]
- **For native child controls in a custom fragment:** return `UiaHostProviderFromHwnd(childHwnd)` from `HostRawElementProvider`, and/or implement `IRawElementProviderHwndOverride::GetOverrideProviderForHwnd` on the fragment root to reposition window-based children logically. [MS-UIA-ServerSide]
- **Task Manager mapping [DERIVED]:** expose tabs/nav as Tab/TabItem, process table as DataGrid/Table with Header/DataItem children, rows with GridItem/DataItem, columns with HeaderItem, buttons with Button/Invoke, toggle (EcoQoS) with Toggle, graphs with Image + HelpText/Value summary, status bar as StatusBar with live text via Notification events. [MS-UIA-ControlTypes] [MS-UIA-Notification]

### 5.7 Keyboard navigation and focus

- **Tab stops:** only interactive elements should be tab stops; order must be logical and predictable; initial focus should land on the most logical element. [MS-KeyboardInteractions] [MS-FocusNavigation]
- **Composite controls:** provide arrow-key navigation within tables/lists/tree; Space/Enter activate; Tab moves between major regions. [MS-KeyboardInteractions] [MS-AccessibilityChecklist]
- **Focus visual:** show a clearly visible focus indicator whenever an element receives keyboard/gamepad focus; Fluent high-visibility focus visuals use a **2 px primary border** outside a **1 px secondary border**. [MS-KeyboardInteractions] [MS-FocusVisuals]
- **Shortcuts/access keys:** provide keyboard shortcuts and access keys for key actions (e.g., Ctrl+F search, F5 refresh, Delete End task, Alt+Enter Properties, Ctrl+C Copy, context-menu key/Shift+F10, F6 pane cycling, Esc close menu/dialog). [MS-KeyboardInteractions] [MS-AccessibilityChecklist] [DERIVED]
- **No keyboard traps:** Esc closes menus/dialogs and returns focus to the invoking control; after ending/removing a row, move focus to the next/previous row, not nowhere. [MS-WCAG22] [DERIVED]
- **Context menus:** keyboard-invokable, arrow-navigable, with mnemonics; return focus on dismiss. [MS-KeyboardInteractions] [DERIVED]
- **Dialog navigation:** native Win32 dialogs get tab/arrow handling via `IsDialogMessageW`; custom D2D dialogs must implement equivalent traversal. [MS-DPI-HighDPI] [DERIVED]

### 5.8 DPI, high contrast, reduced motion

**DPI**

- Declare **PerMonitorV2** in the manifest: `<dpiAware>True/PM</dpiAware>` plus `<dpiAwareness>PerMonitorV2, PerMonitor</dpiAwareness>`; or call `SetProcessDpiAwarenessContext(DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2)` **before any HWND/UI is created**. [MS-DPI-Manifests] [MS-DPI-SetProcess] [MS-DPI-Context]
- PMv2 is available Windows 10 1703+; it gives top-level and child DPI notifications, no bitmap scaling, automatic non-client scaling, automatic Win32 dialog scaling, and DPI-aware common-control theme bitmaps. [MS-DPI-Context] [MS-DPI-HighDPI]
- Handle `WM_DPICHANGED`; use the **suggested rectangle** from the message to resize/reposition the window, avoiding cursor drift and recursive DPI-change loops. [MS-DPI-HighDPI]
- Replace non-DPI-aware calls with `GetDpiForWindow`, `SystemParametersInfoForDpi`, `GetSystemMetricsForDpi`, `AdjustWindowRectExForDpi`; re-evaluate cached font sizes and re-rasterize/scale bitmaps on DPI change. [MS-DPI-HighDPI]
- Set Direct2D render-target DPI (`SetDpi(GetDpiForWindow(hwnd), ...)`) and layout in DIPs. [MS-D2DSetDpi]
- **Testing:** move windows across monitors of different DPI, launch on each monitor, change scale while running, change primary display and sign out/in. [MS-DPI-HighDPI]

**High contrast / contrast themes**

- Detect with `SystemParametersInfoW(SPI_GETHIGHCONTRAST, sizeof(HIGHCONTRASTW), &hc, 0)` and test `hc.dwFlags & HCF_HIGHCONTRASTON`; this is the documented supported check. [MS-HighContrast] [MS-HighContrastStruct]
- When high contrast is on: map all colors to one foreground/background pair using `GetSysColor(COLOR_WINDOWTEXT/COLOR_WINDOW)` or `COLOR_BTNTEXT/COLOR_BTNFACE`; omit background bitmaps behind text; draw multi-color images in foreground/background colors. [MS-HighContrast]
- Re-check on `WM_SYSCOLORCHANGE` and initialization. [MS-HighContrast] [MS-HighContrastLegacy]
- Windows 11 contrast themes include **Aquatic, Desert, Dusk, Night sky** plus user-editable colors; contrast themes are distinct from light/dark and take precedence. [MS-HighContrastThemes]
- **[DERIVED]** Build a high-contrast theme variant that uses system colors for every surface, text, border, selection, focus ring, and graph series; use patterns/labels in addition to color (WCAG 1.4.1). [MS-HighContrast] [MS-WCAG22]

**Reduced motion**

- Query `SystemParametersInfoW(SPI_GETCLIENTAREAANIMATION, 0, &enabled, 0)`; `TRUE` means animations enabled, `FALSE` means disabled. [MS-ClientAreaAnimation] [MS-SystemParametersInfo]
- Alternatively/complementarily use WinRT `UISettings.AnimationsEnabled` and `AnimationsEnabledChanged`; WinUI composition guidance says apps should respond to this setting. [MS-UISettings-Animations] [MS-CompositionTailoring]
- Re-query on `WM_SETTINGCHANGE`; when disabled, skip non-essential transitions/animations (or keep only instant state changes); the graphs still update because that is data display, not decorative motion. [MS-ClientAreaAnimation] [DERIVED]
- WCAG 2.3.3 (AAA) requires interaction-triggered motion animation to be disableable unless essential; honoring the OS setting is the desktop equivalent. [MS-WCAG22] [DERIVED]

---

## 6. Standards, accessibility, security, and coding practice

### 6.1 WCAG 2.2 AA for a desktop app

WCAG 2.2 is a W3C Recommendation (12 December 2024) with A, AA, and AAA conformance levels; its success criteria are written as testable, technology-agnostic statements, although the document is framed for web content. [MS-WCAG22] Applying WCAG 2.2 AA to a native desktop app is a **product/policy decision [DERIVED]**; the mapping below is the recommended interpretation for this rewrite.

| WCAG 2.2 criterion | Level | Concrete requirement for this app | Verification |
|---|---|---|---|
| **1.1.1 Non-text Content** | A | Every icon-only button, graph, status indicator, and chart gets a programmatic name/description through UIA; decorative images are marked decorative. [MS-WCAG22] [MS-UIA-ServerSide] | Inspect/Accessibility Insights live inspect; Narrator. [MS-AccessibilityChecklist] |
| **1.3.1 Info and Relationships** | A | Process table exposes table/row/column-header relationships and sort state; navigation groups and dialogs have proper roles. [MS-WCAG22] [MS-UIA-ControlTypes] | Inspect UIA tree; Narrator table navigation. |
| **1.3.2 Meaningful Sequence** | A | Programmatic/focus order matches visual order (left-to-right, top-to-bottom) and remains coherent when window is resized. [MS-WCAG22] [MS-FocusNavigation] | Keyboard-only walkthrough. |
| **1.4.1 Use of Color** | A | Do not encode CPU/memory heat, selection, “elevated”, or status by color alone; add numeric text, icons, patterns, or labels. [MS-WCAG22] [MS-AccessibilityChecklist] | Grayscale/high-contrast review. |
| **1.4.3 Contrast (Minimum)** | AA | Normal text ≥ 4.5:1; large text ≥ 3:1 against its background. [MS-WCAG22] [MS-AccessibleText] | Contrast analyzer on default light/dark themes. [MS-AccessibilityChecklist] |
| **1.4.4 Resize Text** | AA | Text/display scaling up to 200% without loss of content or functionality. [MS-WCAG22] | Test at 200% text scaling. [MS-BestPractices] |
| **1.4.10 Reflow** | AA | Web criterion (320 CSS px equivalent, no two-dimensional scrolling except essential cases); desktop analog: usable at narrow window widths with vertical scrolling/panning and no clipped controls. [MS-WCAG22] | Resize to minimum width; verify all controls reachable. [DERIVED] |
| **1.4.11 Non-text Contrast** | AA | Focus rings, selection outlines, graph lines/bars, input borders, and meaningful icons have ≥ 3:1 contrast against adjacent colors. [MS-WCAG22] | Contrast analyzer; high-contrast test. |
| **1.4.13 Content on Hover or Focus** | AA | Tooltips/popovers are dismissible (Esc), hoverable, and persistent until dismissed. [MS-WCAG22] | Hover/focus/Esc test. |
| **2.1.1 Keyboard** | A | Every action (navigation, selection, sorting, column chooser, context menu, dialogs, copy) is operable by keyboard. [MS-WCAG22] [MS-KeyboardInteractions] | Keyboard-only walkthrough. |
| **2.1.2 No Keyboard Trap** | A | Focus can always leave a component using standard keys (Tab/Shift+Tab/Esc); no custom trap. [MS-WCAG22] | Keyboard-only walkthrough. |
| **2.1.4 Character Key Shortcuts** | A | Single-character shortcuts (if any) can be turned off, remapped, or are active only on focus. [MS-WCAG22] | Shortcut settings test. [DERIVED] |
| **2.2.2 Pause, Stop, Hide** | A | Auto-updating content that starts automatically and runs >5 s alongside other content must be pausable/stoppable/hideable; provide “Pause updates” (F5 resumes) while keeping live data as the default. [MS-WCAG22] | Pause/resume test. [DERIVED] |
| **2.3.1 Three Flashes or Below Threshold** | A | No content flashes more than three times per second. [MS-WCAG22] | Visual review of graphs/status animations. |
| **2.4.3 Focus Order** | A | Tab/arrow order follows logical workflow; restoring focus after dialogs/row removal is predictable. [MS-WCAG22] [MS-KeyboardInteractions] | Keyboard-only walkthrough. |
| **2.4.7 Focus Visible** | AA | Keyboard focus is always visible (Fluent 2 px primary + 1 px secondary border). [MS-WCAG22] [MS-FocusVisuals] | Screenshot/review in light/dark/high contrast. |
| **2.4.11 Focus Not Obscured (Minimum)** | AA (new in 2.2) | When a component receives keyboard focus, it is not **entirely** hidden by author-created content; sticky headers/footers or flyouts must not cover the focused row. [MS-WCAG22] | Scroll focused row to visible; test sticky headers/flyouts. |
| **2.5.7 Dragging Movements** | AA (new in 2.2) | Any drag operation (column reorder, splitter, row drag) has a single-pointer non-drag alternative (menu, keyboard, spin buttons). [MS-WCAG22] | Test each drag feature without dragging. |
| **2.5.8 Target Size (Minimum)** | AA (new in 2.2) | Pointer targets are at least 24×24 CSS px, or meet the spacing/equivalence/inline/essential exceptions. [MS-WCAG22] | Measure buttons, checkboxes, graph hit targets, tree expanders. |
| **3.2.1 On Focus / 3.2.2 On Input** | A | Focus alone or changing a field/selection must not unexpectedly end a task, sign off, or open a modal; destructive actions require explicit activation. [MS-WCAG22] | Interaction review. |
| **3.2.4 Consistent Identification** | AA | Same icons/labels/actions are identified consistently across tabs and dialogs. [MS-WCAG22] | Design review. |
| **3.2.6 Consistent Help** | A (new in 2.2) | If help mechanisms (help button, shortcuts help, about/support) are repeated, they appear in the same relative order. [MS-WCAG22] | Design review. |
| **3.3.1 Error Identification / 3.3.3 Error Suggestion** | A / AA | Access denied, protected process, failed launch, invalid command line, and service errors are explained in text with a suggested next step. [MS-WCAG22] | Error-state review. |
| **3.3.4 Error Prevention (Legal, Financial, Data)** | AA | Destructive actions (End task, Sign off, Restart, Delete history) require confirmation or reversal; confirmation names the target and consequence, not a generic “Are you sure?”. [MS-WCAG22] [MS-BestPractices] | Destructive-action review. |
| **3.3.7 Redundant Entry** | A (new in 2.2) | Information already entered in the same process is auto-populated or selectable (e.g., remember last Run new task command within the session). [MS-WCAG22] | Run-task workflow review. |
| **4.1.2 Name, Role, Value** | A | Custom D2D controls expose name, role, state, and value through UIA and raise change notifications. [MS-WCAG22] [MS-UIA-ServerSide] | Inspect; Accessibility Insights automated checks. |
| **4.1.3 Status Messages** | AA | Status changes (“Task ended”, “Access denied”, “Dump saved”) are announced without moving focus, via UIA notification events or an accessible status bar. [MS-WCAG22] [MS-UIA-Notification] | Narrator test. |

- WCAG 2.2 removes **4.1.1 Parsing**; it is no longer a conformance requirement. [MS-WCAG22]
- Microsoft’s accessibility checklist additionally requires accessible names/descriptions, keyboard access, readable text size, 4.5:1 text contrast, high-contrast testing, no color-only meaning, and testing with Inspect/Accessibility Insights/Narrator. [MS-AccessibilityChecklist] [MS-BestPractices]
- **Testing tools:** Inspect (UIA tree), Accessibility Checker/AccChecker, Accessibility Insights for Windows (Live Inspect, event monitoring, automated checks), Narrator, and high-contrast/200% scale passes. [MS-AccessibilityChecklist] [MS-BestPractices]

### 6.2 Microsoft accessibility and UI Automation

- Win32 standard controls come with UIA providers; custom controls must implement server-side providers and control patterns. [MS-UIA-ProvidersOverview]
- The UIA provider layer is in-box (`UIAutomationCore.dll` / `uiautomationcoreapi.h`), so **no Windows App SDK is needed** for accessibility. [MS-UIA-ReturnRaw] [MS-UIA-Notification]
- The provider must expose a coherent fragment tree, not just the top-level `HWND`; this is the main accessibility cost of the D2D-rendered UI. [MS-UIA-ServerSide] [MS-UIA-ProvidersOverview]
- Build accessible names from visible labels; use `AutomationId`/`HelpText` for non-visible context; do not put dynamic metrics in the name if they change every second without a corresponding value/event pattern (prefer a `Value` pattern or status summary). [MS-UIA-ServerSide] [DERIVED]

### 6.3 Security best practices

- Follow the **Microsoft Security Development Lifecycle (SDL)**: establish security standards, use proven security features/languages/frameworks, threat-model the design, define cryptography standards, secure the supply chain, secure the engineering environment, perform security testing, ensure operational platform security, monitor/respond, and train. [MS-SDL-Practices]
- SDL core phases are requirements, design, implementation, verification, and release; threat modeling with data-flow diagrams is a design-phase activity, and manual code review by a separate reviewer is required before release branches. [MS-SDL-Assurance]
- Microsoft’s app best practices: do not require admin to install or run; separate privileged features into their own processes; use memory-safe languages such as Rust for risky code paths; use compiler/toolset mitigations; use standard crypto libraries; digitally sign all EXE/DLL/installer components; keep dependencies current. [MS-BestPractices]
- Desktop certification requirements include least privilege, strong ACLs on executables/directories/registry keys, and a manifest that declares execution level. [MS-WindowsCert]
- **Concrete security requirements for this app [DERIVED from the cited docs]:**

| Area | Requirement | Source |
|---|---|---|
| Elevation | Main UI manifest `asInvoker`; helper elevated only via `ShellExecuteExW("runas")`; no auto-elevation at startup. | [MS-RunningAdmin] [MS-SHELLEXECUTEINFOW] |
| Privileges | Never request `PROCESS_ALL_ACCESS`; enable `SeDebugPrivilege` only inside the one-shot elevated helper and only for the operation. | [MS-ProcessSecurity] [MS-DebugPrivilege] |
| Native calls | Dynamically load `NtQuerySystemInformation`/`NtQueryInformationProcess` via `LoadLibraryW`/`GetProcAddress`; do not statically import ntdll internals. | [MS-NtQSI] [MS-NtQueryInformationProcess] |
| Snapshot parsing | Bounds-check `NextEntryOffset` and all variable-length fields; cap buffer sizes; handle process exit/PID reuse via held handles and creation time. | [MS-NtQSI] [MS-Win32-Process] [DERIVED] |
| IPC | Named pipe with explicit DACL, `PIPE_REJECT_REMOTE_CLIENTS`, `FILE_FLAG_FIRST_PIPE_INSTANCE`, client PID/path verification, closed operation allowlist. | [MS-NamedPipeSecurity] [MS-CreateNamedPipeW] [MS-GetNamedPipeClientProcessId] |
| UIPI | Never use window messages for privileged commands; allowlist only specific messages if unavoidable; check `PostMessage` errors. | [MS-UIPI] [MS-ChangeWindowMessageFilterEx] [MS-PostMessageW] |
| DLL loading | Call `SetDefaultDllDirectories(LOAD_LIBRARY_SEARCH_DEFAULT_DIRS)` early; load optional DLLs by absolute path; avoid current-directory/PATH search. | [MS-DynamicLinkLibrarySecurity] [MS-SetDefaultDllDirectories] [MS-LoadLibraryExW] |
| Command launching | Prefer explicit `lpApplicationName`; quote/validate arguments; never pass raw user text as helper arguments. | [MS-CreateProcessW] [MS-DynamicLinkLibrarySecurity] [DERIVED] |
| Data | Do not parse `SRUDB.dat`; do not persist command lines (may contain secrets); store history in per-user app data with current-user ACLs. | [MS-Powercfg] [DERIVED] |
| Code signing | Sign EXE, helper EXE, and any DLLs; maintain signature verification in helper IPC checks. | [MS-BestPractices] |
| Supply chain | Pin/audit crates, keep `windows` and dependencies current, generate SBOM/vulnerability scan in CI. | [MS-BestPractices] [MS-SDL-Practices] |

### 6.4 Rust and `windows-rs` coding standards

- Rust for Windows exposes the Windows API through the **`windows` crate**, generated from `win32metadata`; the Rust API docs are at `microsoft.github.io/windows-docs-rs`, and Cargo manages dependencies. [MS-RustForWindows]
- `windows-rs` guidance: prefer focused crates when they cover the need; use `windows` for broad pre-generated APIs or `windows-bindgen` for project-specific bindings; APIs are behind feature flags; **feature availability does not guarantee availability on the running OS**; read the generated Rust signature rather than translating C by hand (out params may become return values, pointer/count pairs slices, HRESULTs `Result`). [MS-windows-rs-Readme]
- Follow the **Rust Style Guide** (rustfmt/default style) and **Rust API Guidelines** (naming, common traits, meaningful errors, argument validation, docs/examples). [RUST-StyleGuide] [RUST-APIGuidelines]
- **Project conventions [DERIVED]:**
  - Keep `unsafe` and raw FFI in a small `platform` layer; expose safe, typed domain APIs to UI/model code. Every `unsafe` block documents its safety invariant; no panics across FFI callbacks; no `unwrap()` on OS/API results.
  - Wrap `HANDLE`, `SC_HANDLE`, `PDH_HQUERY`, `PDH_HCOUNTER`, `HWCT`, `PROCESSENTRY32W`-style buffers, and COM interfaces in RAII types (`Drop` closes/frees); never double-close or leak on early return. [MS-ProcessSecurity] [MS-ETW-StartTraceW] [MS-PDH-CreateQuery] [MS-OpenThreadWaitChainSession]
  - Centralize OS build/feature detection in one `os` module (`RtlGetVersion` or `VerifyVersionInfo`; prefer capability probing, e.g. try EX2, check DWM attr return, DXCore NPU enumeration). [MS-PMC-EX2] [MS-DWMEnum] [MS-DXCore-Enum] [DERIVED]
  - Use explicit error enums carrying Win32 error code/NTSTATUS/HRESULT plus context; check `GetLastError` immediately after failure; `PDH_STATUS` values are not Win32 errors. [MS-PdhAddEnglishCounterW] [DERIVED]
  - COM: STA on UI thread (`CoInitializeEx(COINIT_APARTMENTTHREADED | COINIT_DISABLE_OLE1DDE)`); initialize security only in helper/worker as required; do not call Shell/COM STA objects from worker threads. [MS-ShellExecuteExW] [DERIVED]
  - Direct2D: single-threaded factory used on the UI thread; worker threads never touch D2D/DWrite objects. [MS-D2DCreateFactory] [DERIVED]
  - Logging: no secrets, no command lines by default; ETW/TraceLogging or rolling file logs with user consent. [MS-BestPractices] [DERIVED]
  - Tests (to be run later on a Windows test host, not in this research task): table-driven unit tests for parsers/calculators, fake platform traits for UI/model, real-host smoke tests for actions and accessibility.

---

## 7. Parity gaps, risks, and safe fallbacks

### 7.1 What cannot be matched exactly through documented public APIs

| # | Feature / area | Why exact parity is hard | Safe fallback | Risk |
|---|---|---|---|---|
| 1 | **Exact Task Manager internals** | Task Manager is documented as using “different data sources in Windows and private APIs”; some columns/grouping are not reproducible. [MS-TM-Troubleshoot] | Ship documented metrics; label estimates; keep a “Details” raw view. | Medium |
| 2 | **Legacy CPU Utility / old Processes-tab formula** | Current Task Manager uses standard metrics; legacy value is an optional column, but its formula is undocumented. [MS-TM-CPU-KB] [MS-TM-Troubleshoot] | Implement only the current standard formula; optionally add an “estimated legacy” column only if reverse-engineered and clearly labeled. [DERIVED] | Low |
| 3 | **`SYSTEM_PROCESS_INFORMATION` hidden fields** | Public `winternl.h` layout reserves time/I/O/cycle fields; native layout is internal and can change. [MS-NtQSI] | Use NtQSI for snapshot/name/IDs; use documented per-process APIs for times, memory, I/O. [DERIVED] | Medium |
| 4 | **Per-process disk-only bytes** | `GetProcessIoCounters` is all I/O; no documented per-process disk-only API; ETW `Kernel-Disk` schema not verified on Learn. [MS-GetProcessIoCounters] [MS-KernelProviders-QA] | Label the column “I/O”; show system disk from PDH; optional ETW research spike. | Medium |
| 5 | **Per-process network bytes** | ETW `Kernel-Network` real-time collection requires admin/Performance Log Users; per-connection EStats requires admin + prior enablement. [MS-ETW-StartTraceW] [MS-ETW-OpenTraceW] [MS-GetPerTcpConnectionEStats] | System network via `GetIfTable2`; per-process connections via `GetTcpTable2`/`GetUdpTable`; byte counters only when elevated helper/ETW is available. [MS-GetIfTable2] [MS-GetTcpTable2] [MS-GetUdpTable] | High (privilege) |
| 6 | **UWP / packaged app grouping** | ApplicationFrameHost + PLM + multiple processes; `EnumWindows` excludes UWP top-level windows; exact grouping is private. [MS-EnumWindows] [MS-UWP-PLM] [MS-ApplicationFrameHost-QA] [MS-TM-Troubleshoot] | Group by package family name/AUMID (`GetApplicationUserModelId`/`GetPackageFamilyName`), merge frame host heuristically, expose child processes. [MS-GetApplicationUserModelId] [MS-GetPackageFamilyName] | Medium |
| 7 | **Packaged startup-task enumeration/toggle for other packages** | `StartupTask.GetForCurrentPackageAsync` is current-package only; Task Manager can disable any package’s startup task, but third-party toggle path is undocumented. [MS-StartupTask-Class] [MS-PackagedStartup-Registry] | Show packaged startup tasks if discoverable; Enable/Disable writes AppModel `State` only as **[UNDOCUMENTED]** best-effort or deep-links to Settings > Apps > Startup. | High |
| 8 | **StartupApproved format** | Binary value format is community-observed, not official; observed values include 02/03/04/06. [MS-StartupApproved-Forensics] [MS-StartupApproved-QA] | Read/write 02 enabled / 03 disabled; treat unknown first DWORD as enabled and warn; test across Windows 11 builds. | Medium |
| 9 | **Startup impact** | Measurement source is private; no public API to query Task Manager’s rating. [MS-TM-Troubleshoot] [MS-StartupApps-Compat] | Show “Not measured” unless our own optional startup observer collected data; label estimated ratings. [MS-StartupApps-Support] [DERIVED] | Medium |
| 10 | **App history before first run** | Task Manager claims history since install/last clear; backend is private/SRUM-like with ~30–60 day retention; no public per-app query API. [MS-TM-New] [MS-SRUM-SANS] [MS-TM-Troubleshoot] | Own persistent hourly history from first run; Delete usage history; no SRUM parsing. [DERIVED] | Medium |
| 11 | **Power usage / trend buckets** | Qualitative labels and exact mapping undocumented; E3 data availability is hardware/battery-dependent. [MS-PowerUsage-HowToGeek] [MS-E3-DevBlog] [MS-Powercfg] | Hide on desktops/no battery; otherwise show our own CPU/GPU/disk-based qualitative estimate, clearly labeled. | Medium |
| 12 | **NPU per-process columns on 22H2** | MCDM exists since Win10 1903, but Task Manager NPU page/columns rolled out later on supported devices/builds; engine names vary by driver. [MS-NPU-Guide] [MS-NPU-TM-Blog] [MS-MCDM] | Feature-detect DXCore NPU + `GPU Engine` LUID counters; hide if absent; display engine label verbatim. [MS-DXCore-Enum] [MS-NPU-QA] | Medium |
| 13 | **GPU per-process memory accuracy** | Per-process dedicated+shared double-counts cross-process shared memory; known over-report issue on some Windows 10 systems. [MS-GPU-TM-Blog] [MS-GPU-Mem-Troubleshoot] | Show adapter-level memory on Performance page; per-process values as “accounted”, with footnote; missing = “—”, not 0. [MS-WinML-Perf] | Medium |
| 14 | **GPU temperature, disk type/SMART/temperature, Wi-Fi SSID/signal, battery details** | Not covered by the documented PDH/ETW/WMI/API surfaces verified here; vendor/device-specific APIs are required. **[GAP — not verified in this research]** | Omit or show “Unavailable”; do not guess. | Low |
| 15 | **Restart process** | No single documented API; command line is mutable/non-authoritative; working directory not exposed; UWP needs AUMID activation. [MS-CommandLine-OldNewThing] [MS-ActivateApplication] | Start replacement first using image path + recovered command line; confirm; leave old running if launch fails. [DERIVED] | Medium |
| 16 | **Graceful End task** | `WM_CLOSE` is advisory and UIPI can block it; console `CTRL_CLOSE_EVENT` cannot be sent directly to an arbitrary console; `GenerateConsoleCtrlEvent` only works on shared console. [MS-WM_CLOSE] [MS-PostMessageW] [MS-UIPI] [MS-GenerateConsoleCtrlEvent] | Graceful close via helper when elevated; bounded wait; explicit force-terminate confirmation; document console limitation. | Medium |
| 17 | **Protected, PPL, critical processes** | Kernel denies terminate/set/query rights; protected anti-malware services cannot be stopped by admins; terminating critical process can crash OS. [MS-ProcessSecurity] [MS-ProtectingAntiMalware] [MS-IsProcessCritical] | Disable actions; show reason; never attempt bypass. | High (safety) |
| 18 | **>64 logical processors** | `GetSystemTimes` only primary group; `SetProcessAffinityMask` single-group restrictions. [MS-GetSystemTimes] [MS-SetProcessAffinityMask] [MS-ProcessorGroups] | Use PDH/per-group queries; CPU Sets; hide single-mask affinity UI for multi-group processes. | Low |
| 19 | **32-bit build limitations** | 32-bit snapshot cannot read 64-bit modules; module snapshots error `ERROR_PARTIAL_COPY`. [MS-ToolhelpSnapshot] | Ship x64 and ARM64 builds only; use `QueryFullProcessImageNameW` for paths. [MS-QueryFullProcessImageNameW] | Low |
| 20 | **22H2 GA vs later builds** | EX2 needs Sept 2023 CU; `SystemBasicProcessInformation` needs 26100.4770; NPU columns are later; DWM backdrop 38 needs 22621. [MS-PMC-EX2] [MS-NtQSI] [MS-NPU-TM-Blog] [MS-DWMSystemBackdrop] | Runtime capability detection; never assume latest columns exist. | Medium |
| 21 | **“Switch user”** | No simple documented WTS call identified in this research. **[GAP]** | Omit or route through documented Windows UI; do not fake with WTS. | Low |
| 22 | **Accessibility parity** | D2D-drawn controls have no built-in UIA tree; full parity requires a provider for every element and pattern. [MS-UIA-ProvidersOverview] [MS-UIA-ServerSide] | Budget a UIA provider layer; use native controls for text input/dialogs; test with Narrator/Inspect. | High (effort) |

### 7.2 Minimum-OS / feature-detection matrix

| Capability | API / attribute | Minimum OS | 22H2 baseline | Guard / fallback |
|---|---|---|---|---|
| Per-monitor v2 DPI | `DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2` | Windows 10 1607/1703+ (V2 in 1703) [MS-DPI-Context] | Yes | Manifest + `SetProcessDpiAwarenessContext` before HWND. [MS-DPI-SetProcess] |
| Dark title bar | `DWMWA_USE_IMMERSIVE_DARK_MODE` (20) | Windows 11 build 22000 [MS-DWMEnum] | Yes | If `DwmSetWindowAttribute` fails, keep light title bar. |
| Rounded corners | `DWMWA_WINDOW_CORNER_PREFERENCE` (33) | Windows 11 build 22000 [MS-DWMCorner] | Yes | Default system behavior. |
| System backdrop (Mica) | `DWMWA_SYSTEMBACKDROP_TYPE` (38) | Windows 11 build 22621 [MS-DWMSystemBackdrop] | Yes (GA build 22621) | Fallback solid theme color. |
| Private working set | `PROCESS_MEMORY_COUNTERS_EX2` | Win10 22H2 + Sep 2023 CU or Win11 22H2 + Sep 2023 CU [MS-PMC-EX2] | Conditional | Probe EX2; fallback EX / `QueryWorkingSetEx` / NtQSI. [MS-PMC-EX] [MS-QueryWorkingSetEx] [MS-NtQSI] |
| Fast process snapshot | `SystemBasicProcessInformation` | Windows 11 26100.4770 [MS-NtQSI] | No | Use `SystemProcessInformation`. |
| GPU counters | `GPU Engine` / `GPU Adapter Memory` PDH | WDDM 2.0+; Windows 10 1709+ [MS-GPU-TM-Blog] [COMMUNITY-OBSERVED] | Conditional on driver | Enumerate objects; hide if absent. |
| NPU page / per-process NPU | DXCore NPU + PDH `GPU Engine` | MCDM Win10 1903+ [MS-MCDM]; per-process columns later rollout [MS-NPU-TM-Blog] | Conditional | DXCore LUID + PDH; hide if absent. |
| EcoQoS | `ProcessPowerThrottling` + `EXECUTION_SPEED` | API Win8+; Eco level Windows 11 [MS-SetProcessInformation] [MS-QoS] | Yes | If `SetProcessInformation` fails, show error/disable. |
| Wait chain | `OpenThreadWaitChainSession` / `GetThreadWaitChain` | Windows Vista [MS-GetThreadWaitChain] | Yes | Needs `SE_DEBUG_NAME` for cross-user/service threads. [MS-GetThreadWaitChain] |
| User-mode dump | `MiniDumpWriteDump` | Windows XP+ [MS-MiniDumpWriteDump] | Yes | Rights may fail for protected processes. [MS-MiniDumpWriteDump] |
| UIA notification event | `UiaRaiseNotificationEvent` | Windows 10 1709 [MS-UIA-Notification] | Yes | Fallback to status-bar `Name` property change event. [DERIVED] |
| Real-time ETW | `StartTraceW` / `OpenTraceW` | Windows Vista [MS-ETW-StartTraceW] | Yes but privileged | Admin/Performance Log Users; otherwise no per-process network bytes. [MS-ETW-StartTraceW] [MS-ETW-OpenTraceW] |
| WTS session APIs | `WTSEnumerateSessionsW`, etc. | Windows Vista [MS-WTSEnumerateSessions] | Yes | Admin needed for other sessions. [MS-WTSEnumerateProcessesEx] |
| PDH locale-neutral add | `PdhAddEnglishCounterW` | Windows Vista [MS-PdhAddEnglishCounterW] | Yes | Use `PdhAddCounterW` only if English add fails? Prefer English. |
| Physical RAM | `GetPhysicallyInstalledSystemMemory` | Windows Vista SP1 [MS-GetPhysicallyInstalled] | Yes | Fallback `GlobalMemoryStatusEx`. [MS-GlobalMemoryStatusEx] |
| Process protection query | `ProcessProtectionLevelInfo` | `GetProcessInformation` Win8+ [MS-GetProcessInformation] | Yes | Treat non-none values as protected. [MS-ProcessProtectionInfo] |

### 7.3 Release guardrails [DERIVED]

- **Do not block the UI on privileged/slow calls:** ETW/WMI/PDH/dump must be off the UI thread; show progress and allow cancel. [MS-ETW-ProcessTrace] [MS-MiniDumpWriteDump]
- **Never claim unavailable data as zero:** missing GPU/ETW/counter data is “—/Unavailable”, not 0%. [MS-WinML-Perf]
- **Never force-terminate critical or protected processes:** disable the action and explain. [MS-IsProcessCritical] [MS-ProcessSecurity] [MS-ProtectingAntiMalware]
- **Confirm destructive actions with target identity:** name, PID, creation time/start time, and consequence. [MS-BestPractices] [MS-WCAG22]
- **Handle races:** process exits between snapshot and action; PID reuse; window destroyed before `PostMessage`; service state changes between enumerate and control. Revalidate with held handles and report “process exited” gracefully. [MS-Win32-Process] [MS-QueryServiceStatusEx] [DERIVED]
- **Accessibility is release-blocking:** keyboard-only, Narrator, Inspect/Accessibility Insights, high contrast, 200% scaling, reduced motion. [MS-BestPractices] [MS-AccessibilityChecklist] [MS-WCAG22]

---

## 8. Sources

> Keys below match the inline citations used throughout this document. Microsoft Q&A, Microsoft-owned sample repositories, and third-party research are marked where they are not official documentation.

### Microsoft Learn / Microsoft Support / Microsoft engineering blogs / W3C

- **[MS-AccessibilityChecklist]** — Accessibility checklist — Windows apps: https://learn.microsoft.com/en-us/windows/apps/design/accessibility/accessibility-checklist
- **[MS-AccessibleText]** — Accessible text requirements — Windows apps: https://learn.microsoft.com/en-us/windows/apps/design/accessibility/accessible-text-requirements
- **[MS-ActivateApplication]** — IApplicationActivationManager::ActivateApplication: https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nf-shobjidl_core-iapplicationactivationmanager-activateapplication
- **[MS-ApplicationFrameHost-QA]** — “What is ApplicationFrameHost?” Microsoft Q&A (community answer): https://learn.microsoft.com/en-us/answers/questions/900062/what-is-applicationframehost
- **[MS-BestPractices]** — Windows app development best practices: https://learn.microsoft.com/en-us/windows/apps/get-started/best-practices
- **[MS-CallNtPowerInformation]** — CallNtPowerInformation: https://learn.microsoft.com/en-us/windows/win32/api/powerbase/nf-powerbase-callntpowerinformation
- **[MS-ChangeServiceConfigW]** — ChangeServiceConfigW: https://learn.microsoft.com/en-us/windows/win32/api/winsvc/nf-winsvc-changeserviceconfigw
- **[MS-ChangeWindowMessageFilterEx]** — ChangeWindowMessageFilterEx: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-changewindowmessagefilterex
- **[MS-ClientAreaAnimation]** — Client area animation parameter: https://learn.microsoft.com/en-us/windows/win32/winauto/client-area-animation
- **[MS-CollectingUserModeDumps]** — Collecting User-Mode Dumps (Task Manager live dump enhancements): https://learn.microsoft.com/en-us/windows/win32/wer/collecting-user-mode-dumps
- **[MS-CommandLine-OldNewThing]** — “How do I get the command line of another process?” (Raymond Chen, Microsoft): https://devblogs.microsoft.com/oldnewthing/20091125-00?p=15923
- **[MS-CompositionTailoring]** — Composition tailoring for WinUI apps (animations settings): https://learn.microsoft.com/en-us/windows/apps/develop/composition/composition-tailoring
- **[MS-ControlService]** — ControlService: https://learn.microsoft.com/en-us/windows/win32/api/winsvc/nf-winsvc-controlservice
- **[MS-ConvertStringSD]** — ConvertStringSecurityDescriptorToSecurityDescriptorW: https://learn.microsoft.com/en-us/windows/win32/api/sddl/nf-sddl-convertstringsecuritydescriptortosecuritydescriptorw
- **[MS-CreateNamedPipeW]** — CreateNamedPipeW: https://learn.microsoft.com/en-us/windows/win32/api/namedpipeapi/nf-namedpipeapi-createnamedpipew
- **[MS-CreateProcessAsUserW]** — CreateProcessAsUserW: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessasuserw
- **[MS-CreateProcessW]** — CreateProcessW: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessw
- **[MS-D2DCreateFactory]** — D2D1CreateFactory: https://learn.microsoft.com/en-us/windows/win32/api/d2d1/nf-d2d1-d2d1createfactory
- **[MS-D2DOverview]** — About Direct2D: https://learn.microsoft.com/en-us/windows/win32/direct2d/direct2d-overview
- **[MS-D2DSetDpi]** — ID2D1RenderTarget::SetDpi: https://learn.microsoft.com/en-us/windows/win32/api/d2d1/nf-d2d1-id2d1rendertarget-setdpi
- **[MS-D2DText]** — Direct2D API overview (drawing text): https://learn.microsoft.com/en-us/windows/win32/direct2d/the-direct2d-api
- **[MS-DarkLight]** — Support Dark and Light themes in Win32 apps: https://learn.microsoft.com/en-us/windows/apps/desktop/modernize/ui/apply-windows-themes
- **[MS-DebugPrivilege]** — Debug Privilege (SeDebugPrivilege example): https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/debug-privilege
- **[MS-DesktopStartupTask-Manifest]** — desktop:StartupTask manifest element: https://learn.microsoft.com/en-us/uwp/schemas/appxpackage/uapmanifestschema/element-desktop-startuptask
- **[MS-DevFAQ]** — Windows developer FAQ: https://learn.microsoft.com/en-us/windows/apps/get-started/windows-developer-faq
- **[MS-DiskCounters]** — Windows Performance Monitor Disk Counters Explained: https://learn.microsoft.com/en-us/archive/blogs/askcore/windows-performance-monitor-disk-counters-explained
- **[MS-DiskTime-Limitations]** — Examining and Tuning Disk Performance (disk-time limitations): https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-2000-server/cc938959(v=technet.10)
- **[MS-DPI-Context]** — DPI_AWARENESS_CONTEXT handle: https://learn.microsoft.com/en-us/windows/win32/hidpi/dpi-awareness-context
- **[MS-DPI-HighDPI]** — High DPI Desktop Application Development on Windows: https://learn.microsoft.com/en-us/windows/win32/hidpi/high-dpi-desktop-application-development-on-windows
- **[MS-DPI-Manifests]** — Application manifests (dpiAwareness): https://learn.microsoft.com/en-us/windows/win32/sbscs/application-manifests
- **[MS-DPI-SetProcess]** — SetProcessDpiAwarenessContext: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setprocessdpiawarenesscontext
- **[MS-DumpBlog]** — “What is a dump, and how do I create one?” (Microsoft Debugger blog): https://blogs.msdn.microsoft.com/debugger/2009/12/30/what-is-a-dump-and-how-do-i-create-one
- **[MS-DWMCorner]** — DWM_WINDOW_CORNER_PREFERENCE: https://learn.microsoft.com/en-us/windows/win32/api/dwmapi/ne-dwmapi-dwm_window_corner_preference
- **[MS-DWMEnum]** — DWMWINDOWATTRIBUTE: https://learn.microsoft.com/en-us/windows/win32/api/dwmapi/ne-dwmapi-dwmwindowattribute
- **[MS-DWMSystemBackdrop]** — DWM_SYSTEMBACKDROP_TYPE: https://learn.microsoft.com/en-us/windows/win32/api/dwmapi/ne-dwmapi-dwm_systembackdrop_type
- **[MS-DWriteCreateFactory]** — DWriteCreateFactory: https://learn.microsoft.com/en-us/windows/win32/api/dwrite/nf-dwrite-dwritecreatefactory
- **[MS-DWriteFallbackLayout]** — IDWriteTextLayout2::SetFontFallback: https://learn.microsoft.com/en-us/windows/win32/api/dwrite_2/nf-dwrite_2-idwritetextlayout2-setfontfallback
- **[MS-DWriteFontFace5]** — IDWriteFontFace5: https://learn.microsoft.com/en-us/windows/win32/api/dwrite_3/nn-dwrite_3-idwritefontface5
- **[MS-DWriteFontResource]** — IDWriteFontResource: https://learn.microsoft.com/en-us/windows/win32/api/dwrite_3/nn-dwrite_3-idwritefontresource
- **[MS-DWriteFontSelection]** — Font selection (DirectWrite variable fonts): https://learn.microsoft.com/en-us/windows/win32/directwrite/font-selection
- **[MS-DWritePortal]** — DirectWrite (DWrite): https://learn.microsoft.com/en-us/windows/win32/directwrite/direct-write-portal
- **[MS-DWriteSystemFallback]** — IDWriteFactory2::GetSystemFontFallback: https://learn.microsoft.com/en-us/windows/win32/api/dwrite_2/nf-dwrite_2-idwritefactory2-getsystemfontfallback
- **[MS-DXCore-Enum]** — Using DXCore to enumerate adapters: https://learn.microsoft.com/en-us/windows/win32/dxcore/dxcore-enum-adapters
- **[MS-DXGI-AdapterDesc1]** — DXGI_ADAPTER_DESC1: https://learn.microsoft.com/en-us/windows/win32/api/dxgi/ns-dxgi-dxgi_adapter_desc1
- **[MS-DXGI-Adapters]** — IDXGIFactory1::EnumAdapters1: https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nf-dxgi-idxgifactory1-enumadapters1
- **[MS-DynamicLinkLibrarySecurity]** — Dynamic-Link Library Security: https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-security
- **[MS-E3-Defrag]** — Defrag Tools #157 — Energy Estimation Engine (E3): https://learn.microsoft.com/en-us/shows/defrag-tools/157-energy-estimation-engine-e3
- **[MS-E3-DevBlog]** — Measuring Your Application Power and Carbon Impact (Part 1): https://devblogs.microsoft.com/sustainable-software/measuring-your-application-power-and-carbon-impact-part-1/
- **[MS-EMI-Rails]** — Naming Convention for EMI Rails: https://learn.microsoft.com/en-us/windows-hardware/drivers/powermeter/rail_naming
- **[MS-EnergyTrace]** — Access trace data (.NET TraceProcessing): https://learn.microsoft.com/en-us/windows/apps/trace-processing/tutorial
- **[MS-EnumProcesses]** — EnumProcesses: https://learn.microsoft.com/en-us/windows/win32/api/psapi/nf-psapi-enumprocesses
- **[MS-EnumServicesStatusExW]** — EnumServicesStatusExW: https://learn.microsoft.com/en-us/windows/win32/api/winsvc/nf-winsvc-enumservicesstatusexw
- **[MS-EnumWindows]** — EnumWindows: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-enumwindows
- **[MS-ETW-ConsumingEvents]** — Consuming Events (Event Tracing): https://learn.microsoft.com/en-us/windows/win32/etw/consuming-events
- **[MS-ETW-DTrace]** — DTrace ETW (provider names/GUIDs): https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/dtrace-etw
- **[MS-ETW-EnableTraceEx2]** — EnableTraceEx2: https://learn.microsoft.com/en-us/windows/win32/api/evntrace/nf-evntrace-enabletraceex2
- **[MS-ETW-EventTraceProperties]** — EVENT_TRACE_PROPERTIES: https://learn.microsoft.com/en-us/windows/win32/api/evntrace/ns-evntrace-event_trace_properties
- **[MS-ETW-OpenTraceW]** — OpenTraceW: https://learn.microsoft.com/en-us/windows/win32/api/evntrace/nf-evntrace-opentracew
- **[MS-ETW-ProcessTrace]** — ProcessTrace: https://learn.microsoft.com/en-us/windows/win32/api/evntrace/nf-evntrace-processtrace
- **[MS-ETW-StartTraceW]** — StartTraceW: https://learn.microsoft.com/en-us/windows/win32/api/evntrace/nf-evntrace-starttracew
- **[MS-FluentColor]** — Fluent 2 Web Alias Color Tokens: https://fluent2.microsoft.design/color-tokens2
- **[MS-FluentShapes]** — Fluent 2 Shapes: https://fluent2.microsoft.design/shapes
- **[MS-FluentTokens]** — Fluent 2 Design tokens: https://fluent2.microsoft.design/design-tokens
- **[MS-FocusNavigation]** — Focus navigation without a mouse: https://learn.microsoft.com/en-us/windows/apps/develop/input/focus-navigation
- **[MS-FocusVisuals]** — Visual feedback (high visibility focus visuals): https://learn.microsoft.com/en-us/windows/apps/design/input/guidelines-for-visualfeedback
- **[MS-GenerateConsoleCtrlEvent]** — GenerateConsoleCtrlEvent: https://learn.microsoft.com/en-us/windows/console/generateconsolectrlevent
- **[MS-GetApplicationUserModelId]** — GetApplicationUserModelId: https://learn.microsoft.com/en-us/windows/win32/api/appmodel/nf-appmodel-getapplicationusermodelid
- **[MS-GetDiskFreeSpaceExW]** — GetDiskFreeSpaceExW: https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getdiskfreespaceexw
- **[MS-GetIfTable2]** — GetIfTable2: https://learn.microsoft.com/en-us/windows/win32/api/netioapi/nf-netioapi-getiftable2
- **[MS-GetLogicalProcessorInfoEx]** — GetLogicalProcessorInformationEx: https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/nf-sysinfoapi-getlogicalprocessorinformationex
- **[MS-GetNamedPipeClientProcessId]** — GetNamedPipeClientProcessId: https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-getnamedpipeclientprocessid
- **[MS-GetPackageFamilyName]** — GetPackageFamilyName: https://learn.microsoft.com/en-us/windows/win32/api/appmodel/nf-appmodel-getpackagefamilyname
- **[MS-GetPackageFullName]** — GetPackageFullName: https://learn.microsoft.com/en-us/windows/win32/api/appmodel/nf-appmodel-getpackagefullname
- **[MS-GetPerformanceInfo]** — GetPerformanceInfo: https://learn.microsoft.com/en-us/windows/win32/api/psapi/nf-psapi-getperformanceinfo
- **[MS-GetPerTcpConnectionEStats]** — GetPerTcpConnectionEStats: https://learn.microsoft.com/en-us/windows/win32/api/iphlpapi/nf-iphlpapi-getpertcpconnectionestats
- **[MS-GetPhysicallyInstalled]** — GetPhysicallyInstalledSystemMemory: https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/nf-sysinfoapi-getphysicallyinstalledsystemmemory
- **[MS-GetPriorityClass]** — GetPriorityClass: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getpriorityclass
- **[MS-GetProcessAffinityMask]** — GetProcessAffinityMask: https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-getprocessaffinitymask
- **[MS-GetProcessHandleCount]** — GetProcessHandleCount: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getprocesshandlecount
- **[MS-GetProcessId]** — GetProcessId: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getprocessid
- **[MS-GetProcessInformation]** — GetProcessInformation: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getprocessinformation
- **[MS-GetProcessIoCounters]** — GetProcessIoCounters: https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-getprocessiocounters
- **[MS-GetProcessMemoryInfo]** — GetProcessMemoryInfo: https://learn.microsoft.com/en-us/windows/win32/api/psapi/nf-psapi-getprocessmemoryinfo
- **[MS-GetProcessTimes]** — GetProcessTimes: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getprocesstimes
- **[MS-GetSystemPowerStatus]** — GetSystemPowerStatus: https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-getsystempowerstatus
- **[MS-GetSystemTimes]** — GetSystemTimes: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getsystemtimes
- **[MS-GetTcpTable2]** — GetTcpTable2: https://learn.microsoft.com/en-us/windows/win32/api/iphlpapi/nf-iphlpapi-gettcptable2
- **[MS-GetThreadWaitChain]** — GetThreadWaitChain: https://learn.microsoft.com/en-us/windows/win32/api/wct/nf-wct-getthreadwaitchain
- **[MS-GetTokenInformation]** — GetTokenInformation: https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-gettokeninformation
- **[MS-GetUdpTable]** — GetUdpTable: https://learn.microsoft.com/en-us/windows/win32/api/iphlpapi/nf-iphlpapi-getudptable
- **[MS-GetWindowThreadProcessId]** — GetWindowThreadProcessId: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getwindowthreadprocessid
- **[MS-GlobalMemoryStatusEx]** — GlobalMemoryStatusEx: https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/nf-sysinfoapi-globalmemorystatusex
- **[MS-GPU-Counter-QA]** — “How to get the special process GPU usage with the PDH API” (Microsoft Q&A, community answer): https://learn.microsoft.com/en-us/answers/questions/5641645/how-to-get-the-special-process-gpu-usage-with-the
- **[MS-GPU-Mem-Troubleshoot]** — GPU Process Memory counters report incorrect value: https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/gpu-process-memory-counters-report-wrong-value
- **[MS-GPU-TM-Blog]** — GPUs in the task manager (DirectX Developer Blog): https://devblogs.microsoft.com/directx/gpus-in-the-task-manager/
- **[MS-GPU-WMI-Repo]** — Microsoft WMI schema (GPUAdapterMemory properties): https://github.com/microsoft/wmi/blob/master/server23h2/root/cimv2/Win32_PerfFormattedData_GPUPerformanceCounters_GPUAdapterMemory.go
- **[MS-HighContrast]** — High contrast parameter: https://learn.microsoft.com/en-us/windows/win32/winauto/high-contrast-parameter
- **[MS-HighContrastLegacy]** — Enabling High Contrast: https://learn.microsoft.com/en-us/previous-versions/aa925850(v=msdn.10)
- **[MS-HighContrastStruct]** — HIGHCONTRASTW: https://learn.microsoft.com/en-us/windows/win32/api/winuser/ns-winuser-highcontrastw
- **[MS-HighContrastThemes]** — Contrast themes — Windows apps: https://learn.microsoft.com/en-us/windows/apps/design/accessibility/high-contrast-themes
- **[MS-IApplicationActivationManager]** — IApplicationActivationManager: https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nn-shobjidl_core-iapplicationactivationmanager
- **[MS-ILCreateFromPathW]** — ILCreateFromPathW: https://learn.microsoft.com/en-us/windows/win32/api/shlobj_core/nf-shlobj_core-ilcreatefrompathw
- **[MS-ImpersonateNamedPipeClient]** — ImpersonateNamedPipeClient: https://learn.microsoft.com/en-us/windows/win32/api/namedpipeapi/nf-namedpipeapi-impersonatenamedpipeclient
- **[MS-IRegisteredTask]** — IRegisteredTask: https://learn.microsoft.com/en-us/windows/win32/api/taskschd/nn-taskschd-iregisteredtask
- **[MS-IRegisteredTask-Enabled]** — IRegisteredTask::get_Enabled: https://learn.microsoft.com/en-us/windows/win32/api/taskschd/nf-taskschd-iregisteredtask-get_enabled
- **[MS-IRegisteredTask-Run]** — IRegisteredTask::Run: https://learn.microsoft.com/en-us/windows/win32/api/taskschd/nf-taskschd-iregisteredtask-run
- **[MS-IsProcessCritical]** — IsProcessCritical: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-isprocesscritical
- **[MS-IsWindowVisible]** — IsWindowVisible: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-iswindowvisible
- **[MS-ITaskService-Connect]** — ITaskService::Connect: https://learn.microsoft.com/en-us/windows/win32/api/taskschd/nf-taskschd-itaskservice-connect
- **[MS-ITaskService-GetFolder]** — ITaskService::GetFolder: https://learn.microsoft.com/en-us/windows/win32/api/taskschd/nf-taskschd-itaskservice-getfolder
- **[MS-JobObjects]** — Job Objects: https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects
- **[MS-KeyboardInteractions]** — Keyboard interactions — Windows apps: https://learn.microsoft.com/en-us/windows/apps/design/input/keyboard-interactions
- **[MS-LoadLibraryExW]** — LoadLibraryExW: https://learn.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-loadlibraryexw
- **[MS-MCDM]** — Microsoft Compute Driver Model Overview: https://learn.microsoft.com/en-us/windows-hardware/drivers/display/mcdm
- **[MS-MemoryPerfInfo]** — Memory Performance Information: https://learn.microsoft.com/en-us/windows/win32/memory/memory-performance-information
- **[MS-MemoryStatusEx]** — MEMORYSTATUSEX: https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/ns-sysinfoapi-memorystatusex
- **[MS-MiniDumpType]** — MINIDUMP_TYPE: https://learn.microsoft.com/en-us/windows/win32/api/minidumpapiset/ne-minidumpapiset-minidump_type
- **[MS-MiniDumpWriteDump]** — MiniDumpWriteDump: https://learn.microsoft.com/en-us/windows/win32/api/minidumpapiset/nf-minidumpapiset-minidumpwritedump
- **[MS-NamedPipes]** — Named Pipes: https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipes
- **[MS-NamedPipeSecurity]** — Named Pipe Security and Access Rights: https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipe-security-and-access-rights
- **[MS-NPU-Guide]** — Copilot+ PCs developer guide: https://learn.microsoft.com/en-us/windows/ai/npu-devices
- **[MS-NPU-QA]** — “How to programatically get NPU utilization using C/C++/C#” (Microsoft Q&A, accepted answer): https://learn.microsoft.com/en-us/answers/questions/1692325/how-to-programatically-get-npu-utilization-using-c
- **[MS-NPU-TM-Blog]** — Task Manager features for visibility into AI workloads (Windows IT Pro Blog): https://techcommunity.microsoft.com/blog/windows-itpro-blog/task-manager-features-for-visibility-into-ai-workloads/4545150
- **[MS-NtQSI]** — NtQuerySystemInformation: https://learn.microsoft.com/en-us/windows/win32/api/winternl/nf-winternl-ntquerysysteminformation
- **[MS-NtQueryInfoProc-Cmdline]** — “ProcessCommandLineInformation” usage discussion (Microsoft Q&A, community; class 60 undocumented): https://learn.microsoft.com/en-us/answers/questions/6000235/conhost-exe-command-line-changes-from-0xffffffff-f
- **[MS-NtQueryInformationProcess]** — NtQueryInformationProcess: https://learn.microsoft.com/en-us/windows/win32/api/winternl/nf-winternl-ntqueryinformationprocess
- **[MS-OldNewThing-EndTask]** — “Why can’t you trap TerminateProcess?” (Raymond Chen, Microsoft): https://devblogs.microsoft.com/oldnewthing/20040722-00?p=38373
- **[MS-OpenClipboard]** — OpenClipboard: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-openclipboard
- **[MS-OpenSCManagerW]** — OpenSCManagerW: https://learn.microsoft.com/en-us/windows/win32/api/winsvc/nf-winsvc-openscmanagerw
- **[MS-OpenThreadWaitChainSession]** — OpenThreadWaitChainSession: https://learn.microsoft.com/en-us/windows/win32/api/wct/nf-wct-openthreadwaitchainsession
- **[MS-PdhAddEnglishCounterW]** — PdhAddEnglishCounterW: https://learn.microsoft.com/en-us/windows/win32/api/pdh/nf-pdh-pdhaddenglishcounterw
- **[MS-PdhCollectQueryData]** — PdhCollectQueryData: https://learn.microsoft.com/en-us/windows/win32/api/pdh/nf-pdh-pdhcollectquerydata
- **[MS-PDH-Consume]** — Using the PDH Functions to Consume Counter Data: https://learn.microsoft.com/en-us/windows/win32/perfctrs/using-the-pdh-functions-to-consume-counter-data
- **[MS-PDH-CreateQuery]** — Creating a Query: https://learn.microsoft.com/en-us/windows/win32/perfctrs/creating-a-query
- **[MS-PDH-Functions]** — Performance Counters Functions: https://learn.microsoft.com/en-us/windows/win32/perfctrs/performance-counters-functions
- **[MS-PdhGetFormattedCounterArrayW]** — PdhGetFormattedCounterArrayW: https://learn.microsoft.com/en-us/windows/win32/api/pdh/nf-pdh-pdhgetformattedcounterarrayw
- **[MS-PDH-LimitedUser]** — Limited User Access Support: https://learn.microsoft.com/en-us/windows/win32/perfctrs/limited-user-access-support
- **[MS-PdhOpenQueryW]** — PdhOpenQueryW: https://learn.microsoft.com/en-us/windows/win32/api/pdh/nf-pdh-pdhopenqueryw
- **[MS-PerfFormatted-NetworkInterface]** — Win32_PerfFormattedData_Tcpip_NetworkInterface: https://learn.microsoft.com/en-us/previous-versions/aa394293(v=vs.85)
- **[MS-PerfFormatted-PhysicalDisk]** — Win32_PerfFormattedData_PerfDisk_PhysicalDisk: https://learn.microsoft.com/en-us/previous-versions/aa394262(v=vs.85)
- **[MS-PerfInfo]** — PERFORMANCE_INFORMATION: https://learn.microsoft.com/en-us/windows/win32/api/psapi/ns-psapi-performance_information
- **[MS-PMC-EX]** — PROCESS_MEMORY_COUNTERS_EX: https://learn.microsoft.com/en-us/windows/win32/api/psapi/ns-psapi-process_memory_counters_ex
- **[MS-PMC-EX2]** — PROCESS_MEMORY_COUNTERS_EX2: https://learn.microsoft.com/en-us/windows/win32/api/psapi/ns-psapi-process_memory_counters_ex2
- **[MS-PostMessageW]** — PostMessageW: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-postmessagew
- **[MS-Powercfg]** — Powercfg command-line options (/srumutil): https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options
- **[MS-PowerInfo-QA]** — Task Manager “Speed” stuck on Intel hybrid CPUs (Microsoft Q&A, community): https://learn.microsoft.com/en-us/answers/questions/6092876/task-manager-speed-is-stuck-at-a-constant-value-on
- **[MS-PowerToys-GPUStats]** — Microsoft PowerToys GPUStats.cs (GPU counter names/instance parsing): https://github.com/microsoft/PowerToys/blob/main/src/modules/cmdpal/ext/Microsoft.CmdPal.Ext.PerformanceMonitor/DevHome/Helpers/GPUStats.cs
- **[MS-PowerUsage-HowToGeek]** — How to See Power Usage in Windows 10’s Task Manager (third-party): https://www.howtogeek.com/367850/how-to-see-power-usage-in-windows-10s-task-manager/
- **[MS-PowerUsage-Winaero]** — Power Usage in Task Manager in Windows 10 Version 1809 (third-party): https://winaero.com/power-usage-task-manager-windows-10-version-1809/
- **[MS-PrivilegeConstants]** — Privilege Constants (Winnt.h): https://learn.microsoft.com/en-us/windows/win32/secauthz/privilege-constants
- **[MS-ProcessorGroups]** — Processor Groups: https://learn.microsoft.com/en-us/windows/win32/procthread/processor-groups
- **[MS-ProcessorPowerInfo]** — PROCESSOR_POWER_INFORMATION: https://learn.microsoft.com/en-us/windows/win32/power/processor-power-information-str
- **[MS-ProcessPowerThrottlingState]** — PROCESS_POWER_THROTTLING_STATE: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/ns-processthreadsapi-process_power_throttling_state
- **[MS-ProcessProtectionInfo]** — PROCESS_PROTECTION_LEVEL_INFORMATION: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/ns-processthreadsapi-process_protection_level_information
- **[MS-ProcessSecurity]** — Process Security and Access Rights: https://learn.microsoft.com/en-us/windows/win32/procthread/process-security-and-access-rights
- **[MS-ProtectingAntiMalware]** — Protecting anti-malware services: https://learn.microsoft.com/en-us/windows/win32/services/protecting-anti-malware-services-
- **[MS-QoS]** — Quality of Service: https://learn.microsoft.com/en-us/windows/win32/procthread/quality-of-service
- **[MS-QueryFullProcessImageNameW]** — QueryFullProcessImageNameW: https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-queryfullprocessimagenamew
- **[MS-QueryServiceConfigW]** — QueryServiceConfigW: https://learn.microsoft.com/en-us/windows/win32/api/winsvc/nf-winsvc-queryserviceconfigw
- **[MS-QUERY_SERVICE_CONFIGW]** — QUERY_SERVICE_CONFIGW: https://learn.microsoft.com/en-us/windows/win32/api/winsvc/ns-winsvc-query_service_configw
- **[MS-QueryServiceStatusEx]** — QueryServiceStatusEx: https://learn.microsoft.com/en-us/windows/win32/api/winsvc/nf-winsvc-queryservicestatusex
- **[MS-QueryWorkingSetEx]** — QueryWorkingSetEx: https://learn.microsoft.com/en-us/windows/win32/api/psapi/nf-psapi-queryworkingsetex
- **[MS-RunKeys]** — Run and RunOnce Registry Keys: https://learn.microsoft.com/en-us/windows/win32/setupapi/run-and-runonce-registry-keys
- **[MS-RunningAdmin]** — Running with Administrator Privileges: https://learn.microsoft.com/en-us/windows/win32/secbp/running-with-administrator-privileges
- **[MS-RustForWindows]** — Rust for Windows, and the windows crate: https://learn.microsoft.com/en-us/windows/dev-environment/rust/rust-for-windows
- **[MS-SDL-Assurance]** — Microsoft Security Development Lifecycle (SDL) — Microsoft Service Assurance: https://learn.microsoft.com/en-us/compliance/assurance/assurance-microsoft-security-development-lifecycle
- **[MS-SDL-Practices]** — Microsoft Security Development Lifecycle Practices: https://www.microsoft.com/en-us/securityengineering/sdl/practices
- **[MS-SERVICE_STATUS_PROCESS]** — SERVICE_STATUS_PROCESS: https://learn.microsoft.com/en-us/windows/win32/api/winsvc/ns-winsvc-service_status_process
- **[MS-SetClipboardData]** — SetClipboardData: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setclipboarddata
- **[MS-SetDefaultDllDirectories]** — SetDefaultDllDirectories: https://learn.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-setdefaultdlldirectories
- **[MS-SetForegroundWindow]** — SetForegroundWindow: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setforegroundwindow
- **[MS-SetPriorityClass]** — SetPriorityClass: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-setpriorityclass
- **[MS-SetProcessAffinityMask]** — SetProcessAffinityMask: https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-setprocessaffinitymask
- **[MS-SetProcessInformation]** — SetProcessInformation: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-setprocessinformation
- **[MS-SetThreadInformation]** — SetThreadInformation: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-setthreadinformation
- **[MS-ShellExecuteExW]** — ShellExecuteExW: https://learn.microsoft.com/en-us/windows/win32/api/shellapi/nf-shellapi-shellexecuteexw
- **[MS-SHELLEXECUTEINFOW]** — SHELLEXECUTEINFOW: https://learn.microsoft.com/en-us/windows/win32/api/shellapi/ns-shellapi-shellexecuteinfow
- **[MS-SHOpenFolderAndSelectItems]** — SHOpenFolderAndSelectItems: https://learn.microsoft.com/en-us/windows/win32/api/shlobj_core/nf-shlobj_core-shopenfolderandselectitems
- **[MS-ShowWindow]** — ShowWindow: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-showwindow
- **[MS-SRUM-Libyal]** — System Resource Usage Monitor (SRUM) database format (third-party research): https://github.com/libyal/esedb-kb/blob/main/documentation/System%20Resource%20Usage%20Monitor%20%28SRUM%29.asciidoc
- **[MS-SRUM-SANS]** — System Resource Utilization Monitor (SANS ISC, third-party): https://isc.sans.edu/diary/System+Resource+Utilization+Monitor/21927
- **[MS-SRUM-Velociraptor]** — Digging into SRUM (Velociraptor, third-party): https://docs.velociraptor.app/blog/2019/2019-12-31_digging-into-the-system-resource-usage-monitor-srum-afbadb1a375
- **[MS-StartServiceW]** — StartServiceW: https://learn.microsoft.com/en-us/windows/win32/api/winsvc/nf-winsvc-startservicew
- **[MS-StartupApproved-Forensics]** — Windows Incident Response: StartupApproved\Run (third-party forensic analysis): http://windowsir.blogspot.com/2022/07/startupapprovedrun-pt-ii.html
- **[MS-StartupApproved-QA]** — “Task Manager Disable Startup Items” (Microsoft Q&A, community answer): https://learn.microsoft.com/en-us/answers/questions/2820480/task-manager-disable-startup-items
- **[MS-StartupApps-Compat]** — Desktop Startup apps — Compatibility Cookbook: https://learn.microsoft.com/en-us/windows/compatibility/startup-apps
- **[MS-StartupApps-Support]** — Configure Startup applications in Windows (Microsoft Support): https://support.microsoft.com/en-us/windows/configure-startup-applications-in-windows-115a420a-0bff-4a6f-90e0-1934c844e473
- **[MS-StartupTask-Class]** — StartupTask Class: https://learn.microsoft.com/en-us/uwp/api/windows.applicationmodel.startuptask
- **[MS-StartupTask-Manifest]** — uap5:StartupTask: https://learn.microsoft.com/en-us/uwp/schemas/appxpackage/uapmanifestschema/element-uap5-startuptask
- **[MS-StartupTask-RequestEnable]** — StartupTask.RequestEnableAsync: https://learn.microsoft.com/en-us/uwp/api/windows.applicationmodel.startuptask.requestenableasync
- **[MS-SystemParametersInfo]** — SystemParametersInfoA (SPI_GETCLIENTAREAANIMATION): https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-systemparametersinfoa
- **[MS-TaskManagerLiveDump]** — Generate Live Kernel Dumps Using Task Manager: https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/task-manager-live-dump
- **[MS-TaskScheduler]** — Task Scheduler for developers: https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page
- **[MS-TerminateProcess]** — TerminateProcess: https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-terminateprocess
- **[MS-ThemeRegistry-Issue]** — WindowsAppSDK issue #6890 (theme registry values described as undocumented; Microsoft repo, community discussion): https://github.com/microsoft/WindowsAppSDK/issues/6890
- **[MS-TM-CPU-Insider]** — Announcing Windows 11 Insider Preview Build 26120.3360 (Task Manager CPU changes): https://blogs.windows.com/windows-insider/2025/02/28/announcing-windows-11-insider-preview-build-26120-3360-dev-and-beta-channels/
- **[MS-TM-CPU-KB]** — August 29, 2025—KB5064081 (Task Manager standard metrics / CPU Utility): https://support.microsoft.com/en-us/servicing/os/windows-11/2025/08/august-29-2025-kb5064081-os-build-26100-5074-preview
- **[MS-TM-New]** — Windows 8 / Windows Server 2012: The New Task Manager: https://learn.microsoft.com/en-us/archive/blogs/supportingwindows/windows-8-windows-server-2012-the-new-task-manager
- **[MS-TM-Troubleshoot]** — Troubleshoot processes by using Task Manager: https://learn.microsoft.com/en-us/troubleshoot/windows-server/support-tools/support-tools-task-manager
- **[MS-ToolhelpSnapshot]** — CreateToolhelp32Snapshot: https://learn.microsoft.com/en-us/windows/win32/api/tlhelp32/nf-tlhelp32-createtoolhelp32snapshot
- **[MS-Tx-KernelNetwork]** — Microsoft Tx generated Kernel-Network event types (manifest-derived): https://github.com/microsoft/Tx/blob/master/Generated/Microsoft_Windows_Kernel_Network.cs
- **[MS-Typography]** — Typography in Windows: https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/typography
- **[MS-UAC-Arch]** — User Account Control architecture: https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/architecture
- **[MS-UAC-How]** — How User Account Control works: https://learn.microsoft.com/en-us/windows/security/identity-protection/user-account-control/how-user-account-control-works
- **[MS-UIA-ControlTypes]** — Supporting UI Automation Control Types: https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-supportinguiautocontroltypes
- **[MS-UIA-Notification]** — UiaRaiseNotificationEvent: https://learn.microsoft.com/en-us/windows/win32/api/uiautomationcoreapi/nf-uiautomationcoreapi-uiaraisenotificationevent
- **[MS-UIA-ProvidersOverview]** — UI Automation Providers Overview: https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-providersoverview
- **[MS-UIA-ReturnRaw]** — UiaReturnRawElementProvider: https://learn.microsoft.com/en-us/windows/win32/api/uiautomationcoreapi/nf-uiautomationcoreapi-uiareturnrawelementprovider
- **[MS-UIA-ServerSide]** — Implement a Server-Side UI Automation Provider: https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-serversideprovider
- **[MS-UIPI]** — New UAC Technologies for Windows Vista — User Interface Privilege Isolation: https://learn.microsoft.com/en-us/previous-versions/bb756960(v=msdn.10)
- **[MS-UISettings-Animations]** — UISettings.AnimationsEnabled: https://learn.microsoft.com/en-us/uwp/api/windows.ui.viewmanagement.uisettings.animationsenabled
- **[MS-UsingWCT]** — Using WCT: https://learn.microsoft.com/en-us/windows/win32/debug/using-wct
- **[MS-UWP-PLM]** — Testing and debugging Process Lifetime Management: https://learn.microsoft.com/en-us/windows/uwp/debug-test-perf/testing-debugging-plm
- **[MS-WaitChainNode]** — WAITCHAIN_NODE_INFO: https://learn.microsoft.com/en-us/windows/win32/api/wct/ns-wct-waitchain_node_info
- **[MS-WCAG22]** — Web Content Accessibility Guidelines (WCAG) 2.2 (W3C Recommendation): https://www.w3.org/TR/WCAG22/
- **[MS-Win11Fonts]** — Font List Windows 11 — Typography: https://learn.microsoft.com/en-us/typography/fonts/windows_11_font_list
- **[MS-Win32-PerfFormattedData]** — Win32_PerfFormattedData class: https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-perfformatteddata
- **[MS-Win32-PerfRawData]** — Win32_PerfRawData class: https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-perfrawdata
- **[MS-Win32-Process]** — Win32_Process class: https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-process
- **[MS-Win32-Processor]** — Win32_Processor class: https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-processor
- **[MS-Win32-Service]** — Win32_Service class: https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-service
- **[MS-Win32-StartupCommand]** — Win32_StartupCommand class: https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-startupcommand
- **[MS-WinAppSDK-Deploy]** — Windows App SDK deployment guide for framework-dependent packaged apps: https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/deploy-packaged-apps
- **[MS-WinML-Perf]** — Windows ML CLI perf command: https://learn.microsoft.com/en-us/windows/ai/new-windows-ml/command-line/commands/perf
- **[MS-WinUI3]** — WinUI 3 — Windows apps: https://learn.microsoft.com/en-us/windows/apps/winui/winui3
- **[MS-WMI-FormattedProvider]** — Formatted Performance Data Provider: https://learn.microsoft.com/en-us/windows/win32/wmisdk/formatted-performance-data-provider
- **[MS-WMI-MonitoringPerf]** — Monitoring Performance Data: https://learn.microsoft.com/en-us/windows/win32/wmisdk/monitoring-performance-data
- **[MS-WMI-RemoteConnect]** — Connecting to WMI on a Remote Computer: https://learn.microsoft.com/en-us/windows/win32/wmisdk/connecting-to-wmi-on-a-remote-computer
- **[MS-WMI-RetrievingPerfDocs]** — Retrieving Documentation for Raw and Formatted Performance Data Objects: https://learn.microsoft.com/en-us/windows/win32/wmisdk/retrieving-raw-and-formatted-performance-data
- **[MS-WPT-CPU]** — CPU Analysis (Windows Performance Toolkit): https://learn.microsoft.com/en-us/windows-hardware/test/wpt/cpu-analysis
- **[MS-WPT-NPU]** — What’s New in the Windows Performance Toolkit May 2024: https://learn.microsoft.com/en-us/windows-hardware/test/wpt/whats-new-in-the-windows-performance-toolkit-v11
- **[MS-WTS_CONNECTSTATE]** — WTS_CONNECTSTATE_CLASS: https://learn.microsoft.com/en-us/windows/win32/api/wtsapi32/ne-wtsapi32-wts_connectstate_class
- **[MS-WTS_INFO_CLASS]** — WTS_INFO_CLASS: https://learn.microsoft.com/en-us/windows/win32/api/wtsapi32/ne-wtsapi32-wts_info_class
- **[MS-WTS_SESSION_INFO]** — WTS_SESSION_INFOW: https://learn.microsoft.com/en-us/windows/win32/api/wtsapi32/ns-wtsapi32-wts_session_infow
- **[MS-WTSDisconnectSession]** — WTSDisconnectSession: https://learn.microsoft.com/en-us/windows/win32/api/wtsapi32/nf-wtsapi32-wtsdisconnectsession
- **[MS-WTSEnumerateProcessesEx]** — WTSEnumerateProcessesExW: https://learn.microsoft.com/en-us/windows/win32/api/wtsapi32/nf-wtsapi32-wtsenumerateprocessesexw
- **[MS-WTSEnumerateSessions]** — WTSEnumerateSessionsW: https://learn.microsoft.com/en-us/windows/win32/api/wtsapi32/nf-wtsapi32-wtsenumeratesessionsw
- **[MS-WTSLogoffSession]** — WTSLogoffSession: https://learn.microsoft.com/en-us/windows/win32/api/wtsapi32/nf-wtsapi32-wtslogoffsession
- **[MS-WTSQuerySessionInfo]** — WTSQuerySessionInformationW: https://learn.microsoft.com/en-us/windows/win32/api/wtsapi32/nf-wtsapi32-wtsquerysessioninformationw
- **[MS-WTSSendMessage]** — WTSSendMessageW: https://learn.microsoft.com/en-us/windows/win32/api/wtsapi32/nf-wtsapi32-wtssendmessagew
- **[MS-WindowsCert]** — Desktop certification requirements (Win32 apps): https://learn.microsoft.com/en-us/windows/win32/win_cert/certification-requirements-for-windows-desktop-apps
- **[MS-windows-rs-Readme]** — windows crate README (microsoft/windows-rs): https://github.com/microsoft/windows-rs/blob/master/crates/libs/windows/readme.md

### Rust language references

- **[RUST-APIGuidelines]** — Rust API Guidelines: https://rust-lang.github.io/api-guidelines
- **[RUST-StyleGuide]** — The Rust Style Guide: https://doc.rust-lang.org/stable/style-guide/

### Community-observed / third-party sources used only with labels

- **[MS-KernelNetwork-Manifest]** — Microsoft-Windows-Kernel-Network manifest excerpt (third-party mirror): https://github.com/repnz/etw-providers-docs/blob/master/Manifests-Win7-7600/Microsoft-Windows-Kernel-Network.xml
- **[MS-KernelProviders-QA]** — “Looking for the right API to get separate Disk and Network for each Process” (Microsoft Q&A, community): https://learn.microsoft.com/en-us/answers/questions/355597/looking-for-the-right-api-to-get-seprate-disk-and
- **[MS-PackagedStartup-Registry]** — UWP / packaged desktop application startup persistence (third-party research): https://research.nasbench.dev/research/other/uwp-applications-persistence

---

## 9. Open questions for the swarm (not answered by this research)

1. Should the first release include the elevated helper at all, or ship non-elevated with disabled privileged actions and add the helper later? The helper is required for parity of End task on elevated apps, HKLM startup toggle, service control, and per-process network ETW. [MS-UIPI] [MS-ETW-StartTraceW] [MS-OpenSCManagerW] [DERIVED]
2. Do we need `Kernel-Disk`/`Kernel-File` ETW for per-process disk parity, or is “I/O” labeling acceptable for v1? Requires a dedicated schema-validation spike. [MS-KernelProviders-QA] [DERIVED]
3. Do we implement legacy CPU Utility at all, or only current standard metrics? [MS-TM-CPU-KB] [DERIVED]
4. How will we enumerate and toggle packaged startup tasks for other packages without an undocumented registry write? Deep-link to Settings may be the only safe v1 behavior. [MS-StartupTask-Class] [MS-PackagedStartup-Registry] [DERIVED]
5. Is a UIA provider layer planned from day one? It is release-blocking for WCAG 2.2 AA / Narrator parity. [MS-WCAG22] [MS-UIA-ServerSide] [DERIVED]

---

*End of draft. Every non-[DERIVED] factual claim above carries an inline source key that resolves in §8. Items labeled **[COMMUNITY-OBSERVED]**, **[UNDOCUMENTED]**, or **[GAP]** are not Microsoft contractual statements and must be validated on real Windows 11 22H2/23H2/24H2/25H2 test hosts before release.*

