---
name: locomotion-diagnosis
description: Diagnose Go2 locomotion RL failures using IsaacLab behavior, RoboGauge metrics, experiment diffs, actuator settings, rewards, observations, domain randomization, and curriculum. Use only after sim2sim contract errors are ruled out when cross-simulator behavior differs.
---

# Locomotion Diagnosis

## Goal

Explain the most likely cause of a locomotion failure and propose the smallest next experiment that can distinguish competing hypotheses.

This is a diagnosis skill, not a generic "change rewards until it works" skill.

---

## Evidence hierarchy

Prefer:

1. deterministic contract audit;
2. exact experiment diff;
3. IsaacLab rollout behavior;
4. RoboGauge metric deltas;
5. training curves;
6. logs;
7. visual observations;
8. general RL intuition.

Do not let a plausible story override contradictory measurements.

---

## First split: where does the failure occur?

Classify the symptom.

### A. IsaacLab and MuJoCo both poor

Likely categories:

- training objective;
- policy capacity/optimization;
- observation sufficiency;
- action/control authority;
- curriculum;
- domain randomization;
- reward tradeoff.

### B. IsaacLab good, MuJoCo/RoboGauge poor

Before policy diagnosis, require a sim2sim contract audit.

Then investigate:

- actuator/control profile;
- timing;
- contact model;
- friction/damping/armature;
- default pose;
- delay;
- DR coverage.

### C. Standalone MuJoCo good, RoboGauge poor

Compare validation profiles:

- PD gains;
- robot XML;
- command scaling;
- task/goal distribution;
- randomization;
- terrain;
- noise;
- action delay;
- model adapter.

Do not immediately blame the policy.

### D. RoboGauge aggregate good but one metric poor

Perform metric-specific diagnosis.

---

## Diagnosis tree

### Velocity tracking poor

Check in this order:

1. command observation order and scale;
2. command range;
3. tracking reward definition and weight;
4. control timestep;
5. action scale;
6. actuator response/PD;
7. latency/delay;
8. policy history and recurrent/CTS state;
9. competing regularization penalties;
10. curriculum command distribution.

Useful evidence:

- x/y/yaw error separately;
- low-speed versus high-speed response;
- transient versus steady-state error.

### Yaw drift / asymmetric walking

Check:

1. left-right joint mapping;
2. joint default pose symmetry;
3. actuator gain symmetry;
4. observation/action ordering;
5. command yaw bias;
6. terrain/contact asymmetry;
7. seed sensitivity;
8. policy asymmetry.

Do not diagnose "reward imbalance" before mapping and actuator asymmetry are checked.

### Base roll/pitch instability

Check:

1. PD damping;
2. action smoothness/rate;
3. angular-velocity penalties;
4. base-height objective;
5. mass/COM randomization;
6. contact/friction;
7. terrain curriculum;
8. control frequency.

### High torque / power

Check:

1. action scale;
2. Kp;
3. target-position excursions;
4. action-rate behavior;
5. joint-limit behavior;
6. reward weighting for power/torque;
7. motor model/saturation;
8. mismatch between training and validation actuator profile.

### Poor torque smoothness / oscillation

Check:

1. Kd;
2. action-rate penalty;
3. action-smoothness penalty;
4. policy frequency;
5. action delay;
6. motor delay;
7. observation velocity noise;
8. history semantics;
9. contact chatter.

Distinguish:

- high-frequency actuator oscillation;
- gait-level periodic motion;
- contact-induced spikes.

### Joint-limit violations

Check:

1. action scale;
2. default pose;
3. joint mapping;
4. joint-limit penalty;
5. target clipping;
6. actuator gains;
7. terrain-specific posture demand.

### Terrain robustness poor

Check:

1. terrain curriculum exposure;
2. curriculum progression;
3. terrain sampling distribution;
4. command distribution on terrain;
5. contact/friction DR;
6. base mass/COM DR;
7. observation sufficiency;
8. privileged critic design;
9. actuator robustness.

### Low-speed response poor

Check:

1. command distribution near zero;
2. stand-still logic/thresholds;
3. hip/joint pose penalties near zero command;
4. reward shape around small errors;
5. action regularization dominance;
6. friction/contact dead-zone effects;
7. policy history inertia.

---

## Cross-metric interpretation

Do not optimize one metric in isolation.

Examples:

### Tracking improves, smoothness worsens

Possible mechanisms:

- more aggressive action targets;
- higher effective stiffness;
- weaker action-rate regularization.

Next experiment:

- keep tracking change fixed;
- vary only smoothing/control parameter.

### Stability improves, tracking worsens

Possible mechanisms:

- over-damped actuator;
- excessive posture regularization;
- conservative action scale.

Next experiment:

- test one responsiveness parameter at a time.

### IsaacLab reward improves, RoboGauge robustness worsens

Possible mechanisms:

- overfitting to training distribution;
- DR narrowed unintentionally;
- curriculum changed;
- validation profile mismatch.

Check contract and experiment diff before modifying rewards.

---

## Hypothesis protocol

For every diagnosis, produce at most three leading hypotheses.

For each hypothesis include:

- mechanism;
- evidence for;
- evidence against;
- cheapest discriminating test.

Example:

```markdown
### H1: Kd is too low
Evidence for:
- high-frequency joint oscillation;
- torque-smoothness regression.

Evidence against:
- no oscillation in IsaacLab.

Test:
- same checkpoint, validation-only Kd sweep at fixed Kp and identical RoboGauge profile.
```

Do not propose a large retraining run when a validation-only test can separate hypotheses.

---

## Experiment design rules

Prefer:

- one independent variable;
- same seed set;
- same checkpoint when testing validation/control parameters;
- same RoboGauge profile;
- explicit baseline.

Examples of good experiments:

- same policy, Kd A/B/C in MuJoCo;
- same config, one reward weight changed;
- same checkpoint, two actuator profiles;
- same policy, action-delay on/off.

Examples of poor experiments:

- change Kp, Kd, reward, DR, and action scale together;
- compare two runs with different benchmark grids.

---

## Required output

```markdown
# Locomotion Diagnosis

## Symptom
...

## Evidence used
...

## Contract status
PASS | PASS_WITH_WARNINGS | FAIL

## Leading hypotheses

### H1
- mechanism:
- evidence for:
- evidence against:
- discriminating test:

### H2
...

## Recommended next experiment
- change:
- keep fixed:
- evaluation:
- success criterion:

## Do not change yet
...
```

If contract status is `FAIL`, stop and recommend fixing the contract instead of training changes.
