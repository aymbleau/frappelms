# MODIFICATIONS

This repository is an unaltered-history import of Frappe Learning (frappe/lms) (GNU AGPL v3) carrying a small number of changes
made for a private Frappe Cloud bench ("Wellness Studio OS"). This file is the visible notice
of modification required by AGPL v3 section 5(a). The licence of the whole work is unchanged (see `license.txt`).

Branch: `main-frappe-cloud`. Base: upstream commit `1efa6b52d` (2.69.0).
Our changes are listed below with their dates; `git diff 1efa6b52d..main-frappe-cloud` shows them exactly.
No synchronisation with the upstream repository has been made since the base commit.

| Date | Commit | File | Change |
|---|---|---|---|
| 2026-12-01 | e8d9f2c98 | pyproject.toml | `payments` constraint widened to `<4.0.0` in `[tool.bench.frappe-dependencies]` to accept Dokos Payments 3.x |

The version deployed for Wellness Studio OS is identified by the Git tag `wso-ref-2026-12-02`.
