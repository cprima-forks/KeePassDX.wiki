> **Status:** draft  
> **Audience:** KeePassDX maintainers now; users later  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#2](https://github.com/cprima-forks/KeePassDX/issues/2), fork [#13](https://github.com/cprima-forks/KeePassDX/issues/13)

How Android shows a text with a link, what a tap does, and what a long-press does. Written for a reader who knows HTML. Nothing here is a decision.

Evidence: **verified** means read in the Android source (branch `android13-release`, see [Research-Android-Linkify](Research-Android-Linkify)). **known** means well-known Android behaviour that was not read in the source for this page.

## Text and markup are kept apart

- A `TextView` shows a plain string. Styling is attached as a list of **spans**: a range of characters (start, end) and a type. (known)
- HTML puts the markup in the text: `call <a href="tel:+4930123">+4930123</a> now`. Android keeps the string `call tel:+4930123 now` and, next to it, the span "characters 9 to 17 are a link". (known)
- A span is only the range and the type. It is not the text.

## Link

- A link is a `URLSpan`. It extends `ClickableSpan` and holds a target URL; `getURL` returns it (verified, `URLSpan.java` lines 48, 113 to 117).
- The shown characters and the target are independent, as the link text and the `href` are in HTML.
- `Linkify` attaches `URLSpan`s to a text. The pattern based call takes a regular expression and a scheme. The target is the scheme followed by the matched text (verified, `Linkify.java` lines 580 to 589).
- A `MatchFilter` is a yes/no check for each match. A `TransformFilter` would rewrite the target (verified, lines 551 to 553 and 576 to 577).
- Linkify runs when the text is shown. The stored value is not changed. (known)

| HTML | Android |
|---|---|
| `<a href="tel:…">text</a>` | a `URLSpan`: a range and a target, stored beside the plain text |
| a script that auto-links URLs | `Linkify` with a regular expression and a scheme |
| the page source | the stored field text |

## What a tap does

- `URLSpan.onClick` builds `Uri.parse(getURL())` and starts `new Intent(Intent.ACTION_VIEW, uri)`. If no app can handle it, it logs a warning (verified, `URLSpan.java` lines 119 to 131).
- Android then finds the apps that declared they can handle that address. One app opens at once; several give the **"Open with"** list; the choice can be remembered ("Just once" or "Always"). (known)
- A dialer that handles `tel:` shows the number and waits. Nothing is dialled until the user presses call. (known; seen on the test phone)
- After the tap the app has no say. Which app answers is Android's decision.

| HTML | Android |
|---|---|
| a protocol handler, `mailto:` | an Intent that Android matches to an app, with the "Open with" list |

## What a long-press does

This is a separate system feature, not the link. Three steps work together.

1. **The selection.** When the long-press lands on a link span, `Editor.selectCurrentWord()` selects the whole span, from its start to its end (verified, `Editor.java` lines 3445 to 3455).
2. **Smart selection.** The selection mode then starts through `SelectionActionModeHelper`. With smart selection on, it asks the **TextClassifier** to suggest a selection. If the classifier suggests other bounds, "the boundaries replace the original long-press selection" (verified, `SelectionActionModeHelper.java` lines 257 to 269 and 565 to 569).
3. **The toolbar.** Its actions come from the classifier's classification of the selected text: *Call* for a phone number, *Open* for a web address, *Email* for an address. They appear only if the classification contains them (verified, lines 606 to 614). *Copy*, *Share* and *Select all* are standard.

- The Android code has no digit or length limit for this. A limit would be inside the TextClassifier service of the device, which was not read. (verified for the helper; unknown for the service)
- The nearest HTML comparison is the smart text selection of a mobile browser. It offers *Call* for a number in plain text, with or without an `<a>` tag. (known)

| HTML | Android |
|---|---|
| double-click or long-press selects a word | long-press selects the link span, or what the TextClassifier suggests |
| the browser's suggested actions | the toolbar actions from the TextClassifier |

## Which part the app controls

| Part | Controlled by |
|---|---|
| which characters are a link, and the target | the app (the regular expression, the filters, the scheme) |
| the app that opens after a tap | Android and the user's choice |
| the selection after a long-press | Android's smart selection, starting from the link span |
| the toolbar actions | the TextClassifier of the device |

## Measured on one phone

For a few field texts, the link span, the selection after a long-press and whether *Call* was offered are listed in [Research-Android-Linkify](Research-Android-Linkify#input-and-output-samples). The selection was larger than the link span in some rows. The reason was not recorded.

Related: [Glossary](Glossary), [Expected behaviour](Expected-Behaviour-Tel-Links).
