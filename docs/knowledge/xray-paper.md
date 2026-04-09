# X-Ray: Automatic Hardware Parameter Measurement

> **Source**: `papers/X-ray.pdf`
> **Authors**: Kamen Yotov, Keshav Pingali, Paul Stodghill (Cornell University)
> **Year**: 2005
> **Companion Paper**: "Automatic measurement of memory hierarchy parameters" (SIGMETRICS'05)

## Overview

X-Ray is a portable framework, entirely in ANSI C'89, for automatically measuring hardware parameters needed by self-optimizing computing systems (ATLAS, FFTW, SPIRAL). It introduces:

1. **The `switch(volatile)` anti-optimization technique** — a novel method to prevent compiler optimizations while still allowing register allocation.
2. **Theorem 1** — a formal characterization of compact/non-compact address sequences enabling cache parameter detection via binary search.
3. **Algorithms for measuring**: CPU frequency, instruction latency/throughput, register counts, cache capacity/associativity/block-size.
4. Extensive validation on 11 platforms showing more accurate and complete results than lmbench v3.0-a4.

**Key distinction from other tools**: X-Ray uses formal mathematical reasoning (Theorem 1) for cache parameter detection, rather than curve-fitting or plateau/jump heuristics.

---

## Core Mechanics

### The `switch(volatile)` Trick (Core Innovation)

The central anti-optimization technique:

```c
measure_S(R) {
    initialize;
    volatile int v = 0;
    switch (v) {
    case 0:
        i = R/U;
        ts = now();
    loop:
        case 1: S;
        case 2: S;
        ...
        case U: S;
        if (--i) goto loop;
        te = now();
        if (!v) return te - ts;
    }
    use;
}
```

**Why it works**:
1. `v` is `volatile` — compiler must read from memory, cannot determine which case is selected at compile time.
2. All case blocks are potential control flow targets — compiler cannot combine, reorder, or eliminate any.
3. At runtime, case 0 always executes, falling through all cases — achieving loop unrolling (U copies of statement S).
4. The `initialize` and `use` statements copy to/from `volatile` variables, preventing dead-code elimination.

### CPU Frequency Measurement

**Assumption**: Dependent integer additions execute at 1 per cycle (holds for most processors).

**Nano-benchmark**: `S = <p0 = p0 + p1, <p0, p1 : int>>`

**Formula**:
```
F_CPU = 1000 / time(S)    [MHz, time in nanoseconds]
```

**Caveat**: Pentium 4 Xeon with double-pumped ALUs reports 2× actual frequency (INT ADD latency = 0.5 cycles). Relative measurements remain correct.

### Instruction Latency

**Definition**: Cycles from dispatch until result available to dependent instructions.

**Nano-benchmark**: `S_{O,T} = <p0 = O(p0, p1), <p0, p1 : T>>`

**Formula**:
```
L_{O,T} = time(S_{O,T}) * F_CPU / 1000    [cycles]
```

### Instruction Throughput

**Definition**: Rate (in cycles) at which CPU can issue independent instructions of a type.

**Two-phase algorithm**:

**Phase 1 — Grow N (ILP via independent variable streams, B=1)**:
```
N ← 2
while time(S_{O,T,N,1}) / time(S_{O,T,N-1,1}) > 1 - ε:
    N ← N + 1
```

**Phase 2 — Grow B (ILP within case labels, for VLIW)**:
```
B ← 2; N ← N - 1
while time(S_{O,T,N*B,B}) / B) / (time(S_{O,T,N*(B-1),B-1}) / (B-1)) > 1 - ε:
    B ← B + 1
```

**Final**: `TP_{O,T} = (time(S_{O,T,N*(B-1),B-1}) / (B-1)) * F_CPU / 1000`

### Register Count Measurement

**Nano-benchmark**:
```
S_{T,N} = p_{i%N} = p_{i%N} + p_{(i+N-1)%N},  <p0..pN : T>
```

When N exceeds available registers, variables spill to memory and execution time jumps.

**Algorithm**: Exponential search (double N until performance drops), then binary search in [N/2, N).

**Key insight**: Measures "available" registers (what the compiler allocates), not architectural registers. Compilers reserve registers for SP, FP, etc. This is what self-optimizing software actually needs.

---

## Theorem 1: Compact/Non-Compact Sequences

> **Theorem 1.** Consider a cache with parameters `<A, B, C>` and a sequence `W = <m0, S, N>` (N addresses starting at m0, stride S = 2^σ).
>
> **(a)** W is **compact** iff `N ≤ Nc = A × ⌊T/S⌋` where `T = C/A` (stride of cache).
>
> **(b)** W is **non-compact** iff `N ≥ Nnc = (A+1) × ⌊T/S⌋`

**Definitions**:
- **A** = associativity, **B** = block size, **C** = capacity, **T = C/A** = size of each way
- **Compact**: every access is a cache hit (avg time ≈ l_hit)
- **Non-compact**: every access is a cache miss (avg time ≈ l_miss)
- **Semi-compact**: neither (some hits, some misses)

**Interpretation**: As stride S grows, the maximum compact sequence length decreases, bottoming out at A. The minimum non-compact length decreases to A+1.

---

## Cache Parameter Detection Algorithms

### Capacity and Associativity

Uses Theorem 1 with doubling strides and binary search:

```
S ← 1; N ← 1

// Phase 1: Find initial non-compact N at S=1
while is_compact(<m0, S, N>):
    N ← 2 × N

// Phase 2: Double stride, binary search for smallest non-compact N
repeat:
    S ← 2 × S
    N_old ← N
    N ← min{N' ∈ [1, N_old] : NOT is_compact(<m0, S, N'>)}  // binary search
until N == N_old

A ← N - 1
C ← (S/2) × A
```

When N stabilizes, asymptotic limit reached: `A = N - 1`, `C = (S/2) × A`.

### Block (Line) Size

For cache with stride T and associativity A:

- `<m0, T, 2A>` is non-compact (exceeds associativity in one set).
- Split as `D = <m0, T, A> ∪ <m0 + C + δ, T, A>`.
- When `0 ≤ δ < B`: both halves map to same set → D is non-compact.
- When `δ ≥ B`: different sets → D is compact.

**Algorithm**: Exponential search for smallest δ making D compact → `δ = B`.

### `is_compact()` Implementation

Compares measured average access time for a sequence against l_hit. Close to l_hit → compact.

Sequences use **pointer chasing** in pseudo-random order to defeat hardware stride prefetchers.

---

## Mathematical Formulas

### CPU Frequency
```
F_CPU = 1000 / time(S)    [MHz]
```

### Instruction Latency
```
L_{O,T} = time(S_{O,T}) × F_CPU / 1000    [cycles]
```

### Cache Compactness Thresholds
```
Compact:      N ≤ A × ⌊T/S⌋
Non-compact:  N ≥ (A+1) × ⌊T/S⌋
```

### Cache Parameters from Stabilized Search
```
A = N_stabilized - 1
C = (S_stabilized / 2) × A
T = C / A
```

### lmbench Normalization (for comparison)
```
f_lmb = 1000 / c_lmb           [MHz]
latency_cycles = l_lmb / c_lmb
throughput = l_lmb / p_lmb
```

---

## Comparison with lmbench v3.0-a4

| Parameter | lmbench | X-Ray |
|-----------|---------|-------|
| Register count (I32, F32, F64) | Not measured | Measured |
| FMA existence | Not measured | Measured |
| FPU existence | Not measured | Measured |
| Cache associativity | Not measured | Measured |
| Cache block size | Some platforms | All platforms |
| Cache capacity | Some platforms | All platforms |
| Instruction throughput | "Parallelism" (indirect) | Direct measurement |
| Portability | Failed on some (`!os`) | All 11 platforms |

### Accuracy Advantages

- **Itanium 2**: lmbench ADD I32 throughput = 0.469 cycles (actual 0.167); X-Ray = 0.169. lmbench off by 3×.
- **R12000**: lmbench L1 block size = 32 bytes (actual 16); X-Ray = 16.
- **AMD Athlon/Opteron**: X-Ray correctly exposes cache exclusion behavior — reports effective combined L1+L2 capacity, which is what tiling optimizations need.

---

## Pitfalls & Mitigations

### What IS Done

| Mitigation | Mechanism |
|------------|-----------|
| Prevent compiler optimization | `switch(volatile)` technique — compiler cannot determine case, cannot eliminate/reorder |
| Prevent dead-code elimination | Variables initialized from and stored back to `volatile` variables |
| Prevent prefetching | Pointer-chasing in pseudo-random order for cache measurements |
| Loop unrolling | U copies of S per loop body via case fall-through |
| Adaptive timing | Double repetitions until elapsed ≥ t_min (default 0.25s) |
| Handle exclusive caches | Correctly reports effective combined capacity (AMD) |
| Pure ANSI C'89 | Maximum portability |

### What is NOT Done

| Missing | Impact |
|---------|--------|
| **TLB parameters** | Not measured |
| **Instruction cache** | Not measured |
| **Cache replacement policy** | Not measured |
| **Bandwidth** | Not measured |
| **Instruction bundling (VLIW)** | Not fully explored |
| **Lower-level caches on non-Linux** | Requires super-pages; only Linux implemented |
| **Pentium 4 frequency** | Reports 2× actual due to double-pumped ALU |
| **Register count underestimates** | Measures compiler-available, not architectural (by design) |

---

## Experimental Results Summary

Tested on 11 platforms: UltraSPARC IIIi, R12000, Power 3, Pentium 4 Xeon, Itanium 2, Athlon MP, Opteron 240, ARM SA1110, xScale PXA250, Xtensa LX, MIPS R4400.

### Key Findings

- **L1 Cache Capacity**: Matched actual on all 11 platforms.
- **L1 Associativity**: Matched all except Power 3 (129 vs 128) and AMD exclusion (by design).
- **L1 Block Size**: Matched all; lmbench got R12000 wrong.
- **Register Counts**: Generally correct; integer underestimated (measures usable, not architectural).
- **AMD Cache Exclusion**: Correctly reported L1+L2 effective capacity (e.g., Opteron: 1088KB = 64KB L1 + 1024KB L2).
- **Xtensa Reconfiguration**: Successfully re-measured after adding functional units and changing cache config — demonstrating utility for configurable processors.

### Notable Anomalies

- **Pentium 4**: 6097 MHz reported (actual 3060) due to 0.5-cycle INT ADD. Internally consistent.
- **Power 3**: "Integer FMA" detected — ISA has no FMA, but hardware achieves equivalent throughput. Useful for optimization.
- **MIPS R4400**: INT MUL latency 15 cycles (actual 12) — includes hi/lo register transfer overhead. Reflects actual usable latency.
