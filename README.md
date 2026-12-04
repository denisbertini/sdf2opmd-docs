# sdf2opmd documentation site

MkDocs-Material user documentation for **sdf2opmd**, the EPOCH SDF → openPMD
(ADIOS2 BP5) converter: <https://denisbertini.github.io/sdf2opmd-docs/>

Same structure and publishing workflow as `bbstage-docs` (mkdocs-material +
GitHub Pages via `.github/workflows/docs.yml`, strict build in CI).

## Content sources (provenance)

| page | derived from |
|---|---|
| `docs/index, quickstart, mapping, cli, converting, faq` | `README.md` + validator/analyzer behavior in `bench/epoch-lwfa/` of [sdf2opmd](https://github.com/denisbertini/sdf2opmd) |
| `docs/validation, hpc` | the LRZ Orion conversion campaign (`REPORT.md`, job IDs cited there: benchmark legs, gates 1–2, failure post-mortems) |

Keep in sync: converter behavior changes (mapping, CLI, gate output formats)
must land in BOTH the repository docs and these pages; `mkdocs build
--strict` gates every push (dead links and broken nav fail CI).

## Local preview

```sh
python3 -m venv .venv && . .venv/bin/activate
pip install mkdocs-material
mkdocs serve        # http://127.0.0.1:8000
```

## License

Documentation text: GPL-3.0-only (see LICENSE). Copyright (c) 2026 Denis Bertini.
