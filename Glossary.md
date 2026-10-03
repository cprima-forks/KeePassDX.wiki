> **Status:** draft  
> **Audience:** KeePassDX maintainers now; users later  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#2](https://github.com/cprima-forks/KeePassDX/issues/2)

The terms of the standards used on these pages, kept to the minimum. Each meaning is taken from the standard named in the last column.

| Term | Meaning | Source |
|---|---|---|
| `tel` URI | A web-style address that names a telephone number, for example `tel:+49277471550`. It names the number; it does not say how to reach it. | RFC 3966, section 1 |
| global number | A number that starts with `+` and is made of a country code and a national number. It means the same everywhere. | RFC 3966, section 5.1.4 |
| local number | A number that is unique only within an area or part of a network, such as a PBX, a state or a country. It has no `+`. | RFC 3966, section 5.1.5 |
| `phone-context` | The parameter that says where a local number is unique. Its value is a domain name or a number that starts with `+`. A local number must have one. | RFC 3966, section 5.1.5 |
| visual separator | A character that only makes a number easier to read and is ignored when dialling: `-`, `.`, `(` and `)`. A space is not one. | RFC 3966, section 5.1.1 |
| `ext` | The parameter that holds an extension behind a private branch exchange (`;ext=12`). | RFC 3966, section 5.2 |
| `isub` | The parameter that holds an ISDN subaddress (`;isub=12345`). A `tel` URI cannot hold both `ext` and `isub`. | RFC 3966, section 5.2 |
| dial string | The digits, symbols and pauses a person enters on a phone. The RFC leaves them out of its scope. | RFC 3966, section 1 |
| country code, national number | A global number is made of a country code (CC) and a national number (NSN). | RFC 3966, section 5.1.4 |
| trunk prefix, trunk code | The digits dialled before a national number. In national notation E.123 encloses them in brackets, "to remind the user not to dial the enclosed digits for calls within the same numbering area". Brackets are not allowed in an international number. | ITU-T E.123, 7.2 |
| `Linkify` | The Android class that finds text and turns it into link spans. A pattern based call adds links for one regular expression; a mask based call finds web addresses, e-mail addresses and phone numbers and removes existing links first. | Android `Linkify.java`; see [Research-Android-Linkify](Research-Android-Linkify) |
| `MatchFilter` | A `Linkify` callback that decides for each match whether it becomes a link. | Android `Linkify.java` |
| `URLSpan` | The text span that makes a part of a text a link and holds the link target. | Android |
| TextClassifier, smart selection | The Android system service that, on a long-press, may replace the selection with what it recognises (a phone number, a web address) and supplies the toolbar actions such as *Call*. | Android `SelectionActionModeHelper.java`; see [Research-Android-Linkify](Research-Android-Linkify) |
| E.123 | The ITU-T recommendation for how to write telephone numbers in print. It uses spaces to group the digits of an international number and brackets in national numbers. | ITU-T E.123; read in full, see [Research-E123](Research-E123) |
| E.164 | The ITU-T recommendation for the international numbering plan. A global number in RFC 3966 is built as E.164 and E.123 say. | ITU-T E.164; not read, named by RFC 3966 |

Related: [Research-RFC-3966](Research-RFC-3966), [Research-E123](Research-E123), [Research-Android-Linkify](Research-Android-Linkify).
