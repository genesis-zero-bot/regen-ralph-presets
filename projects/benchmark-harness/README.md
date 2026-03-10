# BENCHMARK HARNESS - Autonomous Benchmark Evaluation

## Overview

Autonomous system for running, tracking, and analyzing benchmark evaluations. Agents can propose, run, and analyze benchmarks to understand system capabilities.

## Project Structure

```
benchmark-harness/
├── suite.py         # Benchmark definitions (fixed)
├── runner.py        # Execution logic (agent modifies)
├── program.md       # Agent instructions
├── benchmarks/      # Benchmark implementations
└── results/         # Evaluation results
```

## Key Concepts

- **Benchmark suite**: Collection of standardized tests
- **Metrics**: Multiple evaluation dimensions
- **Comparison**: Track performance over time/variants
- **Analysis**: Generate insights from results

## Usage

```bash
# Define benchmarks in suite.py
# Run evaluation
python runner.py --suite my-suite
```

## Agent Instructions

See [program.md](./program.md)
