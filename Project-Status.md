# Project Status

Consolidated status of the repository. The authoritative source is
`JIMINY_PROJECT_STATUS.md` in the repository; this page summarises it.

---

## 1. Snapshot

| Field | Value |
|---|---|
| Git revision (base) | `c746c76a6d7e06850789e692f174588ee3dc2dc4` |
| Release | `v0.2.0-phase-v` |
| Release commit | `6d93edfffb3b032ce1ba8aac0c66f79b20993425` |
| Executed-code SHA-256 | `8f137a8dc1d8513f89d0e36612aa65e71ac5c2ba52155c547034077f9d058585` |
| Python / pytest | 3.10.12 / 9.0.2 |
| Package | `jiminy-engine` 0.1.0 (`pyproject.toml`, authoritative) |
| Optional deps used for verification | `python-sat`, `causalgraphicalmodels`, `numpy`, `graphviz`, `matplotlib` |

## 2. Test results

`python -m pytest -q` → **496 passed, 0 skipped**.

| Area | Tests |
|---|---|
| Inherited Phase IV-B suite | 407 |
| Unified explanation schema | 15 |
| Unified visualization | 17 |
| Scenario schema and runner | 27 |
| Scenario reports | 4 |
| Evaluation harness | 8 |
| Consolidated CLI | 18 |
| **Total** | **496** |

## 3. Implemented and verified

- JIMINY engine semantics (loader, constitutive closure, conflicts, priority/grounded/
  preferred/stable/naive/jiminy, explanations).
- ASPIC+ formal core: contrariness, classical negation, attacks, preference-based defeat,
  Dung semantics, independent reference evaluator, transposition closure, explanation
  verifier, native and optional SAT backends, CLI, packaging, CI, benchmark.
- Causal core: SCM validation, `do`, exact abduction, counterfactuals, Halpern–Pearl
  causation, normality, Chockler–Halpern responsibility and blame, independent verification.
- Certificate layer: positive witnesses for derivations, attacks, defeats, extensions,
  acceptance, interventions, counterfactuals, AC1/AC2(a)/AC2(b), responsibility and blame;
  completeness/minimality by bounded exhaustive recomputation.
- Phase V: explanation schema, visualization engine, scenario files/reports, CLI,
  evaluation harness, release manifest.

## 4. Implemented, tested, not independently audited

- `causal/probabilistic.py`, `causal/temporal.py`, `causal/relational.py`,
  `causal/learning.py`, `causal/sensitivity.py`, `causal/normative.py`,
  `causal/aspic_bridge.py` — unit/differential tests, no independent formal audit beyond the
  Phase IV causal audit.

## 5. Experimental

- ASPIC+ A22 quotient cycle approximation.
- ASPIC+ A23 restricted correspondence: R and R′ are exhaustively checked for 3 and 4 heads;
  the general correspondence is refuted by an explicit counterexample. The restricted proof
  is a sketch, not a full induction.
- `causal/temporal.py` `least_fixed_point`: `check_monotone` verifies the monotonicity
  precondition; without it, only a fixed point reached by synchronous iteration is
  guaranteed, not the least fixed point.
- `causal/relational.py` is an isolated finite grounding layer.

## 6. Incomplete / blocked

- C32 composed semantics: **not implemented and not claimed**; separated queries exist.
- C33 empirical HRI study: **blocked** (no human-subject data).
- Packaged ROS 2 `colcon`/`ament` node: adapter and simulated demo implemented; packaged node
  pending.
- Systematic literature review: positioning documented; review pending.
- Remote CI verification: workflow defined; no remote run observed.

## 7. Resolved technical debt

- Main CLI packaging/import-time execution: `cli/main.py` exposes `main(argv=None)` and is
  registered as `jiminy`; `cli/jiminy_cli.py` is import-safe.
- `pyproject.toml` is authoritative; `requirements.txt` mirrors it.
- CI optional-dependency jobs added in `.github/workflows/phase_v.yml`.

## 8. Remaining work

1. Observe the Phase V CI workflow remotely.
2. Run the C0–C5 ablation study and record raw results; do not interpret simulated results as
   empirical human-subject evidence.
3. Implement the packaged ROS 2 node (lifecycle, diagnostics, rosbag2/MCAP), keeping
   actuation advisory.
4. Prove or refute the authority-respecting restricted correspondence for arbitrary head
   counts (A23/R′); the general case is refuted.
5. Formalise restricted counterfactual-composition soundness (C32); no composed semantics is
   claimed.
6. Conduct a systematic literature review before any novelty claim.
7. Run the HRI study only with ethics approval (C33, blocked).

## 9. Source

- [JIMINY_PROJECT_STATUS.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/JIMINY_PROJECT_STATUS.md)
- [JIMINY_MASTER_ROADMAP.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/JIMINY_MASTER_ROADMAP.md)
- [docs/JIMINY_REQUIREMENTS_MATRIX.csv](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_REQUIREMENTS_MATRIX.csv)
