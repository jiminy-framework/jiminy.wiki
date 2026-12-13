# Evaluation

The reproducible evaluation infrastructure is implemented in `jiminy/evaluation/`. It
prepares the C0–C5 ablation study from `docs/JIMINY_EXPERIMENTAL_PROTOCOL.md`.

---

## 1. Configurations

| ID | Reasoning stages |
|---|---|
| C0 | normative only |
| C1 | ASPIC+ only |
| C2 | causal only |
| C3 | normative + argumentative |
| C4 | normative + causal |
| C5 | full integrated (normative + ASPIC+ + causal + decision) |

Each configuration is encoded as an explicit set of stages; a configuration never runs a
stage it does not declare.

## 2. Reproducibility

- **Seeds:** `random` and (when available) `numpy` are seeded.
- **Environment capture:** Python version, executable, platform, machine, Git revision and
  package versions.
- **Experiment identifiers:** `new_experiment_id(configuration, seed)` produces unique ids;
  the CLI uses them when `--experiment-id` is omitted.

## 3. Metrics

- Reasoning-completeness indicator (fraction of declared stages that produced results).
- Norm compliance.
- ASPIC+ argument/attack/defeat counts and skeptical conclusions.
- Causal causes and responsibility.
- Explanation verification status, validity, completeness and identifier.
- Decision policy, selected action, abstention, Pareto frontier and unresolved set.
- Wall-clock duration and peak memory (`tracemalloc`).
- Errors.

## 4. Export

Raw JSON and CSV are written to the configured output directory:

```bash
jiminy benchmark --config C5 \
  --scenario-dir scenarios/phase_v \
  --output-dir experiments/results \
  --seed 0 --repeat 1
```

Files: `<output-dir>/<experiment-id>.json` and `<output-dir>/<experiment-id>.csv`.

## 5. What is and is not claimed

- The harness **runs** the scenarios and records actual values; it does not fabricate
  results.
- No C0–C5 scientific results are reported or interpreted in the wiki.
- Simulated outcomes are not empirical human-subject evidence.
- The protocol's full ablation study is pending.

## 6. Source

- [docs/JIMINY_EXPERIMENTAL_PROTOCOL.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_EXPERIMENTAL_PROTOCOL.md)
- `jiminy/evaluation/`
- `tests/test_evaluation_harness.py`
