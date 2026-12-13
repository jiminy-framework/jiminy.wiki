# Phase V Overview — Unified Architecture, Explainability and Visualization

Phase V consolidated JIMINY as an integrated research framework for normative,
argumentative and causal reasoning, verifiable explainability and accountability in
autonomous robotic systems.

It did **not** introduce new reasoning paradigms. Instead, it added shared interfaces and
data contracts across the existing paradigms, while keeping their formal semantics
independent.

---

## 1. What Phase V added

| Layer | Module | Responsibility |
|---|---|---|
| Unified explanation | `jiminy/explanation/` | versioned schema (v1.0), typed payloads, generation, verification, rendering, migration |
| Unified visualization | `jiminy/visualization/graph.py`, `views.py` | backend-independent graph, visual grammar, twelve views |
| Scenarios and reports | `jiminy/scenario/` | versioned scenario schema, loader, validator, runner, artifact generation |
| Evaluation | `jiminy/evaluation/` | C0–C5 ablations, seeds, environment capture, timing/memory, JSON/CSV |
| Consolidated CLI | `cli/main.py` | `main()`, subcommands, exit codes, JSON output |
| Packaging/CI | `pyproject.toml`, `.github/workflows/phase_v.yml` | authoritative packaging and CI jobs |

The legacy `cli/jiminy_cli.py` was refactored to expose `main(argv=None)` and no longer
executes at import time.

## 2. Verification

- Full suite: **496 passed, 0 skipped**.
- Phase V added 89 tests:
  - `tests/test_explanation_schema.py` — 15
  - `tests/test_visualization_graph.py` — 17
  - `tests/test_scenario_schema.py` — 27
  - `tests/test_scenario_reports.py` — 4
  - `tests/test_evaluation_harness.py` — 8
  - `tests/test_cli_main.py` — 18
- All six C0–C5 configurations run through the evaluation harness with 0 errors
  (infrastructure smoke test; no scientific results are claimed).

## 3. Classification

| Result | Classification |
|---|---|
| Explanation schema, round-trip, validation, migration | implemented and verified by tests |
| Generation adapters for all eight explanation kinds | implemented and verified by tests |
| Explanation verification (structural, integrity, causal delegation) | implemented and verified by tests |
| Unified graph representation and visual grammar | implemented and verified by tests |
| Twelve views | implemented and verified by tests (data compared to reasoning results) |
| DOT/JSON/Mermaid backends | implemented and verified by tests |
| SVG/PNG backends | implemented; require Graphviz; missing-backend error verified |
| Ten persisted scenarios | implemented and verified by tests |
| Scenario reports | implemented and verified by tests |
| Consolidated CLI | implemented and verified by tests |
| Legacy CLI import safety | fixed and verified |
| Evaluation harness | implemented and verified by tests |
| C0–C5 ablation results | **not run as a scientific experiment**; harness only |
| Empirical HRI validation | **blocked** (no human-subject data) |
| General paradigm equivalence | **not claimed** |

## 4. Limitations and non-claims

- The unified explanation schema is a common envelope plus typed payloads; it does not force
  a common formal semantics.
- Causal explanations are model-relative.
- Completeness/minimality indicators are bounded by the underlying search.
- Hashes are content hashes, not cryptographic signatures.
- SVG/PNG require Graphviz; optional dependencies remain optional.
- Scenario and evaluation outcomes are labelled `simulated`.
- Remote CI success was not observed.
- The packaged ROS 2 node, arbitrary-size A23 proof, composed C32 semantics, systematic
  literature review and HRI study remain out of scope or blocked.

## 5. Detailed pages

- [[Architecture]]
- [[Explanation Schema]]
- [[Visualization]]
- [[Scenarios and Reports]]
- [[CLI]]
- [[Evaluation]]
- [[Verification]]
- [[Decision and Accountability]]
- [[Formal Integration]]
- [[ASPIC Plus]]
- [[Causal Reasoning]]
- [[Project Status]]
- [[Release v0.2.0]]

## 6. Source documents (stable tag)

- [JIMINY_PHASE_V_REPORT.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/JIMINY_PHASE_V_REPORT.md)
- [JIMINY_PROJECT_STATUS.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/JIMINY_PROJECT_STATUS.md)
- [JIMINY_MASTER_ROADMAP.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/JIMINY_MASTER_ROADMAP.md)
- [docs/JIMINY_ARCHITECTURE.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_ARCHITECTURE.md)
- [docs/JIMINY_REQUIREMENTS_MATRIX.csv](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_REQUIREMENTS_MATRIX.csv)
