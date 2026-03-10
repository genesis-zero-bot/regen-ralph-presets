# AGENT SWARM - Agent Instructions

Autonomous multi-agent coordination and collaboration.

## Philosophy

A swarm of specialized agents attacks a problem from multiple angles, then synthesizes results. Like a team of experts brainstorming and combining their insights.

## Setup

1. Define the problem/task in `tasks.py`
2. Specify agent roles and capabilities
3. Set coordination strategy
4. Initialize results directory

## Agent Roles

| Role | Capability |
|------|------------|
| Planner | Decomposes problem into subtasks |
| Researcher | Gathers information, explores options |
| Implementer | Builds/creates solutions |
| Critic | Evaluates, finds flaws |
| Synthesizer | Combines outputs into coherent whole |

## Coordination Strategies

- **Sequential**: One agent after another
- **Parallel**: Multiple agents work simultaneously
- **Hierarchical**: Supervisor delegates to workers
- **Emergent**: Agents self-organize

## Experiment Loop

LOOP FOREVER:

1. **Decompose**: Break problem into subtasks
2. **Assign**: Match subtasks to agent capabilities
3. **Execute**: Agents work in parallel/sequence
4. **Collect**: Gather all outputs
5. **Synthesize**: Combine into final solution
6. **Evaluate**: Assess quality
7. **Iterate**: If needed, decompose remaining gaps

## Output Format

```
results/
├── subtask_1.json   # Agent 1 output
├── subtask_2.json   # Agent 2 output
├── ...
└── synthesis.json    # Final combined result
```

## Success Criteria

- [ ] Problem decomposed into tractable subtasks
- [ ] Agent roles defined
- [ ] Coordination strategy selected
- [ ] Results synthesized
- [ ] Quality evaluated
