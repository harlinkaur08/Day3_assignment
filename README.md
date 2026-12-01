# Day 3 – RAM and Storage Analysis

## PC Hardware Passport

**Laptop:** Dell G15 5511  
**Processor:** Intel Core i5-11260H  
**RAM:** 8 GB DDR4, 3200 MHz  
**Storage:** SK hynix BC711 NVMe SSD 512 GB  
**Operating System:** Windows 64-bit  
**Fictional Business:** Shree Kirana Stores (Three-Branch Kirana Chain)

## Objective

The objective of Day 3 was to understand RAM modules, identify storage devices, measure storage copy speed, and monitor memory usage under different workloads.

All practical tasks were performed using Windows PowerShell without opening the laptop.

---

## Task 1: RAM Report

**File created:** `day3_ram_report.txt`

PowerShell command used:

```powershell
Get-CimInstance Win32_PhysicalMemory | Format-Table DeviceLocator, BankLabel, Capacity, SMBIOSMemoryType, Speed, ConfiguredClockSpeed
```

### RAM Module Details

| RAM Module | Size | Type | Speed | Slot |
|---|---|---|---|---|
| Module 1 | 4 GB | DDR4 | 3200 MHz | DIMM A |
| Module 2 | 4 GB | DDR4 | 3200 MHz | DIMM B |

**Summary:**
- Total RAM: 8 GB
- RAM modules: 2
- RAM slots used: 2 out of 2
- DDR generation: DDR4
- Speed: 3200 MHz

SMBIOSMemoryType value 26 indicates DDR4.

---

## Task 2: Storage Report

**File created:** `day3_storage_report.txt`

PowerShell command used:

```powershell
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, BusType, Size, HealthStatus
```

### Storage Details

| Property | Result |
|---|---|
| Model | SK hynix BC711 NVMe 512GB |
| Capacity | 512 GB |
| Storage Type | SSD |
| Interface | NVMe |
| Health Status | Healthy |
| Number of Drives | 1 |

**Summary:**

The laptop has one 512 GB NVMe SSD. Windows reported its health status as Healthy.

---

## Task 3: Storage Speed Test

**File created:** `storage_speed_proof.txt`

The purpose of this task was to measure the time required to copy a 1 GB test file.

### Commands Used

Create a 1 GB test file:

```powershell
fsutil file createnew "$env:USERPROFILE\test1gb.bin" 1073741824
```

Measure copy time:

```powershell
Measure-Command { Copy-Item "$env:USERPROFILE\test1gb.bin" "$env:USERPROFILE\test1gb_copy.bin" }
```

### Test Results

| Property | Result |
|---|---|
| Test File Size | 1 GB (1024 MB) |
| Copy Time | 0.8407 seconds |
| Calculated Copy Speed | Approximately 1218 MB/s |

### Calculation

Copy Speed = File Size ÷ Time Taken

= 1024 ÷ 0.8407

= **Approximately 1218 MB/s**

**Note:** This is the observed copy speed for this test. Windows file caching may affect the result, so it should not be treated as a direct measurement of the SSD's maximum sequential speed.

The temporary test files were deleted after the test.

---

## Task 4: RAM Pressure Test

**File created:** `ram_pressure_proof.txt`

The purpose was to compare RAM usage when the laptop was idle and when additional browser tabs were open.

PowerShell command used:

```powershell
Get-Counter '\Memory\Available MBytes','\Memory\Pages/sec' -SampleInterval 2 -MaxSamples 5
```

### Test 1: Idle RAM Readings

| Reading | Available Memory |
|---|---:|
| 1 | 1431 MB |
| 2 | 1355 MB |
| 3 | 1439 MB |
| 4 | 1439 MB |
| 5 | 1438 MB |

Approximate RAM usage: **82–83%**

### Test 2: Browser Tabs Open

| Reading | Available Memory |
|---|---:|
| 1 | 1293 MB |
| 2 | 1297 MB |
| 3 | 1311 MB |
| 4 | 1312 MB |
| 5 | 1333 MB |

Approximate RAM usage: **84%**

### Observation

RAM usage increased slightly after opening additional browser tabs.

The `Pages/sec` counter was also recorded during both tests. Its values can fluctuate and do not independently confirm disk swapping.

---

## What I Learned

1. How to identify individual RAM modules using PowerShell.
2. How to check RAM size, DDR generation, speed, and slot information.
3. How to identify an SSD and its NVMe interface.
4. How to measure file copy time and calculate approximate copy speed.
5. How to monitor available memory and memory activity.
6. How to compare RAM usage under idle and normal workload conditions.

---

## Conclusion

Day 3 helped me understand the relationship between RAM, storage devices, and system performance. I learned how to collect hardware information and perform basic performance tests using Windows PowerShell.

