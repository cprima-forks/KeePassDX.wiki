> **Status:** draft  
> **Audience:** KeePassDX maintainers now; users later  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#14](https://github.com/cprima-forks/KeePassDX/issues/14), fork [#10](https://github.com/cprima-forks/KeePassDX/issues/10)

# Device case vocabulary

The words a `device` or `manual` case is written in, so that a runner can execute it and a person can read it. A `code` case keeps `expected.links`; this page is only about `device` and `manual` cases in `tel-cases/interaction.json`. The questions it answers: what does the case do (steps), and what is observed after which step (expected).

## Steps

A step is `{"do": VERB, "target": TARGET}`. `target` is left out where it means nothing.

| Verb | Target | Meaning | Observed after it |
|---|---|---|---|
| `look` | none | look at the value in the field as it is shown now | `underline`, `underlineContinuousOverBothLines`, `valueHidden` |
| `tap` | a link or a point on one | tap the target | `tap.*` |
| `longpress` | a link or a point on one | long-press the target | `longPress.*` |
| `call` | none | tap *Call* in the selection toolbar | `call.*` |
| `copy` | none | tap the copy button next to the field | `clipboard` |
| `edit` | none | open the entry in edit mode | `editFieldText` |
| `enter` | a field; `"value": "V-…"` | type the value into the field | none |
| `save` | none | save the entry | `saved`, `invalidUrlMessage` |
| `reopen` | none | leave the entry and open it again | none |
| `back` | none; `"until"`: `entry-view` or `list` | press Back until the named screen shows | none |

`back` never presses a fixed number of times. It checks the condition before each press and stops at a limit, as `back_until` does in the device tooling today. After the observations of a case the runner returns to the list on its own, so a case does not end with a cleanup step.

**Targets:** `link` (the only link), `link:2` (the second link), `link:second-line` (a point on the second line of a wrapped link), `link:end` (a point at the end of the link text), `field:url`, `field:custom`, `field:notes`.

## Expected

The keys of `expected`. An observation belongs to the step that precedes it, as the table above says. `expected` is stated from the requirement, never from what an app does today.

| Key | Type | What it states |
|---|---|---|
| `underline` | list of texts | the texts that are underlined as links; `[]` for none |
| `underlineContinuousOverBothLines` | bool | one link is drawn without a break across two lines |
| `valueHidden` | bool | the value is not shown |
| `tap.uri` | text | the URI the tap hands to Android |
| `tap.callPlaced` | bool | a call was placed |
| `tap.chooser` | bool | Android asks which app opens the link |
| `tap.opens` | `browser` or `mailer` | the app that opened for a web or e-mail link |
| `tap.url`, `tap.to` | text | the address the browser or the mailer received |
| `longPress.selection` | text | the selected text |
| `longPress.toolbar` | list of texts | entries the toolbar **contains**; others may be present |
| `call.uri` | text | the URI the *Call* action hands to Android |
| `call.callPlaced` | bool | a call was placed |
| `clipboard` | text | the clipboard after the copy |
| `editFieldText` | text | the text in the field in edit mode, which is the stored value |
| `saved`, `invalidUrlMessage`, `appCrashed` | bool | the entry was saved; an "invalid URL" message appeared; the app crashed |

## What a verdict rests on

The question of a `device` case is what leaves KeePassDX, not what a dialer shows. So `tap.uri` and `call.uri` are the verdict keys for a `tel:` link. They are read from a **sink**: a receiving app that is the chosen handler of `tel:` and logs the exact URI it receives. What a real dialer shows (`ext`, `isub`, `phone-context`, local and short numbers) is **compatibility evidence**: it is recorded per dialer and never appears in `expected`.

## Results and errors

- A case **fails** when what is observed does not meet `expected`. In the runner this is a `BusinessException`.
- A case yields an **error** when no valid verdict could be reached: the device, the automation, the fixture or the observation failed, or a person was needed. In the runner this is a `SystemException`, including `NeedsPerson`.
- A result is written per case ID, in the same `results.csv` format as the code level.

## Related

[Test environments](environments), [Traceability](traceability), [Test-Device-Automation](../Test-Device-Automation).
