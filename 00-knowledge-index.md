# Knowledge Base Index

This knowledge base documents design patterns, techniques, code locations, mathematical formulas, and pitfalls extracted from 5 memory characterization tools and 1 academic paper in this repository.

---

## Codebase References

### [calibrator-manegold.md](calibrator-manegold.md) — Calibrator v0.9e (Original)
Stefan Manegold's original single-file C tool for automatic cache/TLB hierarchy detection via pointer-chasing latency measurement with EPSILON-based plateau/jump detection and gnuplot visualization. The reference implementation from which the two forks derive.

### [calibrator-fukien.md](calibrator-fukien.md) — Calibrator (fukien-alpha Fork)
Wentao Huang's minimal modernization patch fixing `getpagesize()` deprecation, `round()` C99 conflict, and `<unistd.h>` inclusion for contemporary Linux compatibility. Algorithm is byte-for-byte identical to Manegold; only 3 functional lines changed.

### [calibrator-magsilva.md](calibrator-magsilva.md) — Calibrator (magsilva Fork)
Marco Aurelio Graciotto Silva's fork that **removed all gnuplot I/O**, dramatically improving measurement accuracy. Adds CPU frequency auto-detection via sysfs and free memory detection via `/proc/meminfo`. Upgrades floating-point precision from `float` to `double`. Linux-only.

### [lmbench.md](lmbench.md) — lmbench Memory Characterization Suite
The most comprehensive tool in the collection. Features a multi-layered prefetch defeat mechanism (Fisher-Yates page shuffle + bit-reversal intra-page randomization + word rotation), a sophisticated multi-process benchmp framework with pipe-based synchronization, platform-specific CPU pinning, page coloring mitigation, and up to 16-way memory-level parallelism measurement.

### [tinymembench.md](tinymembench.md) — tinymembench Bandwidth & Latency Benchmark
Practical bandwidth and latency benchmark with hand-written assembly kernels for x86-SSE2, ARM-NEON, AArch64, and MIPS32. Uses a novel LCG PRNG-based latency measurement (`seed |= zerobuffer[addr]` trick) instead of pointer chasing, anti-aliased buffer allocation with complementary bit patterns, and hugepage-aware testing with `MADV_HUGEPAGE`/`MADV_NOHUGEPAGE`.

## Papers

### [xray-paper.md](xray-paper.md) — X-Ray: Automatic Hardware Parameter Measurement
Cornell paper (Yotov, Pingali, Stodghill, 2005) introducing a formal framework for cache parameter detection. Key innovations: Theorem 1 (compact/non-compact sequences) enabling binary-search-based cache detection, the `switch(volatile)` anti-optimization technique, and algorithms for measuring CPU frequency, instruction latency/throughput, register counts, and cache capacity/associativity/block-size. Does NOT cover TLB or bandwidth.

---

## Cross-Cutting Themes

### Pointer-Chasing Techniques
- **Simple stride**: Calibrator (all 3 variants) — circular linked list with fixed forward stride. Trivially prefetchable.
- **Randomized**: lmbench — bit-reversal permutation within pages + Fisher-Yates shuffle across pages. Most sophisticated prefetch defeat.
- **LCG PRNG**: tinymembench — computed random addresses via linear congruential generator. No pre-built linked list.
- **Pointer chase for cache probing**: X-Ray — pseudo-random order to defeat stride prefetchers.

### Timing Approaches
- **gettimeofday()**: All tools (Calibrator, lmbench, tinymembench).
- **Adaptive iteration count**: Calibrator (MINTIME doubling), lmbench (BENCH_INNER proportional/8× scaling), tinymembench (doubling until 0.5s), X-Ray (doubling until t_min).
- **Minimum selection**: Calibrator (best-of-3), lmbench (TRIES=11, sorted insertion, save_minimum), tinymembench (min of up to 10 repeats).

### Compiler Optimization Defeat
- **Non-static global sink**: Calibrator (`use_result_dummy`, non-static `long`).
- **Volatile sink**: lmbench (`static volatile uint64 use_result_dummy`), tinymembench (`static volatile uint32_t dummy`).
- **`switch(volatile)`**: X-Ray — prevents case elimination, reordering, and dead-code removal.
- **`__attribute__((noinline))`**: tinymembench — prevents inlining that would reveal zero-buffer.
- **`volatile` destination**: tinymembench C benchmarks — all stores go through `volatile int64_t *dst`.

### Cache Hierarchy Detection
- **Plateau/jump heuristic**: Calibrator (EPSILON1/EPSILON4 thresholds, draft[0..3] state machine).
- **Latency ratio threshold**: lmbench (THRESHOLD=1.5 for cache, 1.15 for TLB).
- **Formal binary search**: X-Ray (Theorem 1 compact/non-compact with provable bounds).

### What Each Tool Measures

| Capability | Calibrator | lmbench | tinymembench | X-Ray |
|-----------|-----------|---------|-------------|-------|
| Cache latency | Yes | Yes | Yes | Yes |
| Cache sizes | Yes (auto) | Yes (auto) | No (manual) | Yes (auto) |
| Cache line size | Yes (auto) | Yes (auto) | No | Yes (auto) |
| Cache associativity | No | No | No | Yes |
| TLB parameters | Yes (auto) | Yes (auto) | No | No |
| Bandwidth | No | Yes | Yes (assembly) | No |
| MLP | No | Yes (1-16 chains) | Yes (dual read) | No |
| CPU frequency | No (user input) | No | No | Yes (auto) |
| Register counts | No | No | No | Yes |
| Instruction latency/throughput | No | Indirect | No | Yes |
| Hugepage awareness | No | No | Yes | No |
| Multi-arch assembly | No | No | Yes (x86/ARM/AArch64/MIPS) | No |
