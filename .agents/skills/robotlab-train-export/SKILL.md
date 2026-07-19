---
name: robotlab-train-export
description: Manage go2_rl_robotlab training, resume, playback, checkpoint identification, and policy export. Use for RobotLab-Go2-v0 experiments and exported policy generation. Do not use for RoboGauge metric interpretation or sim2sim root-cause diagnosis.
---

# RobotLab Train and Export

## Goal

Execute reproducible training and export workflows for this repository without mixing configuration from different runs.

This skill owns:

- inspecting the active Go2 task and RSL-RL configuration;
- creating a controlled experiment;
- training;
- resuming;
- locating checkpoints;
- IsaacLab playback;
- exporting the intended policy.

It does not own:

- RoboGauge benchmark design;
- checkpoint ranking from metrics;
- sim2sim mismatch diagnosis.

Use the corresponding skills for those jobs.

---

## Required repository context

Inspect these files first when relevant:

- `source/robot_lab/robot_lab/tasks/go2/env_cfg.py`
- `source/robot_lab/robot_lab/tasks/go2/rsl_rl_cfg.py`
- `source/robot_lab/robot_lab/tasks/go2/__init__.py`
- `scripts/rsl_rl/train.py`
- `scripts/rsl_rl/play.py`

For a historical run, inspect:

- `<run_dir>/params/env.yaml`
- `<run_dir>/params/agent.yaml`
- checkpoint filename/path;
- available git metadata/logs.

The current source tree is not the source of truth for an old checkpoint.

---

## Workflow: create a new experiment

### Step 1: identify the baseline

Record:

- baseline run directory;
- baseline checkpoint;
- baseline git commit if available;
- baseline evaluation result if the request is comparative.

If the user did not name a baseline, use the closest explicitly known stable run, not an arbitrary latest run.

### Step 2: state the hypothesis

Write one sentence:

`Changing <parameter/group> from <baseline> to <candidate> is expected to improve <specific behavior/metric> because <mechanism>.`

If the requested change mixes unrelated factors, point this out and keep a manifest of every changed factor.

### Step 3: inspect the diff before running

Show only the intended configuration/code difference.

Verify that unrelated values did not change.

### Step 4: choose a unique run name

Recommended pattern:

`<date>_<topic>_<variant>`

Examples:

- `2026-07-19_pd_responsive`
- `2026-07-19_knee_kd_090`
- `2026-07-19_reward_action_rate_x2`

Never reuse a baseline run directory.

### Step 5: run lightweight checks

Prefer checks that do not start a full simulator when possible.

At minimum:

- Python syntax for edited files;
- imports if the environment supports them;
- task registration visibility when practical;
- config extraction or static contract extraction.

### Step 6: print and run the exact command

Default training entry point:

```bash
python scripts/rsl_rl/train.py --task=RobotLab-Go2-v0 --headless
```

Add only needed overrides.

When using asynchronous RoboGauge integration, preserve the exact server port and training arguments in the experiment record.

### Step 7: preserve run configuration

The training script saves run configuration under the run's `params/` directory.

Treat these snapshots as immutable evidence for that run.

---

## Workflow: resume training

Before resume:

1. resolve the exact checkpoint;
2. resolve its parent run;
3. inspect saved `env.yaml` and `agent.yaml`;
4. check whether the current working tree differs from the original run;
5. explicitly state whether resume is:
   - exact continuation;
   - continuation with changed config/code.

Never describe a modified-code resume as an exact continuation.

---

## Workflow: select a checkpoint for export

Do not assume the newest checkpoint is the best.

When the user asks only to export a specific checkpoint, export that exact checkpoint.

When the user asks for the best checkpoint:

- hand off ranking to `policy-selection`;
- export the selected exact checkpoint after ranking.

Record:

- checkpoint path;
- checkpoint step/iteration;
- parent run;
- export format;
- export output path.

---

## Workflow: playback and export

Use `scripts/rsl_rl/play.py` according to the repository's current CLI.

Before export, verify:

- task is `RobotLab-Go2-v0` unless intentionally changed;
- checkpoint path resolves to the intended file;
- correct runner/model type is used;
- the export is compatible with the CTS/MoE policy implementation.

After export, report:

- source checkpoint;
- exported path;
- file size;
- format;
- whether a quick load/smoke check succeeded.

Do not claim MuJoCo compatibility merely because export succeeded.

Invoke `sim2sim-contract-audit` before meaningful cross-simulator comparison.

---

## Experiment manifest

For each experiment, create or update a machine-readable manifest when the repository has an experiment-recording workflow.

Recommended fields:

```yaml
schema_version: 1
experiment:
  name: ""
  hypothesis: ""
  created_at: ""
  baseline_run: ""
  baseline_checkpoint: ""

source:
  git_commit: ""
  git_dirty: false
  patch_path: ""

training:
  task: RobotLab-Go2-v0
  run_dir: ""
  seed: null
  runtime_overrides: {}
  env_config_path: ""
  agent_config_path: ""

artifacts:
  checkpoints: []
  selected_checkpoint: ""
  exported_models: []

validation:
  contract_audit: ""
  standalone_mujoco: []
  robogauge: []
```

Do not fabricate unavailable fields. Use null/empty values and explain what is missing.

---

## Safety and reproducibility rules

Never:

- delete old runs to make room without explicit instruction;
- overwrite a baseline checkpoint;
- silently edit a saved historical config;
- mix current-source config with a historical checkpoint and present it as exact;
- launch multiple expensive training jobs unless requested;
- change reward and actuator settings together without recording both changes.

Prefer:

- one experiment hypothesis;
- one run name;
- one exact checkpoint;
- one explicit export artifact.

---

## Handoff

After training/export:

- use `sim2sim-contract-audit` before interpreting simulator differences;
- use `robogauge-evaluation` to generate comparable evaluation data;
- use `policy-selection` when multiple checkpoints compete;
- use `locomotion-diagnosis` only after contract problems are ruled out.
