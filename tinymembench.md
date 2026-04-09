# tinymembench — Bandwidth & Latency Benchmark

> **Source**: `code-refs/tinymembench/` (16 files)
> **Key Files**: `main.c`, `util.c`, `util.h`, `asm-opt.c`, `asm-opt.h`, `x86-sse2.S`, `aarch64-asm.S`, `arm-neon.S`, `mips-32.S`
> **Author**: Siarhei Siamashka
> **License**: MIT

## Overview

tinymembench is a practical bandwidth and latency benchmark with **hand-written assembly kernels** for x86-SSE2, ARM-NEON, AArch64, and MIPS32. Its most distinctive features are:

1. **LCG PRNG-based latency measurement** instead of traditional pointer chasing — the `seed |= zerobuffer[addr]` trick creates a data dependency through a zero-filled buffer.
2. **Anti-aliased buffer allocation** using complementary bit patterns (`0xAAAAAAAA`/`0x55555555`) to prevent cache set conflicts between src/dst buffers.
3. **Architecture-specific assembly** ensuring measured instructions match exactly what's tested (no compiler variability).
4. **Hugepage awareness** with explicit `MADV_HUGEPAGE`/`MADV_NOHUGEPAGE` to separate TLB effects.
5. **Dual random read test** for memory-level parallelism measurement.

Reports peak (maximum) bandwidth and minimum latency, with standard-deviation-based early termination.

---

## Core Mechanics

### LCG PRNG Latency Measurement

**`random_read_test()`** (`main.c:203–275`):

The core latency benchmark uses a Linear Congruential Generator instead of pointer chasing:

```c
// Three LCG iterations per access (lines 245-250):
seed = seed * 1103515245 + 12345;
v = (seed >> 16) & 0xFF;              // bits [7:0]
seed = seed * 1103515245 + 12345;
v |= (seed >> 8) & 0xFF00;            // bits [15:8]
seed = seed * 1103515245 + 12345;
v |= seed & 0x7FFF0000;               // bits [30:16]

// The critical anti-optimization line (line 251):
seed |= zerobuffer[v & addrmask];
```

**Why `seed |= zerobuffer[addr]` works**: The buffer is filled with zeros (`memset(buffer, 0, size)` at `main.c:404`), so the OR is a no-op at runtime. But the compiler cannot prove this (the function receives `char *zerobuffer` as a parameter and is `__attribute__((noinline))` at line 203). The CPU must stall on the memory load because the next LCG iteration depends on `seed`, which depends on the load result. This creates a **serialized chain of dependent loads** — exactly like pointer chasing, but without pre-constructing a linked list.

**Additional anti-optimization safeguards**:
- `static volatile uint32_t dummy` (line 209): final `seed` stored to volatile (line 273).
- `__attribute__((noinline))` (line 203): prevents inlining that would reveal the buffer is zeros.
- ARM inline assembly path (lines 211–242): uses `.rept 16` unrolled `mla` instructions, opaque to compiler.

**Baseline subtraction** (`main.c:406–419`): Run with `nbits=1` (address mask = 1, only bytes 0–1 accessed = always in L1). Measured time = pure ALU overhead. Subtracted at line 447: `t = t_after - t_before - t_noaccess`.

### LCG vs. Pointer Chasing

| Aspect | tinymembench LCG | Traditional Pointer Chase |
|--------|-----------------|--------------------------|
| Setup cost | None | O(n) to build linked list |
| Access pattern | Pseudo-random (uniform over power-of-2) | Pre-determined stride or permutation |
| Data dependency | `seed \|= memory[addr]` (zero-buffer trick) | `ptr = *ptr` (load result IS next address) |
| ALU overhead | 3 multiplies + shifts per access (subtracted via baseline) | Minimal (single dereference) |
| Prefetch defeat | Hard to predict (computed address) | Stride prefetchers can detect patterns |
| MLP testing | Explicit dual-read test | Typically single chain only |

### Dual Random Read (`main.c:277–367`)

`random_dual_read_test` generates two independent addresses from 5 LCG iterations, performs two loads. Tests whether the memory subsystem can handle **multiple outstanding requests** (memory-level parallelism). Second address XOR'd with first (`v1 ^= v2`, line 341) for some independence.

### Bandwidth Measurement

**`bandwidth_bench_helper()`** (`main.c:79–152`):

**Direct mode** (`use_tmpbuf=0`, lines 115–121): Calls benchmark function on full 32 MiB buffer repeatedly.

**2-pass mode** (`use_tmpbuf=1`, lines 104–113): Copies in 2048-byte chunks through a small temp buffer, simulating L1-mediated transfer. Can be faster than direct copy on systems with poor hardware prefetching.

**Adaptive timing** (lines 98–124): Inner loop count starts at 1, doubles until elapsed ≥ 0.5 seconds.

**Statistical convergence** (lines 127–139):
- Tracks `maxspeed`, running sum/sum-of-squares.
- After 3+ samples, if std-dev < 0.1% of max: early termination.
- Up to `MAXREPEATS=10` iterations.

---

## Anti-Aliased Buffer Allocation

**`alloc_four_nonaliased_buffers()`** (`util.c:319–364`):

Allocates up to 4 buffers from a single `malloc` with carefully chosen offsets:

```c
int antialias_pattern_mask = (ALIGN_PADDING - 1) & ~(CACHE_LINE_SIZE - 1);
// = 0xFFF80 — bits that select cache sets within 1 MiB
```

| Buffer | Offset Pattern | Masked Value |
|--------|---------------|--------------|
| buf1 | `0xAAAAAAAA` | `0xAAA80` |
| buf2 | `0x55555555` | `0x55500` |
| buf3 | `0xCCCCCCCC` | `0xCCC80` |
| buf4 | `0x33333333` | `0x33300` |

Complementary bit patterns (`0xAA` vs `0x55`, `0xCC` vs `0x33`) ensure buffers map to **maximally different cache sets** on set-associative caches. This prevents src/dst/tmp buffers from evicting each other's cache lines.

Constants: `ALIGN_PADDING = 0x100000` (1 MiB, line 311), `CACHE_LINE_SIZE = 128` (line 312).

---

## Assembly Benchmark System

### Dispatch Architecture (`asm-opt.c`)

**`bench_info` struct** (`asm-opt.h:29–34`):
```c
typedef struct {
    const char *description;
    int use_tmpbuf;
    void (*f)(int64_t *, int64_t *, int);
} bench_info;
```

All benchmarks (C, libc, assembly) share the same function signature: `void f(int64_t *dst, int64_t *src, int size)`.

**CPU feature detection** (`asm-opt.c:30–120`): Reads `/proc/cpuinfo` on Linux; uses CPUID inline assembly for x86 SSE2 detection.

### x86-SSE2 Assembly (`x86-sse2.S`, 251 lines)

All routines use Intel syntax (line 26), portable register convention via macro (lines 31–53).

**Representative routines**:

| Lines | Function | Instructions | Bytes/iter |
|-------|----------|-------------|------------|
| 115–130 | `aligned_block_copy_sse2` | `movdqa` load + `movdqa` store | 64 |
| 132–147 | `aligned_block_copy_nt_sse2` | `movdqa` load + `movntdq` store (non-temporal) | 64 |
| 149–166 | `aligned_block_copy_pf32_sse2` | `prefetchnta` + `movdqa` load + `movntdq` store | 64 |
| 223–234 | `aligned_block_fill_sse2` | `movdqa` store (pattern loaded once) | 64 |
| 236–247 | `aligned_block_fill_nt_sse2` | `movntdq` store (non-temporal fill) | 64 |
| 77–93 | `aligned_block_copy_movsb` | `rep movsb` (CPU microcode) | varies |
| 95–113 | `aligned_block_copy_movsd` | `rep movsd` | varies |

**SSE2 copy pattern** (lines 117–128):
```asm
movdqa  xmm0, [SRC + 0]     ; load 4 × 16 bytes
movdqa  xmm1, [SRC + 16]
movdqa  xmm2, [SRC + 32]
movdqa  xmm3, [SRC + 48]
movdqa  [DST + 0],  xmm0    ; store 4 × 16 bytes
movdqa  [DST + 16], xmm1
movdqa  [DST + 32], xmm2
movdqa  [DST + 48], xmm3
add     SRC, 64              ; advance
add     DST, 64
sub     SIZE, 64
jg      0b
```
All loads before all stores — allows load pipelining. `PREFETCH_DISTANCE = 256` (line 29) for prefetched variants.

### AArch64 Assembly (`aarch64-asm.S`, 185 lines)

- `ldp`/`stp` (load/store pair): 16 bytes per pair with GP registers, 32 bytes with Q-registers.
- `stnp` for non-temporal stores (lines 152–172).
- `ld1`/`st1` for NEON: `ld1 {v0.16b, v1.16b, v2.16b, v3.16b}, [SRC]` = 64 bytes in one instruction.
- Prefetch distance: 320 bytes (vs. 256 on x86).
- Rich prefetch hints: `pldl2strm` (L2, streaming) vs `pldl1keep` (L1, keep).

### ARM 32-bit NEON (`arm-neon.S`, 475 lines)

- Dedicated read benchmarks (`aligned_block_read_neon`, lines 43–220) with `vadd.u32` accumulation.
- Dual-stream reads testing bus bandwidth.
- VLD1/VST1 with alignment hints (`:256`).
- Backward copy variants.
- Fallback paths: ARMv5TE (VFP + `pld`), ARMv4 (`stmia` store-multiple).
- 128 bytes/iteration (vs. 64 on x86).

### MIPS32 (`mips-32.S`, 183 lines)

- Scalar only — no SIMD. 32-bit `lw`/`sw` instructions.
- 16 scalar registers (`$t0-$t7`, `$s0-$s7`) for 64 bytes/iter.
- `PREF` instruction for cache hints.
- Manual delay slot management (`.set noreorder`).

---

## C Benchmark Implementations (`util.c:31–297`)

All C functions cast destination to `volatile int64_t *dst` to prevent store elimination.

| Lines | Function | Strategy |
|-------|----------|---------|
| 31–56 | `aligned_block_copy` | Forward, interleaved 64B load/store |
| 58–85 | `aligned_block_copy_backwards` | Backward walk |
| 91–120 | `aligned_block_copy_backwards_bs32` | Backward walk, forward within 32B blocks |
| 126–155 | `aligned_block_copy_backwards_bs64` | Backward walk, forward within 64B blocks |
| 157–184 | `aligned_block_copy_pf32` | With `__builtin_prefetch` every 32 bytes |
| 186–212 | `aligned_block_copy_pf64` | With `__builtin_prefetch` every 64 bytes |
| 214–231 | `aligned_block_fill` | Fill with single value, 64B/iter |
| 239–257 | `aligned_block_fill_shuffle16` | Shuffled write order within 16B blocks |
| 259–277 | `aligned_block_fill_shuffle32` | Shuffled within 32B blocks |
| 279–297 | `aligned_block_fill_shuffle64` | Shuffled within 64B blocks |

Shuffle-fill variants test write-combining buffer behavior with out-of-order stores.

---

## Result Reporting

### Bandwidth: Peak (Maximum)

```c
if (speed > maxspeed) maxspeed = speed;  // main.c:131-132
return maxspeed;                          // main.c:151
```
Rationale: system noise only reduces bandwidth, never increases it.

### Latency: Minimum

```c
if (n == 1 || t < min_t) min_t = t;     // main.c:453-454
printf("... %6.1f ns ...", min_t * 1e9 / count);  // main.c:477
```
Same rationale: noise only adds latency.

### Standard Deviation Early Termination

Both bandwidth and latency break after 3+ samples if std-dev < 0.1% of peak/min:
```c
s = sqrt((s0 * s2 - s1 * s1) / (s0 * (s0 - 1)));
if (s < maxspeed / 1000.) break;  // main.c:136-138
```

---

## Pitfalls & Mitigations

### What IS Done

| Mitigation | Mechanism | Location |
|------------|-----------|----------|
| **Prevent store elimination** | `volatile int64_t *dst` cast in all C benchmarks | `util.c:35,62,95,130,161,190,218,243,263,283` |
| **Prevent dead-code** | `static volatile uint32_t dummy` for latency seed | `main.c:209,283` |
| **Prevent inlining** | `__attribute__((noinline))` on latency functions | `main.c:203,277` |
| **Anti-aliased buffers** | Complementary bit-pattern offsets (0xAA/0x55/0xCC/0x33) | `util.c:319–364` |
| **Hugepage control** | `MADV_HUGEPAGE`/`MADV_NOHUGEPAGE` + 4 MiB alignment | `main.c:394–398` |
| **Cache associativity** | Random offset within allocation per test size | `main.c:436–442` |
| **Assembly guarantees** | Hand-written ISA-specific kernels | `x86-sse2.S`, `aarch64-asm.S`, etc. |
| **Warmup** | One call before timing | `main.c:97` |
| **Statistical convergence** | Std-dev early termination, max/min selection | `main.c:127–139,453–474` |
| **Baseline subtraction** | L1-only LCG overhead measured and subtracted | `main.c:406–419,447` |

### What is NOT Done

| Missing Mitigation | Impact |
|--------------------|--------|
| **No `clock_gettime(CLOCK_MONOTONIC)`** | `gettimeofday()` not monotonic (NTP adjustments possible). Mitigated by 0.5s minimum duration. |
| **No CPU pinning** | Thread migration can cause cache pollution. |
| **No NUMA awareness** | Memory may be allocated on remote node. |
| **No `mlockall()`** | Page faults during measurement possible. |
| **No cache hierarchy detection** | Only reports latency per buffer size; no automatic level detection. |
| **No page coloring mitigation** | Relies on random offset (line 442) but no swap-based fix. |
| **No TLB-specific measurement** | Hugepage split helps but no dedicated TLB size detection. |

---

## Timing

**`gettime()`** (`util.c:299–304`): `gettimeofday()` returning seconds as `double`. Microsecond resolution.

**Adaptive inner loop** (`main.c:98–124`): Doubles `innerloopcount` until elapsed ≥ 0.5 seconds.

**MAXREPEATS** = 10 (`main.c:46–47`), **LATBENCH_COUNT** = 10,000,000 (`main.c:49–50`).
