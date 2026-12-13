# Causal Reasoning

JIMINY includes an opt-in causal subsystem under `jiminy/causal/`. It is independent of the
normative and ASPIC+ cores and is exposed through a separate CLI (`jiminy-causal`).

> This page documents the **structural causal model subsystem**. It is distinct from
> [[Causal Explanation]], which documents the JIMINY transparency layer that traces deontic
> actions back to their motivating facts, institutions, rules and stakeholders.

---

## 1. Modules

| Module | Responsibility |
|---|---|
| `model.py` | finite deterministic acyclic SCM, `do`, abduction, counterfactuals, serialization |
| `causes.py` | Halpern–Pearl actual causation, normality, responsibility, blame, sensitivity |
| `certificates.py` | independent witness/completeness/responsibility/blame certificates |
| `verification.py` | recomputation-based verification + independent witness checks |
| `probabilistic.py` | finite probabilistic SCM, exact enumeration |
| `temporal.py` | cyclic models, fixed-point policies; monotonicity precondition check |
| `relational.py` | finite relational/first-order grounding layer |
| `learning.py` | limited exact table learner |
| `sensitivity.py` | structural perturbation sensitivity |
| `normative.py` | causal → JIMINY action evaluation, provenance, `AuditTrail`, replay |
| `aspic_bridge.py` | causal claims → ASPIC+ theory, injective literal encoding, theory merge |
| `coordination.py` | two-step coordination + separated counterfactual query interface (C32) |

## 2. Features

- finite deterministic acyclic structural causal models;
- `do`-interventions and exact abduction;
- counterfactual evaluation (abduction, action, prediction);
- Halpern–Pearl actual causation (original and updated variants);
- normality and Chockler–Halpern responsibility and blame;
- probabilistic, cyclic/temporal, relational and learning layers;
- independent certificates for interventions, counterfactuals, AC1/AC2(a)/AC2(b),
  responsibility and blame.

## 3. Certificates

`jiminy.causal.certificates` provides:

- `build_cause_certificate` / `verify_cause_certificate` — positive witness for AC1,
  AC2(a), AC2(b); explicitly does not prove minimality or completeness.
- `verify_causes_complete` — completeness and AC3 minimality by bounded exhaustive
  recomputation with an independent `_check_cause`.
- intervention and counterfactual certificates;
- responsibility (`1/(k+1)`) and blame certificates.

A positive witness never establishes AC3 minimality or completeness of a cause set.

## 4. CLI

```bash
jiminy-causal --help
```

The main `jiminy` CLI also exposes causal results through `jiminy reason --engine causal`,
`jiminy counterfactual`, and the `structural_causal`, `intervention` and
`counterfactual_comparison` visualizations.

## 5. Tests and evidence

- `tests/test_causal_*.py` — model, causes, verification, probabilistic, temporal,
  relational, learning, sensitivity, integration, external, scenarios.
- `tests/reference_causation.py` — a from-scratch Halpern–Pearl reference implementation.
- `tests/test_causal_certificates.py` — certificate positive/negative tests.
- `tests/test_phase_ivb_regressions.py`, `tests/test_phase_ivb_review_regressions.py` —
  engineering-defect regressions.

## 6. Status and limitations

- The causal core is implemented, tested and independently audited.
- Probabilistic/temporal/relational/learning claims remain as documented in the causal
  audit; they are not general theorems.
- Per-variable responsibility is an engineering extension (maximum over containing causes),
  not the published set-level definition.
- `causal/normative.py` separates causal responsibility from moral/legal/institutional
  responsibility; no formal model of the latter is provided.
- C32 has separated queries; a composed semantics is **not** claimed.
- C33 (empirical HRI study) is **blocked**.

## 7. Source

- [CAUSAL_REASONING_IMPLEMENTATION_REPORT.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/CAUSAL_REASONING_IMPLEMENTATION_REPORT.md)
- [CAUSAL_REASONING_INDEPENDENT_AUDIT.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/CAUSAL_REASONING_INDEPENDENT_AUDIT.md)
- [CAUSAL_REASONING_ROADMAP.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/CAUSAL_REASONING_ROADMAP.md)
- [docs/JIMINY_FORMAL_INTEGRATION.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_FORMAL_INTEGRATION.md)
