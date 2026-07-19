# `audit_sim2sim.py` Interface Specification

## Purpose

`audit_sim2sim.py` compares the training contract produced by `extract_contract.py` with one or more validation contracts:

- standalone MuJoCo deployment;
- RoboGauge robot/task configuration;
- optional exported-model metadata.

It produces:

1. deterministic machine-readable findings;
2. a concise Markdown audit report;
3. a verdict that can gate downstream diagnosis.

The v1 tool should not launch IsaacLab or run a full RoboGauge benchmark.

---

## Proposed location

```text
tools/agent/audit_sim2sim.py
```

---

## CLI

### Training versus standalone MuJoCo

```bash
python tools/agent/audit_sim2sim.py \
  --training-contract artifacts/contracts/model_50000.training_contract.yaml \
  --mujoco-config deploy/deploy_mujoco/configs/go2.yaml \
  --output artifacts/audits/model_50000.audit.yaml \
  --report artifacts/audits/model_50000.audit.md
```

### Training versus RoboGauge

```bash
python tools/agent/audit_sim2sim.py \
  --training-contract <CONTRACT_YAML> \
  --robogauge-root <ROBOGAUGE_REPO> \
  --robogauge-task <TASK_NAME> \
  --model-path <EXPORTED_MODEL> \
  --output <AUDIT_YAML> \
  --report <AUDIT_MD>
```

### Compare all validation paths

```bash
python tools/agent/audit_sim2sim.py \
  --training-contract <CONTRACT_YAML> \
  --mujoco-config <GO2_YAML> \
  --robogauge-root <ROBOGAUGE_REPO> \
  --robogauge-task <TASK_NAME> \
  --model-path <EXPORTED_MODEL> \
  --strict \
  --output <AUDIT_YAML> \
  --report <AUDIT_MD>
```

---

## Arguments

- `--training-contract PATH`
  - required;
  - output from `extract_contract.py`.

- `--mujoco-config PATH`
  - optional;
  - standalone MuJoCo YAML/config.

- `--robogauge-root PATH`
  - optional;
  - local RoboGauge checkout.

- `--robogauge-task NAME`
  - required when RoboGauge parsing needs registered task resolution.

- `--robogauge-config PATH`
  - optional future/alternate mode;
  - explicit saved RoboGauge `configs.yaml` from a completed run;
  - preferred for historical evaluation auditing.

- `--model-path PATH`
  - optional exported policy identity check.

- `--output PATH`
  - required machine-readable YAML/JSON output.

- `--report PATH`
  - optional Markdown report.

- `--strict`
  - exit nonzero when any `ERROR` finding exists.

- `--profile-name NAME`
  - optional human-readable validation profile label.

- `--tolerance FLOAT`
  - default numeric tolerance for scalar equality;
  - suggested default `1e-6`.

- `--verbose`
  - print extraction/mapping details.

---

## Exit codes

- `0`
  - no blocking error;
  - warnings may exist when not strict-warning mode;

- `2`
  - CLI/input error;

- `3`
  - missing source/config;

- `4`
  - parse error;

- `5`
  - invalid training contract;

- `6`
  - deterministic `ERROR` findings in strict mode;

- `7`
  - unable to resolve required validation mapping;

- `10+`
  - unexpected internal error.

---

## Severity model

Every finding must use one of:

- `PASS`
- `EXPECTED_DIFFERENCE`
- `WARNING`
- `SEMANTIC_WARNING`
- `ERROR`

Machine-readable fields:

```yaml
- id: timing.control_dt
  severity: PASS
  domain: timing
  training: 0.02
  validation: 0.02
  message: Policy control timestep matches.
  evidence:
    - ...
  recommendation: null
```

---

## Verdict

Calculate:

- `FAIL`
  - at least one `ERROR`;

- `PASS_WITH_WARNINGS`
  - no `ERROR`, but at least one `WARNING` or `SEMANTIC_WARNING`;

- `PASS`
  - only `PASS` and `EXPECTED_DIFFERENCE`.

`EXPECTED_DIFFERENCE` does not downgrade to warning.

---

## Validation-contract extraction

### Standalone MuJoCo

Normalize when available:

```yaml
validation:
  type: standalone_mujoco

  identity:
    model_path: ""

  observation:
    single_frame_dim: null
    terms: []
    history_length: null
    history_owner: unknown

  action:
    dim: 12
    scale_by_joint: {}
    joint_order: []

  control:
    physics_dt: null
    frame_skip: null
    control_dt: null
    type: position

  robot:
    default_joint_positions: {}
    mujoco_joint_order: []

  actuator:
    kp_by_joint: {}
    kd_by_joint: {}
```

If a field is defined in Python rather than YAML, v1 may use a dedicated parser/adapter for this repository.

Do not execute arbitrary config code without explicit trust boundaries.

### RoboGauge saved-run mode

When `--robogauge-config` points to a completed run's `configs.yaml`, prefer it over current RoboGauge source.

Normalize:

- simulator config;
- robot config;
- gauge config;
- task args.

### RoboGauge current-task mode

Resolve:

- registered task;
- robot config class;
- observation builder;
- action mapping;
- control profile;
- simulator timestep.

For Go2 adapters, inspect or normalize:

- `mj2model_dof_indices`;
- inverse mapping;
- default DOF positions;
- action scale;
- observation scales;
- command scales;
- control dt;
- Kp/Kd.

---

## Comparison rules

## 1. Identity

### Checkpoint/export linkage

If metadata exists:

- exported model source checkpoint must equal requested checkpoint.

Mismatch:

- `ERROR`.

If no metadata exists:

- `WARNING`;
- recommend sidecar export metadata.

---

## 2. Observation

### Dimension

If both sides expose model input dimension and they differ:

- `ERROR`.

If only single-frame dimension is comparable:

- compare single-frame layout;
- do not infer flattened-history input for CTS/MoE without tracing model semantics.

### Term order

Different term order:

- `ERROR`.

### Term scale

Different scale:

- `ERROR` when it changes the actual model input and is not compensated elsewhere;
- `SEMANTIC_WARNING` when normalization is performed inside the exported model and cannot be determined statically.

### Joint-dependent observation mapping

For joint position, velocity, and last action:

- construct the effective model-order permutation;
- verify all 12 model joints appear exactly once;
- verify inverse mapping.

Invalid permutation:

- `ERROR`.

---

## 3. Action

Compare:

- dimension;
- scale;
- default offset;
- joint order;
- model-to-MuJoCo permutation.

Wrong dimension/order:

- `ERROR`.

Different action scale:

- normally `ERROR` for the same exported policy unless explicitly compensated.

---

## 4. Timing

Compute training:

```text
training_control_dt = physics_dt * decimation
```

Compute validation:

```text
validation_frame_skip = control_dt / physics_dt
```

Rules:

### Same control dt, different physics dt

- `EXPECTED_DIFFERENCE` when integer frame skip and intended policy rate match.

### Different control dt

- `WARNING` by default;
- `ERROR` when the exported policy is known to assume the training rate and no resampling/compensation exists.

### Non-integer frame skip

- `ERROR`.

Use numeric tolerance.

---

## 5. Actuator/control profile

Compare:

- control type;
- Kp;
- Kd;
- torque/effort limits;
- delay;
- motor model.

Rules:

- different control type: usually `ERROR`;
- different Kp/Kd: `WARNING`;
- different motor model: `WARNING`;
- missing profile: `WARNING`.

The report must name each profile separately.

Do not merge standalone MuJoCo and RoboGauge into one generic "MuJoCo" profile.

---

## 6. Default pose

Different default joint positions:

- `ERROR` when used to decode action targets differently;
- `WARNING` when difference only affects simulator reset pose.

The tool should distinguish these semantics if possible.

---

## 7. History

Compare:

- training history length;
- deploy config history field;
- exported-model history ownership.

Rules:

- known flattened external history mismatch: `ERROR`;
- known model-internal history with unused external config field: `EXPECTED_DIFFERENCE`;
- unresolved: `SEMANTIC_WARNING`.

Never classify history solely by matching integer fields.

---

## 8. Physics/environment

Compare but do not usually block:

- friction;
- restitution;
- mass variation;
- action delay;
- observation noise;
- terrain.

Use `WARNING` or `EXPECTED_DIFFERENCE` depending on whether the difference is intentional benchmark stress.

---

## Output schema

```yaml
schema:
  name: go2_rl_robotlab.sim2sim_audit
  version: 1

generated_at: ""

inputs:
  training_contract: ""
  standalone_mujoco: ""
  robogauge_config: ""
  robogauge_root: ""
  robogauge_task: ""
  model_path: ""

profiles:
  training: {}
  standalone_mujoco: {}
  robogauge: {}

verdict: PASS_WITH_WARNINGS

summary:
  pass: 0
  expected_difference: 0
  warning: 0
  semantic_warning: 0
  error: 0

findings: []

mapping:
  training_joint_order: []
  mujoco_joint_order: []
  mj2model_indices: []
  model2mj_indices: []
  permutation_valid: null

timing:
  training:
    physics_dt: null
    decimation: null
    control_dt: null
  standalone_mujoco: {}
  robogauge: {}

recommended_next_action: ""
```

---

## Markdown report

Required structure:

```markdown
# Sim2Sim Contract Audit

## Verdict

## Inputs

## Blocking errors

## Warnings

## Contract matrix

| Domain | Field | Training | Standalone MuJoCo | RoboGauge | Status |

## Joint mapping

## Observation mapping

## Action mapping

## Timing

## Actuator profiles

## History semantics

## Recommended next action
```

The report should be concise. Put full normalized data in YAML/JSON.

---

## Python API

Recommended API:

```python
from pathlib import Path
from typing import Any

def load_training_contract(path: Path) -> dict[str, Any]:
    ...

def extract_standalone_mujoco_contract(
    config_path: Path,
    repo_root: Path | None = None,
) -> dict[str, Any]:
    ...

def extract_robogauge_contract_from_saved_config(
    config_path: Path,
) -> dict[str, Any]:
    ...

def extract_robogauge_contract_from_task(
    robogauge_root: Path,
    task_name: str,
) -> dict[str, Any]:
    ...

def compare_contracts(
    training: dict[str, Any],
    standalone_mujoco: dict[str, Any] | None = None,
    robogauge: dict[str, Any] | None = None,
    tolerance: float = 1e-6,
) -> dict[str, Any]:
    ...

def render_markdown_report(audit: dict[str, Any]) -> str:
    ...
```

---

## Implementation architecture

Use parser adapters rather than one giant script.

Suggested future structure:

```text
tools/agent/
├── extract_contract.py
├── audit_sim2sim.py
└── contract/
    ├── schema.py
    ├── training_parser.py
    ├── standalone_mujoco_parser.py
    ├── robogauge_parser.py
    ├── compare.py
    └── report.py
```

For v1, files may remain simpler, but preserve these boundaries in functions.

---

## Important repository-specific acceptance checks

### Check A: joint mapping

Training joint order:

```text
FL hip, thigh, calf
FR hip, thigh, calf
RL hip, thigh, calf
RR hip, thigh, calf
```

The normalized RoboGauge permutation must map every MuJoCo joint into this model order exactly once.

### Check B: observation layout

Expected current single-frame structure:

```text
3 ang_vel
3 projected_gravity
3 command
12 joint_pos
12 joint_vel
12 last_action
= 45
```

### Check C: timing equivalence

Current training:

```text
0.005 * 4 = 0.020 s
```

A validation using another physics dt can still pass when its control dt is 0.020 s and frame skip is valid.

### Check D: PD profile drift

If standalone MuJoCo and RoboGauge use different Kp/Kd:

- create a `WARNING`;
- name both profiles;
- do not report a generic "MuJoCo contract" as if they were identical.

### Check E: history semantics

If training history length is 10 while a deploy config contains another history field:

- trace whether exported model manages history internally;
- unresolved state must be `SEMANTIC_WARNING`, not automatic `ERROR`.

---

## Non-goals for v1

Do not:

- run a benchmark;
- modify configs;
- automatically tune gains;
- automatically retrain;
- decide the best checkpoint;
- infer semantic equivalence from model execution unless a future explicit dynamic mode is added.

---

## Acceptance tests

### Test 1: exact contract

Equivalent normalized training and validation contracts.

Expected:

- `PASS`.

### Test 2: different physics dt, same control dt

Training:

- physics 0.005;
- decimation 4.

Validation:

- physics 0.002;
- control 0.020.

Expected:

- timing physics dt: `EXPECTED_DIFFERENCE`;
- control dt: `PASS`.

### Test 3: swapped FR/RL joint blocks

Expected:

- joint mapping: `ERROR`;
- verdict: `FAIL`.

### Test 4: action scale 0.25 versus 0.5

Expected:

- `ERROR` unless explicit compensation metadata exists.

### Test 5: Kp profile difference

Expected:

- `WARNING`;
- verdict: `PASS_WITH_WARNINGS`.

### Test 6: unresolved history field mismatch

Expected:

- `SEMANTIC_WARNING`;
- not an `ERROR`.

### Test 7: invalid frame skip

Validation control dt not divisible by physics dt within tolerance.

Expected:

- `ERROR`;
- verdict: `FAIL`.
