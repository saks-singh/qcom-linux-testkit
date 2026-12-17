# Memory_Map Performance Test

`Memory_Map` collects a Yocto/Linux memory snapshot from the target and prints a final memory component report to stdout. It is designed to run directly from the target serial shell or from an automation environment such as LAVA without requiring Ubuntu-only tools like `procrank` or `dmabuf_dump`.

The test uses only standard Linux interfaces where possible:

- `/proc/meminfo`
- `/proc/iomem`
- `/proc/*/smaps_rollup`
- `/proc/vmstat`, `/proc/zoneinfo`, `/proc/slabinfo`, `/proc/vmallocinfo`
- `/sys/kernel/debug/*` when debugfs is available
- `/sys/class/kgsl/*` when KGSL is available
- `/sys/block/zram*/mm_stat` when zram is available
- Device tree reserved-memory nodes, when present

---

## Quick start

From the Memory_Map suite directory on the target:

```sh
cd /tmp/Runner/suites/Performance/Memory_Map
./run.sh
```

A normal run prints progress messages while collection is happening, prints the memory map metrics and the compact memory component table, then selected debug summaries (meminfo, top processes, DMA-BUF), and ends with the PASS/FAIL status. The table comes before the debug dumps so that it survives a serial console that drops the tail of a long burst of output (seen in LAVA); `VERBOSE=1` adds the artifact manifest and the reserved-memory, NHLOS, zram and KGSL dumps after them.

The table's first five rows are the memory map of the Qualcomm Linux performance dashboard ("Measure memory map", <https://dragonwingdocs.qualcomm.com/System/Performance/performance-dashboards#measure-memory-map>), computed the same way from `/proc/meminfo`, `/proc/iomem` and `/proc/vmstat`. The rows below them are the inputs and extra counters.

Example final stdout table (IQ-9075; the meminfo values are from a real run, the System RAM value is illustrative):

```text
------------------------------------------------------------
Mem Component (in MB)                Qualcomm Technologies, Inc. Lemans IQ 9075 EVK
------------------------------------------------------------
Total RAM                            36864.00
Non-Linux                            2219.00
Kernel static                        759.40
Application + framework              1107.69
Free memory                          32777.91
------------------------------------------------------------
Total Linux (iomem System RAM)       34645.00
MemTotal                             33885.60
MemFree                              32253.04
Cached                               533.09
Shmem                                33.72
Buffers                              25.50
ION cache (vmstat nr_ion_heap_pool)  0.00
------------------------------------------------------------
Slab                                 155.18
PageTables                           8.63
KernelStack                          8.18
VmallocUsed                          183.52
CMA Used                             0.00
Swap Used                            0.00
------------------------------------------------------------
```

The same five fields are written to `logs_Memory_Map/metrics.txt` and reported to LAVA as measurements (MB) by `send-metrics-to-lava.sh`:

```text
memory-map-total-ram pass 36864.00 MB
memory-map-non-linux pass 2219.00 MB
memory-map-kernel-static pass 759.40 MB
memory-map-apps-framework pass 1107.69 MB
memory-map-free-memory pass 32777.91 MB
```

A field that cannot be computed (for example `/proc/iomem` is unreadable without root) is reported as `fail` with no measurement.

Generated artifacts are stored under:

```text
./logs_Memory_Map/
```

The run is expected to end with:

```text
[PASS] ... Memory_Map: PASS
```

If the test cannot collect required memory information such as `/proc/meminfo`, it exits FAIL.

---

## Current run behavior

The current `run.sh` flow performs the following high-level steps:

1. Creates the output directory, usually `./logs_Memory_Map`.
2. Prints run configuration such as output directory, collection delay, and top process count.
3. Optionally prepares debugfs access.
4. Collects platform, boot, `/proc`, `/sys`, and debugfs memory artifacts.
5. Builds `memory_summary.txt` from `/proc/meminfo`.
6. Scans `/proc/*/smaps_rollup` for process memory accounting.
7. Generates summaries for reserved memory, DMA-BUF, zram, and KGSL.
8. Writes `memory_component_summary.txt`, `memory_map_fields.txt` and `metrics.txt`.
9. Prints the memory map metrics and the final memory component summary to stdout, then the meminfo, top-process and DMA-BUF summaries (and, with `VERBOSE=1`, the manifest and the other artifacts).
10. Emits PASS/FAIL result; under LAVA the yaml also sends `metrics.txt` as measurements.

The progress messages are intentionally printed before slower steps, especially the process memory scan, so users can see that the test is still active.

---

## Common usage

### Default run

```sh
./run.sh
```

Use this for normal collection and stdout reporting.

### Capture stdout to a file

```sh
./run.sh | tee Memory_Map_stdout.log
```

This is useful for local debugging or attaching the run output to a bug report.

### Inspect generated logs

```sh
ls -lh logs_Memory_Map
cat logs_Memory_Map/memory_component_summary.txt
cat logs_Memory_Map/memory_summary.txt
cat logs_Memory_Map/process_top_pss.txt
```

### Re-run after clearing old logs

```sh
rm -rf logs_Memory_Map Memory_Map_stdout_*.log
./run.sh
```

### Check command-line help

If the suite wrapper exposes command-line options, use:

```sh
./run.sh --help
```

Typical parameters controlled by the wrapper are:

- output directory
- collection delay
- top process count
- debugfs mount behavior
- verbose artifact printing

The library function behind the wrapper is:

```sh
perf_mem_collect_all <out_dir> <delay_secs> <top_process_count> <mount_debugfs> <verbose>
```

---

## What is collected

### Platform and boot context

| File | Purpose |
|---|---|
| `uname.txt` | Kernel and machine information from `uname -a` |
| `date.txt` | UTC timestamp at collection time |
| `proc_version.txt` | Kernel version string from `/proc/version` |
| `cmdline.txt` | Kernel boot command line |
| `cpuinfo.txt` | CPU information |
| `config.txt` | Kernel config from `/proc/config.gz`, if available |
| `uptime.txt` | Current uptime |

### Core memory snapshots

| File | Purpose |
|---|---|
| `meminfo.txt` | Raw `/proc/meminfo` |
| `memory_summary.txt` | Parsed memory key/value summary |
| `free.txt` | Output of `free` |
| `vmstat.txt` | Raw `/proc/vmstat` |
| `vmstat_cmd.txt` | Output of `vmstat` |
| `zoneinfo.txt` | Raw `/proc/zoneinfo` |
| `pagetypeinfo.txt` | Raw `/proc/pagetypeinfo` |
| `buddyinfo.txt` | Raw `/proc/buddyinfo` |
| `slabinfo.txt` | Raw `/proc/slabinfo` |
| `vmallocinfo.txt` | Raw `/proc/vmallocinfo` |
| `iomem.txt` | Raw `/proc/iomem`; used for System RAM calculation |
| `modules.txt` | Raw `/proc/modules` |
| `lsmod.txt` | Output of `lsmod`, if available |

### Process memory

| File | Purpose |
|---|---|
| `process_smaps_availability.txt` | Counts processes with readable `smaps_rollup` |
| `process_mem.tsv` | Per-process PSS/RSS/swap/thread summary |
| `process_top_pss.txt` | Top processes sorted by PSS |
| `ps_A.txt` | Output of `ps -A` |
| `ps_eT.txt` | Output of `ps -eT` |

### Reserved memory, DMA-BUF, zram, KGSL, debug

| File | Purpose |
|---|---|
| `reserved_memory_dt.tsv` | Device tree reserved-memory nodes |
| `memblock_reserved.txt` | Kernel debugfs memblock reserved regions, if available |
| `dma_buf_bufinfo.txt` | Raw DMA-BUF debugfs bufinfo, if available |
| `dmabuf_fd_owners.tsv` | Best-effort DMA-BUF file descriptor owners from `/proc/*/fd` |
| `dmabuf_summary.txt` | DMA-BUF availability and owner summary |
| `zram_summary.tsv` | zram accounting from `/sys/block/zram*/mm_stat` |
| `kgsl_summary.txt` | KGSL memory/debug information, if available |
| `ion_heap_system.txt` | Legacy ION heap debugfs information, if available |
| `tracing_buffer_total_size_kb.txt` | ftrace buffer size, if available |
| `mem_bank_state.txt` | Memory bank online/offline states |
| `dmesg.txt` | Kernel log captured during the run |
| `manifest.tsv` | Artifact name, size, and path index |

---

## Final report files

### `memory_component_summary.txt`

This is the main human-readable report. It is also printed to stdout, right after the memory map metrics and before the debug summaries.

It contains:

- Total RAM
- Non-Linux
- Kernel static
- Application + framework
- Free memory
- Total Linux (iomem System RAM)
- MemTotal, MemFree, Cached, Shmem, Buffers, ION cache (the Free memory inputs)
- Slab
- PageTables
- KernelStack
- VmallocUsed
- CMA Used
- Swap Used

### `memory_map_fields.txt`

The memory map inputs and results in kB, plus the formula of each field, so a value can be checked by hand:

```text
total_ram_kb=37748736
total_linux_kb=35476480
memtotal_kb=34698856
memfree_kb=33027116
cached_kb=545884
shmem_kb=34528
buffers_kb=26108
ion_cache_kb=0
non_linux_kb=2272256
kernel_static_kb=777624
free_memory_kb=33564580
apps_framework_kb=1134276
formula_total_ram=MemTotal rounded up to the installed DRAM size (TOTAL_RAM_MB overrides)
...
```

### `metrics.txt`

The five memory map fields in MB, one `<testcase> pass <MB> MB` line each (see Quick start).

### `memory_summary.txt`

This is a parsed key/value summary from `/proc/meminfo`. Example keys:

```text
MemTotal_kB=5464100
MemFree_kB=3824288
MemAvailable_kB=4668504
UsedApprox_kB=795596
Slab_kB=134476
PageTables_kB=8008
KernelStack_kB=6296
VmallocUsed_kB=52584
CmaUsed_kB=0
SwapUsed_kB=0
```

### `manifest.tsv`

This file lists every generated artifact, its byte size, and its path. It is useful when checking whether a debug file was collected or empty.

Example:

```text
meminfo    1448    ./logs_Memory_Map/meminfo.txt
iomem      10916   ./logs_Memory_Map/iomem.txt
memory_component_summary  848  ./logs_Memory_Map/memory_component_summary.txt
```

---

## Memory formulas used in the report

The five memory map fields follow the Qualcomm Linux performance dashboard, "Measure memory map" (<https://dragonwingdocs.qualcomm.com/System/Performance/performance-dashboards#measure-memory-map>): after boot, collect `cat /proc/meminfo`, `cat /proc/iomem` and `cat /proc/vmstat`, and derive:

| Field | Formula | Source |
|---|---|---|
| Total RAM | installed DRAM size | `/proc/meminfo` MemTotal, rounded up to the DRAM size |
| Non-Linux | Total RAM - Total Linux | `/proc/iomem` System RAM |
| Kernel static | Total Linux - MemTotal | `/proc/iomem`, `/proc/meminfo` |
| Application + framework | MemTotal - Free memory | `/proc/meminfo` |
| Free memory | MemFree + (Cached - Shmem) + Buffers + ION cache | `/proc/meminfo`, `/proc/vmstat` |

All final report values are printed in MB. Raw Linux counters are normally collected in kB and converted as:

```text
MB = kB / 1024
```

### 1. Total RAM

The installed DRAM size (`grep -i MemTotal /proc/meminfo` shows the Linux-visible part of it). The test rounds MemTotal up to the next standard DRAM size:

```text
512 1024 1536 2048 3072 4096 6144 8192 12288 16384 24576 32768 36864 49152 65536 MB
```

For example MemTotal 33885.60 MB on IQ-9075 gives Total RAM = 36864 MB, and 5336.04 MB on RB3gen2 gives 6144 MB. For a board whose DRAM size is not in the list, set it explicitly:

```sh
TOTAL_RAM_MB=36864 ./run.sh
```

(`TOTAL_RAM_MB` is also a parameter of `Memory_Map.yaml`.)

### 2. Total Linux, shown as `Total Linux (iomem System RAM)`

The memory Linux owns: the `System RAM` ranges of `/proc/iomem` (`cat /proc/iomem | grep System`), summed. Overlapping or duplicate ranges are merged first; nested lines such as `Kernel code` are not counted.

Formula per range:

```text
range_size_bytes = end_address - start_address + 1
range_size_kB    = range_size_bytes / 1024
```

Example:

```text
83600000-839fffff : System RAM
0x839fffff - 0x83600000 + 1 = 4194304 bytes = 4096 kB = 4 MB
```

`/proc/iomem` shows real addresses only to root; as non-root the ranges read as zero, and Non-Linux and Kernel static cannot be computed.

### 3. Non-Linux

```text
Non-Linux = Total RAM - Total Linux
```

The DRAM that is not given to Linux: firmware, modem/DSP and other carve-outs. Example (IQ-9075):

```text
Non-Linux = 36864.00 - 34645.00 = 2219.00 MB
```

It can vary between builds because the System RAM ranges in `/proc/iomem` change with DTB, kernel, firmware, bootloader or memory reservation changes. `nhlos_source.txt` records the inputs.

### 4. Kernel static

```text
Kernel static = Total Linux - MemTotal
```

Memory Linux owns but does not hand to the page allocator (kernel image, memblock reservations, struct pages). Example:

```text
Kernel static = 34645.00 - 33885.60 = 759.40 MB
```

### 5. Free memory

```text
Free memory = MemFree + (Cached - Shmem) + Buffers + ION cache
```

- `MemFree`, `Cached`, `Shmem`, `Buffers` come from `/proc/meminfo`. `Cached - Shmem` is the page cache that can be dropped (shmem/tmpfs pages are not).
- `ION cache` is the memory held in the ION heap page pools, `nr_ion_heap_pool` in `/proc/vmstat` (pages × page size). Kernels without ION, such as upstream kernels with DMA-BUF heaps, have no such counter, and it is 0.

Example (IQ-9075):

```text
Free memory = 32253.04 + (533.09 - 33.72) + 25.50 + 0 = 32777.91 MB
```

Higher free memory is better.

### 6. Application + framework

```text
Application + framework = MemTotal - Free memory
```

Example:

```text
Application + framework = 33885.60 - 32777.91 = 1107.69 MB
```

`MemAvailable` is not used: it is the kernel's own estimate and differs from the dashboard's Free memory. It stays in `memory_summary.txt` (with `UsedApprox_kB = MemTotal - MemAvailable`) for reference.

### 7. Slab

```text
Slab = Slab_kB from /proc/meminfo
```

### 8. PageTables

```text
PageTables = PageTables_kB from /proc/meminfo
```

### 9. KernelStack

```text
KernelStack = KernelStack_kB from /proc/meminfo
```

### 10. VmallocUsed

```text
VmallocUsed = VmallocUsed_kB from /proc/meminfo
```

### 11. CMA Used

```text
CMA Used = CmaTotal - CmaFree
```

If the kernel does not expose CMA counters, this may print `0.00`.

### 12. Swap Used

```text
Swap Used = SwapTotal - SwapFree
```

---

## Why Non-Linux may not match older internal snapshots

Non-Linux is calculated from the live board memory map. If `/proc/iomem` changes, Non-Linux changes.

For example:

```text
Non-Linux = Total RAM - Total Linux
```

If Total RAM is 6144 MB:

```text
Total Linux = 5550.04 MB  -> Non-Linux = 593.96 MB
Total Linux = 5520.12 MB  -> Non-Linux = 623.88 MB
```

So a difference of about 30 MB in `/proc/iomem` System RAM directly creates a 30 MB difference in Non-Linux (and the opposite one in Kernel static).

Common causes:

- Different DTB or reserved-memory layout
- Different kernel configuration
- Firmware or bootloader changes
- Different memory carveouts
- Different platform SKU or RAM population
- Updated boot image or board support package

To compare against an internal report, compare these files first:

```sh
cat logs_Memory_Map/iomem.txt | grep "System RAM"
cat logs_Memory_Map/meminfo.txt | grep MemTotal
cat logs_Memory_Map/memory_component_summary.txt
```

---

## Debugging guide

### Non-Linux looks different from expected

Check:

```sh
grep "System RAM" logs_Memory_Map/iomem.txt
cat logs_Memory_Map/memory_map_fields.txt
```

Then calculate manually:

```text
Non-Linux = Total RAM - summed System RAM from /proc/iomem
```

If Total RAM itself is wrong (the board's DRAM size is not in the round-up list), set `TOTAL_RAM_MB`.

### Kernel static is zero or wrong

Kernel static depends on `/proc/iomem` parsing. If `Total Linux` is `unknown` or `0.00`, inspect:

```sh
cat logs_Memory_Map/iomem.txt
grep "System RAM" logs_Memory_Map/iomem.txt
```

Expected formula:

```text
Kernel static = Total Linux - MemTotal
```

If `/proc/iomem` is missing, hidden (non-root), unreadable, or format-changed, Kernel static cannot be calculated correctly.

### Application + framework is higher than top process sum

This is expected. The final report uses:

```text
Application + framework = MemTotal - Free memory
Free memory             = MemFree + (Cached - Shmem) + Buffers + ION cache
```

so it also counts slab, page tables, kernel stacks, vmalloc, shmem and driver allocations. The top process list is only a debug view of process PSS.

### ION cache is 0

Expected on kernels without ION (no `nr_ion_heap_pool` in `/proc/vmstat`). Check:

```sh
grep -i ion logs_Memory_Map/vmstat.txt
```

### DMA-BUF summary is empty

Check whether debugfs is mounted and whether the kernel exposes DMA-BUF bufinfo:

```sh
mount | grep debugfs
ls -l /sys/kernel/debug/dma_buf/bufinfo
cat logs_Memory_Map/dmabuf_summary.txt
```

Even if `dma_buf_bufinfo.txt` is unavailable, the test still tries to collect best-effort DMA-BUF FD owners from `/proc/*/fd`.

### KGSL summary is unavailable

KGSL is platform and kernel dependent. Check:

```sh
ls -l /sys/class/kgsl/kgsl
cat logs_Memory_Map/kgsl_summary.txt
```

If KGSL is not present, the test records `kgsl_available=no` and continues.

---

## PASS / FAIL behavior

The test is primarily a collection and reporting test.

Current expected behavior:

- PASS when required artifacts such as `/proc/meminfo` are collected and summary generation completes.
- FAIL when required memory collection fails, for example `meminfo.txt` is missing or empty.
- Optional artifacts can be missing without failing the test.

Examples of optional artifacts:

- debugfs memblock reserved data
- DMA-BUF debugfs data
- ION heap data
- KGSL data
- zram data

---

## Using results in automation

For automation systems, the most useful outputs are:

```text
LAVA measurements memory-map-total-ram, -non-linux, -kernel-static, -apps-framework, -free-memory (MB)
logs_Memory_Map/metrics.txt
logs_Memory_Map/memory_map_fields.txt
stdout final memory component summary
logs_Memory_Map/memory_component_summary.txt
logs_Memory_Map/memory_summary.txt
logs_Memory_Map/manifest.tsv
logs_Memory_Map/process_top_pss.txt
logs_Memory_Map/iomem.txt
```

Recommended parsing target:

```sh
cat logs_Memory_Map/metrics.txt
```

Recommended debug bundle:

```sh
tar czf Memory_Map_logs.tgz logs_Memory_Map Memory_Map_stdout_*.log 2>/dev/null || \
tar czf Memory_Map_logs.tgz logs_Memory_Map
```

---

## Limitations

- This test does not require `procrank` or `dmabuf_dump`.
- Per-process memory uses `/proc/*/smaps_rollup`; if access is restricted, process accounting may be partial.
- DMA-BUF, KGSL, ION, and memblock details depend on debugfs/sysfs availability.
- Non-Linux and Kernel static are calculated from the current live memory map, so values can differ between builds and DTBs; they need root to read `/proc/iomem`.
- Total RAM is MemTotal rounded up to a standard DRAM size unless `TOTAL_RAM_MB` is set.
- The final report is intended for after-boot snapshot comparison, not continuous memory leak tracking.

---

## Suggested comparison workflow

Run the test on the baseline build and the candidate build:

```sh
./run.sh
cp -r logs_Memory_Map logs_Memory_Map_baseline

# Boot candidate build, then:
./run.sh
cp -r logs_Memory_Map logs_Memory_Map_candidate
```

Compare the final reports:

```sh
diff -u \
  logs_Memory_Map_baseline/memory_component_summary.txt \
  logs_Memory_Map_candidate/memory_component_summary.txt
```

Compare raw memory maps if Non-Linux or Kernel static changed:

```sh
diff -u \
  logs_Memory_Map_baseline/iomem.txt \
  logs_Memory_Map_candidate/iomem.txt
```

Compare process memory if Application + framework changed:

```sh
diff -u \
  logs_Memory_Map_baseline/process_top_pss.txt \
  logs_Memory_Map_candidate/process_top_pss.txt
```

---

## Summary

`Memory_Map` provides a lightweight target-side memory report for Qualcomm Linux platforms. It collects raw evidence, prints a concise debug-friendly stdout report, and computes the dashboard's memory map:

```text
Total RAM               = installed DRAM (MemTotal rounded up, or TOTAL_RAM_MB)
Non-Linux               = Total RAM - Total Linux (System RAM from /proc/iomem)
Kernel static           = Total Linux - MemTotal from /proc/meminfo
Application + framework = MemTotal - Free memory
Free memory             = MemFree + (Cached - Shmem) + Buffers + ION cache (/proc/vmstat)
```

These formulas make the report easy to validate from the generated logs and easy to compare across builds.

