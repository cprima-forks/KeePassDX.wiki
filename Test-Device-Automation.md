> **Status:** draft  
> **Audience:** upstream  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#10](https://github.com/cprima-forks/KeePassDX/issues/10), fork [#12](https://github.com/cprima-forks/KeePassDX/issues/12), fork [#13](https://github.com/cprima-forks/KeePassDX/issues/13)

How the fork tests the `tel:` link feature on a real phone without a person tapping: what runs where, what a run does, what it writes, and what it will not do. It describes what exists in `cprima-fork/test-fixtures/tel/` and `cprima-fork/tools/phonectl/` on the branch `feature/1852-tel-scheme`. For the levels around it see [Test management](Test-Management).

## What it is for

Levels 1 and 2 test text in, links out. They cannot show a tap, a long-press selection, the app chooser, the *Copy* action or what the dialer receives. The device run does that, for every entry of the [tel fixture](Test-Fixture-Tel-Kdbx) (50 entries), and records each step with a screenshot.

## Parts

| Part | Where | Job |
|---|---|---|
| fixture | `cprima-fork/test-fixtures/tel/kp-test-tel.kdbx`, `fixture-spec.json` | the 50 entries and, per entry, the scenarios and the expected result |
| phonectl | `cprima-fork/tools/phonectl/` | a small Java program that runs on the phone (`app_process`, no app, no root) and answers as JSON |
| runner | `cprima-fork/test-fixtures/tel/ui_test.py`, `device.py` | drives the phone through phonectl, judges, writes the report |
| object repository | `repository/*.json` | what the runner knows about screens and elements: systems, screens, elements, lists |
| environment profile | `environments/<name>.json` | the phone: default apps, expected lists (for example the apps in the chooser) |
| publishing | `cprima-fork/tools/publish_png.py` | cropped, metadata-stripped copies of the screenshots |

### phonectl

Why not `adb` alone: the clipboard is not readable with `service call` on Android 13, and `uiautomator dump` waits for an idle screen (2 to 12 s, because of the blinking cursor). phonectl runs as the shell user and uses the hidden clipboard service and the accessibility framework directly.

Commands: `clip-get`, `clip-set`, `shot DIR NAME`, `focus`, `env PACKAGE...`, `tree [windows]`, `tap`, `swipe`, `long-press`, `key`, `text`, `quit`, `serve NAME`.

In server mode (`serve`) it listens on an abstract local socket; the host reaches it with `adb forward tcp:0 localabstract:NAME`. A command then costs milliseconds, not a process start: `focus` about 4 ms, `tree` 70 to 130 ms. Answers are JSON lines; a screenshot comes back as inline PNG bytes. Built with `build.py` (javac `--release 8` plus d8); the paths of the JDK and SDK come from `cprima-fork/tools/.env`, which is never committed.

## What a run does

The model is the one used for robotic process automation.

1. **Initialize**: check the phone (unlocked, KeePassDX installed, expected default apps), read the environment, set what the run needs (screen timeout, education hints off), open the fixture database, record the state that End must restore.
2. **One transaction per entry**: open the entry, then run its scenarios.
3. **End**: restore what Initialize changed, stop the phonectl server, write the report. End also runs after a failure.

Scenarios (as named in the fixture spec):

| Scenario | Does | Judges |
|---|---|---|
| `UI-LINK` | opens the entry in view mode | which characters are linked |
| `UI-NOLINK` | the same, for entries that must stay plain text | no link; a long-press selects a single word |
| `UI-NOTEL` | entries with only a web or mail link | no part of it is a phone link |
| `UI-TAP` | taps the link, picks the Phone app in the chooser | the dialpad holds the number (the call button is never pressed) |
| `UI-LONGPRESS` | long-presses the link, presses *Copy* | which characters are selected, which buttons the toolbar shows, what the clipboard holds |
| `UI-LONGPRESS-TWO` | long-presses the second of two numbers | only that number is selected and dialled |
| `UI-CALL` | *Call* in the selection toolbar | the dialpad holds the expected number |
| `UI-WRAP` | a number that wraps over two lines | the underline is continuous; tap and long-press work on the second line |
| `UI-WEB`, `UI-MAIL` | taps the web or mail link | the browser or a mail app opens |
| `UI-REOPEN` | leaves and opens the entry again | shown as before |
| `UI-EDIT` | edit mode (waits for the person when Android asks for a PIN) | a plain text field, left without saving |
| `UI-COPY` | the copy button of the field, then reads the clipboard | the whole value or only a part |

Rules:

- **No fixed sleeps.** The runner waits for a condition (`settled()`, `wait_stable()`): the focused window, the tree is the same twice, a dialog is gone.
- **Retry only for system exceptions** (a dropped connection, an ANR dialog). A wrong result is never retried; it is a result.
- **Handover**: when the phone shows something the runner does not know, it stops and says what it sees, instead of guessing.
- **Copy-back**: where the app offers *Copy*, the runner presses it and reads the clipboard through phonectl (a marker value is set first, so an old clipboard cannot pass for a result). No share sheet, no paste.
- **Search field**: cleared with the "x" (*Clear query*), which only exists while the field has text.
- **Verdict per entry**: `PASS`, `FAIL` (a scenario judged wrong) or `ERROR` (the scenario could not be carried out).

## What a run writes

A folder `cprima-fork/test-fixtures/tel/runs/<date>-<time>-<id>/` (git-ignored; run evidence is published only in this wiki, when asked):

- a screenshot per step, `NAME.png`
- `NAME.png.raw.json`: the raw answer of phonectl, also left on the phone
- `NAME.png.json`: the sidecar (schema 2): time on the phone's clock, the status bar height measured on the phone (81 px on the FP4), the device, the environment (default apps, APK checksum), the code state, and, where it applies, the step and the clipboard value
- a report with the expected and the as-is result for every entry
- `published/`: copies cropped by the measured status bar height and stripped of metadata chunks (eXIf, tEXt, zTXt, iTXt, tIME), each verified after writing, with a provenance file. Only a whitelist of facts is public; anything marked private in the device facts stays out.

Whether to crop is not decided; the crop step can be left out.

## How to run

From `cprima-fork/test-fixtures/tel/`, with the phone connected, unlocked, USB debugging on and `cprima-fork/tools/.env` filled:

```
uv run python ui_test.py --environment cprima-dev                  # all 50 entries
uv run python ui_test.py --environment cprima-dev --only works-minimal
```

Other options: `--no-setup` (the phone is ready), `--leave-open` (do not close the app at the end). Exit codes: 0 all pass; 1 at least one entry is not `PASS`; 3 the run was aborted; 4 a screenshot has no sidecar; 5 a published copy did not verify.

Checks that need no phone: `uv run python check_alignment.py kp-test-tel.kdbx` (spec, case file and database agree), `check_shot_meta.py` (the sidecar code).

## Measured speed

On the FP4, one entry: 390 s at first (separate `adb` calls, fixed sleeps), 73 s with phonectl in server mode and condition waits. Typing 7 to 13 characters into the search still takes 0.6 to 0.9 s.

## Privacy rules

- No names, accounts, serial numbers or private paths in anything committed or published. The fixture holds only example data.
- The harvest dumps of the phone's screens (`repository/harvest/_dumps/`) are git-ignored.
- `cprima-fork/tools/.env` is never committed.

## Limits

- One phone profile exists (`cprima-dev`, Fairphone 4, Android 13). Another phone needs its own profile and probably new entries in the object repository.
- The call button is never pressed: the dialpad is only read, nothing is dialled.
- `sms:` and the E.123 notation are not built and so not tested.
- The result of the full run is recorded in fork issue [#13](https://github.com/cprima-forks/KeePassDX/issues/13), not here, until the evidence page is written.
