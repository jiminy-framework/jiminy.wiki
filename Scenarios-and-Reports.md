# Scenarios and Reports

Scenario files are versioned, machine-readable and independent of the test suite. The
implementation lives in `jiminy/scenario/`.

---

## 1. Scenario schema (v1.0)

Required keys:

| Key | Meaning |
|---|---|
| `schema_version` | `"1.0"` |
| `scenario_id` | stable identifier |
| `description` | human-readable description |
| `causal_model` | causal model mapping |
| `norms` | list of norms |
| `candidate_actions` | non-empty list of candidate actions |
| `outcome_variable` | must exist in the causal model |

Optional keys:

| Key | Meaning |
|---|---|
| `metadata` | `{simulated, author, tags}` |
| `context` | `{observations, exogenous}` |
| `stakeholders` | `{name: {authority: number}}` |
| `preferences` | `{contrariness, base_priorities}` |
| `risk` | `{action_id: non-negative number}` |
| `policy` | `pareto_unique`, `lexicographic`, `abstain` |
| `expected` | expected decision/explanation/verification properties |

Example:

```yaml
schema_version: '1.0'
scenario_id: obstacle_avoidance
description: mobile robot obstacle avoidance
metadata: {simulated: true}
context:
  observations: {obstacle: 1, sensor_ok: 1}
  exogenous: {obstacle: 1, sensor_ok: 1}
stakeholders:
  Safety: {authority: 5}
  Navigation: {authority: 1}
norms:
  - id: n_stop
    body: ["danger=1"]
    head: "brake=1"
    tau: r
    stakeholder: Safety
preferences:
  contrariness:
    brake=1: ["brake=0"]
    brake=0: ["brake=1"]
  base_priorities: {Safety: 5, Navigation: 1}
causal_model:
  name: obstacle
  variables:
    - {name: obstacle, domain: [0, 1], exogenous: true}
    - {name: sensor_ok, domain: [0, 1], exogenous: true}
    - {name: brake, domain: [0, 1], exogenous: false}
    - {name: danger, domain: [0, 1], exogenous: false}
    - {name: collision, domain: [0, 1], exogenous: false}
  equations:
    - {target: brake, parents: [], expression: '0'}
    - {target: danger, parents: [obstacle, sensor_ok], expression: 'obstacle and sensor_ok'}
    - {target: collision, parents: [brake, danger], expression: '(1 - brake) * danger'}
candidate_actions:
  - {id: stop, interventions: {brake: 1}}
  - {id: go, interventions: {brake: 0}}
outcome_variable: collision
policy: pareto_unique
expected:
  decision: {selected: stop, abstained: false}
  verification: {all_verified: true}
  explanation: {verification_status: VERIFIED}
```

## 2. Persisted scenarios

Ten scenarios are stored in `scenarios/phase_v/`:

1. `obstacle_avoidance`
2. `hri_handover`
3. `sensor_failure`
4. `conflicting_stakeholders`
5. `emergency_stop`
6. `conflicting_objectives`
7. `multiple_causes`
8. `preventive_intervention`
9. `norm_violation_without_harm`
10. `harm_without_norm_violation`

They were exported once from the canonical definitions and are now independent of
`tests/test_end_to_end_scenarios.py`.

## 3. API

```python
from jiminy.scenario import (
    load_scenario_file,
    run_scenario_file,
    generate_scenario_report,
    generate_all_scenario_reports,
    compare_to_expected,
)

scenario = load_scenario_file("scenarios/phase_v/obstacle_avoidance.yaml")
record = run_scenario_file("scenarios/phase_v/obstacle_avoidance.yaml")
report = generate_scenario_report(scenario, "reports")
```

`validate_scenario`, `scenario_from_dict`, `scenario_to_dict`, `save_scenario_file` and
`scenario_json_schema` are also available.

## 4. Report artifacts

`generate_scenario_report` writes, under `<output_dir>/<scenario_id>/`:

- `result.json` — machine-readable execution record, labelled `simulated`;
- `report.md` — human-readable Markdown report;
- `explanations.json` — versioned explanation records;
- `certificates.json` — causal certificates;
- `verification.json` — verification report;
- `accountability.json` — accountability record;
- `counterfactual.json` — counterfactual analysis and separated query;
- `graphs/` — DOT, JSON and Mermaid for all twelve views, plus SVG/PNG when Graphviz is
  available.

## 5. CLI workflow

```bash
jiminy scenario list
jiminy scenario validate scenarios/phase_v/obstacle_avoidance.yaml
jiminy scenario run scenarios/phase_v/obstacle_avoidance.yaml
jiminy scenario report scenarios/phase_v/obstacle_avoidance.yaml --output-dir reports
```

## 6. Validation rules

- Required keys and supported schema version.
- Causal model is valid (variables, equations, acyclicity).
- Norm `tau` is one of `c`, `r`, `p`; body is a list; head/stakeholder present.
- Candidate actions are non-empty, have non-empty unique ids and mapping interventions.
- Outcome variable exists in the model.
- Stakeholders/preferences/risk/policy have the expected types.

## 7. Non-claims

- Scenario outcomes are simulated; they are not empirical results.
- Expected properties describe intended deterministic behaviour, not scientific claims.
- Scenario files do not encode a general semantics for the three paradigms.

## 8. Source

- [docs/JIMINY_SCENARIO_SCHEMA.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_SCENARIO_SCHEMA.md)
- `jiminy/scenario/`
- `scenarios/phase_v/`
