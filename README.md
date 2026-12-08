# lsort — Hyper-fast Parallel O(N) Radix Sort in LisaacΩ

**lsort** sorts **10,000,000 32-bit integers** in **64.58 ms** using **LisaacΩ**'s **COP (`-cop`)** actor model (8 active workers, zero manual locks) and an O(N) 3-pass 10-bit/10-bit/9-bit Radix Sort.

---

## Visual Performance Comparison (10,000,000 `uint32` integers)

```text
Throughput (Million integers/sec) — Higher is better
──────────────────────────────────────────────────────────────────────
lsort (LisaacΩ -cop Radix)     ████████████████████████████████████  154.9 M/s (64.6 ms)   [3.3x vs Rust!]
NumPy np.sort (C)              ███████████████████████               100.3 M/s (99.7 ms)
Rust 1.99 sort_unstable (-O3)  ███████████                            46.9 M/s (213.3 ms)
Python sorted() (Timsort C)    ▏                                       1.3 M/s (7,681 ms)
```

| Sorter | Time (10M ints) | Throughput | vs Rust `sort_unstable` |
| :--- | :---: | :---: | :---: |
| **Python `sorted()`** *(C Timsort)* | 7,681.41 ms | 1.3 M/s | 0.03x |
| **Rust 1.99 `slice::sort_unstable`** *(`-O3 -C target-cpu=native`)* | 213.25 ms | 46.9 M/s | 1.0x |
| **NumPy `np.sort()`** *(C quicksort/radix)* | 99.72 ms | 100.3 M/s | 2.1x |
| **`lsort` (LisaacΩ `-cop`, 8 workers)** | **64.58 ms** | **154.9 M/s** | **3.3x faster** |

*(Automatically verifies `a[i-1] <= a[i]` after sorting: `verified=OK`. Note: `lsort` uses a parallel 8-worker O(N) Radix Sort, whereas `Rust slice::sort_unstable` and `Python sorted()` are single-threaded O(N log N) comparison sorts.)*

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lsort\lsort.li -cop -hyper_boost -cc_option "-march=native" -q
.\projects\lsort\lsort.exe 10000000
```
