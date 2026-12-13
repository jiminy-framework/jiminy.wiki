# Verification

JIMINY distinguishes several kinds of verification and is explicit about what each one
establishes.

---

## 1. Verification kinds

| Kind | What it does | Trust basis |
|---|---|---|
| Internal consistency | checks that a result is well formed and agrees with the generator's definitions | implementation self-consistency |
| Recomputation-based | recomputes the result and compares | agreement between executions |
| Independent-reference | compares against a separately written implementation | agreement between independent algorithms |
| Certificate-based | checks a claimed witness directly against the definition | direct re-evaluation from the model/theory |
| Empirical model validation | compares predictions with observed data | data (**not implemented**; C33 blocked) |

The kinds are not interchangeable. A recomputation check proves internal consistency, not
correctness against the definition. A positive witness does not establish completeness or
minimality.

## 2. Certificates

| Claim | Positive witness | Completeness / minimality |
|---|---|---|
| Argument construction | yes | no |
| Attack witness | yes | no |
| Defeat witness / preference | yes | no |
| Extension membership | yes | maximality by bounded superset enumeration |
| Credulous acceptance | yes | — |
| Skeptical acceptance | — | by recomputing all extensions |
| Structural intervention | yes | — |
| Counterfactual result | yes | uniqueness recorded |
| AC1 / AC2(a) / AC2(b) | yes | — |
| AC3 minimality | — | bounded exhaustive recomputation |
| Causal responsibility | `1/(k+1)` for the witness | minimality of `k` bounded exhaustive |
| Epistemic blame | recomputation | — |

Negative tests deliberately manipulate certificates (wrong alternative values, witnesses,
responsibility, conclusions, attack elements, defeat reasons, extension membership and
acceptance flags) and assert detection.

## 3. Unified explanation verification

`jiminy.explanation.verification.verify_explanation_record` adds:

1. **Structural** validation (identifier, schema version, type, question, answer, statuses,
   payload shape).
2. **Integrity** — the deterministic identifier and the answer hash are recomputed and
   compared; tampering is detected.
3. **Kind-specific** checks — causal records delegate to `verify_causal_explanation`;
   decision records require a policy; argumentative records keep attacks and defeats
   separate; accountability records require a record.
4. **Optional semantic verifier** callbacks.

The verifier never trusts the record's own `verification_status`.

## 4. Non-claims

- No certificate proves a general theorem for arbitrary theories or models.
- No certificate authenticates a result cryptographically; hashes are content hashes, not
  signatures.
- Empirical validation of causal explanations is not performed (C33 blocked).
- The ASPIC+ explanation verifier checks structure and semantics, not narrative text.
- Skeptical acceptance is a universal claim; a credulous witness is not evidence for it.

## 5. Source

- [docs/JIMINY_VERIFICATION_ARCHITECTURE.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_VERIFICATION_ARCHITECTURE.md)
- `jiminy/aspic/certificates.py`, `jiminy/causal/certificates.py`
- `jiminy/explanation/verification.py`
