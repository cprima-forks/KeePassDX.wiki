> **Status:** draft  
> **Audience:** KeePassDX maintainers now; users later  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#14](https://github.com/cprima-forks/KeePassDX/issues/14)

# Traceability

[traceability.csv](traceability.csv) shows, for every requirement, the cases that check it and the latest applicable result per environment. It is generated and is not edited by hand. The history is in the run pages.

**Generated:** 2026-10-03, from [run 2026-10-03-04](runs/2026-10-03-04) (per-case results: [2026-10-03-04.results.csv](runs/2026-10-03-04.results.csv)), with `cprima-fork/test-fixtures/tel/make_traceability.py` in the repository.

For the same data as a table of requirements against environments, see [traceability-matrix](traceability-matrix).

## Columns

| Column | Meaning |
|---|---|
| `requirement` | an ID of [requirements.csv](requirements.csv) |
| `scope` | `in` or `out`, from [requirements.csv](requirements.csv) |
| `case` | a case ID; empty for a requirement without a case |
| `level` | `code`, `device` or `manual` |
| `environment` | an ID of [Test environments](environments) |
| `run` | the run the result comes from; empty if the case was not executed |
| `coverage` | `covered`, `not covered` or `not applicable` |
| `result` | `pass` or `fail` when the coverage is `covered`, empty otherwise |
| `defect` | the ID of the defect in [defects.md](defects) for a `fail` of an in-scope requirement; empty otherwise |

## State on 2026-10-03

401 rows for 62 requirements, over the code environments E-003 (desktop JVM, API 34), E-007 (desktop JVM, API 28) and E-004 (phone, API 33).

| | Requirements |
|---|---|
| a covered case, and none fails | 35 |
| a covered case fails, the requirement is in scope (a defect, D-001 to D-010 and D-017) | 11 |
| a covered case fails, the requirement is out of scope (evidence of the boundary, no defect) | 6 |
| no covered case (`device` or `manual` cases only, not executed) | 10 |

The 11 in-scope requirements with a failing case: R-016, R-018, R-029, R-032 to R-038 and R-043. R-043 fails only in E-007 (Android 9): the same case passes in E-003 and E-004, so a requirement can pass in one environment and fail in another (defect D-017). The 6 out-of-scope requirements whose cases fail on purpose: R-055 to R-060. A failing case of an out-of-scope requirement documents what the feature deliberately does not do; it stays visible and is not a defect. The 10 without a covered case: R-014, R-015, R-023, R-046 to R-052. Eight of the 35 requirements that pass at the `code` level, and 4 of the 17 that fail, also have `device` or `manual` cases that are not executed. So "pass" means that no executed case fails, not that the requirement is fully checked.

## Not yet

- **Device and manual cases** are listed under E-001 with the coverage `not covered`. They have no result until `phonectl` reports per case ID.
- **Other environments** (E-002 and every environment that is not defined) have no rows.

## Related

[Test environments](environments), [Test-Strategy](../Test-Strategy), [Expected behaviour](../Expected-Behaviour-Tel-Links).
