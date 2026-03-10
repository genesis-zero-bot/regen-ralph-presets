# HYPEROPTIMIZER - Autonomous Hyperparameter Tuning

## Overview

Autonomous hyperparameter optimization for ML models. Agent explores the hyperparameter space systematically, tracking results and converging on optimal configurations.

## Project Structure

```
hyperoptimizer/
├── config.py          # Fixed: config schema, defaults (DO NOT MODIFY)
├── search.py         # Agent modifies: search strategy, space definition
├── program.md        # Agent instructions
├── results.csv      # Trial log (auto-generated)
└── best_config.json  # Best found configuration
```

## Key Concepts

- **Fixed trial budget**: Run N experiments, then stop
- **Metric**: User-defined (accuracy, loss, F1, etc.)
- **Search space**: Agent defines hyperparameter ranges
- **Strategy**: Bayesian, random, grid, evolutionary

## Usage

```bash
# Define search space in search.py
# Run optimization
python search.py
```

## Agent Instructions

See [program.md](./program.md)
