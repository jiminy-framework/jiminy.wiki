# Architecture

JIMINY is organised in layers. The three reasoning paradigms are independent; the bridges
between them are explicit, policy-driven engineering operations, not equivalence theorems.

---

## 1. Layers

```
┌───────────────────────────────────────────────────────────────┐
│ Presentation:  cli/main.py, cli/aspic_cli.py, cli/causal_cli.py│
│                legacy cli/jiminy_cli.py, tui/                  │
├───────────────────────────────────────────────────────────────┤
│ Cross-cutting: explanation, visualization, scenarios,          │
│                evaluation                                      │
├───────────────────────────────────────────────────────────────┤
│ Coordination:  jiminy/decision/                                │
│                jiminy/causal/coordination.py (separated CF)    │
├───────────────────────────────────────────────────────────────┤
│ Paradigms (independent, opt-in):                              │
│   normative  jiminy/engine.py                                 │
│   ASPIC+     jiminy/aspic/                                    │
│   causal     jiminy/causal/                                   │
├───────────────────────────────────────────────────────────────┤
│ Bridges:  aspic/integration.py, causal/aspic_bridge.py,       │
│           causal/normative.py                                 │
├───────────────────────────────────────────────────────────────┤
│ Shared primitives: Literal, Variable, StructuralEquation,      │
│                    Norm, Argument, ActionResult, AuditTrail    │
└───────────────────────────────────────────────────────────────┘
```

## 2. Module map

| Concern | Module |
|---|---|
| Normative reasoning | `jiminy/engine.py`, `jiminy/norms.py`, `jiminy/arguments.py`, `jiminy/yaml_loader.py` |
| ASPIC+ | `jiminy/aspic/` |
| Causal | `jiminy/causal/` |
| Decision | `jiminy/decision/` |
| Bridges | `jiminy/aspic/integration.py`, `jiminy/causal/aspic_bridge.py`, `jiminy/causal/normative.py`, `jiminy/causal/coordination.py` |
| Explanation | `jiminy/explanation/` |
| Visualization | `jiminy/visualization/graph.py`, `jiminy/visualization/views.py` |
| Scenarios and reports | `jiminy/scenario/` |
| Evaluation | `jiminy/evaluation/` |
| Presentation | `cli/main.py`, `cli/aspic_cli.py`, `cli/causal_cli.py`, `tui/` |
| Accountability | `jiminy/causal/normative.py` (`decision_provenance`, `AuditTrail`, `replay_decision`) |

## 3. Shared interfaces versus shared inference

The new layers share **interfaces and data contracts**, not inference implementations:

- the explanation envelope is shared, but each kind carries a typed payload produced by its
  own engine;
- the graph representation is shared, but nodes and edges are populated from the actual
  engine results;
- the scenario schema is shared, but it describes inputs and expected properties, not a
  unified reasoning algorithm.

No shared interface asserts that two paradigms compute the same thing.

## 4. Boundaries introduced in Phase V

| Boundary | Rule |
|---|---|
| Explanation generation vs verification vs rendering | separate modules; verification never trusts a status flag |
| Attack vs defeat | distinct edge types and distinct explanation fields |
| Causal dependency vs argumentative support | causal edges only from the structural model |
| Simulation vs empirical evidence | scenario/evaluation results are labelled `simulated` |
| Scenario definition vs test implementation | persisted YAML files are independent of the test suite |

## 5. Invariants

1. The three paradigms remain independent; bridges are explicit and documented.
2. No bridge claims general equivalence.
3. Causal responsibility is never equated with moral/legal/institutional responsibility.
4. The decision engine does not silently resolve incomparable actions.
5. Explanations are generated and verified separately; verification is recomputation-based
   or certificate-based, not an external oracle.
6. A hash chain is tamper-evident, not immutable or authenticating.

## 6. Remaining coupling (documented, not forced)

- `jiminy/engine.py` and `jiminy/aspic/semantics.py` both implement Dung-style semantics for
  different object models; they are not merged.
- `causal/normative.py` `rank_actions` is a documented heuristic distinct from the decision
  engine.
- Bridges remain policy-driven engineering operations, not equivalence theorems.

## 7. Source

- [docs/JIMINY_ARCHITECTURE.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_ARCHITECTURE.md)
- [docs/JIMINY_FORMAL_INTEGRATION.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_FORMAL_INTEGRATION.md)
