> **Status:** draft  
> **Audience:** upstream  
> **Last verified:** 2026-10-02  
> **Issues:** fork [#2](https://github.com/cprima-forks/KeePassDX/issues/2), fork [#9](https://github.com/cprima-forks/KeePassDX/issues/9), fork [#10](https://github.com/cprima-forks/KeePassDX/issues/10)

How the fork tests the `tel:` link feature: which levels exist, what each can and cannot show, when an iteration may be called done, and how results are recorded. It describes what has been done and measured so far, and says where something is only planned.

## Test levels

| Level | What it tests | Where it runs | Needs | Result so far |
|---|---|---|---|---|
| 1. Cases on the desktop | processing by code: an input text gives the expected links | desktop JVM, Robolectric 4.11.1, Android 34, JUnit 4.13.2 | nothing | 35 of 35 pass, about 2 minutes with the compile, 37 s on a rerun |
| 2. Cases on the phone | the same cases, with the phone's own regular expression engine | the phone, as an instrumented test | the phone, connected and unlocked | `OK (35 tests)`, 1.4 s |
| 3. Manual UI checks | what a person does: tap, long-press, reopen an entry, *Call* in the selection toolbar | the phone, with the [fixture](Test-Fixture-Tel-Kdbx) | a person, screenshots | [runs 03 to 06](Test-Evidence) |

What each level cannot show:

- Level 1 uses the desktop's regex engine, not the phone's. That is why level 2 exists.
- Neither automated level can show a **long-press selection**, the tap leading to Android's "Open with" sheet, or what the dialer receives. Those are level 3, and nothing automates them yet.

## Two layers of test data

| Layer | Artefact | About |
|---|---|---|
| code | the case file `tel-link-cases.json`: cases that must work (with the complete list of expected links) and cases that must fail, each with a note naming the decision or RFC section | text in, links out; no `tel:` number in test code |
| UI | the [fixture](Test-Fixture-Tel-Kdbx) and its UI scenarios | what a person does with an entry |

The two are aligned by reference and by an automated check, not by generating one from the other. A fixture entry can take its value from a case, or hold a UI-only value; a case can hold an input that makes no sense as an entry. **Decided on 2026-10-02, not built yet:** it is tracked in [fork #10](https://github.com/cprima-forks/KeePassDX/issues/10).

## Criteria of an iteration

Entry:

- a design issue with the decisions made, and an implementation issue with an outline
- the outline approved by the owner before any code is written

Exit (the "done when" of the implementation issue):

- the unit tests pass on both automated levels
- every device check of the issue is ticked on **one recorded run**, with the build and the fixture checksum noted
- findings that come up are written down in the issue of the next iteration, not fixed inside the closed one

## Sequence used per iteration

1. Outline in the implementation issue, then approval.
2. Code and tests. After the first green run, a **negative control**: put the old behaviour back temporarily and check that the named cases fail (iteration 2: exactly the 21 "must work" cases failed with the old pattern, the 14 "must fail" cases still passed).
3. Show the diff before anything is built for the phone.
4. Build the app and the test APK (about 1 minute incremental; the first build took 13 min 29 s).
5. Install both, run the cases on the phone, then the manual checks with the fixture.
6. Record the run (below), comment on the issue, tick only the boxes that the evidence proves.
7. Commit and push only when the owner asks.

## Evidence

- Every screenshot belongs to **one run**, and every run belongs to an issue. A run page records the build (version, commit, APK checksum), the device (no serial), the fixture version (SHA-256), the result per check with its evidence, and what was **not** covered. The index is [Test-Evidence](Test-Evidence).
- Run ids are `<date>-<number>`. The page of a run is linked from the index, not from the sidebar.
- Screenshots lose their metadata (capture time, embedded UUID, firmware build string) before they are published, and are listed with capture time and pixel hash. Link styling is decided by counting link-coloured pixels, not by eye; optical character recognition cannot see styling and misread a text cursor as a digit.
- The fixture checksum is read on the device before a run and, if possible, after it. A tester's edit that changes the file is recorded as such, and the file is reset (the edited copy is kept aside, the pristine file is copied back, its checksum is verified). This happened once, on 2026-10-02 at 12:29.

## Findings and defects

A finding is recorded where it was found (the run page), and tracked in the issue of the iteration that will deal with it. Example: the long-press selecting the whole `tel:+…` was found in the first iteration, recorded in the addendum of [run 04](Test-Evidence-2026-10-02-04-Clean-Fixture), compared with the unchanged app in [run 05](Test-Evidence-2026-10-02-05-Baseline-4-5-4-Long-Press), tracked in [fork #8](https://github.com/cprima-forks/KeePassDX/issues/8), and fixed in the next iteration ([run 06](Test-Evidence-2026-10-02-06-Number-Only-Link)).

## Commands

| What | Command |
|---|---|
| unit cases | `just gradle :app:testFreeDebugUnitTest --tests '*SpikeLinkifyCases*'` |
| build the app and the test APK | `just gradle :app:assembleFreeDebug :app:assembleFreeDebugAndroidTest` |
| install | `adb install -r --user 0` for the app, `adb install -r -t --user 0` for the test APK |
| cases on the phone | `adb shell am instrument -w -r -e class com.kunzisoft.keepass.view.SpikeLinkifyCasesInstrumentedTest com.kunzisoft.keepass.tests/androidx.test.runner.AndroidJUnitRunner` |
| fixture checksum on the phone | `adb shell sha256sum <path>` |
| strip a screenshot's metadata | `just fork strip-png <in> <out>` |
| fixture generator | `just fixture dry`, `just fixture populate`, `just fixture check` |

How the build environment is set up: [Build-Environment](Build-Environment). The pixel counting and the text recognition used for the evidence were ad hoc scripts, not part of the repository.

## Not covered, or only planned

- one device only (Fairphone FP4, Android 13); other devices, dialer apps and Android versions are untested
- no automated UI test: the long-press, the tap and *Call* stay manual
- not built yet: the UI scenarios as test cases ([Test-Cases-Tel-Link](Test-Cases-Tel-Link)), the fixture spec with its alignment check, fixture version 2 ([fork #10](https://github.com/cprima-forks/KeePassDX/issues/10)); recipes for the unit and phone runs in the `justfile` (the commands above are typed by hand)
- no continuous integration; the phone run needs the phone attached
- the first iteration's tests were hand-written, the second iteration's are data-driven; the first iteration has no phone-side run of its cases

## Related

[Test-Environments](Test-Environments), [Test-Traceability](Test-Traceability), [Test-Fixtures](Test-Fixtures), [Test-Cases](Test-Cases), [Test-Evidence](Test-Evidence), [Content-Strategy](Content-Strategy).
