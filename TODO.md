# TODO

Open work on the template (not rendered: copier renders `template/` only).

- **mypy: exclude every `_csw`, not only the root one** (2026-12-09). `template/pyproject.toml.jinja` has
  `exclude = "^_csw/"`, which matches `<repo>/_csw` only. A workspace deeper in the repository is type-checked
  with everything checked out in it: csorchestrator's smoke workspace `tests/smoke/_csw` holds a checkout of csCMake,
  whose Python failed the mypy hook (csorchestrator works around it with a project override, `module =
  "tests.smoke._csw.*"`, `ignore_errors = true`). Fix: `exclude = "(^|/)_csw/"` (pytest's `norecursedirs = ["_csw"]`
  already matches at any depth; ruff follows `.gitignore`). It concerns the projects using csorchestrator (their
  `_csw` and any nested one) and csorchestrator itself; then drop csorchestrator's override after `copier update`.
