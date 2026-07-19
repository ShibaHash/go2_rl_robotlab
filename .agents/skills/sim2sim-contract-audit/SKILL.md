---
name: sim2sim-contract-audit
description: Audit compatibility between go2_rl_robotlab IsaacLab training, exported policy, standalone MuJoCo deployment, and RoboGauge. Trigger on IsaacLab-vs-MuJoCo behavior differences, joint/observation/action mapping questions, timing mismatches, or validation-profile drift. Do not tune rewards before deterministic contract errors are resolved.
---

# Sim2Sim Contract Audit

## Goal

Determine whether a cross-simulator comparison is valid before attributing behavior differences to reinforcement learning.

This skill compares:

- training contract;
- exported model contract;
- standalone MuJoCo contract;
- RoboGauge contract.

The preferred deterministic implementation is `tools/agent/audit_sim2sim.py`.

---

## Core principle

When IsaacLab succeeds and MuJoCo fails:

**contract first, physics second, policy last.**

Do not recommend reward, curriculum, or policy architecture changes while a deterministic interface error remains unresolved.

---

## Contract domains

Audit these domains independently.

### 1. Identity

- task name;
- training run;
- checkpoint;
- export source checkpoint;
- export format;
- policy class/model family.

### 2. Observation

Check:

- total input dimension;
- single-frame dimension;
- term order;
- per-term dimensions;
- scales;
- clipping when relevant;
- relative versus absolute definitions;
- noise behavior;
- command order;
- command scaling;
- projected-gravity convention;
- quaternion convention if observation construction depends on it;
- history length;
- history ownership:
  - external wrapper;
  - model internal state/history;
  - flattened history input.

Current main-branch policy single-frame layout is expected to be:

1. base angular velocity, 3;
2. projected gravity, 3;
3. velocity command, 3;
4. relative joint position, 12;
5. relative joint velocity, 12;
6. previous action, 12.

Do not use this default for historical runs when saved config exists.

### 3. Action

Check:

- action dimension;
- action ordering;
- action scaling;
- default-position offset;
- clipping;
- control type;
- model-order to MuJoCo-order permutation;
- MuJoCo-order to model-order permutation.

### 4. Robot/joints

Check:

- joint names;
- exact order;
- default joint positions;
- joint limits;
- velocity limits when used by control or clipping;
- actuator assignment.

A permutation mismatch is an `ERROR`.

### 5. Timing

Record separately:

- training physics `dt`;
- training decimation;
- training control `dt`;
- MuJoCo physics `dt`;
- frame skip;
- MuJoCo/RoboGauge control `dt`.

Different physics timesteps are not automatically wrong.

Classify as `PASS` or `EXPECTED_DIFFERENCE` when:

- the policy control timestep matches the intended value;
- frame skip is an integer;
- the control semantics are equivalent.

Classify as `ERROR` when:

- the actual policy update period is unintentionally different;
- frame skip is invalid;
- the model is evaluated at an incompatible frequency without an explicit design reason.

### 6. Actuator/control profile

Check:

- stiffness/Kp;
- damping/Kd;
- motor model versus simple PD;
- torque limits;
- action delay;
- motor-level delay;
- armature;
- joint damping/friction;
- actuator saturation.

Differences here are normally `WARNING`, not `ERROR`, unless the validation claims to use an identical actuator contract.

Always name the validation profile.

Example:

```yaml
validation_profile:
  name: robogauge_go2_lab_v1
  control_type: position
  kp: ...
  kd: ...
```

### 7. Environment/physics

Record:

- friction;
- restitution;
- base mass modification;
- terrain;
- contact settings when available;
- domain randomization active during validation;
- sensor noise;
- action delay.

These differences affect robustness interpretation but normally do not invalidate the model interface.

---

## Required severity classes

Use exactly these conceptual classes.

### PASS

Exact or semantically equivalent.

Example:

- training control dt = 0.020 s;
- MuJoCo control dt = 0.020 s.

### EXPECTED_DIFFERENCE

Intentional implementation difference that preserves the intended contract.

Example:

- IsaacLab physics dt = 0.005 s;
- MuJoCo physics dt = 0.002 s;
- both update the policy at 0.020 s.

### WARNING

Behavior-affecting difference that should be recorded and may explain metric differences.

Example:

- standalone MuJoCo uses one PD profile;
- RoboGauge uses another PD profile.

### SEMANTIC_WARNING

A textual/numeric mismatch whose effect depends on implementation.

Example:

- training config history length differs from a deploy config field;
- exported CTS policy may maintain history internally.

Do not call this an error until data flow is traced.

### ERROR

A deterministic incompatibility likely to invalidate the comparison.

Examples:

- observation input dimension mismatch;
- wrong joint order;
- missing command scaling;
- invalid action permutation;
- wrong exported checkpoint;
- incompatible model input type.

---

## Audit workflow

### Step 1: resolve exact artifacts

Identify:

- training run;
- checkpoint;
- exported model;
- standalone MuJoCo config, if used;
- RoboGauge task/robot config, if used;
- evaluation result directory.

Do not audit vague labels such as "latest model" when exact paths can be resolved.

### Step 2: extract training contract

Prefer:

```bash
python tools/agent/extract_contract.py \
  --run-dir <RUN_DIR> \
  --checkpoint <CHECKPOINT> \
  --output <CONTRACT_YAML>
```

Use saved run configuration for historical runs.

### Step 3: extract/parse validation contracts

Parse standalone MuJoCo and RoboGauge configuration without launching simulation when possible.

Trace custom robot adapter code when a value is computed rather than stored directly.

### Step 4: compare

Compare deterministic fields first:

- dimensions;
- order;
- scales;
- mappings;
- timing.

Then compare behavioral profiles:

- actuator;
- physics;
- noise/randomization.

### Step 5: report blockers

If any `ERROR` exists:

- summarize the likely effect;
- point to both conflicting sources;
- recommend the smallest correction;
- stop policy-level diagnosis.

### Step 6: report warnings

For warnings:

- do not force equality unless required;
- explain whether the difference prevents fair A/B comparison;
- recommend naming/versioning the validation profile.

---

## Required report structure

```markdown
# Sim2Sim Contract Audit

## Verdict
PASS | PASS_WITH_WARNINGS | FAIL

## Artifacts
- training run:
- checkpoint:
- exported model:
- standalone MuJoCo profile:
- RoboGauge profile:

## Blocking errors
...

## Warnings
...

## Contract matrix
| Domain | Training | MuJoCo | RoboGauge | Status | Notes |

## Mapping checks
...

## Timing checks
...

## Actuator-profile checks
...

## Recommended next action
...
```

---

## Known repository-specific checks

Always pay attention to:

- `JOINT_NAMES` ordering in the Go2 environment config;
- `preserve_order=True`;
- action scale;
- 45-dimensional single-frame observation structure;
- policy history semantics;
- current training physics dt and decimation;
- RoboGauge `mj2model_dof_indices`;
- inverse `model2mj` mapping;
- default joint positions;
- RoboGauge command scaling;
- standalone MuJoCo versus RoboGauge PD profile differences;
- exported CTS/MoE model history behavior.

Do not hard-code current values in the audit tool when they can be extracted.

---

## Handoff

When the audit verdict is:

- `FAIL`
  - fix the contract first;

- `PASS_WITH_WARNINGS`
  - run a controlled validation with explicitly named profiles;

- `PASS`
  - proceed to `robogauge-evaluation` or `locomotion-diagnosis`.
