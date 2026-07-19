# Current Go2 Training Contract

This file is a convenience snapshot of the current main-branch policy
contract. It is not authoritative and must not be used to reconstruct a
historical run.

Use these sources instead when precision matters:

- historical run: the exact checkpoint plus `params/env.yaml` and
  `params/agent.yaml`;
- new experiment: the current working tree plus runtime CLI overrides;
- cross-simulator comparison: a contract artifact produced or verified by the
  `sim2sim-contract-audit` workflow.

## Current policy-side defaults

- task: `RobotLab-Go2-v0`
- action type: joint-position target
- action scale: `0.25`
- single-frame policy observation dimension: `45`
- policy history length: `10`
- physics timestep: `0.005 s`
- decimation: `4`
- control timestep: `0.020 s`
- control frequency: `50 Hz`

## Ordered actions and joints

1. `FL_hip_joint`
2. `FL_thigh_joint`
3. `FL_calf_joint`
4. `FR_hip_joint`
5. `FR_thigh_joint`
6. `FR_calf_joint`
7. `RL_hip_joint`
8. `RL_thigh_joint`
9. `RL_calf_joint`
10. `RR_hip_joint`
11. `RR_thigh_joint`
12. `RR_calf_joint`

## Single-frame policy observation layout

| Term | Dimension | Scale |
| --- | ---: | ---: |
| Base angular velocity | 3 | 0.25 |
| Projected gravity | 3 | 1.0 |
| Velocity command | 3 | 1.0 |
| Relative joint position | 12 | 1.0 |
| Relative joint velocity | 12 | 0.05 |
| Previous action | 12 | 1.0 |

## Maintenance

Whenever observation, action, joint ordering, history, or timing changes,
update this snapshot in the same review or replace it with a generated contract
artifact. Never let this document override current source or saved run config.
