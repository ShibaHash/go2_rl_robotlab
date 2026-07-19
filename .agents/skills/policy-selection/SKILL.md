---
name: policy-selection
description: Compare and rank multiple go2_rl_robotlab checkpoints or exported policies from comparable RoboGauge results. Use for candidate screening, Pareto ranking, regression detection, and selecting finalists. Do not rank results produced under incompatible evaluation profiles as if they were directly comparable.
---

# Policy Selection

## Goal

Select robust policy candidates using comparable quantitative evidence rather than latest-checkpoint bias or one scalar training reward.

This skill consumes:

- exact checkpoint/model identity;
- evaluation profile;
- RoboGauge results;
- failure rate;
- optional training-side metrics.

It produces:

- candidate ranking;
- Pareto/frontier view;
- regressions;
- finalists;
- justification.

---

## Preconditions

Before ranking, verify:

1. every candidate maps to an exact checkpoint;
2. every candidate has a complete or explicitly partial evaluation;
3. profiles are comparable;
4. metric direction is known;
5. failed subruns are represented;
6. baseline is identified.

If profiles differ materially, split candidates into separate comparison groups.

---

## Default selection ladder

For many checkpoints:

### Stage 0: eligibility

Reject or flag:

- export failures;
- model-load failures;
- deterministic sim2sim contract errors;
- obviously broken smoke tests.

### Stage 1: Multi Lite

Use a cheap reduced grid to screen many checkpoints.

Keep enough diversity to avoid selecting only one lucky seed.

### Stage 2: full Multi

Evaluate the best small candidate set on the same full grid.

### Stage 3: Level

Use when terrain capability matters.

### Stage 4: Stress

Use for finalists.

Do not run Stress on every checkpoint unless explicitly requested.

---

## No single-score default

Do not automatically compute:

`winner = max(overall_score)`

unless the benchmark defines that score as the user's explicit selection objective.

Prefer a constrained multi-objective decision.

Example:

1. reject candidates below a minimum tracking threshold;
2. reject candidates with unacceptable failure rate;
3. among remaining candidates, compare robustness/safety/quality;
4. detect regressions relative to baseline;
5. identify Pareto-dominant candidates.

---

## Metric handling

For each metric, record:

- value;
- uncertainty/std when available;
- direction:
  - higher is better;
  - lower is better;
- baseline delta;
- relative percentage delta when meaningful.

Never infer metric direction solely from its name when RoboGauge source/config can be inspected.

---

## Failure-aware ranking

Include:

- failed subruns;
- warnings;
- penetration recoveries when available;
- missing metrics.

Default policy:

- deterministic model/config failure: ineligible;
- infrastructure-only failure: rerun before ranking;
- environment/task failure caused by policy: count against robustness;
- partial result: provisional only.

---

## Regression detection

Compare each candidate to the named baseline.

Report:

- clear improvements;
- statistically/noise-level ambiguous changes;
- clear regressions;
- new failure modes.

Recommended format:

```yaml
candidate: model_60000
baseline: model_45000

improvements:
  - metric: tracking
    delta: ...

regressions:
  - metric: torque_smoothness
    delta: ...

risks:
  - ...

verdict: finalist|hold|reject
```

Do not hide a large regression behind a better aggregate score.

---

## Pareto selection

When objectives conflict, identify candidates that are not dominated across the chosen objective set.

Example objective groups:

- tracking;
- robustness;
- safety;
- motion/control quality;
- terrain level.

Then recommend:

- one balanced candidate;
- optionally one specialist candidate if the user values a specific objective.

State the selection preference explicitly.

---

## Suggested checkpoint funnel

For a long training run:

1. sample checkpoints across training, not only the tail;
2. include local training-performance peaks when available;
3. run Multi Lite;
4. keep approximately 3-5 candidates;
5. run full Multi;
6. keep approximately 2-3 candidates;
7. run Level/Stress if needed;
8. select the final model.

These counts are guidelines, not hard rules.

---

## Required output

```markdown
# Policy Selection

## Comparison profile
...

## Candidates
...

## Eligibility
...

## Metric comparison
...

## Regressions versus baseline
...

## Pareto/frontier analysis
...

## Recommendation
1. primary candidate:
2. reason:
3. risks:
4. next validation:
```

Also preserve a machine-readable summary when practical.

---

## Handoff

After selecting a candidate:

- if a candidate underperforms unexpectedly, use `locomotion-diagnosis`;
- if simulator behavior conflicts, use `sim2sim-contract-audit`;
- if more evidence is needed, use `robogauge-evaluation`.
