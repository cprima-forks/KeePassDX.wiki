> **Status:** proposal  
> **Audience:** KeePassDX maintainers now; users later  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#2](https://github.com/cprima-forks/KeePassDX/issues/2), fork [#10](https://github.com/cprima-forks/KeePassDX/issues/10), fork [#13](https://github.com/cprima-forks/KeePassDX/issues/13)

This page lists the behaviour expected when a phone number is stored in the URL field of an entry. The notation is [RFC 3966](Research-RFC-3966) (`tel:` followed by a number). Rows marked "later" lie outside RFC 3966 and are out of scope for now. The main later extension is support for spaces between digit groups, as used in [ITU-T E.123](Research-E123) notation.

| # | URL field | Linked text | Dialer shows | Also expected | In scope |
|---|---|---|---|---|:---:|
| 1 | `tel:+49301234567` | `+49301234567` | `+49301234567` | A tap opens the dialer; nothing is dialled. A long-press selects the number and offers *Call*. | ✓ |
| 2 | `tel:+1234567890` | `+1234567890` | `+1234567890` | A tap opens the dialer; nothing is dialled. A long-press selects the number and offers *Call*. | ✓ |
| 3 | `TEL:+49301234567`, `Tel:+49301234567` | `+49301234567` | `+49301234567` | A tap opens the dialer; nothing is dialled. A long-press selects the number and offers *Call*. | ✓ |
| 4 | `tel:+0301234567` (a zero after the plus) | `+0301234567` | `+0301234567` | A tap opens the dialer; nothing is dialled. | ✓ |
| 5 | `tel:+49-30-123-4567`, `tel:+49.30.123.4567`, `tel:+49(30)123-4567` | `+49-30-123-4567`, `+49.30.123.4567`, `+49(30)123-4567` | `+49-30-123-4567`, `+49.30.123.4567`, `+49(30)123-4567` | The whole number, with its separators, is the link. | ✓ |
| 6 | `Kundenservice (Mo–Fr 8–18 Uhr, kostenfrei): tel:+49-800-123-4567`, when the number wraps onto the next line | `+49-800-123-4567` | `+49-800-123-4567` | One continuous underline over both lines. A tap on either part opens the dialer. | ✓ |
| 7 | `tel:112`, `tel:911`, `tel:4711` | `112`, `911`, `4711` | `112`, `911`, `4711` | A tap opens the dialer with the digits. This goes beyond RFC 3966, which asks a number without `+` to carry a `phone-context`. It is accepted so that emergency numbers work. | ✓ |
| 8 | `tel:+123` | `+123` | `+123` | A long-press selects the number and offers *Call*. | ✓ |
| 9 | `tel:+49301234567.`, `tel:+49301234567,` | `+49301234567` | `+49301234567` | The full stop or the comma is not part of the link. | ✓ |
| 10 | `(tel:+49301234567)`, `"tel:+49301234567"`, `[tel:+49301234567]` | `+49301234567` | `+49301234567` | The brackets and quotation marks are not part of the link. | ✓ |
| 11 | `📞tel:+49301234567`, `tel:+49301234567😀` | `+49301234567` | `+49301234567` | The emoji is not part of the link. | ✓ |
| 12 | `Hotline: tel:+49301234567 (Mo–Fr 8–18 Uhr)` | `+49301234567` | `+49301234567` | Only the number is a link, wherever it stands in the text. | ✓ |
| 13 | `tel:+49`, a line break, `301234` | `+49` | `+49` | The link ends at the line break. | ✓ |
| 14 | `Büro tel:+49301234567, Mobil tel:+491701234567` | `+49301234567`, `+491701234567` | `+49301234567`, `+491701234567` | Both numbers are links, each separate. A long-press on one selects only that number. | ✓ |
| 15 | `https://example.com/kontakt tel:+49301234567` | `https://example.com/kontakt`, `+49301234567` | the web address to the browser; `+49301234567` in the dialer | The web address and the number are separate links. | ✓ |
| 16 | `info@example.com tel:+49301234567` | `info@example.com`, `+49301234567` | the address to the mail app; `+49301234567` in the dialer | The address and the number are separate links. | ✓ |
| 17 | `tel:+4930123;ext=12` | `+4930123;ext=12` | the number and its extension; how the extension is shown is up to the dialer | The extension is part of the link, so a tap hands it over. | ✓ |
| 18 | `tel:+4930123;isub=12345` | `+4930123;isub=12345` | the number and its subaddress; how it is shown is up to the dialer | The subaddress is part of the link, so a tap hands it over. | ✓ |
| 19 | `tel:+4930123;ext=12;isub=3` | – | – | No link. RFC 3966 does not allow `ext` and `isub` in the same `tel:` URI. | ✓ |
| 20 | `tel:tel:+49` | `+49` | `+49` | The second `tel:+49` is a link. The first `tel:` is not. | ✓ |
| 21 | `Hotel:+49301234567`, `Hotel:+4.5`, `Drittel:+3`, `xtel:+49301234567` | – | – | A word that ends in "tel" is not a phone link. No link. | ✓ |
| 22 | `Hôtel:+49` (the "o" with a combining accent) | – | – | No link. | ✓ |
| 23 | `https://example.com/hotel:+49` | `https://example.com/hotel:+49` | the web address to the browser | Only the web address is a link. Nothing inside it is a phone link. | ✓ |
| 24 | `tel:`, `tel:+`, `tel:+abc`, `tel:++49`, an empty field | – | – | No link. | ✓ |
| 25 | `+49301234567`, `030 1234567` | – | – | No link. Only `tel:` makes a number a link. | ✓ |
| 26 | `tel: +49`, `Tel: +49 30 1234567` | – | – | No link. | ✓ |
| 27 | `tel:＋49301234567` (full-width plus), `tel:%2B49301234567` | – | – | No link. | ✓ |
| 28 | `tel:+49301234567` in the title, the user name, the notes or a custom field | – | – | No link. Only the URL field has links. | ✓ |
| 29 | `tel:+49301234567` in a protected field | – | – | No link. The value stays hidden. | ✓ |
| 30 | `sms:+49301234567`, `callto:+49301234567` | – | – | Not linked by this feature. | ✗ |
| 31 | `tel:+49 30 1234567` | `+49 30 1234567` | the digits without the spaces: `+49301234567` | The whole number is a link (E.123, later). | ✗ |
| 32 | `tel:+49 (0) 30 1234567` | `+49 (0) 30 1234567` | `+49301234567` | The whole number is a link (later). The brackets and the `(0)` are not dialled; E.123 does not allow brackets in an international number. | ✗ |
| 33 | `tel:030/1234567` | `030/1234567` | `0301234567` | The whole number is a link (later). `/` is not an RFC 3966 separator; E.123 uses `/` between alternative numbers, not between digit groups. | ✗ |
| 34 | `tel:0301234567` | `0301234567` | `0301234567` | The number is a link. This goes beyond RFC 3966, which asks a local number to carry a `phone-context`; it is accepted for the same reason as for the short numbers above. | ✓ |
| 35 | `tel:0301234567;phone-context=+49`, `tel:112;phone-context=+49`, `tel:7042;phone-context=example.com` | `0301234567;phone-context=+49`, `112;phone-context=+49`, `7042;phone-context=example.com` | `0301234567`, `112`, `7042`; the context is handed over with the link | This is the RFC's own form of a local number. The context is part of the link, so a tap hands it over. | ✓ |
| 36 | `tel:+٤٩٣٠١٢٣٤٥٦٧` (Arabic-Indic digits) | `+٤٩٣٠١٢٣٤٥٦٧` | `+49301234567` | The number is a link (later). The digits are handed over as ASCII digits; RFC 3966 allows only ASCII digits. | ✗ |
| 37 | `1tel:+49`, `_tel:+49`, `-tel:+49`, `.tel:+49`, `a /tel:+49` | `+49` after `-`, `.` or `/`; no link after a letter, digit or underscore | `+49` in the same cases | A letter, digit or underscore directly before `tel:` makes it part of a word: no link. After `-`, `.`, `/` or a space the link works. | ✓ |
| 38 | `tel:+49`, a non-breaking space, `30 1234567` (as pasted from a web page) | `+49 30 1234567` | `+49301234567` | The whole number is a link (later). A non-breaking space is treated like an ordinary space. | ✗ |
| 39 | `tel:+49`, a tab, `30 1234567` | `+49 30 1234567` | `+49301234567` | The whole number is a link (later). A tab is treated like an ordinary space. | ✗ |
| 40 | `tel:+4930123`, then a right-to-left override (U+202E) | – | – | No link. | ✓ |
| 41 | `tel:+4930123`, then an embedding mark (U+202A) | `+4930123` | `+4930123` | The mark is not part of what is handed over. | ✓ |
| 42 | `tel:+49`, an isolate (U+2067), `30123`, an isolate end (U+2069); `tel:+49`, a left-to-right mark, `30123` | `+49` | `+49` | The link ends at the control character. | ✓ |
| 43 | any of the above, when I leave the entry and open it again | the same | the same | The same underline. | ✓ |
| 44 | any of the above, when I edit the entry | – | – | A plain text field with the full text, `tel:` included; no underline. | ✓ |
| 45 | any of the above, when I use the copy button next to the field | – | – | The whole value is copied, `tel:` included. | ✓ |
| 46 | any of the above, when I view, tap or long-press | – | – | The stored text is never changed. | ✓ |
| 47 | any `tel:` URI with `ext`, `isub` or `phone-context` | the number and all its parameters | the number with its parameters | The link covers the number and all its parameters, so a tap hands the complete URI to the dialer. | ✓ |
| 48 | `https://example.com`, `mailto:info@example.com` | the same as before | the same as before | Web and e-mail links work as before. | ✓ |
| 49 | `tel:+49301234567`, typed into the URL field | – | – | The field accepts it. No "Invalid URL" message. | ✓ |
| 50 | `tel:+49301234567`, on a phone with several dialers or none | `+49301234567` | `+49301234567` | Nothing is dialled until I press call. Which app answers is Android's choice. | ✓ |

"In scope" is ✓ when the behaviour belongs to this iteration, ✗ when it is out of scope for now. The selection and the toolbar of a long-press belong to Android; the app only decides what is a link.
