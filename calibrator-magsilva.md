# Calibrator — magsilva Fork (v0.9e)

> **Source**: `code-refs/calibrator-magsilva/calibrator.c` (1138 lines)
> **Original Author**: Stefan Manegold
> **Fork Author**: Marco Aurelio Graciotto Silva (`magsilva@gmail.com`)
> **License**: BSD 4-clause (lines 1–37), unchanged from Manegold

## Overview

The magsilva fork is a more substantial modification of Manegold's Calibrator. Its key insight, documented in the README, is that **removing all gnuplot I/O operations dramatically improved measurement accuracy** — the tool went from consistently guessing cache sizes wrong (usually one order of magnitude too low) to getting them right every time. The fork also adds CPU frequency and free memory auto-detection, uses `double` instead of `float` for calculations, and strips all Windows support.

**Core algorithm**: The pointer-chasing latency sweep and EPSILON-based plateau/jump detection are preserved from the original. The changes are in I/O, type precision, and convenience features.

---

## Core Mechanics

The core measurement mechanics are identical to the Manegold original — see [calibrator-manegold.md](calibrator-manegold.md) for full details. Key preserved elements:

- Backward-constructed circular pointer-chase linked list (lines 346–360)
- `HUNDRED`/`ONEx` unrolled chase macros (lines 380–391)
- `gettimeofday()` timing with adaptive MINTIME (lines 111–122, 1004–1011)
- Best-of-`NUMTRIES=3` minimum selection
- Plateau/jump detection via EPSILON1 (0.1) / EPSILON4 (1.0) with draft[0..3] state machine (lines 653–784 for cache, 801–943 for TLB)
- Two-pass throughput + latency measurement

---

## Codebase Map

### Key Differences from Manegold/Fukien

#### Major Changes

| Change | Details |
|--------|---------|
| **Gnuplot I/O removed** | `plotCache()` and `plotTLB()` functions deleted entirely. `FILE *fp` parameter removed from `loads()`, `runCache()`, `runTLB()`. No `.data` or `.gp` files generated. This is the change that fixed accuracy. |
| **Auto-detection added** | `guess_cpu_frequency()` (line 153) reads `/sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq`. `guess_free_memory()` (line 162) parses `/proc/meminfo` via `bsearch()` over `mem_table_struct`. Tool can now run with **zero arguments**. |
| **`dbl` → `double`** | The `dbl` typedef (`#define dbl float`) is removed. All calculations use `double` (64-bit) instead of `float` (32-bit). **Precision improvement.** |
| **Windows support removed** | No `#ifdef WIN32`, no `timeGetTime()`. Linux-only. |
| **Conditional compilation removed** | All `#ifdef EPSILON1/2/3/4` blocks replaced with direct EPSILON1/EPSILON4 code paths. `#ifdef DEBUG` blocks removed. |

#### Minor Changes

| Change | Details |
|--------|---------|
| Macro renames | `NSperIt` → `NanosecondsPerIteration` (line 74), `CYperIt` → `ClocksPerIteration` (line 75) |
| `lng` typedef removed | Uses `long` directly everywhere |
| `FABS` macro removed | Uses `fabs()` and `labs()` directly |
| `last()` function removed | Inlined as `s[strlen(s)-1]` (line 311) |
| `round()` uses C99 version | No custom `round()`; prints with `%3f` instead of `%3ld` |
| Extensive comments added | Nearly every function has explanatory English comments |
| Uses `getpagesize()` | Not `sysconf(_SC_PAGESIZE)` (unlike fukien fork) |

### New Structs and Functions

| Lines | Signature | Purpose |
|-------|-----------|---------|
| 79–82 | `struct mem_table_struct` | `{ char *name; unsigned long *slot; }` — for `/proc/meminfo` parsing |
| 124–126 | `int compare_mem_table_structs(const void *a, const void *b)` | Comparator for `bsearch()` |
| 129–148 | `unsigned long proc_get_freq_kernel(unsigned int cpu)` | Reads CPU freq (kHz) from sysfs |
| 153–157 | `unsigned long guess_cpu_frequency(void)` | Returns MHz from `proc_get_freq_kernel(0) / 1000` |
| 162–289 | `long guess_free_memory(void)` | Parses `/proc/meminfo`, returns `MemFree` in bytes |

### Preserved Functions

| Lines | Signature | Changes |
|-------|-----------|---------|
| 111–122 | `long now(void)` | Same gettimeofday logic |
| 294–304 | `void ErrXit(char *format, ...)` | Same |
| 309–320 | `long bytes(char *s)` | Simplified (no `last()`) |
| 328–330 | `void use_pointer(void *result)` | Same |
| 335–459 | `long loads(char *array, long range, long stride, long MHz, int delay)` | **`FILE *fp` parameter removed** |
| 461–543 | `long** runCache(char *array, long maxrange, long minstride, long MHz, long *maxstride)` | **`FILE *fp` parameter removed** |
| 545–650 | `long** runTLB(...)` | **`FILE *fp` parameter removed** |
| 653–784 | `cacheInfo* analyzeCache(long **result1, long **result2, long MHz)` | Same algorithm |
| 801–943 | `TLBinfo* analyzeTLB(...)` | Same algorithm |
| 789–798 | `void printCPU(cacheInfo*, long, long)` | Same |
| 946–972 | `void printCache(cacheInfo*, long)` | Same |
| 975–1002 | `void printTLB(TLBinfo*, long)` | Same |
| 1004–1011 | `long getMINTIME(void)` | Same |
| 1013–1136 | `int main(int ac, char **av)` | Supports 0 args via auto-detection |

### Deleted Functions (vs. Manegold)

- `plotCache()` — gnuplot cache visualization
- `plotTLB()` — gnuplot TLB visualization
- `last()` — string utility
- `round()` — custom rounding

### Macros

| Line | Name | Value | Notes |
|------|------|-------|-------|
| 56 | `VERSION` | `"0.9e"` | Kept as 0.9e |
| 58–63 | `NUMLOADS`, `REDUCE`, `NUMTRIES`, `MINRANGE`, `MAXLEVELS`, `LENPLATEAU` | Same as original | Unchanged |
| 65 | `EPSILON1` | `0.1` | Hardcoded (no `#ifdef`) |
| 66 | `EPSILON4` | `1.0` | Hardcoded (no `#ifdef`) |
| 77 | `MEMINFO_FILE` | `"/proc/meminfo"` | **New** |
| 84 | `MAX_LINE_LEN` | `255` | **New** |
| 74 | `NanosecondsPerIteration(t)` | Same formula as `NSperIt` | **Renamed**, uses `double` |
| 75 | `ClocksPerIteration(t)` | Same formula as `CYperIt` | **Renamed**, uses `double` |

### Structs

| Lines | Name | Notes |
|-------|------|-------|
| 88–94 | `cacheInfo` | Moved to near top (was inline in Manegold) |
| 96–104 | `TLBinfo` | Moved to near top |

### CLI

```
calibrator [<MHz> <size>[k|M|G]]
```

- **Zero arguments**: auto-detects MHz via sysfs, size via `/proc/meminfo`.
- **Two arguments**: user-provided MHz and size.
- No filename argument (no file output).

### Build

**Makefile** (14 lines):
- `CC = gcc`, `OPTS = -O2 -std=c99 -D_DEFAULT_SOURCE`, `LIBS = -lm`
- Also has `build-fuzzer` target using clang with ASan/UBSan/fuzzer sanitizers.

---

## Pitfalls & Mitigations

### Inherited from Manegold (Still Present)

- No `volatile` on pointer `p` (declared `register char **p`, line 336)
- No compiler barriers or asm fences
- No prefetch defeat (simple forward-striding circular list)
- No NUMA awareness, hugepage support, or CPU pinning
- No `mlockall()` / memory pinning

### Fixed vs. Manegold

| Issue | Fix |
|-------|-----|
| `dbl` is `float` (32-bit) | **Fixed** — uses `double` (64-bit) throughout |
| Gnuplot I/O corrupting accuracy | **Fixed** — all file I/O removed |
| `round()` C99 conflict | **Fixed** — uses standard C99 `round()` |

### New Issues

| Issue | Impact |
|-------|--------|
| `guess_free_memory()` reads `MemFree` only | Does not account for buffers/cached memory. May underestimate available memory, causing too-small working sets. |
| `guess_cpu_frequency()` reads CPU 0 only | Wrong on heterogeneous (big.LITTLE) systems. |
| No error handling if sysfs absent | `proc_get_freq_kernel` returns 0 → division by zero in `ClocksPerIteration`. |
| `NOABS` macro references undefined `dbl` | Dead code (line 70), but would fail if invoked. |
| Uses `getpagesize()` (not `sysconf`) | Still using the deprecated function (unlike fukien fork). |

---

## README & TODO

**README** (`code-refs/calibrator-magsilva/README`, 40 lines):
- Key quote: "It always guesses wrong the cache size, usually one order less" (about original with gnuplot I/O).
- Key quote: After removing I/O, "the results were amazing: it got the cache and TLB sizes correctly, always!"
- Context: Written for a university cache-detection assignment.
- Build: `make` → `./calibrator [MHz] [memory]`.

**TODO** (`code-refs/calibrator-magsilva/TODO`, 1 line):
- `- Detect memory leaks at calibrator (use 'valgrind').`
