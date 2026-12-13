# Visualization

The unified visualization engine is implemented in `jiminy/visualization/graph.py` and
`jiminy/visualization/views.py`. All renderers consume a backend-independent intermediate
representation, `ReasoningGraph`.

---

## 1. Intermediate graph representation

```python
@dataclass
class ReasoningGraph:
    graph_id: str
    view: str
    nodes: list[GraphNode]
    edges: list[GraphEdge]
    metadata: dict
```

`GraphNode(node_id, node_type, label, status, attributes)` and
`GraphEdge(source, target, edge_type, label, attributes)` are backend independent. Graphs
support duplicate detection, validation, deterministic ordering, JSON round-trip, DOT and
Mermaid output, compact legends and rendering.

## 2. Typed nodes

`observation`, `fact`, `norm`, `obligation`, `permission`, `prohibition`, `argument`,
`stakeholder`, `causal_variable`, `candidate_action`, `selected_action`, `outcome`,
`evidence`, `certificate`.

## 3. Typed edges

`logical_derivation`, `argumentative_support`, `attack`, `defeat`, `preference`,
`norm_applicability`, `stakeholder_ownership`, `causal_dependency`, `intervention`,
`decision_justification`, `provenance`.

**Attack is not defeat.** They are distinct edge types. **Causal dependencies are never
inferred from argumentative support**; they come only from the structural causal model.

## 4. Visual grammar

| Node type | Shape | Colour | Prefix |
|---|---|---|---|
| observation | ellipse | `#1f77b4` | `Obs` |
| fact | box | `#2ca02c` | `Fact` |
| norm | note | `#9467bd` | `Norm` |
| obligation | ellipse | `#d62728` | `Obl` |
| permission | hexagon | `#2ca02c` | `Perm` |
| prohibition | octagon | `#d62728` | `Proh` |
| argument | box | `#ff7f0e` | `Arg` |
| stakeholder | folder | `#8c564b` | `Stk` |
| causal variable | ellipse | `#17becf` | `Var` |
| candidate action | box | `#7f7f7f` | `Act` |
| selected action | box | `#2ca02c` | `Selected` |
| outcome | diamond | `#bcbd22` | `Outcome` |
| evidence | parallelogram | `#aec7e8` | `Evid` |
| certificate | note | `#ffbb78` | `Cert` |

| Edge type | Colour | Style | Label |
|---|---|---|---|
| logical derivation | `#2ca02c` | solid | `derives` |
| argumentative support | `#1f77b4` | solid | `supports` |
| attack | `#d62728` | dashed | `attack` |
| defeat | `#d62728` | solid, width 2.5 | `defeat` |
| preference | `#9467bd` | dotted | `prefers` |
| norm applicability | `#8c564b` | solid | `applies` |
| stakeholder ownership | `#e377c2` | solid | `owned by` |
| causal dependency | `#17becf` | solid | `causes` |
| intervention | `#ff7f0e` | bold | `do` |
| decision justification | `#2ca02c` | bold | `justifies` |
| provenance | `#7f7f7f` | dotted | `provenance` |

Status is encoded redundantly in the label and border/line style: `accepted`, `rejected`,
`undecided`, `incomplete`, `verified`, `unverified`, `failed`.

## 5. Views

| # | View | Builder |
|---|---|---|
| 1 | Normative reasoning graph | `views.normative_reasoning_graph` |
| 2 | Stakeholder and preference graph | `views.stakeholder_preference_graph` |
| 3 | ASPIC+ argument construction graph | `views.aspic_argument_graph` |
| 4 | Attack graph | `views.attack_graph` |
| 5 | Defeat graph | `views.defeat_graph` |
| 6 | Argument acceptance graph | `views.argument_acceptance_graph` |
| 7 | Structural causal graph | `views.causal_graph` |
| 8 | Intervention graph | `views.intervention_graph` |
| 9 | Counterfactual comparison graph | `views.counterfactual_comparison_graph` |
| 10 | Decision justification graph | `views.decision_justification_graph` |
| 11 | Accountability and provenance graph | `views.accountability_graph` |
| 12 | Integrated explanation graph | `views.integrated_explanation_graph` |

The integrated graph preserves each layer's identity by namespacing argument
(`aspic:arg:`), decision (`decision:action:`), accountability and normative nodes, while
causal variables keep their structural names.

## 6. Backends

| Backend | Availability | Output |
|---|---|---|
| DOT | always | `graph.to_dot()` |
| JSON graph | always | `graph.to_json()` |
| Mermaid | always | `graph.to_mermaid()` |
| SVG | Graphviz `dot` binary | `dot -Tsvg` |
| PNG | Graphviz `dot` binary | `dot -Tpng` |

Optional dependencies remain optional. If `dot` is missing, `render_graph(...,
format="svg"|"png")` raises `BackendUnavailable` with a clear message; DOT/JSON/Mermaid
still work. The Python `graphviz` package is not required by the unified engine.

## 7. Determinism and legends

- Nodes are sorted by `(node_type order, node_id)`; edges by
  `(edge_type order, source, target)`.
- DOT labels escape backslashes, quotes, carriage returns, newlines and tabs; Mermaid
  escapes quotes and newlines.
- `legend()` returns only the node types, edge types and statuses actually used.
- Visual grammar uses shape, colour, line style and label redundantly.

## 8. Verification

`tests/test_visualization_graph.py` checks node/edge identity, correct direction,
stakeholder identity, attack vs defeat, acceptance labels, serialization round-trip,
determinism, missing Graphviz, escaping, large/empty/disconnected graphs, and compares
normative graph data with the engine result. `tests/test_scenario_reports.py` checks that
all twelve DOT/JSON/Mermaid views are written and that reports degrade gracefully without
Graphviz.

## 9. Legacy renderers and the TUI

The legacy `GraphVisualizer`, `ArgumentationVisualizer` and `jiminy_graphviz.py` are
preserved for backwards compatibility; new code uses the unified engine. The Textual TUI
(`tui/`) remains a separate presentation backend and does not consume `ReasoningGraph`.

## 10. Source

- [docs/JIMINY_VISUALIZATION_ARCHITECTURE.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_VISUALIZATION_ARCHITECTURE.md)
- [docs/JIMINY_VISUAL_GRAMMAR.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_VISUAL_GRAMMAR.md)
- `jiminy/visualization/`
