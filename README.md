# ARM64 HE Benchmark for Hybrid HE Revision

This project runs a small native ARM64 benchmark for the hybrid HE paper revision.

## What it produces

- `arm_real_benchmark_results.csv`
- `arm_real_benchmark_summary.json`

## What it supports in the paper

Safe claim:

> We executed the benchmark harness on a native Linux ARM64 GitHub-hosted runner. This validates the Paillier/CKKS benchmark pipeline on ARM64 and provides architecture-level latency/context-footprint evidence. It does not replace Raspberry Pi/Jetson board-level power profiling.

Do not claim:

> This is a Raspberry Pi or Jetson experiment.

## How to run

1. Create a public GitHub repository.
2. Upload this project.
3. Go to Actions.
4. Select "ARM64 HE Benchmark".
5. Click "Run workflow".
6. Download the artifact named `arm64-he-benchmark-results`.
