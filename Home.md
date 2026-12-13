# Jiminy Engine

A Python implementation of the **Jiminy Advisor**, a normative reasoning and argumentation
framework for **multi-stakeholder decision making**. Jiminy turns context facts and
normative rules into *explainable moral recommendations* by combining normative systems,
formal argumentation, stakeholder preferences, causal reasoning and context-dependent
reasoning.

> Liao, B., Pardo, P., Slavkovik, M., & van der Torre, L. (2023).
> *The Jiminy Advisor: Moral Agreements among Stakeholders Based on Norms and Argumentation*.
> Journal of Artificial Intelligence Research (JAIR).

---

## Current stable release

| Field | Value |
|---|---|
| Release | `v0.2.0-phase-v` |
| Release commit | `6d93edfffb3b032ce1ba8aac0c66f79b20993425` |
| Base commit | `c746c76a6d7e06850789e692f174588ee3dc2dc4` |
| Executed-code SHA-256 | `8f137a8dc1d8513f89d0e36612aa65e71ac5c2ba52155c547034077f9d058585` |
| Source-tree SHA-256 | `35b19428fbcb68a1d56e595608605f618e363b784b52ac9e719291148ad5416d` |
| Verification | **496 passed, 0 skipped** |

- GitHub Release: https://github.com/jiminy-framework/jiminy/releases/tag/v0.2.0-phase-v
- Release manifest: [docs/JIMINY_RELEASE_MANIFEST.json](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_RELEASE_MANIFEST.json)
- Reproduce the hash: `python scripts/release_code_hash.py`

The executed-code hash covers the package, CLI, TUI, tests, scenario inputs and packaging
files actually exercised by the test suite, not merely the base commit. See
[[Release v0.2.0]] for details.

---

## Overview

Jiminy integrates three independent reasoning paradigms under shared interfaces:

- **Normative reasoning** — constitutive, regulative and permissive norms, multiple
  stakeholders, authority, contrariety and the classical two-phase JAIR semantics.
- **ASPIC+ structured argumentation** — strict/defeasible rules, undermine/rebut/undercut,
  preference-based defeat, Dung semantics, skeptical/credulous acceptance, certificates.
- **Causal reasoning** — finite deterministic SCMs, `do`-interventions, abduction,
  counterfactuals, Halpern–Pearl actual causation, responsibility and blame.

On top of them:

- a **decision engine** that coordinates causal prediction and normative evaluation with an
  explicit Pareto partial order and no silent resolution of incomparable actions;
- an **accountability layer** with decision provenance, replay and a tamper-evident hash
  chain;
- a **unified explanation schema** (v1.0) covering logical, normative, argumentative,
  causal, counterfactual, contrastive, decision and accountability explanations;
- a **unified visualization engine** with a backend-independent graph, a consistent visual
  grammar and twelve views;
- **versioned scenario files**, automated reports and a **C0–C5 evaluation harness**.

```
Context Facts
    -> YAML / versioned scenario
    -> Normative reasoning (JIMINY)
    -> ASPIC+ argumentation
    -> Causal SCM (predictions, causes, counterfactuals)
    -> Decision engine (criteria, Pareto frontier, abstention)
    -> Explanation schema (typed payloads)
    -> Visualization (12 views) + reports + accountability
```

## Quick start

```bash
python3 -m venv venv && source venv/bin/activate
pip install -e ".[test,external,solvers,visualization]"

# Consolidated CLI
jiminy --help
jiminy scenario list
jiminy --json decide scenarios/phase_v/obstacle_avoidance.yaml
jiminy scenario report scenarios/phase_v/obstacle_avoidance.yaml --output-dir reports
```

Classic JAIR semantics through the legacy CLI:

```bash
python -m cli.jiminy_cli --semantics jiminy scenarios/demo_COMMA2026_jair.yaml --facts w1 w2 w3 w4
```

From Python:

```python
from jiminy.engine import Jiminy
from jiminy.yaml_loader import load_scenario

(pf, norms, cont, prio, cd, nd, contrd, pd, bp, mp) = load_scenario("scenarios/demo_COMMA2026_jair.yaml")
jim = Jiminy(norms, cont, prio, cd, nd, contrd, pd, bp, mp)
E, P, O = jim.compute_jiminy(["w1", "w2", "w3", "w4"])
print(sorted(E), sorted(P), sorted(O))
```

## Documentation map

### Foundations

- [[Jiminy Semantics]] — scenario model, all Dung/Jiminy semantics, Python-level algorithms
  and references.
- [[Causal Explanation]] — the JIMINY transparency layer that traces each deontic action
  back to its motivating facts, institutions, rules and stakeholders.
- [[Jair Base Example]] — step-by-step run of `jair_base.yaml` with the attack/winners graph.
- [[Demo COMMA2026 Jair]] — the COMMA 2026 demo explained step by step.

### Reasoning subsystems

- [[ASPIC Plus]] — structured argumentation: rules, attacks, defeats, semantics, backends
  and certificates.
- [[Causal Reasoning]] — SCMs, interventions, counterfactuals, actual causation,
  responsibility/blame and the optional causal layers.
- [[Formal Integration]] — the three paradigms, the bridges, the restricted JIMINY–ASPIC+
  correspondence (A23) and separated counterfactual queries (C32).

### Decision, explanation and accountability

- [[Decision and Accountability]] — the decision engine, criteria, policies, abstention,
  provenance, replay and the hash-chain audit trail.
- [[Explanation Schema]] — the versioned unified explanation model (v1.0), typed payloads,
  generation, verification, rendering and migration.
- [[Verification]] — the verification taxonomy, certificates and unified explanation
  verification.

### Presentation, scenarios and evaluation

- [[Visualization]] — the unified graph representation, visual grammar, twelve views and
  DOT/JSON/Mermaid/SVG/PNG backends.
- [[Scenarios and Reports]] — the versioned scenario schema, the ten persisted scenarios,
  the loader/validator/runner and automated report generation.
- [[CLI]] — the consolidated `jiminy` command hierarchy, exit codes and JSON output.
- [[Evaluation]] — the reproducible C0–C5 ablation harness, seeds, environment capture,
  timing/memory metrics and JSON/CSV export.

### Project state

- [[Phase V Overview]] — what Phase V added, verification evidence and limitations.
- [[Project Status]] — current status, test counts, classification and remaining work.
- [[Release v0.2.0]] — release manifest, hashes, tag and reproducibility instructions.

## Repository layout

```
jiminy/         core engine, ASPIC+, causal, decision, explanation, scenario, evaluation,
                visualization
cli/            consolidated CLI (main.py) and legacy ASPIC+/causal/jiminy CLIs
scenarios/      classic YAML scenarios and scenarios/phase_v/ (ten persisted scenarios)
notebooks/      Jupyter demonstrations
tests/          unit, differential, regression and Phase V tests
docs/           architecture, formal integration, explanation, visualization, scenario,
                CLI, verification and requirements documents
scripts/        benchmarks, correspondence checks, release hash generator
```

## Tests

```bash
python -m pytest -q
# 496 passed, 0 skipped
```

## Non-claims

- Causal explanations are **model-relative**; they are not claims about the real world.
- Argument acceptance is **not** proof of causation.
- Scenario and evaluation outcomes are **simulated**; they are not empirical human-subject
  evidence.
- No general equivalence between the three paradigms is claimed.
- Remote CI success has not been observed; the workflow is defined in
  `.github/workflows/phase_v.yml`.

## Authors

- **Francisco J. Rodríguez-Lera** (University of León) — maintainer.
- **Diego Pastrana** (University of León) — original TurtleBot3 scenarios.
