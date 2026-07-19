# AGENTS.md

## Purpose

This repository trains Unitree Go2 locomotion policies with IsaacLab/RobotLab and validates exported policies in MuJoCo, including RoboGauge evaluation.

The default engineering loop is:

1. inspect the exact training run and its saved configuration;
2. make one controlled change;
3. validate configuration and code;
4. train or resume;
5. export the intended checkpoint;
6. audit the IsaacLab-to-MuJoCo contract;
7. run the lightest useful MuJoCo/RoboGauge evaluation;
8. compare against a named baseline;
9. diagnose only after interface mismatches are ruled out;
10. propose the next experiment with as few changed variables as possible.

Treat this repository as an experiment system, not only as a codebase.

---

## Development Environment

On the Windows development host, execute go2_rl_robotlab Python commands in the Conda environment `go2_rl_robotlab`.

Prefer:

```
conda run -n go2_rl_robotlab python <script>
```

Do not use an arbitrary system Python.

---

## Windows development host

The primary Windows workspace is:

- Go2 training repository:
  `E:/ROBOT_RL/go2_rl_robotlab`

- RoboGauge repository:
  `E:/ROBOT_RL/RoboGauge`

Use the following Python interpreters explicitly.

### IsaacLab / RobotLab

`E:/ROBOT_RL/conda_envs/go2_rl_robotlab/python.exe`

Use this interpreter for:

- Isaac Sim
- IsaacLab
- robot_lab
- rsl_rl
- training
- playback
- policy export
- standalone MuJoCo

### RoboGauge

`E:/ROBOT_RL/conda_envs/robogauge/python.exe`

Use this interpreter for:

- RoboGauge
- RoboGauge server/client
- RoboGauge MuJoCo evaluation

Do not assume that a newly opened PowerShell has an activated Conda environment.

Prefer explicit Python interpreter paths instead of relying on `python`
or automatic Conda activation.

Do not install, uninstall, upgrade, or downgrade Python packages unless
the user explicitly requests an environment change.

Do not attempt to fix working environment dependencies during normal
training or evaluation tasks.

---

## Repository anchors

Before modifying locomotion behavior, inspect the current implementation rather than relying on generic IsaacLab knowledge.

Primary files:

- `source/robot_lab/robot_lab/tasks/go2/env_cfg.py`
  - environment;
  - observations;
  - actions;
  - rewards;
  - events/domain randomization;
  - curriculum;
  - simulation timestep and decimation;
  - ordered joint list.

- `source/robot_lab/robot_lab/tasks/go2/rsl_rl_cfg.py`
  - runner;
  - policy architecture;
  - MoE/CTS settings;
  - PPO settings;
  - checkpoint interval.

- `source/robot_lab/robot_lab/tasks/go2/__init__.py`
  - task registration and configuration entry points.

- `scripts/rsl_rl/train.py`
  - training entry point;
  - runtime overrides;
  - saved run configuration;
  - optional asynchronous RoboGauge integration.

- `scripts/rsl_rl/play.py`
  - IsaacLab playback;
  - checkpoint loading;
  - policy export.

- `deploy/deploy_mujoco/`
  - standalone MuJoCo smoke-test/deployment path.

External validation repository:

- RoboGauge
  - MuJoCo robot adapter;
  - observation/action mapping;
  - Single/Multi/Level/Stress evaluation pipelines.

Do not assume upstream `robot_lab`, upstream IsaacLab, or another Go2 repository has the same behavior as this repository.

---

## Current known training contract

Use these values only as defaults for the current main branch. For a historical run, saved run configuration is the source of truth.

Current Go2 policy-side defaults include:

- task: `RobotLab-Go2-v0`;
- ordered actions/joints:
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
- action type: joint-position target;
- action scale: `0.25`;
- policy single-frame observation layout:
  - base angular velocity: 3, scale 0.25;
  - projected gravity: 3, scale 1.0;
  - velocity command: 3, scale 1.0;
  - relative joint position: 12, scale 1.0;
  - relative joint velocity: 12, scale 0.05;
  - previous action: 12, scale 1.0;
- single-frame policy observation dimension: 45;
- policy history length: 10;
- physics timestep: 0.005 s;
- decimation: 4;
- control timestep: 0.020 s;
- control frequency: 50 Hz.

Never use this section to reconstruct an old experiment when the run contains saved configuration.

---

## Source-of-truth hierarchy

When facts disagree, use this order.

### Historical training run

1. exact checkpoint and run directory;
2. `params/env.yaml`;
3. `params/agent.yaml`;
4. git state/commit recorded with the run, when available;
5. source code from that commit;
6. current working tree.

### New experiment not yet started

1. current working tree;
2. runtime CLI overrides;
3. task/agent Python configuration;
4. repository defaults.

### MuJoCo/RoboGauge validation

1. exact validation result directory and its saved config;
2. exact robot/task config used by the validation;
3. model/export metadata;
4. current validation source.

Do not silently combine configuration from different points in time.

---

## Experiment discipline

### One primary hypothesis per experiment

Prefer changing one causal group at a time.

Examples of one causal group:

- one PD profile;
- one reward term or tightly coupled reward family;
- one observation definition;
- one domain-randomization range;
- one action scale;
- one curriculum schedule.

Do not combine unrelated reward, actuator, observation, and terrain changes in one experiment unless the user explicitly requests a bundle.

### Preserve baselines

Never overwrite:

- baseline checkpoints;
- baseline run folders;
- exported baseline policies;
- RoboGauge baseline result folders.

Create a new run name for a changed experiment.

### Record changes

For every meaningful experiment, preserve:

- run name;
- hypothesis;
- parent/baseline;
- git commit;
- dirty working-tree diff or patch;
- task;
- seed;
- important runtime overrides;
- exact checkpoint;
- export path;
- validation profile;
- RoboGauge result paths.

### No winner from training reward alone

Do not declare the latest checkpoint or highest training reward to be the best policy without validation.

---

## Mandatory gates

### Gate A: before training

Before starting a long training run:

1. show the intended config diff;
2. identify the baseline;
3. confirm the experiment changes only the intended parameters;
4. run the cheapest available syntax/import/configuration checks;
5. state the exact command that will be executed.

Do not start unrelated cleanup or refactoring in the same change.

### Gate B: before sim2sim diagnosis

When IsaacLab and MuJoCo/RoboGauge disagree, run or perform a sim2sim contract audit first.

Check at minimum:

- observation order;
- observation dimensions;
- observation scales;
- history semantics;
- joint order;
- MuJoCo-to-model and model-to-MuJoCo mapping;
- default joint positions;
- action order;
- action scale;
- command order and scale;
- control timestep;
- physics timestep;
- decimation/frame skip;
- PD gains and control type;
- model/export type.

If a deterministic `ERROR` exists, fix or explain that error before tuning rewards, curriculum, or policy architecture.

### Gate C: before policy selection

Do not rank checkpoints until:

- the same evaluation profile is used;
- the same metric definitions are used;
- failed/partial runs are identified;
- validation configuration is recorded.

### Gate D: before locomotion diagnosis

Separate failures into:

1. training-side failure;
2. export failure;
3. sim2sim contract failure;
4. MuJoCo physics/control-profile difference;
5. actual policy weakness.

Do not jump directly from a symptom to reward tuning.

---

## Validation strategy

Use the lightest evaluation that can answer the question.

### Standalone MuJoCo

Use for:

- visual smoke tests;
- obvious action/observation failures;
- wrong joint mapping;
- unstable startup;
- gross timing/control problems.

A visually successful rollout is not sufficient for policy selection.

### RoboGauge Single

Use for:

- quick sanity checks;
- validating a newly exported model;
- checking whether a candidate can complete a basic scenario.

### RoboGauge Multi

Use for:

- checkpoint comparison;
- robustness comparison across seeds and environment parameters;
- routine candidate ranking.

### RoboGauge Level

Use for:

- maximum terrain difficulty;
- comparing terrain capability.

### RoboGauge Stress

Use for:

- final candidates;
- release-quality comparison;
- broad robustness characterization.

Do not run the most expensive benchmark when a cheaper stage can reject the candidate.

---

## Sim2sim comparison semantics

A difference is not automatically an error.

Classify each audit item as:

- `PASS`
  - exact or semantically equivalent;

- `EXPECTED_DIFFERENCE`
  - intentionally different but compatible;
  - example: different physics timesteps with the same control timestep and valid integer frame skip;

- `WARNING`
  - may change behavior and must be recorded;
  - example: different PD profiles between standalone MuJoCo and RoboGauge;

- `SEMANTIC_WARNING`
  - apparently different values whose meaning depends on implementation;
  - example: external history length versus history maintained inside an exported CTS model;

- `ERROR`
  - deterministic incompatibility likely to invalidate comparison;
  - example: incorrect joint permutation or observation dimension.

Do not turn every numeric difference into an error.

---

## Diagnosis order

When a policy works in IsaacLab but performs poorly in MuJoCo/RoboGauge, inspect in this order:

1. model/checkpoint identity;
2. export correctness;
3. observation contract;
4. action contract;
5. joint mapping;
6. timing;
7. actuator/control profile;
8. initial pose/default joint pose;
9. contact/friction/armature/damping differences;
10. domain-randomization coverage;
11. policy/reward/curriculum weakness.

When the policy is poor in both IsaacLab and MuJoCo, prioritize training design over sim2sim mismatch.

---

## Coding rules for agent tools

Agent-support tools under `tools/agent/` must:

- run without importing Isaac Sim unless explicitly necessary;
- prefer parsing saved YAML and source text over launching a simulator;
- provide deterministic machine-readable output;
- also provide a concise human-readable report;
- fail with clear actionable errors;
- never modify training configs unless called with an explicit write/apply flag;
- preserve unknown fields;
- include a schema/version field in generated artifacts.

Prefer YAML or JSON for contracts and Markdown for reports.

---

## Long-running commands

Training and full RoboGauge evaluations can be long-running.

Before launching:

- print the exact command;
- print output/log directory;
- ensure the run name is unique;
- ensure baseline artifacts are not overwritten.

After launching:

- capture process return code when the process ends;
- point to logs/results;
- do not claim success from process startup alone.

When working remotely, prefer commands and log paths that can be resumed or inspected without a GUI.

---

## Git rules

Before meaningful experiment changes:

- inspect `git status`;
- identify existing user changes;
- do not discard unrelated changes;
- avoid broad formatting edits;
- keep experiment changes reviewable.

When reporting a result, include the commit hash when available.

Do not commit automatically unless explicitly asked.

---

## Skill routing

Use these repository skills when their scope matches:

- `robotlab-train-export`
  - training, resume, playback, checkpoint selection for export, export workflow;

- `sim2sim-contract-audit`
  - IsaacLab ↔ standalone MuJoCo ↔ RoboGauge compatibility checks;

- `robogauge-evaluation`
  - choosing and running Single/Multi/Level/Stress evaluation;

- `policy-selection`
  - comparing checkpoints and selecting candidates from comparable evaluation results;

- `locomotion-diagnosis`
  - explaining locomotion failures and proposing the next controlled experiment after contracts are checked.

Multiple skills may be used in sequence, but keep their responsibilities separate.

---

## Definition of done

A training-to-validation task is not complete merely because code was changed.

For a full experiment loop, done means the relevant subset of the following exists:

- intended config diff;
- successful configuration check;
- named training run;
- exact checkpoint;
- exported model;
- sim2sim contract audit;
- MuJoCo/RoboGauge result;
- baseline comparison;
- concise diagnosis;
- recommended next experiment.

If a step cannot be completed, state exactly which step is missing and why.
