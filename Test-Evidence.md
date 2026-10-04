> **Status:** draft  
> **Audience:** upstream  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#6](https://github.com/cprima-forks/KeePassDX/issues/6), fork [#13](https://github.com/cprima-forks/KeePassDX/issues/13)

An index of test runs. Every screenshot is evidence from one run, and every run belongs to an issue. A run page records the build (version, commit, APK checksum), the device (no serial), the fixture version (SHA-256), the result per check with its evidence, and what was not covered.

Run IDs are `<date>-<number>`. Run pages are not in the sidebar; they are listed here.

| Run | Date | Issue | What | Fixture | Result |
|---|---|---|---|---|---|
| [2026-10-02-03](Test-Evidence-2026-10-02-03-Spike-Edited-Fixture) | 2026-10-02 08:45 | fork #6 | first device run of the spike | edited copy of the fixture | `tel:` in the URL field is a link, the dialer opens; three checks not captured |
| [2026-10-02-04](Test-Evidence-2026-10-02-04-Clean-Fixture) | 2026-10-02 09:09 | fork #6, fork #3 | the spike on the pristine fixture | pristine, checked before and after | the same, plus the three controls; an addendum (09:20) shows that a long-press selects the whole `tel:+…` and *Call* passes the prefix to the dialer (fork #8) |
| [2026-10-02-05](Test-Evidence-2026-10-02-05-Baseline-4-5-4-Long-Press) | 2026-10-02 09:24 | fork #8 | long-press on the unchanged F-Droid app 4.5.4 | pristine value, checksum read after the run | selection is only `+1234567890`; *Call* gives the dialpad `+1234567890` |
| [2026-10-02-06](Test-Evidence-2026-10-02-06-Number-Only-Link) | 2026-10-02 12:25 | fork #9 | iteration 2: the link covers only the number; 35 cases on the desktop and on the phone | pristine when checked before the run; the tester edited it at 12:29, after the last check, and it was reset | only the number is the link, the long-press selects only the number; *Call* in the toolbar not captured |
| [2026-10-03-01](Test-Evidence-2026-10-03-01-Full-Run-Flags) | 2026-10-03 01:50 to 02:08 | fork #13, fork #12 | all 50 entries of the fixture on the phone, run by script, with the feature flags at their shipped values | pristine (`44b6c129…76c4`) | 27 pass, 16 fail, 7 error; same verdicts as the baseline run 2026-10-02 (26/16/8) except one scenario; fails and errors not yet classified |

## Earlier material without a run page

| Run | Date | Issue | What is left of it |
|---|---|---|---|
| 2026-10-02-01 | 2026-10-02 07:19 | fork #4 | a dialer test with `adb`; the write-up and its image were removed, nothing is left of it |
| 2026-10-02-02 | 2026-10-02 08:29 to 08:34 | fork #1, fork #6 | baseline of the build before the change: the image [tel-url-plain.png](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-02-baseline/tel-url-plain.png) is published, the APK checksum was **not recorded** and cannot be recovered |

## Rules for a run

- A run uses one build and one fixture version, and both are recorded. The fixture checksum is checked on the device before the run and, if possible, after it.
- A published screenshot belongs to a run, has its metadata removed, and is listed with its capture time and pixel hash.
- The page says what was not covered.

Related: [Test-Fixture-Tel-Kdbx](Test-Fixture-Tel-Kdbx), [Test-Fixtures](Test-Fixture-Tel-Kdbx), [Test-Cases](Test-Strategy).
