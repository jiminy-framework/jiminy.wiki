# Explanation Schema (v1.0)

The unified explanation model is implemented in `jiminy/explanation/`. It separates
**generation**, **representation**, **verification** and **rendering**, and uses typed,
explanation-specific payloads instead of forcing every explanation to populate every field.

---

## 1. Explanation kinds

| Kind | Question answered | Engine |
|---|---|---|
| `logical` | Which facts/rules derive the conclusion? | JIMINY |
| `normative` | Which norms apply, are activated or violated? | JIMINY |
| `argumentative` | Which arguments support/attack/defeat the conclusion? | ASPIC+ |
| `causal` | What caused the observed outcome? | causal SCM |
| `counterfactual` | What would have happened under another intervention? | causal SCM |
| `contrastive` | Why A rather than B? | decision engine |
| `decision` | Why was this action selected or why abstain? | decision engine |
| `accountability` | What was done, why, and can it be replayed? | accountability layer |

## 2. Envelope fields

| Field | Meaning |
|---|---|
| `explanation_id` | deterministic content-addressed identifier (`<kind>-<16 hex>`) |
| `schema_version` | `"1.0"` |
| `explanation_type` | one of the eight kinds |
| `question` / `answer` | the question answered and the answer (integrity-hashed) |
| `reasoning_engine` | `normative`, `aspic+`, `causal`, `decision`, `accountability` |
| `formal_semantics` | the formal semantics used |
| `context` | facts/observations/interventions relevant to the answer |
| `assumptions` | explicit assumptions and model-relative caveats |
| `evidence` | evidence records |
| `conclusions` | derived conclusions / cause assignments |
| `supporting_arguments` | supporting ASPIC+ arguments |
| `attacking_arguments` | attacking arguments (attacks, not defeats) |
| `defeats` | effective defeats |
| `applicable_norms` | norms applicable to the decision |
| `stakeholders` | stakeholders involved |
| `preferences` | preference/criteria information |
| `causal_mechanisms` | structural edges (`{source, target}`) |
| `interventions` | `do`-interventions |
| `counterfactual_outcomes` | counterfactual query and values |
| `provenance` | model hash, generator, answer hash, identifier seed |
| `certificates` | independently checkable certificates |
| `verification_status` | `VERIFIED`, `FAILED`, `UNVERIFIED`, `PARTIAL` |
| `completeness_status` | `COMPLETE`, `PARTIAL`, `UNKNOWN` |
| `limitations` | explicit limitations |
| `payload` | typed, kind-specific payload |

## 3. Typed payloads

| Kind | Payload class | Main fields |
|---|---|---|
| logical | `LogicalPayload` | `derivation_steps`, `rules`, `premises`, `conclusion` |
| normative | `NormativePayload` | `norm_statuses`, `obligations`, `permissions`, `prohibitions`, `violations`, `activated` |
| argumentative | `ArgumentativePayload` | `conclusion`, `argument_ids`, `attacks`, `defeats`, `acceptance`, `extensions` |
| causal | `CausalPayload` | `outcome_variable`, `outcome_value`, `causes`, `responsibility`, `minimal_explanations`, `model_hash`, `actual_world` |
| counterfactual | `CounterfactualPayload` | `query`, `observations`, `interventions`, `values`, `unique`, `comparison` |
| contrastive | `ContrastivePayload` | `chosen`, `alternatives`, `criteria`, `pareto_frontier`, `unresolved`, `reason` |
| decision | `DecisionPayload` | `policy`, `selected`, `selected_criteria`, `ranked`, `pareto_frontier`, `unresolved`, `abstained`, `reason`, `evidence` |
| accountability | `AccountabilityPayload` | `record`, `verification`, `replay` |

## 4. JSON example

```json
{
  "explanation_id": "cau-1f3c0b2a9d4e5f60",
  "schema_version": "1.0",
  "explanation_type": "causal",
  "question": "Why did collision=1 occur?",
  "answer": "The observed outcome collision=1 is explained by the actual cause(s): brake=0, danger=1.",
  "reasoning_engine": "causal",
  "formal_semantics": "finite deterministic structural causal model; Halpern–Pearl actual causation",
  "context": {"obstacle": 1, "sensor_ok": 1},
  "assumptions": ["finite deterministic acyclic causal model"],
  "evidence": [{"kind": "observation", "variable": "obstacle", "value": 1}],
  "conclusions": ["brake=0", "danger=1"],
  "causal_mechanisms": [{"source": "brake", "target": "collision"}],
  "provenance": {"model_hash": "M84a8...", "generator": "jiminy.causal.causes.causal_explanation"},
  "certificates": [],
  "verification_status": "VERIFIED",
  "completeness_status": "PARTIAL",
  "limitations": ["model-relative: correctness is relative to the causal model and observations"],
  "payload": {
    "outcome_variable": "collision",
    "outcome_value": 1,
    "causes": [],
    "responsibility": {"brake": 0.0, "danger": 1.0},
    "minimal_explanations": [],
    "model_hash": "M84a8...",
    "actual_world": {"obstacle": 1, "sensor_ok": 1, "brake": 0, "danger": 1, "collision": 1}
  }
}
```

## 5. API

```python
from jiminy.explanation import (
    Explanation,
    build_causal_explanation,
    build_decision_explanation,
    build_argumentative_explanation,
    migrate_legacy_explanation,
    render_markdown,
    verify_explanation_record,
)

explanation = build_causal_explanation(model, exogenous, "collision", 1)
text = explanation.to_json()
restored = Explanation.from_json(text)              # validates schema version
assert Explanation.from_dict(explanation.to_dict()) == explanation

report = verify_explanation_record(restored, model=model)
print(report["valid"], report["status"])
print(render_markdown(restored))
```

## 6. Generation, verification and rendering

- **Generation** (`builders.py`): adapters from the existing engines.
- **Representation** (`schema.py`): envelope, payloads, validation, JSON.
- **Verification** (`verification.py`):
  1. structural validation;
  2. identifier integrity (recomputes the deterministic id from content);
  3. answer-hash integrity;
  4. kind-specific checks (causal records delegate to the independent causal verifier);
  5. optional semantic verifier callbacks.
- **Rendering** (`rendering.py`): Markdown and plain text; presentation only.

## 7. Migration

`migrate_legacy_explanation(legacy, kind=None)` detects the legacy shape, wraps it in the
v1.0 envelope, preserves the original object under `payload["legacy"]`, sets
`provenance["migrated"] = True` and `verification_status = "UNVERIFIED"`. It never rewrites
the original object.

## 8. Limitations

- A common envelope does not imply a common formal semantics.
- Causal explanations are model-relative.
- Completeness/minimality indicators are bounded by the underlying search.
- Hashes are content hashes, not signatures.
- Rendering is not independently verified.

## 9. Source

- [docs/JIMINY_EXPLANATION_SCHEMA.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_EXPLANATION_SCHEMA.md)
- [docs/JIMINY_EXPLANATION_MODEL.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_EXPLANATION_MODEL.md)
- `jiminy/explanation/`
