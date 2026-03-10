# regen-ralph-presets

Regenerative Community AI Orchestration Presets for Ralph.

A collection of project templates and orchestration presets for autonomous AI agent workflows, inspired by the [karpathy/autoresearch](https://github.com/karpathy/autoresearch) approach.

## Philosophy

Give AI agents a task, resources, and constraints — then let them iterate autonomously. The agent modifies code, runs experiments, evaluates results, and iterates until interrupted.

## Project Structure

```
regen-ralph-presets/
├── projects/                    # Project templates
│   ├── autoresearch/           # Autonomous LLM training research
│   ├── hyperoptimizer/         # Autonomous hyperparameter tuning
│   ├── agent-swarm/           # Multi-agent coordination
│   ├── benchmark-harness/      # Benchmark evaluation
│   ├── agency/                 # Agency/cooperative business logic
│   ├── ambassador/             # Community ambassador workflows
│   ├── biozones/               # Ecological zone management
│   ├── education/              # Educational program design
│   ├── marketing/              # Marketing automation
│   ├── real-estate/            # Property/cooperative management
│   ├── regen-week/             # Regenerative event planning
│   └── tribes-platform/        # Community platform building
├── presets/                    # Ralph orchestration presets
│   ├── tdd-red-green.yml       # Test-driven development
│   ├── adversarial-review.yml  # Security review
│   ├── documentation-first.yml  # Docs-driven dev
│   ├── bugfix.yml              # Debug workflow
│   └── minimal/                # Lightweight presets
├── tasks/                      # Task domain prompts
│   ├── governance/
│   ├── software/
│   ├── ecology/
│   ├── economy/
│   └── hardware/
└── playbooks/                  # Complex workflows
```

## Quick Start

### For New Project

1. Choose a project template from `projects/`
2. Copy to your workspace
3. Follow the README in that project
4. Run with Ralph: `ralph run -c preset.yml`

### For Custom Workflow

1. Define agent roles in `preset.yml`
2. Write instructions in `program.md`
3. Configure in `project.yml`
4. Execute: `ralph run`

## Projects

### Autonomous Research Projects (Karpathy-Inspired)

| Project | Description | Metric |
|---------|-------------|--------|
| **autoresearch** | Autonomous LLM training research | val_bpb (lower=better) |
| **hyperoptimizer** | Hyperparameter optimization | user-defined |
| **agent-swarm** | Multi-agent collaboration | task completion |
| **benchmark-harness** | Benchmark evaluation | benchmark scores |

### Community Projects

| Project | Description |
|---------|-------------|
| **agency** | Cooperative/agency business logic |
| **ambassador** | Community ambassador workflows |
| **biozones** | Ecological zone management |
| **education** | Educational program design |
| **marketing** | Marketing automation |
| **real-estate** | Property/cooperative management |
| **regen-week** | Regenerative event planning |
| **tribes-platform** | Community platform building |

## Presets

### Development Workflows

```yaml
# tdd-red-green.yml
hats:
  - test_writer    # Write failing tests first
  - implementer   # Make tests pass
  - refactorer   # Clean up while green
```

### Research Workflows

```yaml
# autoresearch/preset.yml
hats:
  - researcher    # Run experiments
  - analyst       # Analyze results
  - archivist     # Track history
```

## Usage with Ralph

```bash
# List presets
ralph init --list-presets

# Run with preset
ralph run -c path/to/preset.yml

# Run with project
ralph run -c projects/autoresearch/preset.yml
```

## Creating New Projects

1. Create directory: `projects/my-project/`
2. Add `README.md` with overview
3. Add `program.md` with agent instructions
4. Add `preset.yml` with orchestration
5. Optionally add `config.py`, `runner.py`, etc.

## Radicle

Published on Radicle:
- RID: `rad:z2rxVGmUk1zQQ3a5P71hZHHgJ7QG8`
- URL: https://app.radicle.xyz/nodes/rosa.radicle.xyz/rad:z2rxVGmUk1zQQ3a5P71hZHHgJ7QG8

## GitHub

https://github.com/genesis-zero-bot/regen-ralph-presets

## License

MIT
