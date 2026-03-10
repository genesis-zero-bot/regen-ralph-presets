# AUTORESEARCH - Autonomous LLM Training Research

Inspired by [karpathy/autoresearch](https://github.com/karpathy/autoresearch)

## Overview

Give an AI agent a real LLM training setup and let it experiment autonomously. It modifies code, trains, evaluates, and iterates based on the metric.

## Project Structure

```
autoresearch/
├── prepare.py      # Fixed: data prep, tokenizer, evaluation (DO NOT MODIFY)
├── train.py        # Agent modifies: model, optimizer, hyperparameters
├── program.md      # Agent instructions (this file)
├── pyproject.toml  # Dependencies
└── results.tsv    # Experiment log (auto-generated)
```

## Key Concepts

- **Fixed time budget**: Experiments run for exactly 5 minutes (configurable)
- **Metric**: val_bpb (validation bits per byte) - lower is better
- **Single file to modify**: Agent only touches `train.py`
- **Autonomous loop**: Agent runs experiments until manually stopped

## Usage

```bash
# One-time setup
uv sync
uv run prepare.py

# Run autonomous experiments
# Point your agent to program.md and let it go
```

## Agent Instructions

See [program.md](./program.md) for detailed autonomous experiment workflow.

## Metrics Tracked

| Metric | Description |
|--------|-------------|
| val_bpb | Validation bits per byte (lower = better) |
| peak_vram_mb | GPU memory usage |
| training_seconds | Actual training time |
| mfu_percent | GPU utilization |

## Preset

Use with `ralph` preset: `autoresearch.yml`
