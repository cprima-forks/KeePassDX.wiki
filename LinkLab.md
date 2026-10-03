> **Status:** draft  
> **Audience:** upstream, maintainers of this fork  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#15](https://github.com/cprima-forks/KeePassDX/issues/15), fork [#14](https://github.com/cprima-forks/KeePassDX/issues/14)

# LinkLab

LinkLab shows what Android does with a test value, one case at a time. It is a tool for evidence, not a test runner: it shows no pass or fail.

It is a screen of the debug build of this fork. It is **not part of any KeePassDX release and not part of a pull request**. The release build of the fork was built on 2026-10-03 and contains no trace of it (neither the activities nor the package name, in the code or in the manifest).

## Purpose

Checking a `tel:` value through a `.kdbx` fixture takes minutes per value, and the result is a picture. LinkLab shows the same value in the real KeePassDX field view, in seconds, and records what Android returns for it. Each screen is built to be used as a figure in a pull request discussion on its own: the case, the value and the provenance are on it.

## Start it

- **From the launcher.** The app of the debug build has the entry *LinkLab*. It opens the *About* screen, the legend of this page. *Start* opens the first case.
- **From a computer**, with the phone connected:

```
adb shell am start -n com.kunzisoft.keepass.cprima_fork/com.kunzisoft.keepass.linklab.LabActivity --es case-id C-PA-001
```

- **With `just`**, from the repository root of the fork: `just cprima lab-case C-PA-001`. `just cprima lab-batch` probes every case of the code level without a gesture and pulls the file.

More controls of the intent (all optional):

| Extra | Meaning |
|---|---|
| `--es case-id C-…` | show this case |
| `--es action next`, `prev`, `goto:C-…`, `probe`, `export`, `exit` | move, repeat the probes, write the file, close |
| `--es list C-…,C-…` with `--ez batch true` | probe these cases without a gesture and write the file |
| `--es cases-dir PATH` | use the case files in this folder instead of the packaged ones |
| `--es env-id E-…` | the environment ID, recorded in the header of the run |
| `--es data-commit SHA` | the git commit of the case files, recorded in the header |

The lab writes `state.json` in its folder at every change, so a script never has to read the screen.

## How to read a screen

The wording below is the legend of the app.

> **LinkLab shows what Android does with a test value, one case at a time. It is a tool for evidence, not a test runner: it shows no pass or fail.**
>
> **Header.** The case (C-...), the requirements it belongs to (R-...), its level and a short title. The arrows move to the previous and the next case.
>
> **Stored value.** The exact text of the test value. Invisible characters are written out, for example `<U+202E>`.
>
> **As KeePassDX shows it.** The real KeePassDX field view. Tap a link to hand it to Android; long-press it to see the selection toolbar.
>
> **Links KeePassDX makes.** The link spans on the text: the range, the linked text and the target.
>
> **Android classifier suggests.** What the system text classifier returns for the link: the selection, the entity and actions such as Call. This is the data the selection toolbar is built from. It is not the toolbar.
>
> **Apps that answer the link.** Installed apps that can open the target. Nothing is started.
>
> **Footer.** Run probes repeats the probes for this case. Copy puts the records of the session (JSON lines) on the clipboard. Save writes them to the files of the app (linklab/&lt;run&gt;/diagnostics.jsonl). The last line says what you are looking at: Android version, device, app version, view kind, schema version and the hash of the test data.

![C-NG-001, a plain global number](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/linklab/2026-10-03/01-C-NG-001-top.png)

*`C-NG-001`, a plain global number (R-001, R-013). Header, stored value, the real field, the span `4..16 → tel:+49301234567`. A first build; the layout has not changed since.*

![C-NG-001, scrolled](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/linklab/2026-10-03/02-C-NG-001-scrolled.png)

*The same case, scrolled. The classifier suggests the selection `4..16` (the number without `tel:`), entity phone, actions Call, Add, Message. The header and the footer stay in place.*

## The files

A run writes, in the app's folder on the phone (`Android/data/com.kunzisoft.keepass.cprima_fork/files/linklab/<run>/`):

| File | Content |
|---|---|
| `diagnostics.jsonl` | one JSON record per line. The first is the header of the run: app build, Android version and device, the classifier class, the view kind, the hashes of the case files. Every other record carries `v` (schema version), `run`, `sdk` (API level), `seq`, `t`, `probe`, `case` and `value`. |
| `state.json` | the case on the screen, whether the probes have finished, the schema version and the hash of the data |

Probes that the platform cannot answer (the text classifier before API 26, for example) are recorded as `skipped` with a reason, not left out.

Screenshots of the lab, with their sidecar files, are taken by the fork's `lab_run.py`. Each picture has `<name>.png`, `<name>.png.raw.json` and `<name>.png.json`, with the case, the requirements, the schema and the data hash.

## Limits

- **Observation, not verdict.** The lab never compares with an expected result. The cases and their expected results are in [Expected-Behaviour-Tel-Links](Expected-Behaviour-Tel-Links) and [traceability](test-management/traceability).
- **The classifier is not the toolbar.** The lab shows what the system text classifier returns. What a long-press shows is built from that by the system and by the manufacturer. A long-press in the lab is the way to see the real toolbar.
- **The field is the real one, set up by the lab.** The field is KeePassDX's own view. The lab gives it the tag of the field and then the value, as the app does, but not through the template of an entry. The header of every run records this as `view_kind: textfieldview`.
- **Android versions.** The lab runs on API 19 to 36 in principle. Only the Fairphone FP4 (Android 13, API 33) has run so far; the comparison with other versions is open ([Test-Strategy](Test-Strategy)).
- **Long values.** A value longer than 2000 characters is not probed; the record says so.
- **Debug build only.**

## About

A tool of the cprima fork of KeePassDX, made to collect evidence for a pull request about `tel:` links (fork issue #15). Author: Christian Prior-Mamulyan (cprima). Source: <https://github.com/cprima-forks/KeePassDX>.

## Related

[Test-Strategy](Test-Strategy), [Test-Device-Automation](Test-Device-Automation), [Expected-Behaviour-Tel-Links](Expected-Behaviour-Tel-Links), [Vision](Vision).
