> **Status:** draft  
> **Audience:** the owner of this fork, for review; upstream later  
> **Last verified:** 2026-10-05  
> **Issues:** upstream [#2702](https://github.com/Kunzisoft/KeePassDX/issues/2702)

What the Notes field of an entry should show when its text is read as Markdown, and what is left out. This is a spike: it asks what is useful, and it does not propose a pull request. Nothing here is implemented.

The page has two groups. The **requirements** (`MD-`) say what the product shows and what it leaves out. The **experiments** (`MX-`) are questions that a test page, the "MarkdownLab", answers by observation. An experiment gives no pass or fail and is not a requirement. If an experiment works well, the owner may move its subject into scope, and it then becomes a requirement with evidence behind it.

## 1. How the text is turned into what is shown

The Markdown text goes through the parser commonmark-java. The parsed result goes through a small renderer of our own, which makes styled Android text. The styled text is shown in the existing text view of the field. No Markdown library that makes the Android text itself is used.

Only the **saved entry** (the view screen) shows the rendered text. The **edit screen** always shows the raw stored text.

## 2. Requirements

Basis: **CommonMark** is the CommonMark specification. **GFM** is the GitHub Flavored Markdown specification. **Owner** is a decision of the owner of this fork. **Issue** is issue #2702. Every status is "proposed".

### 2.1 The stored text stays true

| ID | What is required | Basis | Scope |
|---|---|---|:---:|
| MD-001 | The stored Notes text is never changed. The edit screen shows the raw stored text. The saved entry shows the rendered text. | Issue; Owner | in |
| MD-002 | A setting switches the rendering on. It is off by default. With the setting off, the Notes field looks exactly as it does today. | Issue | in |
| MD-003 | *Withdrawn.* Replaced by MD-005. The first draft asked that a single line break stay a line break, which departs from the standard. | Owner | withdrawn |
| MD-004 | Rendering uses no network, asks for no new permission and downloads nothing. | Issue | in |
| MD-005 | The rendering follows the CommonMark rules, with three deliberate changes: the address after a link text and `tel` as a tappable scheme (MD-030), and one empty line between blocks. A single line break in the text becomes a space. A line break needs two spaces at the end of the line, or a backslash (MD-015). A stored note with plain single line breaks therefore looks merged in the saved entry. Standard Markdown also changes some typed characters (emphasis markers, backslash escapes, entities such as `&amp;`, a link title); the cases `M-CC-*` show which. The raw text is visible in the edit screen. | Owner | in |

### 2.2 What is shown as formatting

| ID | What is required | Basis | Scope |
|---|---|---|:---:|
| MD-010 | `#` to `######` at the start of a line is a heading. | CommonMark, ATX headings | in |
| MD-011 | `*text*` and `_text_` are italic. `**text**` is bold. | CommonMark, emphasis | in |
| MD-012 | Lines starting with `-`, `*` or `+` are a bullet list. Lines starting with `1.` are a numbered list. Lists can be nested. | CommonMark, lists | in |
| MD-013 | `` `text` `` is shown in a fixed-width font. | CommonMark, code spans | in |
| MD-014 | `[text](address)` is a link. See MD-030. | CommonMark, links | in |
| MD-015 | Two spaces or a backslash at the end of a line is a line break. | CommonMark, hard line breaks | in |
| MD-022 | A line starting with `>` is a quotation. | CommonMark, block quotes | in |
| MD-023 | `---` on a line alone is a horizontal rule. | CommonMark, thematic breaks | in |

### 2.3 What is left out, and shown as plain text

Nothing is dropped. The characters of an excluded item are shown as they are stored.

| ID | What is left out | Basis | Scope |
|---|---|---|:---:|
| MD-020 | Fenced code (three backticks). | CommonMark, fenced code blocks; Owner | out |
| MD-021 | Indented code (four spaces). The parser must be set so that indented lines are not read as code. | CommonMark, indented code blocks; Owner | out |
| MD-040 | Tables. | GFM, tables; Owner | out |
| MD-041 | Images (`![alt](address)`). Nothing is loaded. | CommonMark, images; Issue | out |
| MD-042 | Inline HTML and HTML blocks. | CommonMark, raw HTML; Issue | out |
| MD-043 | Strikethrough, task lists, footnotes and headings underlined with `===` or `---`. | GFM; CommonMark; Owner | out |

### 2.4 Links, limits and the field

| ID | What is required | Basis | Scope |
|---|---|---|:---:|
| MD-030 | A link always shows its text and its address, in the form `text (address)`. The address is not shown a second time when the text already is the address (an autolink such as `<https://a.example>`, or `a@b.example` for `mailto:a@b.example`). Only an address that starts with `http`, `https`, `mailto` or `tel` can be tapped, and the tap covers the text. Any other address (`javascript:`, a relative address) is shown after the text and cannot be tapped. | Owner | in |
| MD-031 | The reader can see where a link really goes when its shown text differs from its address. Settled by MD-030: the address is always shown. See MX-012 for the remaining display options. | Owner | in |
| MD-032 | A very large note, or one with very deep nesting, is shown as plain text and does not freeze the screen. The limits are **to be set by a measurement**; see MX-010. | Owner | in |
| MD-033 | A hidden (protected) Notes field is not rendered while it is hidden, and is rendered when it is revealed. Settled in the code and checked by `TextFieldViewMarkdownChecks` (JVM); MX-013 would observe it on a phone. | Owner | in |
| MD-050 | Long lines wrap and no text is cut off. Nothing in scope needs sideways scrolling. | Owner | in |
| MD-051 | In the edit screen, copying gives the raw text. In the saved entry, the copy button copies the stored Markdown source, because it copies what `value` returns (checked by `TextFieldViewMarkdownChecks`). What selecting text in the rendered note and copying gives (the rendered text, as I expect) is not tested; see MX-007. | Owner | in |

### 2.5 Platform

| ID | What is required | Basis | Scope |
|---|---|---|:---:|
| MD-052 | The rendering is shown from Android 7.0 (API 24). Below it the Notes field shows its text as it is, and the library is never loaded. Measured: it works on API 24, 28 and 33 and fails on API 19, the `minSdk` of the app, because the library needs `java.util.function`. See [Research-Markdown-minSdk](Research-Markdown-minSdk) and MX-011. | Owner | in |
| MD-053 | The only new dependency is commonmark-java. Its licence is BSD-2-Clause, which is compatible with GPL-3.0. | Owner | in |

### 2.6 Out of scope for the whole spike

- How this behaves together with tel links in the same field. Tel links are linked only in the URL field today.
- Editing Markdown, and a live preview in the edit screen.

## 3. Experiments

Each experiment is a question for the MarkdownLab. The result is an observation. The last column names the requirement that the answer would inform.

| ID | What is tried and observed | Informs |
|---|---|---|
| MX-001 | A table inside the one text view, columns padded in a fixed-width font. Do the columns line up? What happens to a row wider than the screen, wrap or scroll? | MD-040 |
| MX-002 | A table in its own sideways-scrolling view. Does the sideways scroll work? Does it fight the up-and-down scroll of the page? | MD-040 |
| MX-003 | Fenced code inside the text view, long lines wrapped. Is it still readable? | MD-020 |
| MX-004 | Fenced code in its own sideways-scrolling box. | MD-020 |
| MX-005 | Indented code switched on, run over plain notes that happen to have indented lines. How many plain notes turn into code blocks by accident? | MD-021 |
| MX-006 | Selection handles in a field that scrolls sideways (MX-002 and MX-004). Do selecting and scrolling interfere? | MD-050, MD-051 |
| MX-007 | What copying produces in the saved entry: the copy button and a selection copy. Rendered text or Markdown source? | MD-051 |
| MX-008 | Recovery-code style notes containing `*`, `_`, `\` and backticks. Stored text against shown text, character by character. | MD-001, MD-002 |
| MX-009 | A set of plain notes written without Markdown in mind (dashes, `#`, single line breaks, numbers followed by a dot). How many look changed? | MD-005 |
| MX-010 | Notes of growing size and nesting depth. Time to render on the FP4 and on an emulator. | MD-032 |
| MX-011 | Parse and render, with the core library and the tables add-on, on API 19 and API 21 emulators. Crash or not? | MD-052 |
| MX-012 | Link display options: the address shown after the text, the address shown on long-press, no change. Can a reader tell where a link goes? | MD-031 |
| MX-013 | A protected Notes field, hidden and shown. Is it rendered while hidden? | MD-033 |

The tables add-on is `commonmark-ext-gfm-tables`, a separate artifact, version 0.30.0 (BSD-2-Clause). Like the core library it calls `Map.of` and `Set.of`.

## 4. Still open

- **MD-032**, the size and nesting limits. The numbers in the code are placeholders until MX-010 measures them.
- **MD-052**, Android 5.0 to 6.0 (API 21 to 23) and API 26, 27, 29 to 32: not run. They are below the gate or between measured versions.
- **MD-051**, what a selection copy gives in the rendered note: not tested.

## Related

[Research-Android-Linkify](Research-Android-Linkify), [Test-Strategy](Test-Strategy), [Decisions](Decisions).
