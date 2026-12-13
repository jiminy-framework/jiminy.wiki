# Release v0.2.0 — JIMINY Phase V

Stable release of the Phase V consolidation: unified explanation schema, unified
visualization engine, persisted scenarios and reports, consolidated CLI, and C0–C5
evaluation infrastructure.

---

## 1. Release identity

| Field | Value |
|---|---|
| Tag | `v0.2.0-phase-v` (annotated) |
| Release commit | `6d93edfffb3b032ce1ba8aac0c66f79b20993425` |
| Branch | `feature/causal-reasoning-phase-iii` |
| Base commit | `c746c76a6d7e06850789e692f174588ee3dc2dc4` |
| GitHub Release | https://github.com/jiminy-framework/jiminy/releases/tag/v0.2.0-phase-v |

## 2. Executed-code hash

| Field | Value |
|---|---|
| Executed-code SHA-256 | `8f137a8dc1d8513f89d0e36612aa65e71ac5c2ba52155c547034077f9d058585` |
| Source-tree SHA-256 | `35b19428fbcb68a1d56e595608605f618e363b784b52ac9e719291148ad5416d` |
| Executed files | 169 |
| Source files | 175 |
| Algorithm | `sha256-tree` (sorted relative path + NUL + per-file SHA-256 digest) |
| Manifest | [docs/JIMINY_RELEASE_MANIFEST.json](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_RELEASE_MANIFEST.json) |

The **executed-code hash** covers the package (`jiminy/`), CLI (`cli/`), TUI (`tui/`),
tests (`tests/`), scenario inputs (`scenarios/`) and packaging files (`pyproject.toml`,
`requirements.txt`) that were exercised by the test suite. It is the hash of the working
tree actually executed, not merely the base commit. The **source-tree hash** additionally
covers the repository scripts.

Generated artifacts (`.venv/`, `__pycache__/`, `*.png`, `*.svg`, `*.dot`, `*.egg-info/`,
`reports/`, `experiments/`) and the pre-existing user files (`Example.md`,
`notebooks/Example.py`, `scenarios/jair_alt.yaml`) are excluded.

## 3. Verification

- Command: `.venv/bin/python -m pytest -q`
- Result: **496 passed, 0 skipped**
- The committed manifest hash was independently recomputed from the published tree and
  matched exactly.

## 4. Reproduce the hash

```bash
python scripts/release_code_hash.py
```

This prints the executed-code and source-tree hashes, writes the JSON/Markdown manifests,
and records per-file SHA-256 digests.

## 5. What the release contains

- versioned explanation schema v1.0 with typed payloads, verification and migration;
- unified graph representation, visual grammar, twelve views and DOT/JSON/Mermaid/SVG/PNG
  backends;
- ten persisted scenarios with loader/validator/runner and automated reports;
- consolidated import-safe CLI with subcommands, JSON output and exit codes;
- C0–C5 evaluation harness with seeds, environment capture, timing/memory and JSON/CSV
  export;
- Phase V CI workflow; packaging consolidated in `pyproject.toml`.

## 6. Notes and non-claims

- Simulated scenario outcomes are labelled `simulated`; they are not empirical results.
- The CI workflow is defined; **remote CI success was not observed** at release time.
- No scientific novelty is claimed.
- No general equivalence between the three reasoning paradigms is claimed.

## 7. Source documents

- [JIMINY_PHASE_V_REPORT.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/JIMINY_PHASE_V_REPORT.md)
- [JIMINY_PROJECT_STATUS.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/JIMINY_PROJECT_STATUS.md)
- [JIMINY_MASTER_ROADMAP.md](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/JIMINY_MASTER_ROADMAP.md)
- [docs/JIMINY_REQUIREMENTS_MATRIX.csv](https://github.com/jiminy-framework/jiminy/blob/v0.2.0-phase-v/docs/JIMINY_REQUIREMENTS_MATRIX.csv)
