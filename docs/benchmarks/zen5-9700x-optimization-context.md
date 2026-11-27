# Zen 5 CPU optimization context: Ryzen 7 9700X

**Status:** Initial opt-in tuning and benchmark controls committed; performance validation pending.  
**Target host:** AMD Ryzen 7 9700X (Zen 5, 8 cores / 16 threads), 64 GB DDR5-5600, Ubuntu 26, GCC 15.2 Release.  
**Target workload:** Qwen3.5-0.8B, H128/Q4-G32-DOT4, CPU-only, single-stream decode and prompt prefill.  
**Purpose:** Preserve this machine-specific optimization context so future changes are reproducible and do not confuse hypotheses with measured gains.

## Existing host baseline

The user's native Ubuntu 26 run used eight pinned physical cores, performance governor/boost, AVX-512 VNNI, H128/Q4-G32-DOT4, and disabled prefix caching. Reported measurements:

| Prompt length | Prefill tokens/s | Decode tokens/s |
| ---: | ---: | ---: |
| 512 | 2,830 | 108.40 |
| 4,096 | 2,327 | 89.76 |
| 8,192 | 1,889 | 77.11 |
| 16,384 | 1,372 | 59.21 |

The 16K KV cache was reported at 193.5 MiB. These measurements are the comparison baseline, not a promise that every later build or run will reproduce them. Preserve the original benchmark report, model hash, compiler version, command line, affinity and system state with each new run.

## Changes applied to this fork

### 1. Opt-in Zen 5 compiler tuning

CMakeLists.txt now exposes:

~~~sh
-DQWEN35X_ZEN5_TUNING=ON
~~~

When using a supporting GNU/Clang-family compiler, CMake checks for -mtune=znver5 and applies it only to isolated x86 SIMD translation units. The portable baseline and runtime ISA dispatch remain unchanged. If the compiler does not accept the flag, CMake warns and retains the default tuning target.

This changes scheduling/tuning preferences; it does **not** enable AVX-512 globally and does not raise the runtime ISA requirement. Keep the option OFF for generic release binaries unless they are intentionally Zen 5-specific.

Suggested A/B builds:

~~~sh
cmake -S . -B build-znver5 -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DQWEN35X_ZEN5_TUNING=ON
cmake --build build-znver5
ctest --test-dir build-znver5 --output-on-failure

cmake -S . -B build-default -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DQWEN35X_ZEN5_TUNING=OFF
cmake --build build-default
ctest --test-dir build-default --output-on-failure
~~~

Compare the generated compile commands to confirm the tuning flag appears only on ISA-specific files. Do not replace runtime dispatch with global -march=native or -march=znver5.

### 2. Executor spin-count benchmark control

The CPU benchmark executable accepts:

~~~sh
--cpu-executor-spin-count <non-negative-integer>
~~~

The selected value is written to the JSON profile as executor_spin_count. This sets the existing CpuEngineConfig.executor_spin_count; it does not change the server default or the public engine default.

The current executor uses the same configured spin count for two different waits:
- idle workers polling for a new generation before using atomic wait;
- the calling thread polling for worker completion before using atomic wait.

The current default is 6,553,600 loop iterations. It is a historical policy, not a known optimum for Zen 5. A later change may separate the two budgets, but only after measuring the current implementation and preserving the zero-spin behaviour.

Recommended initial matrix for the same binary and workload:

| Spin count | Purpose |
| ---: | --- |
| 0 | Immediate atomic-wait baseline |
| 1,024 | Very short polling |
| 8,192 | Short polling |
| 65,536 | Medium polling |
| 524,288 | Long polling |
| 6,553,600 | Current default |

Use the same thread count, affinity, prompt tokens, output tokens, model artifact, warmup and repetitions for each case. Compare median decode throughput, per-token latency/tick distribution, CPU utilization and wall time. Do not select a value based on one run.

## Required benchmark protocol

1. Build both default and Zen 5-tuned Release binaries from clean build directories.
2. Run all functional tests for both builds.
3. Pin to the same eight physical cores. Discover the actual CPU topology with lscpu -e=CPU,CORE,SOCKET,NODE,ONLINE; do not assume CPU IDs 0–7 are physical cores.
4. Keep the governor, boost policy, power profile, memory configuration and background load constant.
5. Use one warmup and at least three measured runs; run cases sequentially, not concurrently.
6. Measure 512, 4K, 8K and 16K prompt lengths. Record prefill and decode separately.
7. Compare AVX-512 VNNI with AVX2 only through the existing --cpu-isa / --cpu-isa-strict benchmark controls. Confirm the selected ISA in the JSON profile.
8. Retain raw JSON profiles, command lines, binary and model hashes, CPU affinity, compiler version and perf output.

The repository's sequential harness is scripts/benchmark-inference-seq.ps1 (PowerShell 7). On Linux, an equivalent shell runner must preserve the same one-at-a-time execution, warmup, repetitions and metadata contract; do not claim the PowerShell harness is directly executable on Ubuntu.

## Profiling before kernel changes

Use Linux performance counters to identify whether each workload is limited by instruction throughput, cache misses, memory bandwidth, branch behaviour, page walks or synchronization. Start with available generic events, then inspect perf list for AMD Zen 5-specific events:

~~~sh
perf stat -r 5 -e cycles,instructions,cache-references,cache-misses \
  -- taskset -c <physical-core-list> ./build-znver5/qwen35_cpu_bench <same benchmark args>
~~~

Counter availability and semantics vary by kernel, PMU and permissions. Record unavailable events rather than substituting guessed event names. Use perf record / perf report for hotspot attribution. Avoid profiling instrumentation in headline timing runs.

## Optimization candidates: experiments, not applied defaults

### Huge pages / THP

The 425 MB model spans many 4 KiB pages. Test transparent huge pages or madvise(MADV_HUGEPAGE) for large, suitably aligned immutable weight allocations. Measure TLB misses, page walks, startup and steady-state decode. Do not reserve 1 GiB huge pages or change host-wide memory policy as a first step. A KVM guest's huge-page backing is a separate experiment and is not a reason to move the native baseline into a VM.

### Memory-mapped artifact loading

The Q4_H128 artifact uses 64-byte-aligned payload offsets and currently reads tensor payloads into runtime allocations. A future mmap-backed immutable storage adapter may reduce copies, startup time and peak RSS. It will not inherently improve decode once the weights are resident. Any implementation must retain checksum validation, alignment guarantees, file lifetime ownership, Windows support or a clearly scoped platform fallback, and tests for truncated/corrupt artifacts.

### Kernel prefetching

Do not add software prefetch to Q4 DOT4 or attention kernels without hotspot and cache evidence. Test one kernel at a time with controlled prefetch distance and cache hint, compare prefill and decode separately, and retain logit parity tests. Prefetch can increase cache pollution and regress other CPU generations.

### Prefix cache and shared KV pages

Prefix caching is useful when prompts share an exact prefix and reduces repeated prefill / time-to-first-token. It does not make an isolated cold prompt or next-token matrix-vector operation intrinsically faster. The user's baseline explicitly disabled prefix caching; keep that setting for cold single-request comparisons.

Shared KV pages are for concurrent requests sharing a prefix. They are not a single-stream decode optimization. Keep contiguous KV as the reference path until a multi-request benchmark demonstrates a benefit.

## VM / bare-metal decision

Use native Ubuntu 26 as the performance reference. A lightweight Linux VM does not make CPU inference faster; KVM adds another layer and may affect scheduling, memory translation and frequency behaviour. A VM is appropriate later for isolation and OS/platform development, not for claiming faster native inference. Do not change the host OS or boot configuration for these experiments.

## Acceptance criteria for future performance changes

- All existing tests pass in both default and optimized builds.
- Runtime dispatch remains safe on CPUs without the selected ISA.
- Output-token or full-logit parity is checked for kernel changes; tolerances are explicit where exact parity is not expected.
- Benchmarks use identical model/token inputs, thread affinity, run order policy, warmups and repetitions.
- Report prefill, single-stream decode, batch throughput, startup and memory as separate metrics.
- Keep an optimization only when repeated measurements show a meaningful improvement without a correctness, quality, portability or memory regression.
- Update this context with measured results and exact source revision; do not rewrite historical baseline figures.

## Related implementation locations

- CMakeLists.txt: isolated ISA translation units and opt-in compiler tuning.
- include/qwen35x/runtime/cpu_engine.h: CpuEngineConfig.executor_spin_count.
- src/cpu/executor.cpp: persistent workers, polling and atomic wait.
- src/cpu_engine_bench_main.cpp: CPU benchmark options and JSON profile.
- src/cpu/q4_dot4_*.cpp, src/cpu/q4_h128_*.cpp: quantized matrix kernels.
- src/weights/q4_h128_artifact.cpp: artifact reader and checksum validation.
- tests/q4_dot4_test.cpp, tests/q4_h128_test.cpp, tests/q4_h128_artifact_test.cpp: numerical and artifact regression tests.
