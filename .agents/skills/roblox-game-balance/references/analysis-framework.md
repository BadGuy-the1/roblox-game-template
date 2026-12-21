# Roblox balance analysis framework

Use formulas that match the project's actual evaluation order. The examples below are starting points, not universal game rules.

## Normalize the inputs

| Variable | Unit | Source | Current value/range | Confidence |
| --- | --- | --- | --- | --- |

Record caps, floors, rounding, reset cadence, eligibility, probability dependencies, and whether displayed values differ from server values.

## Useful calculations

### Combat

```text
expected_hit_damage = base_damage * expected_crit_multiplier * mitigation_factor
sustained_dps = expected_hit_damage * attacks_per_second * hit_probability * uptime
time_to_kill = target_effective_health / sustained_dps
```

Add resource cost, crowd control, range, mobility, risk, area coverage, and team synergy rather than comparing raw DPS alone.

### Economy flow

```text
gross_faucets = sum(amount_per_event * expected_events)
gross_sinks = sum(cost_per_event * expected_events)
net_flow = gross_faucets - gross_sinks
stockpile_after_n = starting_stockpile + sum(net_flow_per_period)
```

Model eligibility/caps and segment by stage. An economy can have positive aggregate flow while new players are resource-starved and veterans inflate.

### Progression

```text
cumulative_cost(level_n) = sum(cost(level) for each prior level)
expected_time_to_level = cumulative_cost / expected_progress_per_time
marginal_power_gain = power(level + 1) - power(level)
```

Compare marginal time and power/value to expose dead zones and walls.

### Random rewards

For an independent per-attempt chance `p`:

```text
P(at least one success by n attempts) = 1 - (1 - p)^n
expected_attempts_without_pity = 1 / p
```

Do not use these equations when rolls are weighted without replacement, conditional, nested, or modified by pity. Model the actual state transitions.

Expected value alone can hide harmful variance. Report percentiles or cumulative acquisition probabilities at meaningful attempt counts.

## Stress scenarios

- zero and maximum values;
- fastest and slowest valid action cadence;
- strongest legal stacking/party composition;
- new, median-stage, and endgame profile;
- lucky and unlucky random tails;
- duplicate reward and full inventory;
- disconnect/retry during grant or purchase;
- concurrent grants/spends;
- migration from old configuration;
- free-only and paid paths where monetization exists.

## Change comparison

| Metric/cohort | Current | Proposed | Change | Intended outcome | Risk |
| --- | --- | --- | --- | --- | --- |

Change one high-leverage variable at a time where practical. If several must change together, explain the interaction and avoid attributing the result to one variable.

## Report template

### Scope and sources

- system and version;
- authoritative files/instances;
- cohorts/time horizon;
- assumptions and missing evidence.

### Health verdict

`HEALTHY` / `CONCERNS` / `CRITICAL` / `INSUFFICIENT EVIDENCE`

### Baseline findings

- tables/curve summaries;
- dominant or useless choices;
- inflation/depletion/dead-zone/tail-risk findings;
- policy-sensitive behavior.

### Sensitivity

List the variables that move outcomes most and the tested ranges.

### Recommendations

| Priority | Change | Expected effect | Side effects | Validation | Rollback signal |
| --- | --- | --- | --- | --- | --- |

### Evidence plan

Define deterministic tests, Studio playtests, staged rollout, and telemetry needed to learn whether modeled results match player behavior.
