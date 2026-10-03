> **Status:** draft  
> **Audience:** upstream  
> **Last verified:** 2026-10-03  
> **Issues:** fork #4, upstream #1852

Research notes on what Android and AndroidX offer for turning text into links and for selecting text. Read 2026-10-02 and 2026-10-03. Nothing here is a decision or a recommendation.

Evidence: **verified** means read in the Android 13 source (the files are listed under Sources). **reported** means taken from a search summary and not checked at the source. **measured** means observed on one phone (Fairphone FP4, Android 13, Fossify Phone as the dialer). Code examples are sketches of the public API and were not compiled.

## 1. Linkify: turn text into links

`Linkify` attaches a link (`URLSpan`) to parts of a text. There are two ways to call it.

### Pattern based: one regular expression and a scheme (verified)

```kotlin
Linkify.addLinks(textView, Pattern.compile("\\+[0-9]+"), "tel:", matchFilter, transformFilter)
```

The link target is the scheme followed by the matched text. If the matched text already starts with the scheme, the scheme's capitals are applied instead. Existing links are left alone and overlaps are not removed.

| Pattern | Text | Linked text | Link target |
|---|---|---|---|
| `\+[0-9]+` | `call +49301234567 now` | `+49301234567` | `tel:+49301234567` |
| `tel:\+[0-9]+` (case-insensitive) | `TEL:+49301234567` | `TEL:+49301234567` | `tel:+49301234567` |
| `\+[0-9-]+` | `+49-30-123-4567` | `+49-30-123-4567` | `tel:+49-30-123-4567` |

### Mask based: the built-in detectors (verified)

```kotlin
Linkify.addLinks(textView, Linkify.WEB_URLS or Linkify.EMAIL_ADDRESSES)
```

This call **removes all existing links first** and **removes overlapping links** afterwards.

| Text | Calls, in this order | Links afterwards |
|---|---|---|
| `tel:+49 https://example.com` | pattern based for `tel:`, then mask based | the web address only |
| `tel:+49 https://example.com` | mask based, then pattern based for `tel:` | the web address and the number |
| `https://example.com/tel:+49` | mask based, then pattern based for `tel:` | two links: the number inside the web address too |

### Filters (verified)

A `MatchFilter` decides for each match whether it becomes a link. A `TransformFilter` rewrites the link target.

```kotlin
val notAfterLetter = Linkify.MatchFilter { text, start, end ->
    start == 0 || !text[start - 1].isLetter()
}
val withoutDashes = Linkify.TransformFilter { match, url -> url.replace("-", "") }
```

| Filter | Text | Result |
|---|---|---|
| `notAfterLetter` on `\+[0-9]+` | `Hotel+49` | no link |
| `notAfterLetter` on `\+[0-9]+` | `call +49` | link on `+49` |
| `withoutDashes` on `\+[0-9-]+` | `+49-30-123-4567` | linked text `+49-30-123-4567`, target `tel:+49301234567` |

### The built-in phone detector (deprecated)

`Linkify.PHONE_NUMBERS` is deprecated; the documented replacement is `TextClassifier.generateLinks()`, and an AndroidX backport exists (reported). The detector accepts a match only with at least 5 digits and reduces the target to digits and `+` (verified). The older platform detection used libphonenumber's `PhoneNumberMatcher` (reported).

## 2. LinkifyCompat

`LinkifyCompat` offers the same calls for older Android versions.

| API level | Pattern based call |
|---|---|
| 28 and above | calls the platform method |
| below 28 | uses its own loop with the same filters |

The mask based call removes existing links and removes overlaps on all levels (verified). No run on a device below API 33.

## 3. What a tap on a link does

`URLSpan` is a `ClickableSpan` that holds the target.

```kotlin
// what a tap amounts to
startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("tel:+49301234567")))
```

If no app can handle the address, it logs a warning and does nothing else (verified). Android finds the apps that declared they handle the address and asks if there are several (known Android behaviour, not read for this page).

## 4. What a long-press does

The long-press is not part of `Linkify`. It is the system's text selection.

1. When the touch lands on a link, the whole link is selected (verified).
2. The selection mode then asks the **TextClassifier** to suggest a selection, and "the boundaries replace the original long-press selection" if it suggests other bounds (verified).
3. The toolbar actions, such as *Call*, come from the classification of the selected text (verified).

```kotlin
val classifier = textView.textClassifier
val suggestion = classifier.suggestSelection(TextSelection.Request.Builder(text, start, end).build())
val classification = classifier.classifyText(TextClassification.Request.Builder(text, selStart, selEnd).build())
```

The Android code has no digit or length limit for this. A limit would be in the TextClassifier service of the device, which was not read.

### Link span against selection (measured)

| Text | Link | Selection after a long-press | *Call* offered |
|---|---|---|---|
| `tel:+49301234567` | `+49301234567` | `+49301234567` | yes |
| `tel:+4930123;isub=12345` | `+4930123` | `+4930123` | yes |
| `tel:+49301234567.` | `+49301234567.` | `+49301234567.` | yes |
| `tel:+1 (555) 010-0100` | `+1` | `+1 (555) 010-0100` | yes |
| `call tel:+4930123 now` | `+4930123` | `tel:+4930123` | no |
| `tel:+1` | `+1` | `tel:+1` | no |

In the last three rows the selection is larger than the link: it takes in the rest of the number, or the `tel:` prefix. What the TextClassifier did in each case was not recorded.

## 5. Platform comparison (to measure, not yet done)

Run one list of inputs through three implementations and put the links side by side.

| Implementation | What it is |
|---|---|
| `Linkify.PHONE_NUMBERS` | the built-in detector, deprecated |
| `TextClassifier.generateLinks()` | the documented replacement |
| pattern based `Linkify.addLinks` | one regular expression, a scheme and optional filters |

The result is one table: input, then the links of each implementation. It shows how the built-in detection and its replacement treat inputs such as `tel:112` and `tel:+49 30 1234567`.

## 6. Statements still only reported

| Statement | Check that would verify it |
|---|---|
| `Linkify.PHONE_NUMBERS` is deprecated and `TextClassifier.generateLinks()` replaces it | read the deprecation note of `Linkify.java` |
| the older platform detection used libphonenumber's `PhoneNumberMatcher` | read the commit named in the sources |
| `PhoneNumberUtils.convertKeypadLettersToDigits()` turns `1-800-GOOG-411` into `1-800-4664-411` | call it with that input |

## Sources

- `Linkify.java`, `Editor.java`, `SelectionActionModeHelper.java` and `URLSpan.java` in `platform/frameworks/base`, branch `android13-release`: <https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android13-release/core/java/android/text/util/Linkify.java>, and the same tree for the others.
- `LinkifyCompat.java` in AndroidX: <https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/core/core/src/main/java/androidx/core/text/util/LinkifyCompat.java>
- <https://developer.android.com/reference/android/text/util/Linkify> (reported only: the page did not load for this research)
- <https://developer.android.com/jetpack/androidx/releases/textclassifier>
- <https://android.googlesource.com/platform/frameworks/base/+/430fc97%5E%21/> (the libphonenumber commit)
- <https://developer.android.com/reference/android/telephony/PhoneNumberUtils>

## Not yet read

- The TextClassifier service of the device, where a digit or length limit would be.
- The `Linkify` and `LinkifyCompat` pages on developer.android.com.
