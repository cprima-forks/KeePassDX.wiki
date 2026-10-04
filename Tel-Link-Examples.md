> **Status:** draft  
> **Run:** 2026-10-04, FP4 with Android 13, KeePassDX `cprima-fork-862f4976c-dirty`  

# Telephone links as people write them

What KeePassDX does with a telephone number in the URL field, for the ways people really write one. Every row is a fictional address-book entry in the database `tel-link-examples.kdbx`; the second column is exactly the stored text. The other columns are what the phone showed in an automatic run:

- **Linked**: the text that KeePassDX underlines as a `tel:` link.
- **Tap**: the number the dialer holds after a tap on the link. "nothing happens": the tap stayed in KeePassDX.
- **Long-press**: the text that a long-press selects and copies, and whether Android offers *Call* in the toolbar.
- **Dialled (Android 9 emulator)**: the number that the telephony of an emulator passes to its simulated modem when the link is dialled. This shows what the dialer does with hyphens, dots and brackets; it is another dialer than the one of the phone, and no call leaves the computer.

| What it shows | Stored text | Linked | Tap: the dialer holds | Dialled (emulator) | Long-press: selected | *Call* offered |
|---|---|---|---|---|---|---|
| Germany, international form, written without separators | `tel:+493023125567` | `+493023125567` | `+493023125567` | `+493023125567` | `+493023125567` | yes |
| Germany, international form, written with hyphens | `tel:+49-30-231-25567` | `+49-30-231-25567` | `+49-30-231-25567` | `+493023125567` | `tel:+49-30-231-25567` | yes |
| Germany, international form, written with dots | `tel:+49.30.231.25567` | `+49.30.231.25567` | `+49.30.231.25567` | `+493023125567` | `tel:+49.30.231.25567` | yes |
| Germany, the area code in brackets, no spaces | `tel:+49(30)231-25567` | `+49(30)231-25567` | `+49(30)231-25567` | `+493023125567` | `tel:+49(30)231-25567` | yes |
| Germany, international form with spaces between the groups | `tel:+49 30 23125567` | `+49` | `+49` | `+49` | `+49 30 23125567` | yes |
| Germany, international form with the national prefix (0) in brackets and spaces | `tel:+49 (0) 30 23125567` | `+49` | `+49` | `+49` | `tel:+49` | no |
| Germany, international form with the national prefix (0) in brackets, no spaces | `tel:+49(0)3023125567` | `+49(0)3023125567` | `+49(0)3023125567` | `+4903023125567` | `tel:+49(0)3023125567` | yes |
| Germany, national form with a slash after the area code | `tel:030/1234567` | no link | - | - | - |  |
| Germany, national form, only digits | `tel:03023125567` | no link | - | - | - |  |
| Germany, written with the international call prefix 00 | `tel:00493023125567` | no link | - | - | - |  |
| Germany, national form with the area code in brackets and a space | `tel:(030) 23125567` | no link | - | - | - |  |
| Germany, international form with the trunk zero kept after the country code | `tel:+49030231255567` | `+49030231255567` | `+49030231255567` | `+49030231255567` | `tel:+49030231255567` | yes |
| USA, international form with hyphens | `tel:+1-201-555-0123` | `+1-201-555-0123` | `+1-201-555-0123` | `+12015550123` | `tel:+1-201-555-0123` | yes |
| USA, international form with the area code in brackets and spaces | `tel:+1 (201) 555-0100` | `+1` | nothing happens | no call | `+1 (201) 555-0100` | yes |
| An extension carried as a parameter of the link | `tel:+4930123;ext=12` | `+4930123` | `+4930123` | `+4930123` | `tel:+4930123;ext=12` | no |
| An ISDN subaddress carried as a parameter of the link | `tel:+4930123;isub=12345` | `+4930123` | `+4930123` | `+4930123` | `+4930123` | yes |
| A comma after the number: a pause, then the extension digits | `tel:+493023125567,12` | `+493023125567` | not tested | `+493023125567` | not tested |  |
| An extension written as a last group of the number | `tel:+49-30-2312-5567-12` | `+49-30-2312-5567-12` | `+49-30-2312-5567-12` | `+49302312556712` | `tel:+49-30-2312-5567-12` | no |
| A number with an extension inside a sentence | `Call tel:+4930123;ext=12 now` | `+4930123` | `+4930123` | `+4930123` | `tel:+4930123;ext=12` | no |
| Both parameters in one link: not allowed by the standard | `tel:+4930123;ext=12;isub=3` | `+4930123` | not tested | `+4930123` | not tested |  |
| A local number with an extension and the context of its country | `tel:03023125567;ext=12;phone-context=+49` | no link | - | - | - |  |
| A local number with the context of its country | `tel:03023125567;phone-context=+49` | no link | - | - | - |  |
| An internal number with the domain of the company as its context | `tel:7042;phone-context=example.com` | no link | - | - | - |  |
| An emergency number with the context of its country | `tel:112;phone-context=+49` | no link | - | - | - |  |
| The European emergency number, written alone | `tel:112` | no link | - | - | - |  |
| The emergency number of the USA, written alone | `tel:911` | no link | - | - | - |  |
| A four digit service number, written alone | `tel:4711` | no link | - | - | - |  |
| A number inside text, followed by opening hours in brackets | `Hotline: tel:+493023125567 (Mo–Fr 8–18 Uhr)` | `+493023125567` | `+493023125567` | `+493023125567` | `+493023125567` | yes |
| Two numbers in one field, each with its label | `Büro tel:+493023125567, Mobil tel:+491713920012` | `+493023125567`, `+491713920012` | `+493023125567` | `+493023125567`, `+491713920012` | `+493023125567` | yes |
| A number followed by a web address | `tel:+493023125509 https://example.com` | `+493023125509` | `+493023125509` | `+493023125509` | `+493023125509` | yes |
| A web address followed by a number | `https://example.com/a tel:+493023125508` | `+493023125508` | `+493023125508` | `+493023125508` | `+493023125508` | yes |
| An e-mail address followed by a number | `a@example.com tel:+493023125510` | `+493023125510` | not tested | `+493023125510` | not tested |  |
| A number inside a short sentence | `call tel:+4930123 now` | `+4930123` | `+4930123` | `+4930123` | `tel:+4930123` | no |
| A number in round brackets | `(tel:+493023125567)` | `+493023125567)` | not tested | `+493023125567` | not tested |  |
| A number in quotation marks | `"tel:+493023125502"` | `+493023125502` | not tested | `+493023125502` | not tested |  |
| A number at the end of a sentence | `tel:+49301234567.` | `+49301234567.` | `+49301234567.` | `+49301234567` | `+49301234567.` | yes |
| A number followed by a comma in a list | `tel:+493023125567,` | `+493023125567` | `+493023125567` | `+493023125567` | `+493023125567` | yes |
| A number followed by an emoji | `tel:+4930123😀` | `+4930123` | `+4930123` | `+4930123` | `tel:+4930123` | no |
| A number with a line break inside it | `tel:+493023125503<U+000A>301234` | `+493023125503` | `+493023125503` | `+493023125503` | `tel:+493023125503` | yes |
| The prefix in capital letters | `TEL:+493023125567` | `+493023125567` | `+493023125567` | `+493023125567` | `+493023125567` | yes |
| The prefix with a capital first letter | `Tel:+493023125567` | `+493023125567` | not tested | `+493023125567` | not tested |  |
| A plus and a country code, no number | `tel:+1` | `+1` | `+1` | no call | `tel:+1` | no |
| More digits than a telephone number can have | `tel:+123456789012345678901234567890` | `+123456789012345678901234567890` | `+123456789012345678901234567890` | `+123456789012345` | `tel:+123456789012345678901234567890` | no |
| A plus followed by zero: no country starts with 0 | `tel:+03023125567` | `+03023125567` | `+03023125567` | `+03023125567` | `+03023125567` | yes |
| Two plus signs | `tel:++49` | no link | - | - | - |  |
| The plus written as %2B, as in a web address | `tel:%2B49301234` | no link | - | - | - |  |
| The plus written as a full width character | `tel:＋49301234` | no link | - | - | - |  |
| An invisible control character after the number | `tel:+4930123<U+202E>` | no link | - | - | - |  |
| A no-break space inside the number | `tel:+49<U+00A0>301234` | `+49` | `+49` | `+49` | `tel:+49` | no |
| A tab inside the number | `tel:+49<U+0009>301234` | `+49` | nothing happens | `+49` | `301234` | yes |

"not read": the run could not read the value on the screen. "not tested": the step was not run for that entry, or the run could not find the link on the screen and so did not press it. "-": there is no link, so there is nothing to tap or select.
