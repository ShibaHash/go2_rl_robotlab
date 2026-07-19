# `extract_contract.py` Interface Specification

## Purpose

`extract_contract.py` creates a deterministic, machine-readable description of the training-side policy/control contract for a specific `go2_rl_robotlab` run or for the current source configuration.

Primary use cases:

- bind a checkpoint to its historical training configuration;
- provide input to `audit_sim2sim.py`;
- create experiment manifests;
- prevent current-source settings from being mistaken for historical-run settings.

The first implementation should be static/offline where possible and should not launch Isaac Sim by default.

---

## Proposed location

```text
tools/agent/extract_contract.py
```

---

## CLI

### Historical run mode

```bash
python tools/agent/extract_contract.py \
  --run-dir logs/rsl_rl/go2_moe_cts/<RUN> \
  --checkpoint logs/rsl_rl/go2_moe_cts/<RUN>/model_50000.pt \
  --output artifacts/contracts/model_50000.training_contract.yaml
```

### Current source mode

```bash
python tools/agent/extract_contract.py \
  --source-current \
  --task RobotLab-Go2-v0 \
  --output artifacts/contracts/current.training_contract.yaml
```

### Diff/debug output

```bash
python tools/agent/extract_contract.py \
  --run-dir <RUN_DIR> \
  --checkpoint <CHECKPOINT> \
  --output <OUTPUT> \
  --report <OUTPUT_MD> \
  --strict
```

---

## Arguments

### Required mode selection

Exactly one of:

- `--run-dir PATH`
  - extract from a historical run;

- `--source-current`
  - extract from the current source tree.

### Common arguments

- `--checkpoint PATH`
  - optional but strongly recommended in historical mode;
  - must be stored as an exact resolved path;
  - may be omitted when extracting run-level configuration only.

- `--task NAME`
  - default: `RobotLab-Go2-v0`;
  - used mainly for current-source mode.

- `--output PATH`
  - required;
  - YAML by default;
  - JSON allowed when extension is `.json`.

- `--report PATH`
  - optional human-readable Markdown summary.

- `--repo-root PATH`
  - optional;
  - default: auto-detect git root.

- `--strict`
  - exit nonzero when required contract fields cannot be resolved.

- `--allow-source-fallback`
  - historical mode only;
  - allows unresolved fields to fall back to current source;
  - every fallback must be marked with provenance;
  - default: false.

- `--verbose`
  - print provenance/debug details.

---

## Exit codes

- `0`
  - contract created successfully;

- `2`
  - CLI/input error;

- `3`
  - required file missing;

- `4`
  - parse error;

- `5`
  - unresolved required contract field in strict mode;

- `6`
  - inconsistent source data;

- `10+`
  - unexpected internal error.

Do not use exit code `0` for a partially empty contract in strict mode.

---

## Input sources

### Historical mode

Required preferred sources:

1. `<run_dir>/params/env.yaml`;
2. `<run_dir>/params/agent.yaml`.

Optional sources:

- checkpoint filename;
- training log;
- git metadata recorded by the runner;
- repository git state;
- task source from the matching commit when available.

Do not silently parse current `env_cfg.py` as if it were historical truth.

### Current-source mode

Inspect:

- `source/robot_lab/robot_lab/tasks/go2/env_cfg.py`;
- `source/robot_lab/robot_lab/tasks/go2/rsl_rl_cfg.py`;
- `source/robot_lab/robot_lab/tasks/go2/__init__.py`.

Implementation preference:

1. static AST parsing where practical;
2. controlled Python import without Isaac Sim launch if possible;
3. simulator-backed introspection only behind an explicit future flag.

---

## Output schema

Top-level:

```yaml
schema:
  name: go2_rl_robotlab.training_contract
  version: 1

provenance:
  mode: historical_run
  generated_at: ""
  repo_root: ""
  git_commit: ""
  git_dirty: null
  sources: []

identity:
  task: RobotLab-Go2-v0
  experiment_name: ""
  run_name: ""
  run_dir: ""
  checkpoint:
    path: ""
    filename: ""
    step: null

policy:
  runner_class: ""
  algorithm_class: ""
  actor_critic_class: ""
  model_family: ""
  expert_num: null

observation:
  policy:
    single_frame_dim: 45
    history_length: 10
    flatten_history_dim: true
    expected_model_input_dim: null
    terms: []
  critic:
    terms: []

action:
  type: joint_position
  dim: 12
  scale: []
  use_default_offset: true
  preserve_order: true
  joint_order: []

control:
  physics_dt: 0.005
  decimation: 4
  control_dt: 0.02
  control_frequency_hz: 50.0

robot:
  asset_config: ""
  joint_order: []
  default_joint_positions: {}
  joint_limits: {}
  velocity_limits: {}

actuator:
  model: ""
  stiffness: {}
  damping: {}
  effort_limits: {}
  velocity_limits: {}
  delay: {}

domain_randomization:
  events: {}

reward:
  terms: {}

curriculum:
  terms: {}

export:
  expected_exporter: ""
  history_semantics: unknown

unresolved: []
warnings: []
```

Fields may be extended without removing existing fields within schema version 1.

---

## Observation term schema

Each policy observation term:

```yaml
- name: base_ang_vel
  order: 0
  dim: 3
  scale: 0.25
  clip: [-100.0, 100.0]
  noise:
    type: uniform
    min: -0.2
    max: 0.2
  semantic: body_angular_velocity
  provenance:
    source: params/env.yaml
    path: observations.policy.base_ang_vel
```

For terms whose dimension cannot be directly determined:

- derive from explicit joint list or function contract;
- otherwise set `dim: null`;
- add to `unresolved`.

---

## Action scale schema

Support both scalar and per-joint scales.

Recommended normalized representation:

```yaml
action:
  scale_by_joint:
    FL_hip_joint: 0.25
    FL_thigh_joint: 0.25
    ...
```

Do not keep regex-only patterns as the sole normalized representation when the ordered joint list is known.

Preserve the original pattern configuration under a raw/provenance field if useful.

---

## Provenance

Every important extracted field should have traceable provenance.

At minimum preserve a source list:

```yaml
provenance:
  sources:
    - path: <run>/params/env.yaml
      role: historical_env_config
    - path: <run>/params/agent.yaml
      role: historical_agent_config
```

For source fallback:

```yaml
field_provenance:
  action.scale:
    source: current_source_fallback
    path: source/.../env_cfg.py
    warning: true
```

---

## Required fields in strict mode

Strict mode should require:

- task;
- ordered action/joint list;
- action dimension;
- action scale or explicit unresolved scale;
- policy observation term order;
- policy observation dimensions;
- policy observation scales;
- policy history length or explicit history ownership;
- physics dt;
- decimation;
- control dt;
- checkpoint identity when `--checkpoint` is supplied.

For this repository, inability to resolve joint order is a hard failure.

---

## Validation rules

The tool should validate internally:

```text
control_dt == physics_dt * decimation
```

within floating-point tolerance.

Also validate:

- sum of single-frame observation term dimensions equals `single_frame_dim`;
- action dim equals joint-order length for the current Go2 task;
- no duplicate joint names;
- history length is positive;
- checkpoint belongs to or is explicitly external to the run directory.

Do not infer model input dimension as `single_frame_dim * history_length` when the policy architecture may manage history internally. Store this separately and mark semantics.

---

## Python API

Recommended public API:

```python
from pathlib import Path
from typing import Any

def extract_historical_contract(
    run_dir: Path,
    checkpoint: Path | None = None,
    repo_root: Path | None = None,
    allow_source_fallback: bool = False,
) -> dict[str, Any]:
    ...

def extract_current_contract(
    repo_root: Path,
    task: str = "RobotLab-Go2-v0",
) -> dict[str, Any]:
    ...

def validate_contract(
    contract: dict[str, Any],
    strict: bool = False,
) -> list[dict[str, Any]]:
    ...

def write_contract(
    contract: dict[str, Any],
    output: Path,
) -> None:
    ...
```

CLI `main()` should call these functions rather than containing extraction logic directly.

---

## Non-goals for v1

Do not implement in v1:

- automatic simulator launch;
- checkpoint neural-network introspection requiring Isaac Sim;
- direct RoboGauge parsing;
- automatic config modification;
- reward tuning;
- experiment ranking.

These belong to other tools/skills.

---

## Acceptance tests

### Test 1: current main-branch static contract

Expected core values include:

- 12 ordered Go2 joints;
- action scale 0.25 per joint;
- single-frame policy observation dimension 45;
- history length 10;
- physics dt 0.005;
- decimation 4;
- control dt 0.020.

### Test 2: historical config precedence

Modify current source after creating a fixture historical run.

The extracted historical contract must remain based on fixture `params/*.yaml`.

### Test 3: broken joint order

Duplicate or remove a joint in a fixture.

Strict mode must exit nonzero.

### Test 4: timing mismatch

Fixture:

- physics dt 0.005;
- decimation 4;
- stored control dt 0.03.

The tool must flag inconsistency.

### Test 5: unresolved history semantics

When history length is known but exported-model ownership is unknown, extraction succeeds with an explicit semantic warning rather than inventing an input dimension.
