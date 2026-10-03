> **Status:** draft  
> **Audience:** upstream  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#13](https://github.com/cprima-forks/KeePassDX/issues/13), fork [#12](https://github.com/cprima-forks/KeePassDX/issues/12)

**Read at:** the report, the environment facts and the sidecars of the run folder `20261003-015032-44b6c129` (local, git-ignored), on 2026-10-03.

# Run 2026-10-03-01: all 50 entries on the phone, with the feature flags

**Result.** 50 entries: **27 pass, 16 fail, 7 error.** The result is the same as in the baseline run `20261002-210015-44b6c129` (26 pass, 16 fail, 8 error) in every entry and scenario except one: `ui-edit-and-copy`, scenario `UI-COPY`, was an error and passes now, because the runner reads the clipboard now (it did not before). The flags did not change any verdict. **The fails and errors are not yet classified**; this page lists them as the run reported them. How the run works: [Device automation](Test-Device-Automation).

![The 137 screenshots of the run in the order they were taken, 360 px wide](images/runs/2026-10-03-01-full-run-flags/full-run.gif)

## Run record

| | |
|---|---|
| Time | 2026-10-03 01:50:32 to 02:08:12 (phone clock; skew to the host about 1.3 s) |
| Device | Fairphone FP4, Android 13 (API 33), `arm64-v8a`, font scale 1.3, gesture navigation |
| App | `com.kunzisoft.keepass.free`, `4.6.0_beta01`, APK SHA-256 `b33183b8cba6e7459b8942e22b2424db98f90775a045b0b69b901fd2e01b70fd` |
| Code state | git HEAD `afcb7d009` plus 47 uncommitted files. The flag code was among them; it was committed afterwards as `16039799a` (02:02, during the run). I did not rebuild from that commit to compare the APK |
| Fixture | `kp-test-tel.kdbx`, SHA-256 `44b6c129bc1745c848425f10bdd9b53f75e2f731f1340cdc26a3bf41f9a276c4` |
| Spec, cases | `fixture-spec.json` SHA-256 `c7d6aa8e…732f`, `tel-link-cases.json` SHA-256 `bb450674…2a5` |
| Flags | the shipped values: `tel`, URL field only, RFC 3966 |
| Other apps | dialer Fossify Phone 1.11.1, browser Firefox 148.0, mail Thunderbird; the chooser after a tap offers 5 apps |
| Evidence | 137 screenshots, each with its raw JSON and sidecar; 137 cropped, metadata-stripped copies were made; none is missing |

## Results by entry

**27 entries pass** in all their scenarios. They include the controls (web, mail, plain text), the three long-press positions, capitals, trailing dot, country code zero, the cases that must not link and the web address with a word ending in `tel` in the path.

**16 entries fail.** The failing scenarios, as reported:

| Entry | Scenario | What the run saw |
|---|---|---|
| `works-minimal` | long-press, Call | copied `tel:+1` (expected `+1`); toolbar Copy, Share, no Call |
| `works-in-sentence` | long-press, Call | copied `tel:+4930123`; no Call |
| `works-next-to-web-link` | long-press, Call | copied `tel:+4930123`; no Call |
| `works-number-after-web-link` | long-press, Call | copied `tel:+49`; no Call |
| `works-newline-cuts-number` | long-press, Call | copied `tel:+49`; no Call |
| `works-adjacent-numbers` | long-press, Call | copied `tel:+1tel:+2` (expected `+1`); no Call |
| `works-parameter-ends-number` | long-press, Call | copied `tel:+4930123;ext=12`; no Call |
| `works-closing-parenthesis-after-digits` | long-press, Call | copied `(tel:+49)` (expected `+49)`); no Call |
| `ui-two-numbers` | long-press on the second number | no Call in the toolbar |
| `ui-wrapped-number` | tap and long-press on the second line | the chooser opens; no Call |
| `observed-parameters-ext-then-isub` | link, long-press, Call | the number is not drawn as a link at all (0 px of the link colour) |
| `observed-digit-before-prefix` | long-press, Call | copied `1tel:+49`; no Call |
| `observed-format-bracketed-zero` | long-press, Call | copied `tel:+49`; no Call |
| `observed-no-break-space-inside-number` | long-press, Call | copied `tel:+49`; no Call |
| `observed-format-us-brackets` | long-press, Call | Call is offered; the dialer holds `+1 (555) 010-0100` (expected `+1`) |
| `observed-bidi-embedding-after-number` | long-press, Call | Call is offered; the dialer holds `tel:+4930123` (expected `+4930123`) |

What the table shows, without a verdict yet: in 14 of the 16 entries the toolbar of the long-press has no *Call*; where the run reports the copied text (12 of them), it contains `tel:` or other text before the number. The link itself (`UI-LINK`) is drawn as expected in 15 of the 16. In the entries that pass (`ui-longpress-start`, `-middle`, `-end`) the selection is only the number and *Call* works. The cause is not examined. A candidate is Android's own text selection, which depends on the text around the link; that is a hypothesis and has not been tested. The same entries fail in the baseline, so the feature flags are not the cause.

**7 entries error** (the scenario could not be carried out; each was tried twice):

| Entry | Scenario | Reported |
|---|---|---|
| `ctl-bare` | no link | no word of the value could be located |
| `fails-local-number` | no link | no word of the value could be located |
| `fails-plus-leading-zero-without-prefix` | no link | no word of the value could be located |
| `fails-arabic-indic-digits` | no link | no word of the value could be located |
| `works-next-to-email` | link (then long-press, Call, mail not run) | no position found for the address |
| `observed-local-number-with-phone-context-domain` | web (then no-tel not run) | no position found for `example.com` |
| `observed-bidi-isolate-inside-number` | link (then long-press, Call not run) | no position found for `+49` |

All seven come from the runner not finding the text on the screenshot (it locates words by OCR). The report calls the cause `system`; whether the cause is the OCR, the data or the phone is not examined.

## Not covered

- One phone, one Android version, one set of default apps.
- Underline is judged by the link colour in the screenshot, not by the app's span data.
- The code-level cases (desktop and phone) are not part of this run.
- No *Call* was pressed in the dialer.

Related: [Test evidence](Test-Evidence), [Device automation](Test-Device-Automation), [Fixture](Test-Fixture-Tel-Kdbx), [Cases: tel link](Test-Cases-Tel-Link).
