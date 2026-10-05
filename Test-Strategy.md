> **Status:** draft  
> **Audience:** KeePassDX maintainers now; users later  
> **Last verified:** 2026-10-05 (the section on the Markdown spike); the rest 2026-10-03  
> **Issues:** fork [#2](https://github.com/cprima-forks/KeePassDX/issues/2), fork [#10](https://github.com/cprima-forks/KeePassDX/issues/10), fork [#13](https://github.com/cprima-forks/KeePassDX/issues/13), fork [#14](https://github.com/cprima-forks/KeePassDX/issues/14), fork [#15](https://github.com/cprima-forks/KeePassDX/issues/15)

How the fork tests the `tel:` link feature: what is tested against, on which levels, in which environments, with which evidence, and when a result counts. This page holds the rules that stay the same from one iteration to the next. The plan of one iteration, the cases, the fixtures and the runs are on their own pages (see Related). The target structure of the test documentation is defined in fork issue #14.

## Scope

| In scope | Out of scope for now |
|---|---|
| a `tel:` number in the URL field of an entry: the link, the tap, the long-press, copy, reopen, edit | other fields, other schemes (`sms:`, `callto:`, `sip:`), numbers without `tel:` |
| the notation of [RFC 3966](Research-RFC-3966), including local numbers and the parameters `ext`, `isub` and `phone-context` ([Vision](Vision)) | the notation of [ITU-T E.123](Research-E123): it stays the direction, and its flag stays closed until the fork has shown that it can test, implement and communicate a notation (decision of 2026-10-03) |
| what the app hands to Android | what a dialer does with it; this is observed and recorded, not required |

## Test basis

The tests are written against [Expected behaviour](Expected-Behaviour-Tel-Links). Every requirement there has an explicit basis of one of two kinds:

| Basis | Meaning |
|---|---|
| standard | a clause of a standard, such as RFC 3966 |
| owner decision | a decision of the owner, with its date. If it departs from a standard, it names the clause it departs from. |

A test never decides what is right; it reports how far an implementation meets a requirement.

- Test results never create, change or remove a requirement. A disagreement is recorded as a defect.
- A requirement outside the scope is kept and marked `scope: out`. It is not dropped.
- The case file and the fixture record decisions that were taken before the requirements were written down. Where they differ from the requirements, the requirements win and the difference is a finding.

### The four dispositions of a requirement

Every requirement is, at any time, in one of four states. The state is visible in [the traceability](test-management/traceability-matrix) and never changes the requirement.

| Disposition | What it means | What its cases show |
|---|---|---|
| **met** | the implementation meets it | pass |
| **in scope, not met yet** | it is wanted and the implementation does not do it | fail, with an open or accepted `product` defect |
| **out of scope** | the owner excluded it, usually because a standard forbids it | fail on purpose, as evidence of the boundary; no defect |
| **limited by the platform** | the implementation cannot meet it on some Android version or device because of what Android does | fail on those environments, with a `platform` defect |

Not every requirement can be implemented, and not every one that is in scope can pass in every environment. That is a result of the tests, not a reason to drop a requirement or a case.

## Authoritative files

Where the truth lives. If a page, a table or a generated file disagrees with an authoritative file, the authoritative file is right and the other one is wrong. Paths of the source repository are relative to the repository root of the fork ([cprima-forks/KeePassDX](https://github.com/cprima-forks/KeePassDX), branch `feature/1852-tel-scheme`).

| What | Authoritative file | Where |
|---|---|---|
| **Requirements** | `requirements.csv`: one row per requirement with its ID, basis, scope and status | wiki: [test-management/requirements.csv](test-management/requirements.csv) |
| **Test values** | `tel-values.json`: one exact input per value ID | repository: [cprima-fork/app/sharedTest/resources/tel-values.json](https://github.com/cprima-forks/KeePassDX/blob/feature/1852-tel-scheme/cprima-fork/app/sharedTest/resources/tel-values.json) |
| **Test cases and expected results** | `tel-cases/*.json`: eight files by topic, one case per line | repository: [cprima-fork/app/sharedTest/resources/tel-cases/](https://github.com/cprima-forks/KeePassDX/tree/feature/1852-tel-scheme/cprima-fork/app/sharedTest/resources/tel-cases) |
| **Environments** | `environments.md` | wiki: [test-management/environments](test-management/environments) |
| **Defects** | `defects.md`: the register | wiki: [test-management/defects](test-management/defects) |
| **Words of a device case** (steps and expected keys) | `device-vocabulary.md` | wiki: [test-management/device-vocabulary](test-management/device-vocabulary) |

**Not authoritative, and why:**

| File | Status |
|---|---|
| [Expected behaviour](Expected-Behaviour-Tel-Links) | the prose page the requirements were first written from. The rows of `requirements.csv` name it as their source. **Nothing checks that the two agree**; where they differ, `requirements.csv` is the reference and the difference is a finding. |
| `tel-link-cases.json` (repository, same folder as the values) | the older case file, grouped by outcome. **Still read** by the fixture scripts (`fixture-spec.json` refers to it with `valueFrom`), so the device-level data still depends on it. It is not read by any code test or by LinkLab. |
| `fixture-spec.json` | written by hand; names the fixture entries and refers to the old case file. `fixture-spec.generated.json` is generated from the new cases. |
| [traceability.csv](test-management/traceability.csv), [traceability-matrix](test-management/traceability-matrix), the `*.results.csv` files of the runs | **generated** by `make_traceability.py` from the results of a run. They are never edited by hand and are never a source. |
| run pages, [Research-Android-Linkify](Research-Android-Linkify), [Research-Upstream-Fit](Research-Upstream-Fit) | records and findings, not sources of requirements or cases |

## Principles

1. **Explicit basis.** Every requirement names its basis, a standard clause or an owner decision. Behaviour seen on a device informs the results, not the requirements.
2. **Coverage per environment.** A result is reported per environment (below). An environment is defined by the Android platform; a device is only evidence of it and is never the basis of a requirement.
3. **Nothing is dropped.** Every requirement keeps its row, even when no test exists yet. A missing test is shown as not covered. A failing case is kept, never removed to make a run green.
4. **Defects stay visible.** A defect is recorded with its evidence and left in the results until it is fixed. A recorded defect is worth more than a success that was reached by loosening a check. A defect is logged when the evidence shows it; whether its cause is known does not matter.
5. **Small steps.** One iteration changes one thing, and the results before and after are compared.
6. **Evidence is dated and bound** to a build, an environment, a data set (ID, version and SHA-256) and a run.
7. **Result and coverage are kept apart.** A result says whether expected and actual behaviour correspond. A coverage state says whether an execution took place.
8. **A failing case is always accounted for.** It names a defect, or it belongs to an out-of-scope requirement. A failure with neither is an unexplained failure and stops the run from counting.

## Vocabulary

| Term | Meaning |
|---|---|
| pass | the actual behaviour corresponds to the expected result |
| fail | it does not correspond |
| error | the case yielded no valid verdict because the test, the fixture, the environment, the automation or the observation failed. An error creates no product defect on its own. |
| covered | the case was executed in the environment, with a result |
| not covered | no case exists, or it was not executed in the environment |
| not applicable | the requirement cannot apply in the environment; the reason is written down |
| `current` | a field of a case: `matches`, `differs` or `unknown`. **Migration metadata, never a verdict.** It says which task runs the case. A result never reads it. |
| `differs_on_sdk` | an optional field of a case that lists the API levels on which the case is known to differ although `current` says `matches` |
| normal task | the cases not known to differ in this environment. It must be green. |
| known-difference task | the cases known to differ in this environment, run with `-PknownDefects`. They are expected to fail and are never skipped or rewritten. |
| boundary evidence | a failing case of an out-of-scope requirement |

"Not covered" is a coverage state, never a result.

## The evidence ladder

The same requirement can be checked in four places. They are not interchangeable, and each answers a different question.

| Layer | What it is | Answers | Authority |
|---|---|---|---|
| 0. Requirements | [Expected behaviour](Expected-Behaviour-Tel-Links), [requirements.csv](test-management/requirements.csv) | what is wanted and on what basis | the reference everything else is measured against |
| 1. Local tests | the `code` cases on the desktop JVM (Robolectric) and as instrumented tests on a phone | does our code meet the requirement, quickly and repeatably, on a given Android version | authoritative for **our code**. A simulated Android is a stand-in for the platform. |
| 2. LinkLab | [LinkLab](LinkLab): a debug screen that records what Android returns for a value on a real device or emulator, with no verdict | what the platform does on this version: linkify, text classifier, apps that answer a link | near-authoritative for **the platform**. It observes the real thing but does not compare with the requirement. |
| 3. Fixture on a device | a generated `.kdbx` opened in the real app on a phone, driven by `phonectl` | what the user sees and what happens end to end: link, selection, toolbar, dialer | authoritative for **the product as shipped** |

**Precedence.**

- About what **our code** produces, layer 1 decides. A different result in layer 2 or 3 is a finding to be explained, not an overruling.
- About what the **platform** does, layer 2 decides over layer 1, because layer 1 simulates the platform. If they disagree, the simulation is the suspect.
- About what the **user experiences**, layer 3 decides over the others.
- Two layers that agree strengthen a result. D-017 is an example: the same case fails in the Robolectric run at API 28 and in LinkLab on an emulator at API 28.

**Promotion path.** A requirement is first checked locally (layer 1), then observed on real platforms (layer 2), then confirmed end to end (layer 3). The highest layer reached is a fact about each requirement. Today 52 of the 62 requirements have layer 1; the other 10 (R-014, R-015, R-023, R-046 to R-052) have only `device` or `manual` cases and no result at any layer. Layer 2 covers the 115 code cases on two Android versions; layer 3 has the 50 fixture entries from before the case format and no case-based result yet.

**What a pull request carries.** The evidence for upstream is the requirements page, the traceability by environment, the run pages and the LinkLab figures. It is shown at the layer it was reached, and a statement says what was **not** reached.

## Quality characteristics

The nine characteristics of ISO/IEC 25010:2023, and what the tests do about each. No characteristic is required to be tested for a feature of this size; each one is classified.

| Characteristic | Addressed by | State |
|---|---|---|
| Functional suitability (correctness, completeness) | `code` cases; `device` run; the requirement list against the cases | correctness tested on three Android versions; completeness tested in part |
| Performance efficiency | a time limit on generated inputs in the case checks | partly: only a slow pattern is caught |
| Compatibility, interoperability | LinkLab on two Android versions; the device run with the receiving app | partly: two versions observed, one receiving app |
| Interaction capability | the device run shows what a tap and a long-press do | partly: learnability and accessibility are not tested |
| Reliability | the fuzz test; the check that linkifying again changes nothing | partly: input handling only |
| Security | no link in other fields, none in a protected field; no serial numbers or personal data in published evidence | partly: the field rules are tested, the privacy rules are applied by hand |
| Maintainability | the feature flags as a test dimension (345 flag combinations); a guard run that compares results before and after a change | partly |
| Flexibility (adaptability, installability) | the code cases on API 28, 33 and 34; LinkLab on 28 and 33 | partly: API 24 and the older `LinkifyCompat` branch are not run |
| Safety | – | not covered: no analysis of a wrongly handed-over number, including emergency numbers |

## Test levels

| Level | What it tests | Runs on | Input | Can show |
|---|---|---|---|---|
| code | text in, links out | the `code` environments below: the desktop JVM with a simulated Android (API 34 and 28), and a phone as an instrumented test | `tel-values.json`, `tel-cases/*.json`, random strings, flag configurations | which characters are a link, which target; on the phone, the phone's own regular expression engine |
| device | what a person does: tap, long-press, copy, reopen, edit | a phone, driven by `phonectl` ([Test-Device-Automation](Test-Device-Automation)) | the [fixture](Test-Fixture-Tel-Kdbx) and its scenarios, written in the [device vocabulary](test-management/device-vocabulary) | the selection, the toolbar, the app chooser, what reaches the dialer |
| manual | what the device run cannot decide | a phone, by a person | the fixture | anything a person can see |

**LinkLab is not a fourth level.** It records observations with no expected result, so it produces no pass and no fail. It is an evidence source next to the levels: its records feed the platform comparison in [Research-Android-Linkify](Research-Android-Linkify) and explain results of the levels.

What the levels cannot show is part of the strategy: the `code` level has no tap, no long-press and no dialer. Every requirement about those rests on the `device` or `manual` level, so it rests on the environments that were run.

A case belongs to one level. A `code` case runs in every `code` environment and its result is recorded per environment; it is not written twice. Two cases for the same requirement exist only when their observations differ, such as a `code` case for the link and a `device` case for the tap.

**What the verdict of a `device` case rests on.** The question is what leaves KeePassDX, not what a dialer shows. The URI that a tap or the *Call* action hands to Android (`tap.uri`, `call.uri`) is read from a sink, a receiving app that logs the exact URI. What a real dialer shows is compatibility evidence, recorded per dialer, and never part of the expected result.

## Test types

| Type | Question | Where |
|---|---|---|
| Requirement-based | does the behaviour meet the requirement? | `code` and `device` levels |
| Regression | did a change alter any result? | a run is compared case by case with a named earlier run |
| Configuration | does each feature flag do what it says, and nothing else? | flag tests on the `code` level |
| Robustness | does any input hang or fail? | fuzz test on the `code` level |
| Negative control | does the test fail when the old behaviour is put back? | per iteration, temporary, logged |
| Platform comparison | does the platform return the same on another Android version? | LinkLab, the same schema on every environment |

## Environments

Results and coverage are reported per environment: the platform, the Android version (API level), the receiving app and, where it matters, the test runtime. A device is evidence of an environment and never the basis of a requirement. The app build is a fact of each run, not part of the environment. The definition, the rules for IDs, the environments E-001 to E-007 with their coverage state and the known coverage gaps are in [Test environments](test-management/environments).

The app supports API levels 19 to 36 (`minSdk` 19, `targetSdk` 36 in `app/build.gradle`). The `code` level has run on API 34 (simulated), 28 (simulated) and 33 (a phone). LinkLab has observed API 28 (emulator) and 33 (phone). API 24 has an emulator and no run.

## How a result is produced

- **Builds and tests go through the fork's recipes** (`just gradle …`, `just cprima …`), never a bare `./gradlew`. They pin the JDK, the SDK, the Gradle home and the temporary folder; a second configuration produces a second build that locks the first one's files.
- **The normal task** (`:app:testLibreDebugUnitTest`) and **the known-difference task** (`-PknownDefects`) are separate runs. The per-case results of both go into one run page and into the traceability.
- **The traceability is generated** from those results (`make_traceability.py`) as a list ([traceability.csv](test-management/traceability.csv)) and as a matrix of requirements against environments ([traceability-matrix](test-management/traceability-matrix)). It is not edited by hand.
- **Run pages** are in [test-management/runs](test-management/runs/2026-10-03-04) and state the build, the environment, the data and what was not covered.

## Sequence of an iteration

1. Outline in the implementation issue, then approval by the owner.
2. Code and tests. After the first green run, a **negative control**: put the old behaviour back temporarily and check that the named cases fail.
3. Show the diff before anything is built for the phone.
4. Build the app and the test APK; install both.
5. Run the normal task and the known-difference task on every `code` environment; run LinkLab; then the device run with the fixture.
6. Generate the traceability and write the run page; comment on the issue; tick only the boxes that the evidence proves.
7. Commit and push only when the owner asks.

## Commands

Run from the repository root of the fork. Everything that builds goes through `just`, which pins the JDK, the SDK and the temporary folder from `cprima-fork/tools/.env`.

| What | Command |
|---|---|
| build and install the debug app with LinkLab | `just cprima install` |
| normal task on the desktop JVM (API 34 and API 28) | `just gradle :app:testLibreDebugUnitTest` |
| known-difference task | `just gradle :app:testLibreDebugUnitTest -PknownDefects` |
| instrumented cases on the phone, normal | `adb shell am instrument -w -r -e notClass com.kunzisoft.keepass.view.RequirementCasesKnownDefectsInstrumentedTest com.kunzisoft.keepass.tests/androidx.test.runner.AndroidJUnitRunner` |
| instrumented cases on the phone, known differences | the same with `-e class …RequirementCasesKnownDefectsInstrumentedTest` |
| instrumented tests on one named device | `just cprima connected-on <serial>` (add `-PknownDefects` for the known differences) |
| show one case in LinkLab | `just cprima lab-case C-NG-001` |
| LinkLab batch of all code cases, saved to a folder | `just cprima lab-batch` (the device of the build environment) or `just cprima lab-batch-on <serial> <folder> <environment ID>` |
| screenshots of the lab cases, each with its sidecar files | `uv run python cprima-fork/test-fixtures/tel/lab_run.py --all` |
| traceability, list and matrix, from the results of a run | `uv run python cprima-fork/test-fixtures/tel/make_traceability.py --run <ID> --jvm-normal … --jvm-defects … --phone-normal … --phone-defects …` |
| fixture generator | `just fixture dry`, `just fixture populate`, `just fixture check` |
| strip a screenshot's metadata | `just fork strip-png <in> <out>` |

How the build environment is set up: [Build-Environment](Build-Environment).

## Entry and exit criteria of an iteration

Entry:

- a design issue with the decisions, and an implementation issue with an outline
- the outline approved by the owner before any code is written

Exit:

- the **normal task is green in every `code` environment** that the iteration requires
- **every failing case is accounted for**: it belongs to a defect (`product`, `platform`) that is open or accepted, or to a requirement that is out of scope or withdrawn. A failure without either, and any `error`, stops the iteration.
- every requirement in the iteration has a coverage state and, where covered, a result per environment
- a guard run shows no difference from the baseline, except the differences the iteration was meant to make
- no open product defect of a higher severity than the plan for the iteration allows; accepted defects are allowed up to the severity that the plan names
- the full diff has been shown to the owner
- new findings are recorded and tracked in the issue of the next iteration, not fixed inside the closed one

A failing case of an out-of-scope requirement may be run and kept as boundary evidence. It is not a defect and does not block an iteration.

## Test data

- **Values and cases.** The executable test data is in the source repository, because the tests read it at build time: `tel-values.json` (one exact input per value ID, with the code points of invisible characters) and `tel-cases/<topic>.json` (one file per topic of the requirements, never per outcome or scope). A case names its requirements, its level and a value ID. No `tel:` number is written in test code. This wiki shows them in generated pages and does not keep a second copy.
- **`legacy` in a case** names the scenario of the older case file that the case comes from. It is **scenario provenance, not the exact old input**: on 2026-10-03 the inputs of many cases were changed to complete numbers, and then to numbers from ranges that regulators reserve for fiction (Germany: Berlin `030 23125 000` to `999`, mobile `0171 39200 00` to `99`; North America: `555-0100` to `555-0199`), so that a test never dials a real subscriber. The expected results moved with the inputs. The old case file `tel-link-cases.json` keeps the original inputs until the device-run fixture is rebuilt.
- **Data sets.** A data set has a stable ID and an integer version. Each version is immutable and records its SHA-256; a changed data set gets a new version. A data set holds the values and their packaged forms, not the expected results: changing an expected result in a case does not change the data set version. A run records the data set (ID, version, SHA-256) and the git commit of the case files.
- **Changing a case without rebuilding.** LinkLab reads the case files from an override folder (`--es cases-dir`) and records the data hash it used, so a changed case is visible in the evidence.
- **Fixture.** The data set for the device run: a KeePass database made by a generator from a specification. Its SHA-256 is read on the device before and after a run. Entries refer to a value ID; the alignment is checked by a script.
- **Privacy.** Serial numbers and personal data are never published; screenshots are stripped of metadata first. Every screenshot has a raw and a structured sidecar file.

## Defects

A defect is recorded in the [register](test-management/defects), where it is found (the run page), and in the issue that will deal with it. It is listed with its evidence level on [Known-Limitations](Known-Limitations). A defect has a type:

| Type | Meaning |
|---|---|
| product | the app does not meet a requirement |
| platform | the requirement cannot be met in an environment because of what Android or its components do. The app is not at fault, and the app cannot fix it. It stays in the register and the traceability so that the limit is visible. |
| testware | a case, the case file or the automation is wrong |
| environment | the device, the dialer or the setup caused it |
| documentation | a page is wrong or missing |

Only `product` defects count against the exit criteria of the product. A `platform` defect is accounted for, never counted as a pass, and states the Android versions it applies to. A known product defect is not fixed in the iteration that found it unless the owner decides so. An `error` result is looked at first as testware or environment, not as a product defect.

**When the cause is not known**, the defect is still logged, with the type `product` if our code produces the result, and the cause is written as unknown. [D-017](test-management/defects) (a value followed by U+202E is linked on API 28 and not on API 29 or later) was of this kind first. Its cause was found the same day: our code has no rule for the character, and Android's linkify refuses the character from API 29 on. It stays a `product` defect, because the app, not the platform, produces the result.

**Differences of the platform that do not make a requirement fail** (for example what the platform's own phone detector finds) are findings. They go to [Research-Android-Linkify](Research-Android-Linkify) and are not defects.

## Evidence

Every run belongs to an issue and has one page: build (version, commit, APK checksum), environment, data set (ID, version, SHA-256), result per scenario, and what was not covered. The index is [Test-Evidence](Test-Evidence); the runs of the case format are in [test-management/runs](test-management/runs/2026-10-03-04). Link styling is decided by counting link-coloured pixels, not by eye.

## Current state

Counted on 2026-10-03.

- **Requirements:** 65 (see [requirements.csv](test-management/requirements.csv)); 13 in-scope requirements have a failing case (D-001 to D-010, D-017 to D-019), 6 out-of-scope requirements fail on purpose, 36 pass everywhere they are covered, and 10 have no covered case.
- **Cases:** 145: 119 at the `code` level (90 normal and 29 known to differ, plus `C-CC-001` which differs on API 28), 24 `device`, 2 `manual`. The `device` and `manual` cases are not executed as cases yet.
- **Values:** 120 in `tel-values.json`. Four cases (`C-NG-030`, `C-PA-013`, `C-PC-035`, `C-BD-014`) and three proposed requirements (R-063 to R-065) were added on 2026-10-04 from [stored-value-destination.csv](test-management/stored-value-destination.csv); they have run on the desktop JVM only, and the counts of requirements below are those of run 04 plus their results.
- **Code level, [run 2026-10-03-04](test-management/runs/2026-10-03-04):** the normal task is green on API 34 (89), API 28 (88) and API 33 on a phone (89). The known-difference task fails as expected (26, 27 and 26).
- **Platform:** LinkLab observed the 115 code cases on API 33 (phone) and API 28 (emulator). The mask-based linkify is identical on both; the platform phone detector and the text classifier differ ([findings in the issue](https://github.com/cprima-forks/KeePassDX/issues/15#issuecomment-5970379768)).
- **Device level:** the last device run with the fixture, before the case format, was 27 pass, 16 fail, 7 error ([run 2026-10-03-01](Test-Evidence-2026-10-03-01-Full-Run-Flags)), in one environment. It has not been mapped to case IDs, and the sink for the verdict is not built.
- **Defects:** D-001 to D-010 and D-017 to D-019 are open; D-011 to D-016 are withdrawn (out of scope).
- **Not covered:** the `device` and `manual` cases, API 24 and the older `LinkifyCompat` branch, other dialers and device makers, `sms:`, `callto:`, the "Invalid URL" message.

## Second use: Markdown in the notes (spike)

The same four layers were used a second time, for the spike on the Notes field (upstream [#2702](https://github.com/Kunzisoft/KeePassDX/issues/2702), branch `spike/notes-markdown`, requirements in [Requirements-Notes-Markdown](Requirements-Notes-Markdown)). The owner's judgement on 2026-10-05: the unit tests, the tests on a device, the lab and the fixture held up well. This section records how they were set up and what each layer found. It is an account of one spike, not a result for the `tel:` feature.

| Layer | What it was for Markdown | What it found |
|---|---|---|
| 1. Local tests | 65 cases in `cprima-fork/app/sharedTest/resources/markdown-cases` (one case per line), checked by `MarkdownCaseChecks` on the desktop JVM (Robolectric) and as instrumented tests on the phone. The wiring in `TextFieldView` has its own shared checks (`TextFieldViewMarkdownChecks`, 12 checks, plus 3 for Android 4.4). Two cases are known defects (table, footnote) and run in a separate class. | 63 renderer cases and 12 wiring checks pass on the desktop; on the phone 75 of 75 pass, with 1 skipped. It found that a bare web address and the Markdown links fight when upstream's link detection runs again: it removes the existing links (`linkifyingAgainRemovesTheLinksOfTheMarkdown`). |
| 2. MarkdownLab | A debug page in the same debug app. It renders a case by an intent, shows the Markdown with the markers `·` (space) and `↵` (line break), the rendered text and the spans, and writes one record per case. A batch runs all cases without a screen. | It ran on API 19, 24, 28 and 33 and showed what the desktop tests cannot: on API 19 the library fails (61 of 65 cases, `java.util.function` is missing), on 24, 28 and 33 all 65 render identically. This led to the version gate (24). See [Research-Markdown-minSdk](Research-Markdown-minSdk). |
| 3. Fixture on a device | A small database with one fictional entry (`make_markdown_example.py`, `notes-markdown-example.kdbx`), opened in the real app on the FP4; screenshots of the entry in view and in edit mode, one long picture each (`wm size 1080x6000`). | It found what no other layer could: the links did nothing when tapped (no `LinkMovementMethod`; fixed, then tel, mailto and https opened the chooser, Thunderbird and Firefox by hand), and a "Discard changes?" question on an unchanged entry, caused by the expiry time the generator wrote (not by Markdown). |

What carried over from the `tel:` work:

- **One data file, every layer.** The cases are data. The same JSON is read by the desktop test, the instrumented test and the lab, and the checks are in one shared place, so a case means the same thing on every layer.
- **The platform question goes to the lab, not to the simulation.** The rule of the evidence ladder held again: Robolectric cannot show a class that the real Android lacks, so the proof for API 19 is the lab batch on a real emulator, not the Robolectric test on Android 4.4.
- **Known defects stay visible.** The two known-defect cases run in their own class, which is left out by default.
- **Observations, not a verdict, in the lab.** The lab records and shows; the pass and fail stay in layer 1.

What did not hold or was not done:

- The instrumented runner (`AndroidJUnitRunner`) does not start on API 19 (`androidx.tracing.Trace`), and Gradle waited without a message; the lab batch is the way to run the cases there.
- API 20 to 23, 25 to 27 and 29 to 32 were not run.
- The tap on a link was tried by hand on the phone; it is not automated. What selecting and copying text in the rendered note gives is not tested (MX-007).
- The screenshots of the real app need its screenshot setting switched on.
- The size limits of the renderer are placeholders until MX-010 measures them.

## Related

[Expected behaviour](Expected-Behaviour-Tel-Links), [Test environments](test-management/environments), [Traceability by environment](test-management/traceability-matrix), [Defects](test-management/defects), [LinkLab](LinkLab), [Upstream fit](Research-Upstream-Fit), [Test-Device-Automation](Test-Device-Automation), [Test-Fixture-Tel-Kdbx](Test-Fixture-Tel-Kdbx), [Test-Evidence](Test-Evidence), [Research-Android-Linkify](Research-Android-Linkify), [Glossary](Glossary).
