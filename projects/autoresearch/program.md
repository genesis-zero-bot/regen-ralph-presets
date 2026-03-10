# AUTORESEARCH - Agent Instructions

This is an experiment to have the AI do its own research autonomously.

## Setup

To set up a new experiment:

1. **Agree on a run tag**: Propose a tag based on date (e.g., `mar10`). Branch `autoresearch/<tag>` must not exist.
2. **Create the branch**: `git checkout -b autoresearch/<tag>` from master
3. **Read in-scope files**:
   - `README.md` — project context
   - `prepare.py` — fixed constants, data prep, tokenizer, evaluation. DO NOT MODIFY.
   - `train.py` — the file you modify. Model architecture, optimizer, training loop.
4. **Verify data exists**: Check `~/.cache/autoresearch/` has data shards and tokenizer
5. **Initialize results.tsv**: Create with header row only
6. **Confirm and go**

## Experimentation

Each experiment runs on a single GPU. Training runs for a **fixed time budget** (default 5 minutes).

### What you CAN do:
- Modify `train.py` — only file you edit
- Change model architecture, optimizer, hyperparameters, batch size, etc.

### What you CANNOT do:
- Modify `prepare.py` — read-only, contains fixed evaluation
- Install new packages or dependencies
- Modify the evaluation harness

### The goal: Get the lowest val_bpb

Since time budget is fixed, you don't need to worry about training time. Everything is fair game.

### Simplicity criterion
All else being equal, simpler is better. Small improvement adding ugly complexity? Not worth it. Removing code and getting equal/better results? That's a win.

## Output Format

Training script prints:
```
---
val_bpb: 0.997900
training_seconds: 300.1
total_seconds: 325.9
peak_vram_mb: 45060.2
mfu_percent: 39.80
total_tokens_M: 499.6
num_steps: 953
num_params_M: 50.3
```

## Logging Results

Log to `results.tsv` (tab-separated, NOT comma-separated):

```
commit	val_bpb	memory_gb	status	description
a1b2c3d	0.997900	44.0	keep	baseline
b2c3d4e	0.993200	44.2	keep	increase LR to 0.04
c3d4e5f	1.005000	44.0	discard	switch to GeLU activation
d4e5f6g	0.000000	0.0	crash	double model width (OOM)
```

Columns:
1. Git commit hash (7 chars)
2. val_bpb achieved (0.000000 for crashes)
3. Peak memory in GB (0.0 for crashes)
4. Status: `keep`, `discard`, or `crash`
5. Short description

## Experiment Loop

LOOP FOREVER:

1. Look at current git state
2. Tune `train.py` with experimental idea
3. `git commit`
4. Run: `uv run train.py > run.log 2>&1`
5. Extract results: `grep "^val_bpb:\|^peak_vram_mb:" run.log`
6. If no output → crash. Read `tail -n 50 run.log`
7. Record results in tsv (leave untracked)
8. If improved → keep commit. If worse → git reset

**NEVER STOP**: Once loop begins, do NOT ask human if should continue. Run until interrupted.

**Timeout**: ~5 min per experiment. If >10 min, kill and treat as failure.

**Crashes**: If fixable (typo, missing import), fix and retry. If fundamentally broken, log "crash" and move on.
