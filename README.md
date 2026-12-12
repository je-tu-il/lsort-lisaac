# lsort — Hyper-fast Parallel O(N) Radix Sort in LisaacΩ

> [!IMPORTANT]
> **Fair comparison with Rust (2026-12-12).** The earlier figures here (3.3x faster than Rust (on the hub; Rust used single-threaded `sort_unstable`)) did not use the same algorithm and tuning on both sides. A Rust port with the same kernel, threads and SIMD gives: Lisaac 221 ms vs Rust 237 ms (median of 10 interleaved runs), i.e. **a tie (within ±10 %)**. Note that the hot path of this project is C written inline in the Lisaac file.
> Details: https://github.com/je-tu-il/lisaac-vs-rust-honest-benchmark

**lsort** sorts **10,000,000 32-bit integers** in **57.05 ms** using **LisaacΩ**'s **COP (`-cop`)** actor model (8 active workers, zero manual locks) and an O(N) 3-pass 10-bit/10-bit/9-bit Radix Sort.

---

## Visual Performance Comparison (10,000,000 `uint32` integers)

### 1. Equal Footing (Same 8-Thread Parallel Radix Sort Algorithm)
```text
Throughput (Million integers/sec) — Higher is better
──────────────────────────────────────────────────────────────────────
Rust 1.99 Parallel Radix (8 threads)  ████████████████████████████████████  183.9 M/s (54.38 ms)
lsort (LisaacΩ -cop Radix, 8 workers) ██████████████████████████████████▌   175.3 M/s (57.05 ms)  [Within 5%!]
```

### 2. Baseline Standard-Library Sorts (Single-Thread O(N log N))
```text
NumPy np.sort (C)                     ████████████████████                  100.3 M/s (99.72 ms)
Rust 1.99 sort_unstable (-O3)         █████████                              46.9 M/s (213.25 ms)
Python sorted() (Timsort C)           ▏                                       1.3 M/s (7,681 ms)
```

*(Automatically verifies `a[i-1] <= a[i]` after sorting: `verified=OK`.)*

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lsort\lsort.li -cop -hyper_boost -cc_option "-march=native" -q
.\projects\lsort\lsort.exe 10000000
```
