# Causal Explanation

> **Note:** This page documents the JIMINY transparency layer (`explain_causal`) that traces
> deontic actions back to their motivating facts, institutions, rules and stakeholders. For
> the opt-in structural causal model subsystem (SCMs, `do`-interventions, counterfactuals,
> Halpern–Pearl actual causation, responsibility and blame), see [[Causal Reasoning]].

This page documents the **causal explanation** layer of the Jiminy Engine
(`jiminy/engine.py`). It is a *transparency* component: it is **not** part of the
formal semantics, but it makes the result of any semantics **explainable** by
tracing, for every deontic action, the **chain of motivation** that produced it.

The layer is implemented by two methods:

- `Jiminy._causal_chain(atom)` — recursively reconstructs the derivation chain of a
  single conclusion.
- `Jiminy.explain_causal(accepted, rejected, context)` — produces the full causal
  explanation for every active action.

On top of the textual explanation, the demonstration notebooks draw each active
action as a **causal derivation graph** (Graphviz), so the motivation is visible at a
glance.

---

## 1. Formalization: a deterministic structural causal model

This section situates the causal explanation layer with respect to the formal
causal-calculus literature (Pearl's structural causal models, Halpern's actual
causality) and clarifies, precisely, **what the engine implements and what it does
not**, so that the term "causal" is used in a defensible, technically correct sense.

### 1.1 From a normative scenario to a structural causal model

**Definition 1 (SCM induced by a scenario).** Let a Jiminy scenario be
`S = (K, N, χ)` with:

- `K = {w_1, …, w_m}` — **brute facts** (propositional variables), the context;
- `N = {r_1, …, r_q}` — norms, each `r_j = (φ_1, …, φ_p) ⇒^{τ_j}_{s_j} ψ_j` with
  `τ_j ∈ {c, r, p}` (norm type) and `s_j` the issuing stakeholder;
- `χ` — the contrariety relation on conclusions.

Let `I` be the set of conclusions of the constitutive norms (`τ = c`) and `D` the set
of conclusions of the regulative and permissive norms (`τ ∈ {r, p}`). The scenario
induces a **structural causal model** (Pearl, 2009)

```
M_S = (U, V, F)
```

where:

- `U = K` is the set of **exogenous** variables (brute facts, fixed by the context);
- `V = I ∪ D` is the set of **endogenous** variables;
- `F = { f_ψ : ψ ∈ V }` is the set of **structural equations**, one per endogenous
  variable, defined by the norm that produces it:

```
f_ψ(φ_1, …, φ_p) = 1   iff   ∀j, φ_j = 1        (ψ = r_j's conclusion)
```

i.e. a deterministic Boolean function (a conjunction) of the premises.

The **causal graph** `G_S = (U ∪ V, E)` has an edge `(φ_j, ψ)` for every premise
`φ_j` of the norm producing `ψ`.

**Proposition 1.** `G_S` is a DAG, and every edge `(u, v) ∈ E` is a *causal* edge in
the interventionist sense: `do(u = 0)` forces `v = 0` (ceteris paribus).

*Proof sketch.* (i) Acyclicity: the evaluation of the model is a monotone fixpoint
over the constitutive equations followed by a single pass over the regulative/
permissive equations that read only from the closure, so no variable depends on
itself. (ii) Causality of edges: since `f_v` is a conjunction of its premises,
setting any premise to `0` under an intervention forces `f_v = 0` regardless of the
other premises; hence each edge satisfies the interventionist criterion (Pearl,
2009, §1.3) and is a genuine causal edge, not a mere statistical dependency. ∎

*Remark.* In a **deterministic** SCM the dependency graph *is* the causal graph:
there is no distinction between "dependence" and "causation". This is what licenses
reading the derivation graph of the normative system as a causal graph at all.

### 1.2 What the engine computes: causal tracing (provenance)

**Definition 2 (causal tracing).** For a conclusion `ψ ∈ V`, its **causal tracing**
is the ancestor subgraph of `ψ` in `G_S`:

```
trc(ψ) = Anc_{G_S}(ψ) = { u ∈ U ∪ V : u →* ψ }
```

together with, for each edge on the way, the structural equation (the rule) and its
issuing stakeholder. The tracing is *complete* in the sense that
`trc(ψ) ∩ U` is exactly the set of brute facts on which `ψ` depends.

The method `Jiminy._causal_chain(ψ)` computes `trc(ψ)` by a recursive backward walk
over the norms: the base case is a brute fact (no producing norm), and the recursive
case follows the unique producing norm of `ψ` and recurses on its body.

**Proposition 2 (tracing as a sufficient cause).** Let `M_S` be the SCM of Definition
1, let `M` be the actual world (a total assignment) induced by the context `K`, and
let `d ∈ D` be an accepted action with `d = 1` in `M`. Then the set of assignments
that fix the ancestors `Anc(d)` to their actual values is a **sufficient cause** of
`d = 1` in `M` (in the Halpern–Pearl sense, with the conjunction of the actual
premise values as the candidate cause): fixing `trc(d) ∩ U` to its actual values
forces `d = 1` under the structural equations, because the evaluation of the model is
a deterministic function of `U`.

*Proof sketch.* By the chain rule for SCMs (Pearl, 2009, §2.3), every endogenous
variable is a deterministic function of the exogenous variables:
`d = g_d(U)`. If `d = 1` in the actual world, then every premise on the derivation
chain has value `1`, and re-evaluating `g_d` on the actual values of
`trc(d) ∩ U ⊆ U` yields `1` again. Hence the actual ancestor assignment is
sufficient for `d = 1`. ∎

Consequently, the causal explanation answers the question *"why is `d` the case?"* by
exhibiting a **sufficient causal dependency path** from the exogenous facts to `d`.
In the argumentation-theoretic reading, it is a *provenance* (derivation)
explanation: each node of the chain is a normative argument whose support is fully
detached, and the chain is the sequence of detachment steps from the context to the
accepted conclusion.

### 1.3 The gap with respect to full causal inference

Full **causal inference** in the Pearl sense comprises, beyond the model, three
operator families:

1. the **intervention** operator `do(X = x)` — re-evaluating the model with the
   structural equation of `X` replaced by a constant;
2. **counterfactual** queries — "would `d` have held had `w_j` not held?", answered
   by the three-step procedure (abduction, action, prediction);
3. **causal discovery** — inferring the structure `G` from observational data.

**None of these is implemented** by the current explanation layer:

- **No interventions.** The engine only traces the derivation of the *actual*
  evaluation. It does not answer `P(d | do(w_j))` or "what happens if fact `w_j` is
  removed". (This is a small extension: `do(w_j = 0)` amounts to re-running the
  semantics on `K \ {w_j}` and comparing the extensions.)
- **No counterfactuals.** Consequently, no counterfactual explanation of the form
  "had `w_j` not held, `d` would not have been recommended" is produced.
- **No causal discovery.** The structure `G_S` is **given by design** (the scenario
  author's rules); it is not learned from data.
- **Determinism.** There is no probabilistic component, so a "causal effect" cannot
  be expressed as a difference of distributions; all statements are
  deterministic-dependency statements.

A further, subtler limitation concerns **rejected** actions: the reason an action is
absent from the extension (defeat by a higher-authority contrary, or non-selection by
the greedy procedure) is a **normative** fact about the semantics, *not* a causal
fact about `M_S`. The causal layer reports it as a normative reason, which is the
correct treatment, but it must not be confused with causal tracing: the SCM
"explains" why a rejected action *would have held* if it had been selected, not why
the semantics did not select it.

### 1.4 Terminological verdict

| Claim | Status |
|-------|--------|
| "causal explanation" (explanation-by-derivation / provenance over a deterministic SCM) | **valid** — the traced paths are causal dependency paths in the interventionist sense, and constitute a sufficient cause (Proposition 2) |
| "causal inference" (Pearl's do-calculus: interventions, counterfactuals, discovery) | **not valid** for the current implementation — the model and the tracing are present; the inference operators are not |

The recommended reading of this page is therefore: **a Jiminy scenario *is* a
deterministic SCM, and the causal explanation layer performs causal tracing over the
actual evaluation of that SCM.** It is a transparency component *over* the
argumentation semantics — the explanation is independent of which semantics selected
the extension — not a semantic itself.

**References.**

- Pearl, J. (2009). *Causality: Models, Reasoning, and Inference* (2nd ed.). Cambridge
  University Press.
- Halpern, J. Y. (2016). *Actual Causality*. MIT Press.
- Halpern, J. Y., & Pearl, J. (2005). *Causes and Explanations: A Structural-Model
  Approach I. Causes.* Journal of Artificial Intelligence Research 24:111-135.
- Liao, B., Pardo, P., Slavkovik, M., & van der Torre, L. (2023). *The Jiminy
  Advisor: Moral Agreements among Stakeholders Based on Norms and Argumentation.*
  Journal of Artificial Intelligence Research (JAIR).

---

## 2. What "causal" means here

In the Jiminy model a deontic action (an obligation `d_*` or a permission) is
*produced* by a norm whose body is a set of facts. Those facts are themselves either:

- **brute facts** (`w_*`) — observed in the context, the base of the chain, or
- **institutional facts** (`i_*`) — derived by constitutive norms from other facts.

Therefore every accepted action has a **causal tree**: the brute facts and
institutional facts that activate the rule, the rule itself, and the stakeholder that
issues it. The causal explanation makes that tree explicit.

```
w1, w2 ──c1──> i1 ──c3──┐
w3, w4 ──c2──> i2 ──────┴─c3──> i3 ──r3──> d3  (notify parent1, Family)
```

`d3` is *causally explained* by `i3`, which is *causally explained* by `i1` and `i2`,
which are *causally explained* by the brute facts `w1..w4`.

---

## 3. `_causal_chain(atom)`

`_causal_chain` walks **backwards** from a conclusion to its premises.

```python
def _causal_chain(self, atom):
    """
    Reconstruct the causal derivation chain that produces `atom`.

    Brute facts stop the chain; institutional facts are traced back to the
    constitutive rule that produced them.
    """
    desc = self.context_desc.get(atom) or self.norm_desc.get(atom) or ""
    producing = [n for n in self.norms if n.head == atom]
    if not producing:
        return f"{atom} ({desc})"          # brute fact -> base of the chain

    n = producing[0]
    sub = ", ".join(self._causal_chain(b) for b in n.body)
    kind = {"c": "institutional fact", "r": "obligation", "p": "permission"}[n.tau]
    return (
        f"{atom} ({desc}) = {kind} derived by rule {n.id} "
        f"({n.stakeholder}) from [{sub}]"
    )
```

Key points of the algorithm:

- **Base case.** If no norm produces `atom`, it is a **brute fact** (or an external
  fact): the recursion stops and only the description is returned.
- **Recursive case.** The first norm whose head is `atom` is taken as the producer.
  Each premise in its `body` is expanded recursively, and the result is assembled as
  `atom = <kind> derived by rule <id> (<stakeholder>) from [premise chains]`.
- The `kind` is read from the norm type `τ` (`c` → institutional fact, `r` →
  obligation, `p` → permission).

The output is a **single human-readable string** that reads as a nested justification.
For the example above, `_causal_chain("d3")` yields:

```
d3 (notify parent1) = obligation derived by rule r3 (Family) from [
  i3 (potential risk ...) = institutional fact derived by rule c3 (Law) from [
    i1 (child has access ...) = institutional fact derived by rule c1 (Law) from [w1 (...), w2 (...)],
    i2 (child is unsupervised ...) = institutional fact derived by rule c2 (Manuf) from [w3 (...), w4 (...)]
  ]
]
```

---

## 4. `explain_causal(accepted, rejected, context)`

`explain_causal` builds the full explanation for a reasoning result. It receives the
accepted/rejected arguments produced by **any** semantics (the `semantics` argument is
only used for the header).

```python
def explain_causal(self, accepted, rejected, context, semantics="jiminy"):
    sep = "-" * 60
    lines = [f"CAUSAL EXPLANATION ({semantics})", sep]

    by_head = {}
    for a in accepted:
        by_head.setdefault(a.hd, []).append(a)

    accepted_heads = {a.hd for a in accepted}
    rejected_heads = {a.hd for a in rejected}

    # 1) Active actions and why they are motivated
    lines.append("\nACTIVE ACTIONS AND WHY THEY ARE MOTIVATED")
    for head in sorted(h for h in accepted_heads if not h.startswith("i")):
        a = by_head[head][0]
        n = a.origin_norm
        kind = "obligation" if n.tau == "r" else "permission"
        motiv = ", ".join(self._causal_chain(b) for b in n.body)
        lines.append(f"\n* {head} ({kind}, rule {n.id}, stakeholder {n.stakeholder})")
        lines.append(f"  rule: {tuple(n.body)} =>^{n.tau}_{n.stakeholder} {head}")
        lines.append(f"  why: because {motiv}")

    # 2) Rejected actions and why
    lines.append(f"\nREJECTED ACTIONS AND WHY")
    for head in sorted(h for h in rejected_heads if not h.startswith("i")):
        conflicts = sorted(h for h in accepted_heads if h in self.contrary(head))
        if conflicts:
            reason = f"its conclusion conflicts with the active conclusion(s) {conflicts}"
        else:
            reason = "it was not selected (filtered out or lower stakeholder authority)"
        lines.append(f"\n* {head}: rejected -> {reason}.")

    return "\n".join(lines)
```

The algorithm has two parts:

1. **Motivation of active actions.** For every accepted deontic head (those not
   starting with `i`), it prints the producing rule, its stakeholder and the **why**,
   obtained by expanding each premise with `_causal_chain`. This is the positive,
   constructive explanation.
2. **Justification of rejected actions.** For every rejected deontic head it explains
   *why it is out*: either its conclusion **conflicts with an active conclusion**
   (via the contrariety relation `χ`), or it was simply **not selected** (filtered out
   by the semantics, e.g. lower stakeholder authority or dropped by the bidirectional
   filter).

This second part is important: it makes the explanation **complete** — not only what
the robot recommends, but also *why each alternative was discarded*.

---

## 5. Causal derivation graphs

Besides the textual explanation, the demonstration notebooks draw each active action
as a **causal derivation graph** with Graphviz. The graph is a directed tree/DAG where:

- **brute facts** are blue boxes (`lightblue`),
- **institutional facts** are green boxes (`lightgreen`),
- **obligations** are orange boxes (`orange`),
- **permissions** are khaki boxes (`khaki`),
- edges are labelled by the **rule** that produces the head (constitutive rules `c*`),
- a **legend** subgraph is embedded so the colours are self-explanatory.

The drawing is driven by the same backward walk as `_causal_chain`:

```python
KIND = {"c": ("Institution", "lightgreen"),
        "r": ("Obligation", "orange"),
        "p": ("Permission", "khaki")}

def draw_causal_chain(argument, filename):
    g = Digraph(f"causal_{argument.hd}", format="png")
    g.attr(rankdir="LR", splines="spline", ranksep="1.2", nodesep="0.5")
    g.attr("node", shape="box", style="rounded,filled", fontname="Helvetica", fontsize="11")

    # Colour legend so the diagram is easy to read
    with g.subgraph(name="cluster_legend") as legend:
        legend.attr(label="Legend", style="rounded", color="black", fontsize="14")
        legend.node("lg_fact", "Fact (brute)", fillcolor="lightblue")
        legend.node("lg_inst", "Institution", fillcolor="lightgreen")
        legend.node("lg_obl", "Obligation", fillcolor="orange")
        legend.node("lg_perm", "Permission", fillcolor="khaki")
        legend.edge("lg_fact", "lg_inst", label="rule", penwidth="2")

    def visit(atom):
        producers = [n for n in jim.norms if n.head == atom]
        if not producers:                                   # brute fact -> base
            g.node(atom, f"{atom}\n[Fact]\n{desc(atom)}", fillcolor="lightblue")
            return
        n = producers[0]
        kind, fc = KIND[n.tau]
        g.node(atom, f"{atom}\n[{kind}]\n{n.stakeholder}", fillcolor=fc)
        for b in n.body:
            visit(b)
            g.edge(b, atom, label=n.id if n.tau == "c" else "")

    visit(argument.hd)
    g.render(filename, cleanup=True)
    return f"{filename}.png"
```

The recursion visits the head and, for each premise, recurses and adds an edge from the
premise to the head. The edge is labelled with the rule id only for constitutive rules,
which keeps the deontic edges clean while still showing *which* rule derived each
institutional fact.

### Where it is used

- `notebooks/demo_COMMA2026_jair.ipynb` — per-action causal chains for the COMMA 2026
  demo, for both the standard and the bidirectional result.
- `notebooks/demo_COMMA_jiminy_example.ipynb` — per-action causal chains for the
  classic `jiminy.yaml` scenario, including the `Law > Manuf` variant.

---

## 6. Relationship with the other explanation layer

The engine has **two** explanation layers, both non-formal:

| Layer | Method | Focus |
|-------|--------|-------|
| Narrative | `explain(...)` | *what* happened: context, generated arguments, conflicts, priorities, accepted/rejected, and a free-text narrative per semantics. |
| **Causal** | `explain_causal(...)` | *why* each action: the chain of motivating facts, the rule, the stakeholder, and why each rejected action was discarded. |

They are complementary: `explain` gives the global picture and the final recommendation;
`explain_causal` gives the per-action, step-by-step motivation that makes the
recommendation auditable.
