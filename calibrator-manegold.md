# Calibrator v0.9e — Stefan Manegold (Original)

> **Source**: `code-refs/calibrator-manegold.c` (1241 lines)
> **Author**: Stefan Manegold (`Stefan.Manegold@cwi.nl`)
> **License**: BSD 4-clause (lines 2–38)

## Overview

The Calibrator is a single-file ANSI C tool for **automatic detection of cache and TLB hierarchy parameters** — sizes, line sizes, associativities, and latencies — via pointer-chasing memory latency measurement. It sweeps a 2D grid of `(range, stride)` pairs, measures access latency for each, and applies a plateau/jump detection algorithm to identify cache level boundaries. Results are reported to stdout and as gnuplot scripts for visualization.

**Methodology**: Two-pass measurement — first a "throughput" pass (100 chases per loop body via `HUNDRED` macro) and then a "latency" pass (1 chase + 100 arithmetic fill operations via `ONEx` macro). The difference isolates pure miss latency from loop/replacement overhead.

---

## Core Mechanics

### Pointer-Chasing Linked List Construction

**Lines 178–190** in `loads()`:

```c
for (i = stride; i < range; i += stride);   // find last valid offset
i -= stride;
for (; i >= 0; i -= stride) {               // walk backwards
    p = (char **)&array[i];
    if (i < stride)
        next = &array[range - stride];       // element 0 wraps to last
    else
        next = &array[i - stride];           // normal: point to previous
    *p = next;
}
```

- **Circular singly-linked list** embedded in a flat `char` array.
- Each offset `i` (multiples of `stride`) stores a `char*` pointing to `i - stride`.
- Element at offset 0 wraps to `array[range - stride]`, closing the cycle.
- Traversal goes forward through memory: `0 → stride → 2*stride → … → range-stride → 0`.
- A commented-out forward construction exists at lines 170–175.

### Stride & Range Sweep

- **Range**: sweeps from `MINRANGE` (1024 bytes) up to `maxrange`, at 3 sub-steps per power-of-2 (factors 0.75, 1.0, 1.25 — lines 301–310).
- **Stride**: auto-detected maximum via EPSILON1 convergence (lines 279–292), then swept downward halving to `minstride` = `sizeof(char*)`.
- **Spots** accessed per measurement = `range / stride`.

### Timing

- **Time source**: `gettimeofday()` on Unix (lines 105–114), `timeGetTime()` on Win32 (lines 85–95). Returns microseconds via `now()`.
- **Adaptive iteration count** (MINTIME mechanism, lines 208–245): starts `j=1`, doubles `j` until elapsed time exceeds `MINTIME` (~10ms, adjusted to 10× clock resolution at line 1131).
- **Best-of-3**: `NUMTRIES=3` valid trials; minimum time kept (lines 223–225, 241–243).

### Unrolled Chase Macros

| Line | Macro | Expansion | Purpose |
|------|-------|-----------|---------|
| 192 | `ONE` | `p = (char **)*p;` | Single pointer dereference |
| 193 | `TEN` | `ONE` ×10 | 10 unrolled chases |
| 194 | `HUNDRED` | `TEN` ×10 | 100 unrolled chases (throughput path) |
| 200 | `FILL` | `p++; p--; …` ×5 pairs | 10 no-op pointer ops (delay filler) |
| 201–202 | `ONEx` | `ONE` + `FILL` ×10 | 1 chase + 100 fill ops (latency path) |

### Plateau/Jump Detection Algorithm

Implemented in `analyzeCache()` (lines 484–648) and `analyzeTLB()` (lines 660–827).

**Data structures**:
- `draft[0..3]`: 4 `cacheInfo` structs recording boundary markers (start/body/end of plateau, start of next level).
- `last[LENPLATEAU]`: sliding window of 3 timing values for plateau confirmation.
- `a`: counter into `last[]`; when `a == 0`, plateau is confirmed.

**Phase 1 — Building a plateau** (lines 559–582):
- Requires `LENPLATEAU` (3) consecutive readings within **EPSILON4** (1.0 cycle absolute).
- Test: `fabs(CYperIt(time1) - CYperIt(last[LENPLATEAU-1])) <= 1.0`.

**Phase 2 — Detecting the jump** (lines 543–558):
- After plateau confirmed, watches for a jump: `fabs(CYperIt(time1) - CYperIt(last[LENPLATEAU-1])) >= 1.0`.
- `draft[2]` records last pre-jump point; `draft[3]` records first post-jump point.

**Phase 3 — Refining line size** (lines 512–541):
- Scans across strides using **EPSILON1** (10% relative): `fabs(time1 - last[a]) / time1 < 0.1`.
- Smallest stride still hitting the plateau = cache line size.

**Phase 4 — Post-processing** (lines 605–633):
- Merges levels with `log10(latency)` difference ≤ 0.3.
- Finds exact boundary via maximum timing first-difference in transition region.

### Epsilon Summary

| Constant | Value | Line | Test Type |
|----------|-------|------|-----------|
| `EPSILON1` | 0.1 | 58 | Relative (10%) — plateau continuity across strides |
| `EPSILON4` | 1.0 | 62 | Absolute (1 cycle) — jump detection across ranges |
| `EPSILON2` | 0.04 | 61 | Commented out — alternative relative jump test |
| `EPSILON3` | 2.0 | 59 | Commented out — alternative absolute plateau test |

---

## Codebase Map

### Macros

| Line | Name | Value | Purpose |
|------|------|-------|---------|
| 49 | `VERSION` | `"0.9e"` | Version string |
| 51 | `NUMLOADS` | `100000` | Loads per measurement iteration |
| 52 | `REDUCE` | `10` | Divisor for ONEx mode iterations |
| 53 | `NUMTRIES` | `3` | Best-of-N trials |
| 54 | `MINRANGE` | `1024` | Minimum range (bytes) |
| 55 | `MAXLEVELS` | `9` | Max cache/TLB levels |
| 56 | `LENPLATEAU` | `3` | Consecutive stable readings for plateau |
| 70 | `lng` | `long` | Integer type alias |
| 71 | `dbl` | `float` | **Float, not double** — limits precision |
| 155 | `NSperIt(t)` | `(((dbl)(t)) / (((dbl)NUMLOADS) / 1000.0))` | Microseconds → ns/iteration |
| 156 | `CYperIt(t)` | `(((dbl)((t) * MHz)) / ((dbl)NUMLOADS))` | Microseconds → cycles/iteration |

### Global Variables

| Line | Name | Type | Purpose |
|------|------|------|---------|
| 73 | `MINTIME` | `long` | Min measurement duration (μs); init 10000, adjusted at line 1131 |
| 103 | `oldtp` | `struct timeval` | gettimeofday baseline |
| 158 | `use_result_dummy` | `long` | Non-static global sink for optimizer defeat |

### Structs

| Lines | Name | Key Fields |
|-------|------|------------|
| 476–482 | `cacheInfo` | `levels`, `size[9]`, `linesize[9]`, `latency1[9]`, `latency2[9]` |
| 650–658 | `TLBinfo` | `levels`, `shift`, `mincachelines`, `entries[9]`, `pagesize[9]`, `latency1[9]`, `latency2[9]` |

### Functions

| Lines | Signature | Purpose |
|-------|-----------|---------|
| 105–114 | `lng now(void)` | gettimeofday elapsed microseconds |
| 119–129 | `void ErrXit(char *format, ...)` | Fatal error + exit |
| 131–134 | `lng round(dbl x)` | Rounding (shadows C99 `round()`) |
| 136–140 | `char last(char *s)` | Last char of string |
| 142–153 | `lng bytes(char *s)` | Parse size string ("32M" → bytes) |
| 159 | `void use_pointer(void *result)` | Accumulate ptr into `use_result_dummy` |
| 161–260 | `lng loads(char *array, lng range, lng stride, lng MHz, FILE *fp, int delay)` | **Core benchmark**: builds linked list, runs chase, returns best time |
| 262–356 | `lng** runCache(char *array, lng maxrange, lng minstride, lng MHz, FILE *fp, lng *maxstride)` | Cache sweep driver |
| 358–474 | `lng** runTLB(char *array, lng maxrange, lng minstride, lng shift, lng mincachelines, lng MHz, FILE *fp, lng *maxstride)` | TLB sweep driver |
| 484–648 | `cacheInfo* analyzeCache(lng **result1, lng **result2, lng MHz)` | Plateau/jump detection for cache |
| 660–827 | `TLBinfo* analyzeTLB(lng **result1, lng **result2, lng shift, lng mincachelines, lng MHz)` | Plateau/jump detection for TLB |
| 829–923 | `void plotCache(cacheInfo*, lng**, lng, char*, FILE*, lng)` | Generate gnuplot script for cache |
| 925–1019 | `void plotTLB(TLBinfo*, lng**, lng, char*, FILE*, lng)` | Generate gnuplot script for TLB |
| 1021–1031 | `void printCPU(cacheInfo*, lng, lng)` | Print CPU/L1 info to stdout |
| 1033–1055 | `void printCache(cacheInfo*, lng)` | Print cache hierarchy to stdout |
| 1057–1086 | `void printTLB(TLBinfo*, lng)` | Print TLB hierarchy to stdout |
| 1088–1095 | `lng getMINTIME()` | Measure clock resolution |
| 1097–1240 | `int main(int ac, char **av)` | Entry point: parse args, run sweeps, analyze, output |

### CLI

```
calibrator <MHz> <size>[k|M|G] <filename> [<align>] [<maxCstride>]
```

- `MHz`: CPU clock speed (user-provided).
- `size`: Maximum memory range.
- `filename`: Base name for `.data` and `.gp` output files.
- `align` (optional): Page-offset alignment.
- `maxCstride` (optional): Force maximum cache stride.

### Output Files

1. `<fn>.cache-replace-time.data` — raw cache throughput data
2. `<fn>.cache-miss-latency.data` — raw cache latency data
3. `<fn>.cache-replace-time.gp` — gnuplot script (PostScript)
4. `<fn>.cache-miss-latency.gp` — gnuplot script (PostScript)
5. `<fn>.TLB-miss-latency.data` — raw TLB data
6. `<fn>.TLB-miss-latency.gp` — gnuplot script (PostScript)

---

## Pitfalls & Mitigations

### What IS Done

| Mitigation | How | Lines |
|------------|-----|-------|
| Prevent dead-code elimination | `use_result_dummy` is non-static global; `use_pointer()` accumulates final `p` | 158–159, 216, 235 |
| Minimum timing window | `MINTIME` enforced; measurement retried with doubled `j` if too short | 217–219, 236–238 |
| Clock resolution calibration | `getMINTIME()` measures granularity; MINTIME ≥ 10× granularity | 1088–1095, 1131 |
| Min-of-N | Best of `NUMTRIES=3` valid trials | 223–225, 241–243 |
| Page alignment | Array aligned to page boundary (with optional user offset) | 1118–1128 |
| Two measurement modes | `delay=0` (throughput) vs `delay=1` (latency); difference isolates miss penalty | 208–245 |
| Loop unrolling | `HUNDRED` (100 chases) and `ONEx` (1 chase + 100 fills) reduce loop overhead | 192–202 |

### What is NOT Done

| Missing Mitigation | Impact |
|--------------------|--------|
| **No `volatile`** | `p` is `register char **p` (line 163). Data dependency chain (`p = *p`) prevents reordering in practice, but no formal guarantee. |
| **No compiler barriers / asm fences** | No `__asm__ volatile`, no `_mm_mfence()`, no `rdtsc`. |
| **No prefetch defeat** | Linked list is a simple forward-striding circular pattern — **trivially prefetchable** by HW stride prefetchers. Modern CPUs will detect and prefetch this pattern. |
| **No NUMA awareness** | No `numactl`, `mbind()`, or topology detection. |
| **No hugepage support** | Uses `malloc()` with 4KB pages. |
| **No page coloring** | No control over physical page placement. |
| **No CPU pinning** | No `sched_setaffinity()`. |
| **No frequency scaling** | Relies on user-provided MHz; no warm-up or cpufreq detection. |
| **No `mlockall()`** | Memory can be swapped out during measurement. |
| **`dbl` is `float`** | Line 71: 32-bit float limits timing precision. Could cause false plateau/jump detections. |
| **`round()` shadows C99** | Line 131: custom `round()` conflicts with `<math.h>` on C99+ compilers. |

---

## Notable Design Details

1. **Two-pass cache measurement** (lines 1138, 1144): Cache measured twice — throughput then latency. The difference reveals pure miss penalty vs. replacement overhead.
2. **Stride auto-detection** (lines 279–292): Doubles stride until timing converges within EPSILON1 (10%). The converged stride is where the working set fits entirely in L1.
3. **Result matrix encoding** (line 318): Dimensions packed as `(y << 24) | x` in `result[0][0]`.
4. **Sub-power-of-2 range sampling** (lines 301–310): 3 points per octave (0.75×, 1.0×, 1.25× each power of 2) for finer boundary detection.
5. **TLB stride = s + shift** (line 374): Ensures each access hits a different cache line AND page for TLB isolation.
6. **TLB "best stride" voting** (lines 454–468): Each range votes for the stride with maximum timing; majority stride used for analysis.
7. **Level merging** (line 608): Adjacent levels merged if `log10(latency)` difference ≤ 0.3 (latencies must differ by ~2×).
8. **Boundary refinement** (lines 611–627): Within transition region, finds the range with maximum timing jump as the exact cache size boundary.
