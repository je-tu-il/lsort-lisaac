# lsort — Hyper-fast Parallel O(N) Radix Sort in LisaacΩ

**lsort** sorts **10,000,000 32-bit integers** in **69.51 ms** using **LisaacΩ**'s **COP (`-cop`)** actor model (8 active workers, zero manual locks) and an O(N) 3-pass 10-bit/10-bit/9-bit Radix Sort.

---

## Visual Performance Comparison (10,000,000 `uint32` integers)

```text
Throughput (Million integers/sec) — Higher is better
──────────────────────────────────────────────────────────────────────
lsort (LisaacΩ -cop Radix)  ████████████████████████████████████  143.9 M/s (69.5 ms)   [110x vs Python!]
NumPy np.sort (C)           █████████████████████████             100.3 M/s (99.7 ms)
Python sorted() (Timsort C) ▏                                       1.3 M/s (7,681 ms)
```

| Sorter | Time (10M ints) | Throughput | Speedup vs Python |
| :--- | :---: | :---: | :---: |
| **Python `sorted()`** *(C Timsort)* | 7,681.41 ms | 1.3 M/s | 1.0x |
| **NumPy `np.sort()`** *(C quicksort/radix)* | 99.72 ms | 100.3 M/s | 77.0x |
| **`lsort` (LisaacΩ `-cop`, 8 workers)** | **69.51 ms** | **143.9 M/s** | **110.5x** |

*(Automatically verifies `a[i-1] <= a[i]` after sorting: `verified=OK`.)*

---

## Build & Run

From `Lisaac/`:

```powershell
# Compile with COP concurrency + -hyper_boost (-O3) + native arch
.\bin\lisaac.exe projects\lsort\lsort.li -cop -hyper_boost -cc_option "-march=native" -q

# Run (number of integers, default 10,000,000)
.\projects\lsort\lsort.exe 10000000
```
