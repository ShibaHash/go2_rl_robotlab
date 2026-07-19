# Go2 RL Codex Agent v1

This package contains a repository-scoped first version of an engineering agent design for:

```text
go2_rl_robotlab
    -> IsaacLab / RobotLab training
    -> policy export
    -> standalone MuJoCo smoke test
    -> RoboGauge evaluation
    -> checkpoint selection
    -> locomotion diagnosis
```

## Install into the repository

Copy these paths into the root of `go2_rl_robotlab`:

```text
AGENTS.md
.agents/skills/
tools/agent/
```

Codex discovers repository skills from `.agents/skills`.

## Included skills

- `robotlab-train-export`
- `sim2sim-contract-audit`
- `robogauge-evaluation`
- `policy-selection`
- `locomotion-diagnosis`

## Recommended implementation order

1. implement `extract_contract.py`;
2. implement `audit_sim2sim.py`;
3. validate the two scripts with fixtures;
4. use the train/export and evaluation skills manually;
5. add experiment-manifest tooling;
6. automate checkpoint ranking only after result schemas are stable.

The two Python documents currently define interfaces/specifications. They are intentionally not fake implementations.
