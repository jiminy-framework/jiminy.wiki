# Formal Integration

The three paradigms are different kinds of object. A bridge is a **modelling choice**, not a
definitional identity. This page summarises the bridges and the status of the restricted
JIMINY–ASPIC+ correspondence.

---

## 1. The three paradigms

| Paradigm | Object | Semantics | Module |
|---|---|---|---|
| Normative | norms, stakeholders, context | two-phase greedy authority procedure | `jiminy/engine.py` |
| ASPIC+ | knowledge base, rules, contrariness, preferences | structured argumentation + Dung semantics | `jiminy/aspic/` |
| Causal | finite deterministic SCM | structural equations + `do` + abduction | `jiminy/causal/` |

## 2. Bridge A — Normative → ASPIC+

`jiminy.aspic.integration.from_jiminy` / `Jiminy.to_aspic(context)`.

- Each norm becomes a named rule; context facts become axioms/premises; JIMINY contrariety
  becomes an ASPIC+ contrariness pair; authority/conclusion priorities become rule
  preferences.
- Preserved: rule structure, norm ids (up to collisions), conclusion-level attack relation
  under stated policies, institutional closure for constitutive-only bodies, context.
- Lost: greedy tie-break, permissions (approximated), meta-priority escalation, chaining
  policy, JIMINY narrative/causal explanations.
- **No general equivalence is claimed.**

## 3. Bridge B — ASPIC+ → Causal

`jiminy.causal.aspic_bridge` (`claims_from_model`, `claims_to_aspic_theory`,
`merge_theories`).

- Causal results become ground literals with evidence axioms and defeasible rules.
- Preserved: causal mechanisms remain distinct from inference rules; alternative
  interventions remain distinct hypotheticals; evidence provenance is preserved.
- Lost: argument acceptance is not proof of causation; the merge is syntactic.
- **No correspondence theorem between structural mechanisms and rules is claimed.**

## 4. Bridge C — Normative ↔ Causal

`jiminy.causal.normative` (`evaluate_action`, `evaluate_actions`, `rank_actions`,
`decision_provenance`, `AuditTrail`, `accountability_report`).

- The action is a `do`-intervention; the predicted world is mapped to JIMINY facts.
- Preserved: causal prediction and normative evaluation are separate calls; causal
  responsibility stays separate from moral/legal/institutional responsibility.
- Lost: the fact mapping is a policy choice; `rank_actions` is a heuristic.

## 5. Restricted JIMINY–ASPIC+ correspondence (A23)

- **General equivalence:** **refuted** by an explicit counterexample.
- **Symmetric/empty-attack family (R):** exhaustively verified for 3 heads (48/48) and 4
  heads (1536/1536).
- **Authority-respecting asymmetric family (R′):** exhaustively verified for 3 heads
  (48/48) and 4 heads (1536/1536).
- The restricted proof is a sketch for the stated family, not a general theorem. Bounded
  exhaustive testing is not a proof.
- Reproduce with `tests/test_aspic_correspondence_exhaustive.py` and
  `python scripts/verify_aspic_correspondence.py --max-heads 4`.

## 6. Counterfactual composition (C32)

The three counterfactual notions are kept separate:

| Notion | Object changed | Implementation |
|---|---|---|
| Structural (causal) | structural equations (`do`) | `CausalModel.counterfactual` |
| Argumentative | premises/rules removed | `aspic.explanations.sensitivity_analysis` |
| Normative | norms/context/preferences | JIMINY re-evaluation |

`jiminy/causal/coordination.py` provides one query per changed object:
`argumentative_premise_removal`, `argumentative_rule_modification`,
`normative_policy_modification`, `preference_modification`, `structural_intervention`,
`structural_mechanism_modification`, `exogenous_context_modification`.

Every result carries `composition_claimed=False` and `equivalence_claimed=False`.
**Premise removal is not claimed to be equivalent to a structural intervention.**

## 7. Source

- [docs/JIMINY_FORMAL_INTEGRATION.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_FORMAL_INTEGRATION.md)
- [docs/JIMINY_ASPIC_CORRESPONDENCE.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_ASPIC_CORRESPONDENCE.md)
- [docs/ARGUMENTATIVE_VS_CAUSAL_COUNTERFACTUALS.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/ARGUMENTATIVE_VS_CAUSAL_COUNTERFACTUALS.md)
