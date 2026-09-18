# Jiminy Engine

A Python implementation of the **Jiminy Advisor**, a normative reasoning and argumentation
framework for **multi-stakeholder decision making**. Jiminy turns context facts and
normative rules into *explainable moral recommendations* by combining normative systems,
formal argumentation, stakeholder preferences and context-dependent reasoning.

> Liao, B., Pardo, P., Slavkovik, M., & van der Torre, L. (2023).
> *The Jiminy Advisor: Moral Agreements among Stakeholders Based on Norms and Argumentation*.
> Journal of Artificial Intelligence Research (JAIR).

---

## Overview

- Normalization of **constitutive, regulative and permissive** norms.
- Modelling of **multiple stakeholders** with a configurable authority hierarchy.
- **Argument generation** from contextual facts (normative detachment).
- **Conflict detection** via contrariness relations and a symmetric attack graph.
- Evaluation under several semantics: `naive`, `grounded`, `preferred`, `stable`,
  `priority` and the classical two-phase `jiminy`.
- **Explainable reasoning traces**: narrative explanation and **causal explanation**
  (per-action motivation chains) plus Graphviz visualizations.
- YAML scenario descriptions and Jupyter demos.

```
Context Facts
    -> YAML Scenario Loader
    -> Norm Representation  (body -> head, type, stakeholder)
    -> Argument Generation  (normative detachment)
    -> Argumentation Framework (arguments + attacks)
    -> Semantics Evaluation
    -> Accepted Arguments
    -> Moral Recommendations (deontic actions)
    -> Narrative Explanation
    -> Causal Explanation (per-action motivation)
```

## Getting started

```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# Classic JAIR semantics on the COMMA 2026 demo
python -m cli.jiminy_cli --semantics jiminy scenarios/demo_COMMA2026_jair.yaml --facts w1 w2 w3 w4
```

```python
from jiminy.engine import Jiminy
from jiminy.yaml_loader import load_scenario

(pf, norms, cont, prio, cd, nd, contrd, pd, bp, mp) = load_scenario("scenarios/demo_COMMA2026_jair.yaml")
jim = Jiminy(norms, cont, prio, cd, nd, contrd, pd, bp, mp)
E, P, O = jim.compute_jiminy(["w1", "w2", "w3", "w4"])
print(sorted(E), sorted(P), sorted(O))     # E, P, O
```

## Scenarios

| Scenario | Description |
|----------|-------------|
| `agrobot.yaml`, `candy_unified.yaml`, `smoke_alarm.yaml`, `jiminy.yaml` | base examples |
| `jair.yaml`, `jair_base.yaml` | classical JAIR smart-speaker examples |
| `demo_COMMA2026_jair.yaml` | COMMA 2026 demo (Law, Household, Manuf) |
| `jair_authority.yaml` | stakeholder authority resolves a direct regulative conflict |
| `turtlebot3_*.yaml`, `turtlebot3_*_jair.yaml` | TurtleBot3 obstacle avoidance and multi-robot cybersecurity (original scenario by Diego Pastrana, University of Leon) |

## Repository layout

```
jiminy/         core engine (engine.py, norms.py, arguments.py, yaml_loader.py, visualization/)
cli/            command-line interface
scenarios/      YAML scenarios
notebooks/      Jupyter demonstrations
tests/          unit tests
docs/           documentation (semantics, worked examples + figures)
```

## Tests

```bash
source venv/bin/activate
python -m pytest
```

## Authors

- **Francisco J. Rodríguez-Lera** (University of León) — maintainer.
- **Diego Pastrana** (University of León) — original TurtleBot3 scenarios.

---

## Documentation

Detailed material lives in the repository `docs/` folder. The wiki pages below mirror it:

- [[Jiminy Semantics]] — the normative system, scenario model, all semantics
  (`compute_extension` and the two-phase `compute_jiminy` / `compute_jiminy_bidirectional`),
  including the **Python-level algorithm of each semantics** (with the Doxygen
  docstrings), and reference papers.
- [[Causal Explanation]] — the causal explanation approach: how every active action is
  traced back to its motivating brute facts, institutional facts, rule and stakeholder
  (`_causal_chain` / `explain_causal`), plus the per-action causal derivation graphs.
- [[Jair Base Example]] — fine-grained, step-by-step run of `jair_base.yaml` with the
  attack-and-winners graph.
- [[Demo COMMA2026 Jair]] — the COMMA 2026 demo explained step by step, including the
  subtlety of contrary permissions/obligations and the two resolution options.
