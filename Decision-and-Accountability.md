# Decision and Accountability

The decision engine (`jiminy/decision/`) coordinates the reasoning engines; it does not
replace them. The accountability layer records what was done, why, and whether it can be
replayed.

---

## 1. Candidate actions

`CandidateAction(action_id, interventions, description)` represents an action as a set of
causal interventions (`do`). It is the only action representation the decision engine uses.

## 2. Evaluation pipeline

For each candidate:

1. `world = model.evaluate(exogenous, interventions)` — causal prediction;
2. map the predicted world to JIMINY facts;
3. `(E, P, O) = jim.compute_jiminy(context)` — normative evaluation;
4. compute `NormStatus` per norm;
5. criteria: violations, activated, authority, risk.

The causal and normative steps are separate calls.

## 3. Criteria

| Criterion | Direction | Source |
|---|---|---|
| `violations` | minimize | count of applicable regulative norms not selected |
| `risk` | minimize | supplied by the caller; not inferred |
| `authority` | maximize | sum of stakeholder authority over activated norms |
| `activated` | maximize | count of activated norms |

Risk is not derived from the model.

## 4. Policies

| Policy | Behaviour |
|---|---|
| `pareto_unique` (default) | select only if the Pareto frontier has exactly one action; otherwise **abstain** |
| `lexicographic` | explicit deterministic resolution; records that it resolved an incomparable set |
| `abstain` | always abstain |

The default policy is deliberately conservative: it does not silently resolve incomparable
actions.

## 5. Decision record

`Decision` contains: policy, selected action/result/criteria, ranked candidates, Pareto
frontier, unresolved set, abstention flag, reason, evidence and optional provenance.

## 6. Accountability record

`decision_provenance` records: timestamp, decision/event/agent ids, model hash and versions,
action, predicted world, context, `E/P/O`, per-norm statuses, violations/activated,
causal outcomes, arguments/acceptance (when supplied), candidate actions, observed outcomes,
explanations and verification results.

## 7. Integrity and replay

- `AuditTrail` stores `sequence`, `previous_hash` and `record_hash` (SHA-256 over canonical
  JSON).
- `verify_chain` recomputes the chain and reports the first inconsistency.
- `replay_decision` checks the model hash, recomputes the predicted world, context, `E/P/O`
  and norm statuses, and compares them with the record.

**Limits.** A hash chain detects modification after the fact. It does not make the trail
immutable against an attacker who rewrites the whole chain, and it provides neither
authenticity nor non-repudiation. Replay establishes reproducibility, not that the recorded
observed outcome occurred in the real world.

## 8. Separation of responsibilities

| Kind | Implemented? |
|---|---|
| Causal responsibility | yes |
| Causal blame | yes |
| Norm compliance/violation | yes |
| Moral responsibility | no |
| Legal responsibility | no |
| Institutional responsibility | no |

## 9. Source

- [docs/JIMINY_DECISION_MODEL.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_DECISION_MODEL.md)
- [docs/JIMINY_ACCOUNTABILITY_MODEL.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_ACCOUNTABILITY_MODEL.md)
- `jiminy/decision/`, `jiminy/causal/normative.py`
