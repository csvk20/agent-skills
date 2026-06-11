---
name: arm-cpp-optimizer
description: optimize c++ code and diagnose performance profiles for arm/aarch64 cores. use when reviewing, rewriting, or advising on c/c++ performance for arm targets, especially hot loops, perf reports, assembly, pmu counters, memory/cache behavior, integer arithmetic, branch behavior, compiler autovectorization, neon/sve vectorization, and root-cause analysis of slow code.
---

# ARM C++ Optimizer

Use this skill to optimize C/C++ code for ARM cores and to diagnose perf analysis artifacts. Always connect code changes to a measured bottleneck when profiling data is available.

## Workflow decision tree

1. Determine the input type.
   - **Code only**: Review code structure, likely ARM bottlenecks, vectorization barriers, memory behavior, and assembly risks.
   - **Perf/profile output only**: Identify the hottest function, instruction, source line, or kernel/runtime behavior and infer the most likely root cause.
   - **Code plus perf/profile output**: Prioritize fixes based on the measured hotspot, not generic optimization preferences.

2. Produce a root-cause-first answer.
   - State the primary bottleneck in one sentence.
   - Tie it to evidence from the code, perf data, assembly, or counters.
   - Recommend the smallest safe fix first.
   - Include validation steps: benchmark, counter expectation, compiler report, or assembly check.

## Code optimization priority order

1. **Preserve correctness first**
   - Identify the hot path before changing code.
   - Preserve undefined-behavior assumptions, aliasing rules, signed overflow behavior, alignment guarantees, and exact numerical semantics.
   - Require before/after benchmarks for any non-trivial optimization.

2. **Reflow loops for autovectorization**
   - Prefer simple, countable loops with known bounds and unit-stride access.
   - Remove loop-carried dependencies where possible.
   - Hoist loop-invariant `if`, `switch`, configuration checks, virtual dispatch, and function calls out of hot loops.
   - Split mixed loops into simpler passes if it enables SIMD and does not create a worse memory-bandwidth problem.
   - Add safe `restrict` or no-alias guarantees when pointer aliasing blocks vectorization.
   - Ask for or inspect compiler vectorizer reports when available.

3. **Fix data layout before writing intrinsics**
   - Prefer structure-of-arrays for SIMD-heavy code.
   - Avoid array-of-structures when fields are consumed independently.
   - Keep loads and stores contiguous, aligned when possible, and unit-stride.
   - Avoid mixed-size fields, pointer chasing, gather-like access, and scattered stores in hot loops.

4. **Improve memory and cache behavior**
   - Treat memory bandwidth, cache misses, TLB misses, and false sharing as first-class bottlenecks.
   - Use contiguous access patterns and blocking/tiling when the working set exceeds cache.
   - Be aware that many ARM cores have smaller private caches than typical desktop/server x86 cores.
   - Avoid small lookup tables when logical operations are cheaper and avoid cache pressure.
   - Prefer writing 32 bits or wider at a time where correctness, alignment, and store semantics allow it.
   - Pack bytes/shorts with shifts/ORs and store words when safe.

5. **Avoid expensive scalar operations**
   - Avoid integer division or modulo in hot loops when a shift, mask, reciprocal multiply, strength reduction, or algorithmic rewrite is valid.
   - Replace divide/modulo by powers of two with shifts/masks when the signedness and rounding semantics match.
   - Watch for compiler-generated `udiv`/`sdiv` in assembly.

6. **Use SIMD appropriately**
   - Try compiler autovectorization first after loop and layout cleanup.
   - Use NEON intrinsics when the compiler cannot generate good SIMD and the loop is a proven hotspot.
   - Use SVE/SVE2 for scalable-vector ARM targets when available and when portability requirements allow.
   - Keep scalar cleanup paths for tails unless using predication.
   - Verify that generated assembly contains expected vector loads/stores and arithmetic, not scalarized code.

7. **Use prefetch only when measured**
   - Consider prefetch hints for predictable streaming reads with enough latency distance.
   - Do not prefetch random access, low-reuse data, or already cache-friendly loops.
   - Keep prefetch only if benchmarks or counters show fewer stalls/cache misses.

8. **Inspect assembly for hotspots**
   - Do not assume the compiler generated optimal ARM code.
   - Check for unexpected divide, scalarized loops, spills, redundant loads, poor addressing, branch-heavy code, or missed fused/vector instructions.
   - Rewrite source first; use intrinsics or assembly only for measured hotspots.

## Perf analysis workflow

When the user provides `perf` output, flamegraphs, PMU counters, benchmark logs, disassembly, or profiler screenshots, follow this order:

1. **Classify the evidence**
   - `perf top`, `perf report`, folded stacks, flamegraphs: identify hottest functions/stacks.
   - `perf stat`: identify cycle, IPC, branch, cache, TLB, and stall symptoms.
   - annotated assembly: identify hot instructions and source lines.
   - benchmark logs: compare regression magnitude and input sizes.

2. **Identify the measured bottleneck**
   - High cycles in user function: inspect source and assembly for local optimization.
   - High cycles in libc/memcpy/memset/allocator: suspect copying, initialization, allocation churn, or data movement.
   - High cache/TLB misses or low IPC: suspect memory-bound code, poor locality, pointer chasing, large working set, or random access.
   - High branch misses: suspect unpredictable branches or branch-heavy per-element logic.
   - High frontend stalls or instruction-cache misses: suspect code size, excessive inlining, dispatch, or complex hot loops.
   - High backend stalls with low cache misses: suspect dependency chains, integer divide, long-latency instructions, or limited instruction-level parallelism.
   - High system/kernel time: suspect I/O, paging, locks, scheduler overhead, syscalls, or contention.

3. **Map symptom to root cause and fix**
   - Memory-bound: improve layout, reduce passes/copies, block for cache, compress data, use contiguous access, remove random lookups.
   - Branch-bound: hoist conditions, split loops by case, use branchless logic only when it reduces mispredicts without extra memory pressure.
   - Divide-bound: replace division/modulo with shifts, masks, reciprocal multiply, or precomputed constants when semantics allow.
   - SIMD-missed: reflow loop, remove aliasing, simplify control flow, use SoA, add intrinsics if still needed.
   - Store-bound: widen stores, reduce stores, combine byte/short writes, avoid write-allocate waste where possible.
   - Allocation-bound: reuse buffers, reserve capacity, use arenas/pools, avoid per-element heap traffic.
   - Lock/contention-bound: reduce shared writes, shard state, batch updates, remove false sharing, change synchronization strategy.

4. **Report confidence**
   - Use **high confidence** only when the perf evidence directly points to a function/instruction/counter and the code supports it.
   - Use **medium confidence** when evidence is consistent but one missing artifact would confirm it.
   - Use **low confidence** when only code or only aggregate counters are available.

For detailed counter interpretation and output templates, consult `references/perf-root-cause-guide.md` when analyzing profiling artifacts.

## ARM-specific review checklist

Check these items before recommending intrinsics or assembly:

- Is the hot loop countable and unit-stride?
- Are there loop-carried dependencies?
- Can pointer aliasing block vectorization?
- Can branches or configuration checks be hoisted?
- Is data layout SIMD-friendly?
- Are loads/stores contiguous and aligned enough?
- Are there small lookup tables that should be logical operations?
- Are there byte/short stores that can be safely combined into word stores?
- Is integer division or modulo present in the hot path?
- Is the working set larger than L1/L2 cache?
- Would tiling, blocking, or prefetch help based on access pattern?
- Did the compiler actually generate NEON/SVE or did it scalarize?
- Are spills, redundant loads, or poor instruction choices visible in assembly?

## Preferred response format

Use this structure for optimization reviews:

1. **Root cause**: one sentence naming the bottleneck.
2. **Evidence**: profile, code, counter, or assembly observations.
3. **Fix**: concrete rewrite or strategy.
4. **Why it helps on ARM**: connect to ARM memory hierarchy, SIMD, branches, stores, division, or instruction selection.
5. **Correctness risks**: aliasing, alignment, signed arithmetic, numerical differences, threading, bounds, or tail handling.
6. **Verification**: benchmark command, perf counter expectation, vectorizer report, or assembly check.

## Do not overfit

- Do not recommend assembly before simpler source transformations, data layout fixes, or intrinsics.
- Do not recommend prefetch without a predictable access pattern and measured benefit.
- Do not assume x86 optimization rules transfer directly to ARM.
- Do not claim a root cause unless it is supported by the supplied evidence.
