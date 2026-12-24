# Awesome GPU Kernel Correctness

A curated list of open source tools, benchmarks and papers for checking that GPU kernels compute the right answer: fuzzers and test oracles, race and memory checkers, floating-point checkers, formal verifiers, and the benchmarks used to judge hand-written and LLM-written kernels.

A GPU kernel can be fast, compile cleanly and pass its test, and still be wrong. The usual test runs the kernel on one or two input shapes and compares the output with a reference using a tolerance, which misses bugs that only appear at other shapes, at the edges of a tile, in reduced precision or under a different thread schedule. The problem has grown now that language models write kernels and benchmarks score them automatically. This list collects open projects that test kernels more thoroughly: **benchmarks and corpora** with correctness checks, **testing and fuzzing tools**, **race, memory and verification tools**, **floating-point checkers**, and the **papers** that measure how often each kind of check catches real bugs.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are disclosed in [Disclosure](#disclosure).

## Contents

- [Benchmarks and corpora](#benchmarks-and-corpora)
- [Testing and fuzzing](#testing-and-fuzzing)
- [Race, memory and verification tools](#race-memory-and-verification-tools)
- [Floating-point checkers](#floating-point-checkers)
- [Papers](#papers)
- [Related lists](#related-lists)

## Benchmarks and corpora

- [BackendBench](https://github.com/meta-pytorch/BackendBench) - Evaluation suite for custom PyTorch operator kernels written by people or LLMs, with edge-case correctness tests from PyTorch's OpInfo and FACTO suites.
- [FlashInfer-Bench](https://github.com/flashinfer-ai/flashinfer-bench) - Benchmark suite and workflow for checking and comparing LLM-serving kernels, including AI-generated ones, against reference implementations.
- [gpuemu-corpus](https://github.com/skelf-labs/gpuemu-corpus) - 26-op corpus of correct GPU kernels and LLM-style buggy variants that a one-shape tolerance check passes, with fp64 references and experiment drivers (maintained by the list authors).
- [KernelAgent](https://github.com/meta-pytorch/KernelAgent) - Agent pipeline that turns PyTorch programs into Triton kernels and verifies them at runtime against the reference.
- [KernelBench](https://github.com/ScalingIntelligence/KernelBench) - Benchmark of PyTorch workloads for testing whether LLMs can write correct and fast GPU kernels.
- [robust-kbench](https://github.com/SakanaAI/robust-kbench) - Benchmark for LLM-generated CUDA kernels that varies input shapes and checks for exploits that fool simpler correctness tests.
- [TritonBench](https://github.com/thunlp/TritonBench) - Benchmark of operator-generation tasks for checking whether LLMs can write correct and efficient Triton kernels.

## Testing and fuzzing

- [gpuemu](https://github.com/skelf-labs/gpuemu) - GPU-less correctness oracle that fuzzes CUDA and Triton kernels over operator-aware shapes against fp64 references and replays failures from a seed (maintained by the list authors).
- [Numba CUDA](https://github.com/NVIDIA/numba-cuda) - CUDA target for Numba whose simulator runs kernels in the Python interpreter, where assertions and debuggers work.
- [TileLens](https://github.com/Deep-Learning-Profiling-Tools/tilelens) - Toolkit for Triton kernels with an out-of-bounds sanitizer, a race checker, a profiler and a visualiser, many of which run through Triton's interpreter without a GPU.
- [Triton](https://github.com/triton-lang/triton) - Language and compiler for GPU kernels whose interpreter mode (`TRITON_INTERPRET=1`) runs kernels on the CPU so they can be stepped through and tested.

## Race, memory and verification tools

- [CuSan](https://github.com/tudasc/cusan) - Clang/LLVM-based detector of data races between asynchronous CUDA calls and host code, built on ThreadSanitizer.
- [iGUARD](https://github.com/csl-iisc/iGUARD-SOSP21) - Race detector for NVIDIA GPU programs that finds races involving independent thread scheduling and scoped synchronisation.
- [Oclgrind](https://github.com/jrprice/Oclgrind) - Virtual OpenCL device simulator that detects out-of-bounds accesses, data races and other errors in OpenCL kernels.
- [VerCors](https://github.com/utwente-fmt/vercors) - Deductive verifier for concurrent programs that can prove data-race freedom, memory safety and functional correctness of OpenCL GPU kernels.

## Floating-point checkers

- [FPChecker](https://github.com/llnl/FPChecker) - Dynamic analysis tool that reports floating-point exceptions and precision behaviour in HPC applications.
- [GPU-FPX](https://github.com/llnl/GPU-FPX) - Low-overhead detector of floating-point exceptions in NVIDIA GPU programs, built on NVBit binary instrumentation (requires NVBit, which is under NVIDIA's licence).

## Papers

- [Design and Evaluation of GPU-FPX](https://doi.org/10.1145/3588195.3592991) - Paper describing GPU-FPX and the floating-point exceptions it found in GPU applications.
- [GPUVerify: A Verifier for GPU Kernels](https://doi.org/10.1145/2384616.2384625) - Paper on static verification of race and barrier-divergence freedom in OpenCL and CUDA kernels.
- [iGUARD: In-GPU Advanced Race Detection](https://doi.org/10.1145/3477132.3483545) - Paper describing the iGUARD race detector.
- [KernelBench: Can LLMs Write Efficient GPU Kernels?](https://arxiv.org/abs/2502.10517) - Paper that introduced KernelBench and its correctness and speed metrics.
- [Operator-Aware Mixed-Precision Tolerance Calibration for Tensor Kernels](https://arxiv.org/abs/2607.16228) - Paper on calibrating per-operator tolerances so that correctness checks separate bugs from rounding noise (maintained by the list authors).
- [Static PTX Metrics Track Structural Kernel Regressions but Miss Semantic Ones](https://arxiv.org/abs/2607.02541) - Paper comparing static PTX metrics with runtime behaviour on pairs of correct and buggy kernels (maintained by the list authors).
- [Test-Input Generation for Tensor Programs: What Actually Finds Kernel Bugs](https://arxiv.org/abs/2606.27396) - Paper comparing input-generation strategies for finding bugs in tensor kernels (maintained by the list authors).
- [The Correctness Illusion in LLM-Generated GPU Kernels](https://arxiv.org/abs/2606.20128) - Paper showing that the one-shape tolerance check used by kernel benchmarks passes buggy LLM-style kernels (maintained by the list authors).
- [Towards Robust Agentic CUDA Kernel Benchmarking, Verification, and Optimization](https://arxiv.org/abs/2509.14279) - Paper that introduced robust-kbench and examined how LLM-generated kernels exploit weak tests.
- [TritonBench: Benchmarking Large Language Model Capabilities for Generating Triton Operators](https://arxiv.org/abs/2502.14752) - Paper that introduced TritonBench.

## Related lists

- [Awesome GPU Kernel Optimization](https://github.com/luckily268/Awesome-GPU-Kernel-Optimization) - Resources on LLM-based GPU kernel optimisation.
- [Awesome GPU Simulators](https://github.com/skelf-labs/awesome-gpu-simulators) - GPU simulators, emulators and CPU back ends for running GPU code without the GPU it was written for (maintained by the list authors).
- [Awesome Triton Kernels](https://github.com/zinccat/Awesome-Triton-Kernels) - Collection of kernels written in Triton.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by Skelf Labs, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
