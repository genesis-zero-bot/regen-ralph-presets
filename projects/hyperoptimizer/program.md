# HYPEROPTIMIZER - Agent Instructions

Autonomous hyperparameter optimization.

## Setup

1. Define search space in `search.py`
2. Set trial budget (e.g., 100 trials)
3. Choose optimization strategy
4. Initialize results.csv with headers

## Search Space Definition

Define in `search.py`:
```python
SEARCH_SPACE = {
    "learning_rate": {"type": "loguniform", "min": 1e-5, "max": 1e-1},
    "batch_size": {"type": "choice", "values": [16, 32, 64, 128]},
    "depth": {"type": "int", "min": 4, "max": 12},
    "dropout": {"type": "uniform", "min": 0.0, "max": 0.5},
}
```

## Experiment Loop

LOOP FOREVER (until trial budget exhausted):

1. **Sample configuration** from search space
2. **Run trial** with that config
3. **Record results** to results.csv
4. **Update search strategy** (if Bayesian/evolutionary)
5. **Check if best**: Update best_config.json if improved

## Results Format

CSV with columns:
```
trial_id,learning_rate,batch_size,depth,dropout,metric,status
1,0.001,32,8,0.1,0.85,completed
2,0.0001,64,6,0.2,0.82,completed
```

## Strategies

- **Random**: Uniform sampling
- **Grid**: Systematic sweep
- **Bayesian**: GP-based optimization
- **Evolutionary**: Genetic algorithm
- **Successive Halving**: Early stopping

## Success Criteria

- [ ] Search space defined
- [ ] Trial budget set
- [ ] Metric selected
- [ ] Results tracked
- [ ] Best config saved
