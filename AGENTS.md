# AGENTS.md

## Purpose

This repository trains Unitree Go2 locomotion policies with
IsaacLab/RobotLab and validates exported policies in MuJoCo and RoboGauge.

Treat the repository as an experiment system, not only as a codebase. The
default loop is:

1. resolve the exact run, checkpoint, and saved configuration;
2. make one controlled change;
3. validate configuration and code;
4. train or resume;
5. export the intended checkpoint;
6. audit the IsaacLab-to-MuJoCo contract;
7. run the lightest useful validation;
8. compare against a named baseline;
9. diagnose only after interface errors are ruled out;
10. propose the smallest useful next experiment.

---

## Execution environment

Repository locations on the Windows host:

- Go2 training: `E:/ROBOT_RL/go2_rl_robotlab`
- RoboGauge: `E:/ROBOT_RL/RoboGauge`

Use explicit interpreters in both local and remote shells. Do not rely on
Conda activation or an arbitrary system Python.

- IsaacLab, RobotLab, training, playback, export, and standalone MuJoCo:
  `E:/ROBOT_RL/conda_envs/go2_rl_robotlab/python.exe`
- RoboGauge server, client, and evaluation:
  `E:/ROBOT_RL/conda_envs/robogauge/python.exe`

Example:

```powershell
& "E:\ROBOT_RL\conda_envs\go2_rl_robotlab\python.exe" scripts\rsl_rl\train.py ...
```

Do not install, uninstall, upgrade, or downgrade packages unless the user
explicitly requests an environment change. Do not try to repair working
dependencies during normal training or evaluation work.

---

## Execution modes

### Common behavior

Local and remote execution use the same:

- repository and explicit Python interpreters;
- task and experiment configuration;
- skills and mandatory gates;
- artifact, logging, and reproducibility requirements.

Do not change experiment semantics merely because execution is local or
remote. Headless mode is an execution choice, not a configuration variant.

### Local interactive

GUI playback, viewers, and interactive simulator inspection are allowed when
they help answer the question.

### Remote execution

- prefer headless mode when GUI interaction is unnecessary;
- never depend on manual simulator clicks;
- write outputs to inspectable files and report log/result paths;
- choose commands that can be resumed or inspected without a GUI.

### Execution permissions

Run repository inspection, static analysis, config parsing, Git operations,
and ordinary unit tests inside the Codex sandbox.

Isaac Sim or AppLauncher may need host access. If a command fails specifically
because of sandbox permissions:

1. do not modify the Python environment or reinstall Isaac Sim;
2. report the exact failed command;
3. request approval to rerun only that command outside the sandbox.

Do not request unrestricted access for the whole task when one simulator
command is the only blocked operation.

### Known Windows runtime caveat

A plain `import robot_lab` may fail before AppLauncher initializes the `omni`
runtime. This alone is not an environment failure. Use an AppLauncher-based
smoke test only when real runtime verification is required.

---

## Repository anchors

Inspect this repository's implementation before relying on generic IsaacLab
knowledge. Do not assume upstream RobotLab, IsaacLab, or another Go2 repository
has identical behavior.

Primary files:

- `source/robot_lab/robot_lab/tasks/go2/env_cfg.py`
  - environment, observations, actions, rewards, events, curriculum, timing,
    and ordered joints;
- `source/robot_lab/robot_lab/tasks/go2/rsl_rl_cfg.py`
  - runner, policy architecture, MoE/CTS, PPO, and checkpoint settings;
- `source/robot_lab/robot_lab/tasks/go2/__init__.py`
  - task registration and configuration entry points;
- `scripts/rsl_rl/train.py`
  - training, runtime overrides, saved run config, and asynchronous RoboGauge;
- `scripts/rsl_rl/play.py`
  - playback, checkpoint loading, and export;
- `deploy/deploy_mujoco/`
  - standalone MuJoCo deployment and smoke tests;
- `E:/ROBOT_RL/RoboGauge`
  - robot adapter, mapping, evaluation profiles, and result generation.

---

## Source-of-truth hierarchy

Do not assume the current training contract. For a new experiment, derive it
from current source and runtime configuration. For a historical experiment,
derive it from the saved run configuration. The convenience snapshot in
`docs/agent/current_contract.md` is not authoritative.

When facts disagree, use this order.

### Historical training run

1. exact checkpoint and run directory;
2. `params/env.yaml`;
3. `params/agent.yaml`;
4. recorded Git commit/state, when available;
5. source from that commit;
6. current working tree.

### New experiment

1. current working tree;
2. runtime CLI overrides;
3. task and agent Python configuration;
4. repository defaults.

### MuJoCo or RoboGauge validation

1. exact result directory and saved validation config;
2. exact robot/task config used by validation;
3. export/model metadata;
4. current validation source.

Never silently combine configuration from different points in time.

---

## Experiment invariants

### One primary hypothesis

Prefer changing one causal group at a time, such as one PD profile, reward
family, observation definition, randomization range, action scale, or
curriculum schedule. Do not bundle unrelated actuator, reward, observation,
and terrain changes unless the user explicitly requests it.

### Preserve baselines

Never overwrite baseline checkpoints, run directories, exported policies, or
RoboGauge results. Use a unique run name for every changed experiment.

### Record experiment identity

For every meaningful experiment, preserve:

- run name, hypothesis, and named parent/baseline;
- Git commit and dirty-tree diff/patch;
- task, seed, and important runtime overrides;
- exact checkpoint and export path;
- validation profile and result paths.

### Require validation

Do not declare the newest checkpoint or highest training reward the best
policy without comparable validation.

---

## Mandatory gates

### Gate A: training

Before a long training run:

- show the intended config diff and identify the baseline;
- verify only the intended causal group changed;
- run the cheapest useful syntax/configuration checks;
- state the exact command, unique run name, and output directory.

Do not mix unrelated cleanup or refactoring into the experiment.

### Gate B: sim2sim

Before tuning rewards, curriculum, or policy architecture to explain an
IsaacLab-to-MuJoCo discrepancy, use `sim2sim-contract-audit` to check
deterministic interface compatibility. A numeric difference is not
automatically an error. Fix or explain every deterministic `ERROR` first.

### Gate C: policy selection

Do not rank checkpoints until evaluation profiles and metric definitions are
comparable, failed or partial runs are identified, and validation
configuration is recorded. Use `policy-selection` for the final ranking.

### Gate D: diagnosis

Before locomotion diagnosis:

1. rule out checkpoint/export failure;
2. rule out deterministic sim2sim contract errors;
3. distinguish validation physics/control-profile differences from policy
   weakness;
4. then use `locomotion-diagnosis`.

Use the lightest validation stage that can answer the current question. Use
`robogauge-evaluation` to select and run the appropriate tier.

---

## Agent tooling rules

Tools under `tools/agent/` must:

- avoid importing Isaac Sim unless explicitly necessary;
- prefer saved YAML and source parsing over simulator startup;
- provide deterministic machine-readable output and a concise human report;
- fail with clear, actionable errors;
- modify training config only with an explicit write/apply flag;
- preserve unknown fields;
- include a schema/version field in generated artifacts.

Prefer YAML or JSON for contracts and Markdown for reports.

---

## Long-running commands

Before launch:

- print the exact command and output/log directory;
- ensure the run name is unique;
- ensure no baseline artifact will be overwritten.

After completion:

- capture and report the process exit code;
- point to logs, results, checkpoints, or exports;
- do not claim success from process startup alone.

---

## Git rules

Before meaningful experiment changes:

- inspect `git status` and identify existing user changes;
- preserve unrelated changes;
- avoid broad formatting edits;
- keep experiment changes reviewable.

Report the commit hash when available. Do not commit automatically unless the
user explicitly asks.

---

## Skill routing

Use the repository skills when their scope matches:

- `robotlab-train-export`: training, resume, playback, checkpoint resolution,
  and export;
- `sim2sim-contract-audit`: IsaacLab, exported policy, standalone MuJoCo, and
  RoboGauge compatibility;
- `robogauge-evaluation`: selecting and running Single, Multi, Level, or Stress
  evaluation and collecting comparable results;
- `policy-selection`: ranking comparable checkpoints and selecting finalists;
- `locomotion-diagnosis`: explaining failures and proposing a controlled next
  experiment after contract errors are ruled out.

Multiple skills may be used in sequence, but keep their responsibilities
separate. Detailed checklists, severity semantics, pipeline selection, and
diagnosis order belong in the relevant Skill rather than this file.

---

## Definition of done

A training-to-validation task is not complete merely because code changed or a
process started. The relevant subset of these artifacts must exist:

- intended config diff and successful configuration check;
- named training run and exact checkpoint;
- exported model;
- sim2sim contract audit;
- MuJoCo or RoboGauge result;
- comparable baseline comparison;
- concise diagnosis and recommended next experiment.

If a step cannot be completed, state exactly what is missing and why.
