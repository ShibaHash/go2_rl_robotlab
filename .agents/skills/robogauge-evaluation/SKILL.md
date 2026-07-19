---
name: robogauge-evaluation
description: Plan and run RoboGauge evaluation for go2_rl_robotlab exported policies using Single, Multi, Level, or Stress pipelines. Use for benchmark execution, evaluation-profile selection, asynchronous evaluation integration, and comparable result collection. Do not decide the final best checkpoint without the policy-selection skill.
---

# RoboGauge Evaluation

## Goal

Generate reliable, comparable MuJoCo-based policy evaluation data with the least expensive pipeline that can answer the question.

This skill owns:

- choosing Single/Multi/Level/Stress;
- constructing commands;
- recording evaluation profiles;
- validating result completeness;
- collecting result artifacts.

It does not own:

- final checkpoint ranking;
- RL root-cause diagnosis.

---

## Pipeline selection

### Single

Use for:

- first smoke test after export;
- checking model load;
- checking basic observation/action flow;
- quick basic scenario validation.

Do not use a single run as strong evidence that one checkpoint is better than another.

### Multi

Use for:

- routine checkpoint comparison;
- robustness across seeds;
- controlled friction/base-mass sweeps;
- candidate ranking.

This is the default quantitative comparison stage.

### Level

Use for:

- maximum terrain difficulty;
- terrain capability comparison;
- testing where performance breaks as terrain level increases.

### Stress

Use for:

- final candidates;
- broad multi-terrain robustness;
- release/final-policy characterization.

Do not send every checkpoint directly to Stress.

---

## Evaluation ladder

Recommended default:

1. standalone MuJoCo or RoboGauge Single;
2. Multi Lite;
3. full Multi;
4. Level for terrain-capability finalists;
5. Stress for final candidates.

"Multi Lite" is a project convention, not necessarily a separate RoboGauge pipeline. Implement it as a reduced Multi parameter grid.

Example:

- fewer seeds;
- fewer friction values;
- fixed/limited base-mass values.

Record the exact grid.

---

## Preflight

Before evaluation, resolve:

- exported model path;
- source checkpoint;
- validation task;
- robot config;
- control profile;
- terrain;
- goals;
- seed list;
- friction list;
- base-mass list;
- number of processes;
- output experiment/run name.

Run `sim2sim-contract-audit` first when:

- this is a new export format;
- a config changed observation/action/timing;
- IsaacLab and MuJoCo behavior disagree;
- the robot adapter changed;
- PD/control settings changed in only one validation path.

---

## Comparable-evaluation rule

Two results are directly rankable only when relevant evaluation conditions are equivalent.

At minimum compare:

- same RoboGauge code/version;
- same task;
- same robot configuration;
- same model adapter;
- same goal set;
- same terrain and level;
- same seed grid;
- same friction grid;
- same base-mass grid;
- same metric implementation;
- same control profile.

If profiles differ, label the comparison exploratory.

Do not merge metrics from incompatible profiles into one ranking table without normalization and explicit justification.

---

## Direct execution patterns

Use the repository's current RoboGauge CLI.

Conceptual examples:

### Single

```bash
python robogauge/scripts/run.py \
  --task <TASK> \
  --experiment-name <NAME> \
  --headless
```

### Multi

```bash
python robogauge/scripts/run.py \
  --task <TASK> \
  --experiment-name <NAME> \
  --multi \
  --num-processes <N> \
  --seeds <SEEDS...> \
  --frictions <FRICTIONS...> \
  --headless
```

### Level

```bash
python robogauge/scripts/run.py \
  --task <TASK> \
  --experiment-name <NAME> \
  --search-max-level \
  --seeds <SEEDS...> \
  --search-seeds <SEARCH_SEEDS...> \
  --frictions <ONE_FRICTION> \
  --headless
```

### Stress

```bash
python robogauge/scripts/run.py \
  --task <TASK_BASE> \
  --experiment-name <NAME> \
  --stress-benchmark \
  --stress-terrain-names <TERRAINS...> \
  --num-processes <N> \
  --seeds <SEEDS...> \
  --search-seeds <SEARCH_SEEDS...> \
  --frictions <FRICTIONS...> \
  --headless
```

Use actual registered task names from the installed RoboGauge version rather than guessing.

---

## Asynchronous training integration

The main training repository supports optional asynchronous RoboGauge evaluation.

When using it:

1. record RoboGauge server host/port;
2. record RoboGauge commit/version;
3. record evaluation task mapping;
4. record checkpoint submission interval;
5. do not assume evaluation finishes before the next checkpoint;
6. treat queued tasks as pending, not failed;
7. ensure final pending tasks complete before final ranking.

Do not compare a completed checkpoint against another checkpoint whose evaluation is still partial.

---

## Result collection

For every evaluated model, preserve:

```yaml
schema_version: 1

model:
  exported_path: ""
  source_checkpoint: ""
  source_run: ""

evaluation:
  framework: robogauge
  commit: ""
  pipeline: single|multi|level|stress
  task: ""
  experiment_name: ""
  run_name: ""
  control_profile: ""
  seeds: []
  frictions: []
  base_masses: []
  terrain: ""
  level: null
  goals: []

artifacts:
  result_dir: ""
  aggregated_results: ""
  configs: ""

status:
  complete: false
  failed_subruns: []
  warnings: []
```

Prefer linking to RoboGauge's generated config/result files rather than duplicating every raw result.

---

## Failure handling

A failed subrun is data.

Do not silently drop failed combinations.

For Multi evaluation:

- count total combinations;
- count successful combinations;
- list failed combinations;
- identify whether failure is:
  - model error;
  - simulator error;
  - penetration/recovery warning;
  - metric failure;
  - infrastructure/process failure.

A checkpoint with many failed subruns should not outrank a stable checkpoint merely because its surviving runs have high scores.

---

## Output summary

After an evaluation, report:

- exact model;
- exact profile;
- pipeline;
- completion status;
- major aggregate metrics;
- failures/warnings;
- result paths;
- whether the result is comparable to the requested baseline.

Do not declare the winner here when multiple checkpoints are being compared. Hand off to `policy-selection`.
