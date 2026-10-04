> **Status:** draft  
> **Audience:** KeePassDX maintainers now; users later  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#14](https://github.com/cprima-forks/KeePassDX/issues/14)

# Defects

The register of known defects of the `tel:` link feature. One defect per requirement that a covered case fails. Several failing cases under one requirement are evidence for the same defect; a defect is split only if two independent causes are found. A requirement that is `not covered` is not a defect.

Each defect stays in this register until it is fixed. A defect is never deleted; a fixed one names the run that showed the fix. The defect IDs are written into [traceability.csv](traceability) by `cprima-fork/test-fixtures/tel/make_traceability.py`, which reads the table below.

**Types:** `product` (the app does not meet a requirement), `platform` (the requirement cannot be met on some Android version or component because of what Android does; it names the versions and is never counted as a pass), `testware`, `environment`, `documentation`. Only `product` defects count against the exit criteria of the product. See [Test-Strategy](../Test-Strategy). **Status:** `open`, `accepted`, `fixed`, `withdrawn`. `accepted` needs the owner's decision and its date next to it; none is recorded yet. On 2026-10-03 the owner said that known defects are accepted for now and that a recorded defect is worth more than a loosened check; this is not a decision per defect, so all defects are `open`. **Severity** is not set: the strategy does not define a scale yet.

D-017 was first seen with LinkLab on an emulator and is confirmed by [run 2026-10-03-04](runs/2026-10-03-04), where the code-level cases ran on Android 9 (E-007). D-001 to D-016: first seen in [run 2026-10-03-02](runs/2026-10-03-02), the first run of the case files; unchanged in [run 2026-10-03-03](runs/2026-10-03-03). Both runs failed the same cases in E-003 and E-004. For each case, the expected and the actual links are in the table of run 2026-10-03-02.

| ID | Type | Requirement | Status | The defect | Failing cases (E-003 and E-004) |
|---|---|---|---|---|---|
| D-001 | product | R-016 | open | a full stop directly after the last digit is part of the link | C-BD-001 |
| D-002 | product | R-018 | open | a closing round bracket directly after the last digit is part of the link | C-BD-003, C-BD-004 |
| D-003 | product | R-029 | open | a digit or an underscore directly before `tel:` does not prevent the link | C-PC-018, C-PC-019 |
| D-004 | product | R-032 | open | the `;ext=` parameter is not part of the link | C-PA-001, C-PA-004 |
| D-005 | product | R-033 | open | the `;isub=` parameter is not part of the link | C-PA-002 |
| D-006 | product | R-034 | open | a value with both `;ext=` and `;isub=` is linked up to the first parameter, not left unlinked | C-PA-003 |
| D-007 | product | R-035 | open | the link of a `tel:` URI does not cover all its parameters | C-PA-004, C-PA-005 |
| D-008 | product | R-036 | open | a local number with a `phone-context` is not linked with its context; for a domain context, the domain is linked as a web address | C-PA-005, C-PA-006, C-PA-007, C-PA-008 |
| D-009 | product | R-037 | open | a number without `+` and without `phone-context` is not linked | C-PA-009 |
| D-010 | product | R-038 | open | a short number without `+` (`112`, `911`, `4711`) is not linked | C-PA-010, C-PA-011, C-PA-012 |
| D-011 | product | R-055 | withdrawn | a number with spaces between digit groups is linked only up to the first space | C-NG-023, C-NG-024, C-NG-025 |
| D-012 | product | R-056 | withdrawn | a number with `(0)` or brackets and spaces is linked only up to the first space | C-NG-025, C-NG-026 |
| D-013 | product | R-057 | withdrawn | a number with slashes is linked only up to the first slash, or not at all without `+` | C-NG-027, C-NG-028 |
| D-014 | product | R-058 | withdrawn | a number written with Arabic-Indic digits is not linked | C-NG-029 |
| D-015 | product | R-059 | withdrawn | a no-break space between digit groups ends the link | C-CC-006 |
| D-016 | product | R-060 | withdrawn | a tab between digit groups ends the link | C-CC-007 |
| D-017 | product | R-043 | open | on Android 9 (API 28) a `tel:` value followed by U+202E is linked (`+4930123`); on Android 13 (API 33) and in the JVM tests (sdk 34) it is not. Cause found on 2026-10-03: `SpikeLinkify.kt` has no rule for the character. Android's own function that finds links refuses to link text containing U+202E from Android 10 (API 29) on, and links it on Android 9 and older; the other invisible characters tried (U+200E, U+200B, U+202A) are linked on every version | C-CC-001 in E-007 ([run 2026-10-03-04](runs/2026-10-03-04)); also seen with LinkLab on E-005 |
| D-018 | product | R-063 | open | a global number with a `phone-context` that is not valid is linked up to the context, so the dialer receives `+(0)3023125567`, a number with no country code | C-PA-013 (E-003, E-007; not yet run on the phone) |
| D-019 | product | R-065 | open | a number followed by a comma and digits is linked as the number alone, so the digits after the comma, possibly an extension, are lost | C-BD-014 (E-003, E-007; not yet run on the phone) |

## Withdrawn

D-011 to D-016 (R-055 to R-060: digit groups with spaces, brackets and `(0)` with spaces, slashes, Arabic-Indic digits, a no-break space and a tab between digit groups) are withdrawn on 2026-10-03. The owner excluded these: they violate RFC 3966 section 5.1.1 for a `tel:` value (no spaces), and the requirements have `scope: out`. A requirement that is out of scope cannot be unmet, so it has no defect.

The cases behind them are **kept and still run**. They fail on purpose: a failing case of an out-of-scope requirement is evidence of the boundary (this is what the feature deliberately does not do), and it stays visible in [traceability.csv](traceability) with `scope = out` and no defect ID.

## Known, not yet in the register

These defects were observed in the device run [2026-10-03-01](../Test-Evidence-2026-10-03-01-Full-Run-Flags) and belong to `device` cases that are not executed yet, so they have no covered failing case and no ID: the trailing dot reaches the dialer (case C-IA-019, with D-001), the prefix `tel:` reaches the dialer after U+202A (case C-IA-020), and a long-press on a very short number offers no *Call* (case C-IA-003). They get IDs when a covered case fails.

## Related

[Traceability](traceability), [Test environments](environments), [Test-Strategy](../Test-Strategy).
