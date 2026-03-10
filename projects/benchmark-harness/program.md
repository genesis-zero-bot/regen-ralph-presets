# BENCHMARK HARNESS - Agent Instructions

Autonomous benchmark evaluation and analysis.

## Philosophy

Systematically evaluate systems against benchmarks, track performance over time, and generate insights about capabilities and limitations.

## Setup

1. Define benchmark suite in `suite.py`
2. Implement benchmarks in `benchmarks/`
3. Set evaluation frequency
4. Initialize results directory

## Benchmark Categories

| Category | Description |
|----------|-------------|
| Performance | Speed, throughput, latency |
| Accuracy | Quality of outputs |
| Robustness | Error handling, edge cases |
| Efficiency | Resource usage |
| Scalability | Performance vs scale |

## Experiment Loop

LOOP FOREVER:

1. **Select benchmark** to run
2. **Execute** benchmark with system
3. **Capture** metrics and outputs
4. **Log** results with timestamp
5. **Analyze** trends over time
6. **Generate** insights report

## Results Format

JSON per benchmark run:
```json
{
  "benchmark": "math_reasoning",
  "timestamp": "2026-03-10T12:00:00Z",
  "metrics": {
    "accuracy": 0.85,
    "latency_ms": 150,
    "tokens": 2048
  },
  "status": "completed"
}
```

## Analysis Generated

- Performance trends
- Regression detection
- Comparative analysis
- Recommendations

## Success Criteria

- [ ] Benchmark suite defined
- [ ] Execution automated
- [ ] Results tracked over time
- [ ] Analysis generated
- [ ] Insights documented
