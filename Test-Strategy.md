> **Status:** draft  
> **Audience:** KeePassDX maintainers now; users later  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#2](https://github.com/cprima-forks/KeePassDX/issues/2), fork [#10](https://github.com/cprima-forks/KeePassDX/issues/10), fork [#13](https://github.com/cprima-forks/KeePassDX/issues/13), fork [#14](https://github.com/cprima-forks/KeePassDX/issues/14)

How the fork tests the `tel:` link feature: what is tested against, on which levels, in which environments, and when a result counts. This page holds the rules that stay the same from one iteration to the next. The plan of one iteration, the cases, the fixtures and the runs are on their own pages (see Related). The target structure of the test documentation is defined in fork issue #14.

## Scope

| In scope | Out of scope for now |
|---|---|
| a `tel:` number in the URL field of an entry: the link, the tap, the long-press, copy, reopen, edit | other fields, other schemes (`sms:`, `callto:`, `sip:`), numbers without `tel:` |
| the notation of [RFC 3966](Research-RFC-3966) | the notation of [ITU-T E.123](Research-E123): it stays the direction, and its flag stays closed until the fork has shown that it can test, implement and communicate a notation (decision of 2026-10-03) |
| what the app hands to Android | what a dialer does with it; this is observed and recorded, not required |

## Test basis

The tests are written against [Expected behaviour](Expected-Behaviour-Tel-Links). Every requirement there has an explicit basis of one of two kinds:

| Basis | Meaning |
|---|---|
| standard | a clause of a standard, such as RFC 3966 |
| owner decision | a decision of the owner, with its date. If it departs from a standard, it names the clause it departs from. |

A test never decides what is right; it reports how far an implementation meets a requirement.

- Test results never create, change or remove a requirement. A disagreement is recorded as a defect.
- A requirement outside RFC 3966 is kept on the page and marked out of scope. It is not dropped.
- The case file and the fixture record decisions that were taken before the requirements were written down. Where they differ from the requirements, the requirements win and the difference is a finding (see Current state).

## Principles

1. **Explicit basis.** Every requirement names its basis, a standard clause or an owner decision. Behaviour seen on a device informs the results, not the requirements.
2. **Coverage per environment.** A result is reported per environment (below). An environment is defined by the Android platform; a device is only evidence of it and is never the basis of a requirement.
3. **Nothing is dropped.** Every requirement keeps its row, even when no test exists yet. A missing test is shown as not covered.
4. **Defects stay visible.** A defect is recorded with its evidence and left in the results until it is fixed. A recorded defect is worth more than a success that was reached by loosening a check.
5. **Small steps.** One iteration changes one thing, and the results before and after are compared.
6. **Evidence is dated and bound** to a build, an environment, a data set (ID, version and SHA-256) and a run.
7. **Result and coverage are kept apart.** A result says whether expected and actual behaviour correspond. A coverage state says whether an execution took place.

## Vocabulary

| Term | Meaning |
|---|---|
| pass | the actual behaviour corresponds to the expected result |
| fail | it does not correspond |
| error | the case yielded no valid verdict because the test, the fixture, the environment, the automation or the observation failed. An error creates no product defect on its own. |
| covered | the case was executed in the environment, with a result |
| not covered | no case exists, or it was not executed in the environment |
| not applicable | the requirement cannot apply in the environment; the reason is written down |

"Not covered" is a coverage state, never a result.

## Quality characteristics

The nine characteristics of ISO/IEC 25010:2023, and what the tests do about each. No characteristic is required to be tested for a feature of this size; each one is classified.

| Characteristic | Addressed by | State |
|---|---|---|
| Functional suitability (correctness, completeness) | `code` cases; `device` run; the requirement list against the cases | correctness tested; completeness tested only in part (see Current state) |
| Performance efficiency | a time limit on generated inputs in the case checks | partly: only a slow pattern is caught |
| Compatibility, interoperability | the device run with the receiving app | partly: one environment |
| Interaction capability | the device run shows what a tap and a long-press do | partly: learnability and accessibility are not tested |
| Reliability | the fuzz test; the check that linkifying again changes nothing | partly: input handling only |
| Security | no link in other fields, none in a protected field; no serial numbers or personal data in published evidence | partly: the field rules are tested, the privacy rules are applied by hand |
| Maintainability | the feature flags; a guard run that compares results before and after a change | partly |
| Flexibility (adaptability, installability) | – | not covered: other Android versions and the older `LinkifyCompat` branch are not run |
| Safety | – | not covered: no analysis of a wrongly handed-over number, including emergency numbers |

## Test levels

| Level | What it tests | Runs on | Input | Can show |
|---|---|---|---|---|
| code | text in, links out | the `code` environments below: the desktop JVM with a simulated Android, and a phone as an instrumented test | `tel-values.json`, `tel-cases/*.json`, random strings, flag configurations | which characters are a link, which target; on the phone, the phone's own regular expression engine |
| device | what a person does: tap, long-press, copy, reopen, edit | a phone, driven by `phonectl` ([Test-Device-Automation](Test-Device-Automation)) | the [fixture](Test-Fixture-Tel-Kdbx) and its scenarios | the selection, the toolbar, the app chooser, what reaches the dialer |
| manual | what the device run cannot decide | a phone, by a person | the fixture | anything a person can see |

What the levels cannot show is part of the strategy: the `code` level has no tap, no long-press and no dialer. Every requirement about those rests on the `device` or `manual` level, so it rests on the environments that were run.

A case belongs to one level. A `code` case runs in every `code` environment and its result is recorded per environment; it is not written twice. Two cases for the same requirement exist only when their observations differ, such as a `code` case for the link and a `device` case for the tap.

## Test types

| Type | Question | Where |
|---|---|---|
| Requirement-based | does the behaviour meet the requirement? | `code` and `device` levels |
| Regression | did a change alter any result? | a run is compared case by case with a named earlier run |
| Configuration | does each feature flag do what it says, and nothing else? | flag tests on the `code` level |
| Robustness | does any input hang or fail? | fuzz test on the `code` level |
| Negative control | does the test fail when the old behaviour is put back? | per iteration, temporary, logged |

## Environments

Results and coverage are reported per environment: the platform, the Android version (API level), the receiving app and, where it matters, the test runtime. A device is evidence of an environment and never the basis of a requirement. The app build is a fact of each run, not part of the environment. The definition, the rules for IDs, the environments E-001 to E-004 with their coverage state and the known coverage gaps are in [Test environments](test-management/environments).

The app supports API levels 19 to 36 (`minSdk` 19, `targetSdk` 36 in `app/build.gradle`). Of these, one Android version on one phone and one simulated version on the desktop have been run so far.

## Entry and exit criteria of an iteration

Entry:

- a design issue with the decisions, and an implementation issue with an outline
- the outline approved by the owner before any code is written

Exit:

- the `code` cases pass in every `code` environment
- every requirement in the iteration has a coverage state and, where covered, a result per environment
- a guard run shows no difference from the baseline, except the differences the iteration was meant to make
- no open product defect of a higher severity than the plan for the iteration allows; accepted defects are allowed up to the severity that the plan names
- the full diff has been shown to the owner
- new findings are recorded and tracked in the issue of the next iteration, not fixed inside the closed one

## Test data

- **Values and cases.** The executable test data is in the source repository, because the tests read it at build time: `tel-values.json` (one exact input per value ID, with the code points of invisible characters) and `tel-cases/<topic>.json` (one file per topic of the requirements, never per outcome or scope). A case names its requirements, its level and a value ID. No `tel:` number is written in test code. This wiki shows them in generated pages and does not keep a second copy.
- **Data sets.** A data set has a stable ID and an integer version. Each version is immutable and records its SHA-256; a changed data set gets a new version. A data set holds the values and their packaged forms, not the expected results: changing an expected result in a case does not change the data set version. A run records the data set (ID, version, SHA-256) and the git commit of the case files.
- **Fixture.** The data set for the device run: a KeePass database made by a generator from a specification. Its SHA-256 is read on the device before and after a run. Entries refer to a value ID; the alignment is checked by a script.
- **Privacy.** Serial numbers and personal data are never published; screenshots are stripped of metadata first.

## Defects

A defect is recorded where it was found (the run page) and in the issue that will deal with it. It is listed with its evidence level on [Known-Limitations](Known-Limitations). A defect has a type:

| Type | Meaning |
|---|---|
| product | the app does not meet a requirement |
| testware | a case, the case file or the automation is wrong |
| environment | the device, the dialer or the setup caused it |
| documentation | a page is wrong or missing |

Only product defects count against the exit criteria of the product. A known product defect is not fixed in the iteration that found it unless the owner decides so. An `error` result is looked at first as testware or environment, not as a product defect.

## Evidence

Every run belongs to an issue and has one page: build (version, commit, APK checksum), environment, data set (ID, version, SHA-256), result per scenario, and what was not covered. The index is [Test-Evidence](Test-Evidence). Link styling is decided by counting link-coloured pixels, not by eye.

## Current state

Counted on 2026-10-03.

- The case file `tel-link-cases.json` holds 94 cases: 31 "works", 45 "fails", 18 "observed". It is grouped by outcome and holds the values inline; the layout described above (value IDs, cases by topic) does not exist yet.
- The fixture holds 50 entries; 13 of them have scenarios beyond showing the entry.
- The last device run: 27 pass, 16 fail, 7 error ([run 2026-10-03-01](Test-Evidence-2026-10-03-01-Full-Run-Flags)), in one environment. The 16 fails and 7 errors are not yet classified by defect type.
- The case file and the fixture still assert some earlier decisions that disagree with the requirements: numbers without `+`, the trailing dot, the closing bracket, `ext`, `isub` and `phone-context`, and a digit or underscore before `tel:`. The mapping is not yet written ([Test-Traceability](Test-Traceability) is a stub).
- Requirements about `sms:`, `callto:`, the "Invalid URL" message, several dialers and no dialer have no test.

## Related

[Expected behaviour](Expected-Behaviour-Tel-Links), [Test-Management](Test-Management), [Test-Device-Automation](Test-Device-Automation), [Test-Fixture-Tel-Kdbx](Test-Fixture-Tel-Kdbx), [Test-Evidence](Test-Evidence), [Research-Android-Linkify](Research-Android-Linkify), [Glossary](Glossary).
