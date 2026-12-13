# ASPIC+ Structured Argumentation

JIMINY includes an opt-in ASPIC+ subsystem under `jiminy/aspic/`. It is independent of the
normative and causal cores and is exposed through a separate CLI (`jiminy-aspic`).

---

## 1. Modules

| Module | Responsibility |
|---|---|
| `language.py` | literals, contrariness (classical negation built in) |
| `theory.py` | knowledge base, rules, transposition closure, theory, postulates |
| `arguments.py` | recursive argument construction, cycle diagnostics |
| `attacks.py` | undermine/rebut/undercut, defeat via preferences |
| `preferences.py` | elitist/democratic set comparison |
| `semantics.py` | Dung semantics |
| `explanations.py` | explanations + independent verifier + sensitivity |
| `certificates.py` | argument/attack/defeat/extension/acceptance certificates |
| `backends.py` | native backtracking, optional SAT |
| `first_order.py` | optional ground first-order layer (isolated) |
| `integration.py` | JIMINY → ASPIC+ adapter with policies + diagnostics |
| `serialization.py` | JSON/DOT export |

## 2. Features

- strict and defeasible rules with transposition closure;
- undermine, rebut and undercut attacks;
- preference-based defeat (last-link / weakest-link, elitist / democratic);
- Dung semantics: grounded, preferred, stable, naive, complete;
- skeptical and credulous acceptance;
- traceable explanations and sensitivity analysis;
- independently checkable certificates for positive witnesses;
- native and optional SAT backends.

## 3. Certificates

`jiminy.aspic.certificates` provides:

- `build_argument_certificate` / `verify_argument_certificate` — rebuilds a derivation and
  checks premises/rules/conclusion.
- `build_attack_certificate` / `verify_attack_certificate` — checks the attacker, target,
  witness, contrariness direction and that the attack is produced by `find_attacks`.
- `build_defeat_certificate` / `verify_defeat_certificate` — checks the defeat under the
  stated ordering, reason and preference.
- `build_extension_certificate` / `verify_extension_certificate` — checks the defining
  property of the semantics; maximality by bounded superset enumeration.
- `build_acceptance_certificate` / `verify_acceptance_certificate` — credulous acceptance is
  a positive witness; skeptical acceptance is a universal condition over all extensions.

A positive witness does not establish completeness or minimality.

## 4. CLI

```bash
jiminy-aspic --help
```

The main `jiminy` CLI also exposes ASPIC+ results through `jiminy reason --engine aspic`.

## 5. Tests and evidence

- `tests/test_aspic_*.py` — unit, differential, semantics, explanations, certificates,
  integration, backends and correspondence tests.
- `tests/reference_semantics.py` — an independent Dung reference implementation.
- `tests/test_aspic_correspondence_exhaustive.py` — bounded exhaustive A23 checks.
- `scripts/verify_aspic_correspondence.py` — reproducible correspondence check.
- `scripts/benchmark_aspic.py` — reproducible benchmark.

## 6. Status and limitations

- The formal core is implemented and tested; several claims are independently audited.
- A22 (quotient cycle) and A23 (restricted correspondence) are **experimental**; the general
  correspondence is **refuted** and the restricted proof is a sketch.
- SAT is optional; when unavailable, the native backend is used.
- Argument acceptance is not proof of causation.

## 7. Source

- [ASPIC_PLUS_IMPLEMENTATION_REPORT.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/ASPIC_PLUS_IMPLEMENTATION_REPORT.md)
- [ASPIC_PLUS_INDEPENDENT_AUDIT.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/ASPIC_PLUS_INDEPENDENT_AUDIT.md)
- [ASPIC_PLUS_ROADMAP.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/ASPIC_PLUS_ROADMAP.md)
- [docs/JIMINY_FORMAL_INTEGRATION.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_FORMAL_INTEGRATION.md)
