> **Status:** draft  
> **Audience:** KeePassDX maintainers now; users later  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#14](https://github.com/cprima-forks/KeePassDX/issues/14)

# Traceability by environment

Generated from [run 2026-10-03-04](runs/2026-10-03-04) by `make_traceability.py`, from the same rows as [traceability.csv](traceability.csv). Not edited by hand.

Each cell is what the cases of one requirement say in one environment. `pass 3` means 3 cases ran and none failed. `**fail 1/3 D-017**` means 1 of 3 failed, with the defect. `(boundary)` is a failing case of an out-of-scope requirement (no defect). `not run` means cases exist and none has run there. `no case` means the requirement has no case at that level. `·` means no case of the requirement is assigned to that environment: it is **not** a pass.

| Requirement | Scope | Text | E-003<br>JVM, 34 | E-007<br>JVM, 28 | E-004<br>phone, 33 | E-005<br>emulator, 28 | E-006<br>emulator, 24 | E-001<br>device, 33 | E-002<br>device, 33, Linphone |
|---|---|---|---|---|---|---|---|---|---|
| R-001 | in | A `tel:` value with a `+` followed by at least one digit is a link on the number. | pass 2 | pass 2 | pass 2 | · | · | · | · |
| R-002 | in | A number with a single digit after the `+` (`tel:+1`) is linked. | pass 1 | pass 1 | pass 1 | · | · | · | · |
| R-003 | in | A number of any length is linked in full; there is no maximum length. | pass 1 | pass 1 | pass 1 | · | · | · | · |
| R-004 | in | The prefix `tel:` is recognised in any capitalisation, for example `TEL:` and `Tel:`. | pass 2 | pass 2 | pass 2 | · | · | · | · |
| R-005 | in | A zero directly after the `+` is accepted as a digit and the number is linked. | pass 1 | pass 1 | pass 1 | · | · | · | · |
| R-006 | in | The separators `-`, `.`, `(` and `)` inside a number are part of the link. | pass 6 | pass 6 | pass 6 | · | · | · | · |
| R-007 | in | A number that contains letters, such as `tel:+abc`, is not linked. | pass 1 | pass 1 | pass 1 | · | · | · | · |
| R-008 | in | A `+` followed by nothing or only by separators (`tel:+`, `tel:+()`, `tel:+-.-`) is not... | pass 4 | pass 4 | pass 4 | · | · | · | · |
| R-009 | in | The prefix `tel:` with nothing after it is not linked. | pass 1 | pass 1 | pass 1 | · | · | · | · |
| R-010 | in | A second `+` directly after the first (`tel:++49`) is not linked. | pass 1 | pass 1 | pass 1 | · | · | · | · |
| R-011 | in | A full-width plus sign is not accepted as the plus of a number, so the value is not lin... | pass 1 | pass 1 | pass 1 | · | · | · | · |
| R-012 | in | A percent-encoded plus (`%2B`) is not accepted as the plus of a number, so the value is... | pass 1 | pass 1 | pass 1 | · | · | · | · |
| R-013 | in | The linked text is the number only; the prefix `tel:` is not part of the link. | pass 2 | pass 2 | pass 2 | · | · | not run | · |
| R-014 | in | A tap on the link opens the dialer with the number, and no call is placed until the use... | · | · | · | · | · | not run | · |
| R-015 | in | A long-press on the link selects the number without the prefix `tel:` and offers Call, ... | · | · | · | · | · | not run | · |
| R-016 | in | A full stop directly after the last digit is not part of the link. | **fail 1/1** D-001 | **fail 1/1** D-001 | **fail 1/1** D-001 | · | · | not run | · |
| R-017 | in | A comma directly after the number is not part of the link. | pass 2 | pass 2 | pass 2 | · | · | · | · |
| R-018 | in | A closing round bracket directly after the last digit is not part of the link. | **fail 2/2** D-002 | **fail 2/2** D-002 | **fail 2/2** D-002 | · | · | · | · |
| R-019 | in | Quotation marks and square brackets around a `tel:` value are not part of the link. | pass 3 | pass 3 | pass 3 | · | · | · | · |
| R-020 | in | An emoji directly before `tel:` or directly after the number is not part of the link. | pass 2 | pass 2 | pass 2 | · | · | · | · |
| R-021 | in | A `tel:` value inside surrounding text links the number wherever it stands in the text. | pass 2 | pass 2 | pass 2 | · | · | not run | · |
| R-022 | in | A line break ends the link. | pass 2 | pass 2 | pass 2 | · | · | · | · |
| R-023 | in | A number that wraps onto a second line is one link, underlined without a break, and a t... | · | · | · | · | · | not run | · |
| R-024 | in | Two numbers in one value are two separate links, and a long-press selects only the one ... | pass 3 | pass 3 | pass 3 | · | · | not run | · |
| R-025 | in | A web address or an e-mail address beside a `tel:` number stays its own link, and the n... | pass 7 | pass 7 | pass 7 | · | · | · | · |
| R-026 | in | A `tel:` inside a web address is not linked separately; only the web address is a link. | pass 2 | pass 2 | pass 2 | · | · | not run | · |
| R-027 | in | A Latin letter directly before `tel:` makes it part of a word, so the number is not lin... | pass 14 | pass 14 | pass 14 | · | · | · | · |
| R-028 | in | A letter of another script, or a letter with a combining accent, directly before `tel:`... | pass 3 | pass 3 | pass 3 | · | · | · | · |
| R-029 | in | A digit or an underscore directly before `tel:` makes it part of a word, so the number ... | **fail 2/2** D-003 | **fail 2/2** D-003 | **fail 2/2** D-003 | · | · | · | · |
| R-030 | in | A hyphen, a full stop, a slash or a space directly before `tel:` does not prevent the l... | pass 3 | pass 3 | pass 3 | · | · | · | · |
| R-031 | in | In `tel:tel:+49` only the number after the second `tel:` is a link. | pass 1 | pass 1 | pass 1 | · | · | · | · |
| R-032 | in | A `;ext=` parameter directly after the number is part of the link, so the dialer receiv... | **fail 2/2** D-004 | **fail 2/2** D-004 | **fail 2/2** D-004 | · | · | not run | · |
| R-033 | in | A `;isub=` parameter directly after the number is part of the link, so the dialer recei... | **fail 1/1** D-005 | **fail 1/1** D-005 | **fail 1/1** D-005 | · | · | · | · |
| R-034 | in | A value that holds both `;ext=` and `;isub=` is not linked. | **fail 1/1** D-006 | **fail 1/1** D-006 | **fail 1/1** D-006 | · | · | · | · |
| R-035 | in | The link of a `tel:` URI covers the number and all its parameters (`ext`, `isub`, `phon... | **fail 2/2** D-007 | **fail 2/2** D-007 | **fail 2/2** D-007 | · | · | not run | · |
| R-036 | in | A local number with a `phone-context` (`tel:0301234567;phone-context=+49`, `tel:7042;ph... | **fail 4/4** D-008 | **fail 4/4** D-008 | **fail 4/4** D-008 | · | · | · | · |
| R-037 | in | A number without `+` and without a `phone-context` (`tel:0301234567`) is linked. | **fail 1/1** D-009 | **fail 1/1** D-009 | **fail 1/1** D-009 | · | · | · | · |
| R-038 | in | A short number without `+` (`tel:112`, `tel:911`, `tel:4711`) is linked, so that emerge... | **fail 3/3** D-010 | **fail 3/3** D-010 | **fail 3/3** D-010 | · | · | not run | · |
| R-039 | in | A number without the prefix `tel:` (`+49301234567`, `030 1234567`) is not linked. | pass 7 | pass 7 | pass 7 | · | · | not run | · |
| R-040 | in | A space between `tel:` and the number (`tel: +49`, `Tel: +49 30 1234567`) prevents the ... | pass 2 | pass 2 | pass 2 | · | · | · | · |
| R-041 | in | Only the URL field of an entry has `tel:` links; the title, the user name, the notes an... | pass 5 | pass 5 | pass 5 | · | · | not run | · |
| R-042 | in | A `tel:` value in a protected field is not linked, and the value stays hidden. | pass 1 | pass 1 | pass 1 | · | · | not run | · |
| R-043 | in | A `tel:` value followed by a right-to-left override character (U+202E) is not linked. | pass 1 | **fail 1/1** D-017 | pass 1 | · | · | · | · |
| R-044 | in | A left-to-right embedding character (U+202A) after the number is not part of what is ha... | pass 1 | pass 1 | pass 1 | · | · | not run | · |
| R-045 | in | A bidirectional isolate or mark inside a number ends the link at that character. | pass 2 | pass 2 | pass 2 | · | · | · | · |
| R-046 | in | Leaving an entry and opening it again shows the same links. | · | · | · | · | · | not run | · |
| R-047 | in | Editing an entry shows a plain text field with the full text, `tel:` included, and no u... | · | · | · | · | · | not run | · |
| R-048 | in | The copy button next to the field copies the whole value, `tel:` included. | · | · | · | · | · | not run | · |
| R-049 | in | Viewing, tapping or long-pressing never changes the stored text. | · | · | · | · | · | not run | · |
| R-050 | in | Web links and e-mail links in the URL field (`https://example.com`, `mailto:info@exampl... | · | · | · | · | · | not run | · |
| R-051 | in | The URL field accepts a `tel:` value, and no message that the URL is invalid appears. | · | · | · | · | · | not run | · |
| R-052 | in | On a phone with several dialers or with none, Android chooses the app that answers, and... | · | · | · | · | · | not run | · |
| R-053 | in | An empty URL field has no link and causes no error. | pass 2 | pass 2 | pass 2 | · | · | · | · |
| R-054 | out | A value with `sms:` or `callto:` is not turned into a phone link by this feature. | pass 2 | pass 2 | pass 2 | · | · | · | · |
| R-055 | out | A number with spaces between its digit groups (`tel:+49 30 1234567`) is one link, and t... | **fail 3/3** (boundary) | **fail 3/3** (boundary) | **fail 3/3** (boundary) | · | · | · | · |
| R-056 | out | A number with `(0)` in an international number (`tel:+49 (0) 30 1234567`) is one link, ... | **fail 2/2** (boundary) | **fail 2/2** (boundary) | **fail 2/2** (boundary) | · | · | · | · |
| R-057 | out | A number written with slashes (`tel:030/1234567`) is one link, and the dialer receives ... | **fail 2/2** (boundary) | **fail 2/2** (boundary) | **fail 2/2** (boundary) | · | · | · | · |
| R-058 | out | A number written with Arabic-Indic digits is one link, and the dialer receives ASCII di... | **fail 1/1** (boundary) | **fail 1/1** (boundary) | **fail 1/1** (boundary) | · | · | · | · |
| R-059 | out | A no-break space between digit groups is treated like an ordinary space. | **fail 1/1** (boundary) | **fail 1/1** (boundary) | **fail 1/1** (boundary) | · | · | · | · |
| R-060 | out | A tab between digit groups is treated like an ordinary space. | **fail 1/1** (boundary) | **fail 1/1** (boundary) | **fail 1/1** (boundary) | · | · | · | · |
| R-061 | in | A bidirectional isolate character directly after the number is not part of the link. | pass 1 | pass 1 | pass 1 | · | · | · | · |
| R-062 | in | The target of the link uses the lower-case scheme `tel:`, whatever the capitalisation i... | pass 2 | pass 2 | pass 2 | · | · | · | · |

## Related

[Traceability](traceability), [Test environments](environments), [Defects](defects).
