# Perf Root-Cause Guide for ARM C++

Use this reference when analyzing `perf`, PMU counters, flamegraphs, annotated assembly, benchmark logs, or profiler screenshots for ARM/AArch64 C++ workloads.

## Inputs to ask for when missing

Ask for only the most useful missing artifact:

- `perf report` or flamegraph when the hot function is unknown.
- `perf annotate` or disassembly when the hot function is known but the hot instruction is unknown.
- `perf stat` counters when the bottleneck class is unclear.
- Source for the hot function when only symbols/counters are provided.
- Compiler flags, target CPU, and input size when optimization advice depends on generated code.

## Common `perf stat` symptoms

### Memory-bound

Typical signals:

- Low IPC.
- High cache misses, LLC misses, or TLB misses.
- Many cycles stalled in backend/memory events.
- Hot samples in loads, `memcpy`, `memmove`, `memset`, allocator, or data-structure traversal.

Likely causes:

- Poor locality, pointer chasing, random access, strided access, large working set, unnecessary copies, AoS layout blocking SIMD, excessive temporary buffers.

Fixes:

- Use contiguous access, SoA layout, reduce passes/copies, tile/block for cache, compress data, reuse buffers, remove lookup tables when logic is cheaper, prefetch only for predictable streams.

### Branch-bound

Typical signals:

- High branch-miss rate.
- Hot samples around conditional branches.
- Input-dependent `if`/`switch` inside per-element loops.

Likely causes:

- Unpredictable branches, mixed cases in one loop, data-dependent dispatch, virtual calls, error checks in hot path.

Fixes:

- Hoist invariant branches, split loops by case, use branchless arithmetic/selects only if it reduces mispredict cost, batch homogeneous cases, avoid virtual dispatch in hot loops.

### Divide or long-latency scalar instruction bound

Typical signals:

- Hot samples on `udiv`, `sdiv`, or long dependency chains.
- Low IPC without corresponding cache misses.

Likely causes:

- Integer divide/modulo in hot loops, serial recurrence, dependency chains, scalar reductions blocking vectorization.

Fixes:

- Replace divide/modulo with shift/mask for powers of two when semantics match; use reciprocal multiply or strength reduction for constants; restructure reductions; unroll to expose independent accumulators.

### Missed SIMD/vectorization

Typical signals:

- Hot loop is scalar in assembly.
- Vectorizer report says not vectorized due to aliasing, control flow, unsupported reduction, non-unit stride, or unknown trip count.
- CPU is compute-bound but NEON/SVE is absent.

Likely causes:

- Aliasing, AoS layout, branches in loop, function calls in loop, loop-carried dependencies, gather/scatter-like access, mixed types.

Fixes:

- Add safe no-alias annotations, reflow loops, hoist branches, use SoA, align/contiguize data, split reductions, use NEON/SVE intrinsics if the compiler still misses the pattern.

### Store-bound or write-buffer pressure

Typical signals:

- Hot samples on stores.
- Many narrow stores or scattered writes.
- Store-buffer or memory-ordering stalls if available.

Likely causes:

- Byte/short stores in tight loops, scattered writes, unnecessary stores, false sharing, write-allocate waste.

Fixes:

- Combine narrow writes into 32-bit or wider stores when safe, reduce stores, write contiguously, batch updates, avoid false sharing, use per-thread buffers.

### Allocation-bound

Typical signals:

- Hot samples in `malloc`, `free`, `new`, `delete`, allocator locks, vector growth, string construction.

Likely causes:

- Per-element heap allocation, repeated temporary construction, missing `reserve`, poor object lifetime management.

Fixes:

- Reserve capacity, reuse buffers, use arenas/pools, avoid temporary strings/containers, batch allocations.

### Kernel/system-bound

Typical signals:

- High system time.
- Hot samples in futex, scheduler, page faults, I/O, syscalls, networking, file system, or kernel locks.

Likely causes:

- Lock contention, blocking I/O, paging, excessive syscalls, oversubscription, NUMA or scheduler effects.

Fixes:

- Batch syscalls, reduce locking, shard shared state, use asynchronous I/O where appropriate, avoid page faults, tune threading.

## Annotated assembly checklist

Look for these AArch64 patterns:

- `udiv` or `sdiv` in hot loops: consider strength reduction.
- Scalar `ldr`/`str` with scalar arithmetic where vector ops are expected: investigate missed SIMD.
- Frequent `ldrb`/`strb` or `ldrh`/`strh`: consider safe widening/packing.
- Repeated loads of the same address: check aliasing or missed hoisting.
- Stack spills/reloads inside hot loops: reduce register pressure, split loop, simplify expression, or check compiler flags.
- Branches inside the inner loop: check predictability and hoisting/splitting options.
- Non-contiguous addressing or multiply for address generation: check layout and indexing.

## Output template for perf diagnosis

Use this template:

```markdown
## Root cause
[Name the bottleneck and the exact hot function/loop/instruction if known.]

## Evidence
[Profile percentages, counters, hot symbols, assembly instructions, and relevant source behavior.]

## Fix
[Concrete source-level rewrite first. Mention NEON/SVE/intrinsics only when justified.]

## Why this should help on ARM
[Explain in terms of cache, bandwidth, branch predictor, SIMD lanes, store width, divide latency, or instruction selection.]

## Risks
[Correctness, alignment, aliasing, signedness, overflow, numerical differences, concurrency, or portability.]

## How to verify
[Benchmark and profiler checks: expected counter changes, vectorizer report, assembly patterns, or flamegraph movement.]
```

## Confidence labels

- **High confidence**: exact hot line/instruction/function plus supporting counters or source evidence.
- **Medium confidence**: profile and source point to the same bottleneck class but one confirming artifact is missing.
- **Low confidence**: only partial code, aggregate benchmark data, or generic symptoms are available.
