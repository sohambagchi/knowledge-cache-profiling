# Calibrator — fukien-alpha Fork

> **Source**: `code-refs/calibrator-fukien/calibrator.c` (1242 lines)
> **Original Author**: Stefan Manegold
> **Fork Maintainer**: Wentao Huang (`huangwentao@u.nus.edu`, NUS)
> **Repository**: https://github.com/fukien/calibrator
> **License**: Modified BSD 4-clause (lines 1–39)

## Overview

The "fukien-alpha" fork of Manegold's Calibrator v0.9e is a **minimal modernization patch** that fixes compilation issues on contemporary Linux systems while preserving the original algorithm byte-for-byte. The fork addresses three specific compatibility problems: deprecated `getpagesize()`, custom `round()` conflicting with C99 `<math.h>`, and missing `<unistd.h>`.

The core measurement algorithm — pointer-chasing latency sweeps, EPSILON-based plateau/jump detection, and two-pass throughput/latency measurement — is **completely unchanged** from the Manegold original. Gnuplot output is retained.

---

## Core Mechanics

All core mechanics are identical to the Manegold original. See [calibrator-manegold.md](calibrator-manegold.md) for full details on:

- Pointer-chasing linked list construction (lines 180–192)
- Stride & range sweep logic
- `HUNDRED`/`ONEx` unrolled chase macros (lines 194–207)
- `gettimeofday()` timing with adaptive MINTIME (lines 105–114)
- Best-of-`NUMTRIES=3` minimum selection
- Plateau/jump detection via EPSILON1/EPSILON4 with draft[0..3] state machine
- Two-pass measurement (throughput + latency)

---

## Codebase Map

### Key Differences from Manegold (Complete List)

There are exactly **3 functional changes** and several cosmetic/attribution changes:

#### Functional Changes

| Line(s) | Change | Reason |
|---------|--------|--------|
| 47 | `#include <unistd.h>` uncommented | Required for `sysconf(_SC_PAGESIZE)` |
| 131–136 | Custom `round()` function **commented out** | Conflicts with C99 `<math.h>` `round()` on modern compilers |
| 269, 366, 1108 | `getpagesize()` → `sysconf(_SC_PAGESIZE)` | `getpagesize()` deprecated/unavailable on some modern Linux (e.g., musl libc) |

#### Attribution/Cosmetic Changes

| Line(s) | Change |
|---------|--------|
| 2–4 | Version: `"0.9e"` → `"fukien-alpha"`; added "currently maintained by" |
| 7 (Manegold) | `"No warranties."` line **removed** |
| 13–26 | License clauses reformatted; clause 3 adds Huang; clause 4 cites fukien |
| 49 | `#define VERSION "fukien-alpha"` |
| 322–323, 419–420 | Data file headers updated to fukien attribution |
| 841–842, 908–909, 937–938, 1004–1005 | Gnuplot script attribution strings updated |
| 1110 | Startup banner updated |
| 1241 | `return(0)` → `return 0` |

### Macros (Unchanged)

All algorithmic macros are identical to Manegold:

| Line | Name | Value |
|------|------|-------|
| 51 | `NUMLOADS` | `100000` |
| 52 | `REDUCE` | `10` |
| 53 | `NUMTRIES` | `3` |
| 54 | `MINRANGE` | `1024` |
| 55 | `MAXLEVELS` | `9` |
| 56 | `LENPLATEAU` | `3` |
| 58 | `EPSILON1` | `0.1` |
| 62 | `EPSILON4` | `1.0` |
| 70 | `lng` | `long` |
| 71 | `dbl` | `float` |

### Functions (All Preserved)

| Lines | Signature | Notes |
|-------|-----------|-------|
| 105–114 | `lng now(void)` | Unchanged |
| 119–129 | `void ErrXit(char *format, ...)` | Unchanged |
| 131–136 | `lng round(dbl x)` | **Commented out** |
| 138–142 | `char last(char *s)` | Unchanged |
| 144–155 | `lng bytes(char *s)` | Unchanged |
| 161 | `void use_pointer(void *result)` | Unchanged |
| 163–262 | `lng loads(...)` | Unchanged |
| 264–358 | `lng** runCache(...)` | `sysconf(_SC_PAGESIZE)` at line 269 |
| 360–476 | `lng** runTLB(...)` | `sysconf(_SC_PAGESIZE)` at line 366 |
| 486–650 | `cacheInfo* analyzeCache(...)` | Unchanged |
| 662–829 | `TLBinfo* analyzeTLB(...)` | Unchanged |
| 831–925 | `void plotCache(...)` | Attribution strings only |
| 927–1021 | `void plotTLB(...)` | Attribution strings only |
| 1023–1033 | `void printCPU(...)` | Unchanged |
| 1035–1057 | `void printCache(...)` | Unchanged |
| 1059–1088 | `void printTLB(...)` | Unchanged |
| 1090–1097 | `lng getMINTIME()` | Unchanged |
| 1099–1242 | `int main(int ac, char **av)` | `sysconf` at line 1108; banner at line 1110 |

### Structs (Unchanged)

| Lines | Name |
|-------|------|
| 478–484 | `cacheInfo` |
| 652–660 | `TLBinfo` |

### CLI (Unchanged)

```
calibrator <MHz> <size>[k|M|G] <filename> [<align>] [<maxCstride>]
```

---

## Pitfalls & Mitigations

Identical to Manegold original — see [calibrator-manegold.md](calibrator-manegold.md#pitfalls--mitigations).

**Summary**: No `volatile`, no compiler barriers, no prefetch defeat, no NUMA/hugepage/CPU-pinning awareness, `dbl` is `float` (32-bit precision).

The `round()` conflict with C99 is **fixed** in this fork (commented out at lines 131–136).

---

## README Summary

**File**: `code-refs/calibrator-fukien/README.md` (57 lines)

- Purpose: modernization patch for compatibility with Linux kernel ≥ 4.11.0.
- Fixed: `GetHz` issues and header compatibility problems.
- Build: CMake-based (`mkdir build && cd build && cmake .. && make`).
- Usage: `./calibrator [MHz] [size] [filename]` — same 3 required arguments.
- Provides BibTeX citation entry (`@misc{calibrator_fukien, ...}`, year 2021).
