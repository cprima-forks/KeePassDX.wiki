> **Status:** draft  
> **Run:** 2026-10-04, FP4 with Android 13, KeePassDX `cprima-fork-862f4976c-dirty`  

# Telephone links as people write them: pictures

## A valid number (RFC 3966)

- **Global:** `+`, then digits, with `-` `.` `(` `)` allowed between them. At least one digit. No spaces, no letters.
- **Local** (no `+`): valid only with a `;phone-context=` that says where it applies.
- Anything else is not a valid number. [Details](Research-RFC-3966).

The pictures behind [Tel-Link-Examples](Tel-Link-Examples). Per entry: the entry view, the dialer after a tap on the link, and a long-press on the link (the toolbar above it). A grey picture with "-" means that there is no link to press. "not tested" means that the run did not press it: the step was not run, or the run could not find the link on the screen.

## International form, written without separators

- Stored: `tel:+493023125567`
- Linked: `+493023125567`
- Tap, the dialer holds: `+493023125567`
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: `+493023125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: International form, written without separators](tel-link-examples/v-0001-view.png) | ![tap: International form, written without separators](tel-link-examples/v-0001-tap.png) | ![long-press: International form, written without separators](tel-link-examples/v-0001-longpress.png) |

## International form, written with hyphens

- Stored: `tel:+49-30-231-25567`
- Linked: `+49-30-231-25567`
- Tap, the dialer holds: `+49-30-231-25567`
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: `tel:+49-30-231-25567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: International form, written with hyphens](tel-link-examples/v-0008-view.png) | ![tap: International form, written with hyphens](tel-link-examples/v-0008-tap.png) | ![long-press: International form, written with hyphens](tel-link-examples/v-0008-longpress.png) |

## International form, written with dots

- Stored: `tel:+49.30.231.25567`
- Linked: `+49.30.231.25567`
- Tap, the dialer holds: `+49.30.231.25567`
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: `tel:+49.30.231.25567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: International form, written with dots](tel-link-examples/v-0009-view.png) | ![tap: International form, written with dots](tel-link-examples/v-0009-tap.png) | ![long-press: International form, written with dots](tel-link-examples/v-0009-longpress.png) |

## The area code in brackets, no spaces

- Stored: `tel:+49(30)231-25567`
- Linked: `+49(30)231-25567`
- Tap, the dialer holds: `+49(30)231-25567`
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: `tel:+49(30)231-25567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: The area code in brackets, no spaces](tel-link-examples/v-0010-view.png) | ![tap: The area code in brackets, no spaces](tel-link-examples/v-0010-tap.png) | ![long-press: The area code in brackets, no spaces](tel-link-examples/v-0010-longpress.png) |

## International form with spaces between the groups

- Stored: `tel:+49 30 23125567`
- Linked: `+49`
- Tap, the dialer holds: `+49`
- Dialled on the Android 9 emulator: `+49`
- Long-press selects: `+49 30 23125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: International form with spaces between the groups](tel-link-examples/v-0020-view.png) | ![tap: International form with spaces between the groups](tel-link-examples/v-0020-tap.png) | ![long-press: International form with spaces between the groups](tel-link-examples/v-0020-longpress.png) |

## International form with the national prefix (0) in brackets and spaces

- Stored: `tel:+49 (0) 30 23125567`
- Linked: `+49`
- Tap, the dialer holds: `+49`
- Dialled on the Android 9 emulator: `+49`
- Long-press selects: `tel:+49` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: International form with the national prefix (0) in brackets and spaces](tel-link-examples/v-0021-view.png) | ![tap: International form with the national prefix (0) in brackets and spaces](tel-link-examples/v-0021-tap.png) | ![long-press: International form with the national prefix (0) in brackets and spaces](tel-link-examples/v-0021-longpress.png) |

## International form with the national prefix (0) in brackets, no spaces

- Stored: `tel:+49(0)3023125567`
- Linked: `+49(0)3023125567`
- Tap, the dialer holds: `+49(0)3023125567`
- Dialled on the Android 9 emulator: `+4903023125567`
- Long-press selects: `tel:+49(0)3023125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: International form with the national prefix (0) in brackets, no spaces](tel-link-examples/v-0120-view.png) | ![tap: International form with the national prefix (0) in brackets, no spaces](tel-link-examples/v-0120-tap.png) | ![long-press: International form with the national prefix (0) in brackets, no spaces](tel-link-examples/v-0120-longpress.png) |

## National form with a slash after the area code

- Stored: `tel:030/1234567`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: National form with a slash after the area code](tel-link-examples/v-0022-view.png) | ![tap: National form with a slash after the area code](tel-link-examples/v-0022-tap.png) | ![long-press: National form with a slash after the area code](tel-link-examples/v-0022-longpress.png) |

## National form, only digits

- Stored: `tel:03023125567`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: National form, only digits](tel-link-examples/v-0095-view.png) | ![tap: National form, only digits](tel-link-examples/v-0095-tap.png) | ![long-press: National form, only digits](tel-link-examples/v-0095-longpress.png) |

## Written with the international call prefix 00

- Stored: `tel:00493023125567`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Written with the international call prefix 00](tel-link-examples/v-0122-view.png) | ![tap: Written with the international call prefix 00](tel-link-examples/v-0122-tap.png) | ![long-press: Written with the international call prefix 00](tel-link-examples/v-0122-longpress.png) |

## National form with the area code in brackets and a space

- Stored: `tel:(030) 23125567`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: National form with the area code in brackets and a space](tel-link-examples/v-0126-view.png) | ![tap: National form with the area code in brackets and a space](tel-link-examples/v-0126-tap.png) | ![long-press: National form with the area code in brackets and a space](tel-link-examples/v-0126-longpress.png) |

## International form with the trunk zero kept after the country code

- Stored: `tel:+49030231255567`
- Linked: `+49030231255567`
- Tap, the dialer holds: `+49030231255567`
- Dialled on the Android 9 emulator: `+49030231255567`
- Long-press selects: `tel:+49030231255567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: International form with the trunk zero kept after the country code](tel-link-examples/v-0125-view.png) | ![tap: International form with the trunk zero kept after the country code](tel-link-examples/v-0125-tap.png) | ![long-press: International form with the trunk zero kept after the country code](tel-link-examples/v-0125-longpress.png) |

## International form with hyphens, the number in groups of three, three and four digits

- Stored: `tel:+1-201-555-0123`
- Linked: `+1-201-555-0123`
- Tap, the dialer holds: `+1-201-555-0123`
- Dialled on the Android 9 emulator: `+12015550123`
- Long-press selects: `tel:+1-201-555-0123` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: International form with hyphens, the number in groups of three, three and four digits](tel-link-examples/v-0011-view.png) | ![tap: International form with hyphens, the number in groups of three, three and four digits](tel-link-examples/v-0011-tap.png) | ![long-press: International form with hyphens, the number in groups of three, three and four digits](tel-link-examples/v-0011-longpress.png) |

## International form with the area code in brackets and spaces

- Stored: `tel:+1 (201) 555-0100`
- Linked: `+1`
- Tap, the dialer holds: nothing happens
- Dialled on the Android 9 emulator: no call
- Long-press selects: `+1 (201) 555-0100` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: International form with the area code in brackets and spaces](tel-link-examples/v-0024-view.png) | ![tap: International form with the area code in brackets and spaces](tel-link-examples/v-0024-tap.png) | ![long-press: International form with the area code in brackets and spaces](tel-link-examples/v-0024-longpress.png) |

## An extension carried as a parameter of the link

- Stored: `tel:+4930123;ext=12`
- Linked: `+4930123`
- Tap, the dialer holds: `+4930123`
- Dialled on the Android 9 emulator: `+4930123`
- Long-press selects: `tel:+4930123;ext=12` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: An extension carried as a parameter of the link](tel-link-examples/v-0087-view.png) | ![tap: An extension carried as a parameter of the link](tel-link-examples/v-0087-tap.png) | ![long-press: An extension carried as a parameter of the link](tel-link-examples/v-0087-longpress.png) |

## An ISDN subaddress carried as a parameter of the link

- Stored: `tel:+4930123;isub=12345`
- Linked: `+4930123`
- Tap, the dialer holds: `+4930123`
- Dialled on the Android 9 emulator: `+4930123`
- Long-press selects: `+4930123` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: An ISDN subaddress carried as a parameter of the link](tel-link-examples/v-0088-view.png) | ![tap: An ISDN subaddress carried as a parameter of the link](tel-link-examples/v-0088-tap.png) | ![long-press: An ISDN subaddress carried as a parameter of the link](tel-link-examples/v-0088-longpress.png) |

## A comma after the number: a pause, then the extension digits

- Stored: `tel:+493023125567,12`
- Linked: `+493023125567`
- Tap, the dialer holds: not tested
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: not tested

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A comma after the number: a pause, then the extension digits](tel-link-examples/v-0123-view.png) | ![tap: A comma after the number: a pause, then the extension digits](tel-link-examples/v-0123-tap.png) | ![long-press: A comma after the number: a pause, then the extension digits](tel-link-examples/v-0123-longpress.png) |

## An extension written as a last group of the number

- Stored: `tel:+49-30-2312-5567-12`
- Linked: `+49-30-2312-5567-12`
- Tap, the dialer holds: `+49-30-2312-5567-12`
- Dialled on the Android 9 emulator: `+49302312556712`
- Long-press selects: `tel:+49-30-2312-5567-12` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: An extension written as a last group of the number](tel-link-examples/v-0124-view.png) | ![tap: An extension written as a last group of the number](tel-link-examples/v-0124-tap.png) | ![long-press: An extension written as a last group of the number](tel-link-examples/v-0124-longpress.png) |

## A number with an extension inside a sentence

- Stored: `Call tel:+4930123;ext=12 now`
- Linked: `+4930123`
- Tap, the dialer holds: `+4930123`
- Dialled on the Android 9 emulator: `+4930123`
- Long-press selects: `tel:+4930123;ext=12` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number with an extension inside a sentence](tel-link-examples/v-0090-view.png) | ![tap: A number with an extension inside a sentence](tel-link-examples/v-0090-tap.png) | ![long-press: A number with an extension inside a sentence](tel-link-examples/v-0090-longpress.png) |

## Both parameters in one link: not allowed by the standard

- Stored: `tel:+4930123;ext=12;isub=3`
- Linked: `+4930123`
- Tap, the dialer holds: not tested
- Dialled on the Android 9 emulator: `+4930123`
- Long-press selects: not tested

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Both parameters in one link: not allowed by the standard](tel-link-examples/v-0089-view.png) | ![tap: Both parameters in one link: not allowed by the standard](tel-link-examples/v-0089-tap.png) | ![long-press: Both parameters in one link: not allowed by the standard](tel-link-examples/v-0089-longpress.png) |

## A local number with an extension and the context of its country

- Stored: `tel:03023125567;ext=12;phone-context=+49`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A local number with an extension and the context of its country](tel-link-examples/v-0091-view.png) | ![tap: A local number with an extension and the context of its country](tel-link-examples/v-0091-tap.png) | ![long-press: A local number with an extension and the context of its country](tel-link-examples/v-0091-longpress.png) |

## A local number with the context of its country

- Stored: `tel:03023125567;phone-context=+49`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A local number with the context of its country](tel-link-examples/v-0092-view.png) | ![tap: A local number with the context of its country](tel-link-examples/v-0092-tap.png) | ![long-press: A local number with the context of its country](tel-link-examples/v-0092-longpress.png) |

## An internal number with the domain of the company as its context

- Stored: `tel:7042;phone-context=example.com`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: An internal number with the domain of the company as its context](tel-link-examples/v-0093-view.png) | ![tap: An internal number with the domain of the company as its context](tel-link-examples/v-0093-tap.png) | ![long-press: An internal number with the domain of the company as its context](tel-link-examples/v-0093-longpress.png) |

## An emergency number with the context of its country

- Stored: `tel:112;phone-context=+49`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: An emergency number with the context of its country](tel-link-examples/v-0094-view.png) | ![tap: An emergency number with the context of its country](tel-link-examples/v-0094-tap.png) | ![long-press: An emergency number with the context of its country](tel-link-examples/v-0094-longpress.png) |

## The three-digit emergency number 112, written alone

- Stored: `tel:112`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: The three-digit emergency number 112, written alone](tel-link-examples/v-0096-view.png) | ![tap: The three-digit emergency number 112, written alone](tel-link-examples/v-0096-tap.png) | ![long-press: The three-digit emergency number 112, written alone](tel-link-examples/v-0096-longpress.png) |

## The three-digit emergency number 911, written alone

- Stored: `tel:911`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: The three-digit emergency number 911, written alone](tel-link-examples/v-0097-view.png) | ![tap: The three-digit emergency number 911, written alone](tel-link-examples/v-0097-tap.png) | ![long-press: The three-digit emergency number 911, written alone](tel-link-examples/v-0097-longpress.png) |

## A four digit service number, written alone

- Stored: `tel:4711`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A four digit service number, written alone](tel-link-examples/v-0098-view.png) | ![tap: A four digit service number, written alone](tel-link-examples/v-0098-tap.png) | ![long-press: A four digit service number, written alone](tel-link-examples/v-0098-longpress.png) |

## A number inside text, followed by opening hours in brackets

- Stored: `Hotline: tel:+493023125567 (Mo–Fr 8–18 Uhr)`
- Linked: `+493023125567`
- Tap, the dialer holds: `+493023125567`
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: `+493023125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number inside text, followed by opening hours in brackets](tel-link-examples/v-0038-view.png) | ![tap: A number inside text, followed by opening hours in brackets](tel-link-examples/v-0038-tap.png) | ![long-press: A number inside text, followed by opening hours in brackets](tel-link-examples/v-0038-longpress.png) |

## Two numbers in one field, each with its label

- Stored: `Büro tel:+493023125567, Mobil tel:+491713920012`
- Linked: `+493023125567`, `+491713920012`
- Tap, the dialer holds: `+493023125567`
- Dialled on the Android 9 emulator: `+493023125567`, `+491713920012`
- Long-press selects: `+493023125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Two numbers in one field, each with its label](tel-link-examples/v-0043-view.png) | ![tap: Two numbers in one field, each with its label](tel-link-examples/v-0043-tap.png) | ![long-press: Two numbers in one field, each with its label](tel-link-examples/v-0043-longpress.png) |

## A number followed by a web address

- Stored: `tel:+493023125509 https://example.com`
- Linked: `+493023125509`
- Tap, the dialer holds: `+493023125509`
- Dialled on the Android 9 emulator: `+493023125509`
- Long-press selects: `+493023125509` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number followed by a web address](tel-link-examples/v-0045-view.png) | ![tap: A number followed by a web address](tel-link-examples/v-0045-tap.png) | ![long-press: A number followed by a web address](tel-link-examples/v-0045-longpress.png) |

## A web address followed by a number

- Stored: `https://example.com/a tel:+493023125508`
- Linked: `+493023125508`
- Tap, the dialer holds: `+493023125508`
- Dialled on the Android 9 emulator: `+493023125508`
- Long-press selects: `+493023125508` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A web address followed by a number](tel-link-examples/v-0044-view.png) | ![tap: A web address followed by a number](tel-link-examples/v-0044-tap.png) | ![long-press: A web address followed by a number](tel-link-examples/v-0044-longpress.png) |

## An e-mail address followed by a number

- Stored: `a@example.com tel:+493023125510`
- Linked: `+493023125510`
- Tap, the dialer holds: not tested
- Dialled on the Android 9 emulator: `+493023125510`
- Long-press selects: not tested

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: An e-mail address followed by a number](tel-link-examples/v-0046-view.png) | ![tap: An e-mail address followed by a number](tel-link-examples/v-0046-tap.png) | ![long-press: An e-mail address followed by a number](tel-link-examples/v-0046-longpress.png) |

## A number inside a short sentence

- Stored: `call tel:+4930123 now`
- Linked: `+4930123`
- Tap, the dialer holds: `+4930123`
- Dialled on the Android 9 emulator: `+4930123`
- Long-press selects: `tel:+4930123` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number inside a short sentence](tel-link-examples/v-0037-view.png) | ![tap: A number inside a short sentence](tel-link-examples/v-0037-tap.png) | ![long-press: A number inside a short sentence](tel-link-examples/v-0037-longpress.png) |

## A number in round brackets

- Stored: `(tel:+493023125567)`
- Linked: `+493023125567)`
- Tap, the dialer holds: not tested
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: not tested

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number in round brackets](tel-link-examples/v-0031-view.png) | ![tap: A number in round brackets](tel-link-examples/v-0031-tap.png) | ![long-press: A number in round brackets](tel-link-examples/v-0031-longpress.png) |

## A number in quotation marks

- Stored: `"tel:+493023125502"`
- Linked: `+493023125502`
- Tap, the dialer holds: not tested
- Dialled on the Android 9 emulator: `+493023125502`
- Long-press selects: not tested

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number in quotation marks](tel-link-examples/v-0032-view.png) | ![tap: A number in quotation marks](tel-link-examples/v-0032-tap.png) | ![long-press: A number in quotation marks](tel-link-examples/v-0032-longpress.png) |

## A number at the end of a sentence

- Stored: `tel:+49301234567.`
- Linked: `+49301234567.`
- Tap, the dialer holds: `+49301234567.`
- Dialled on the Android 9 emulator: `+49301234567`
- Long-press selects: `+49301234567.` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number at the end of a sentence](tel-link-examples/v-0028-view.png) | ![tap: A number at the end of a sentence](tel-link-examples/v-0028-tap.png) | ![long-press: A number at the end of a sentence](tel-link-examples/v-0028-longpress.png) |

## A number followed by a comma in a list

- Stored: `tel:+493023125567,`
- Linked: `+493023125567`
- Tap, the dialer holds: `+493023125567`
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: `+493023125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number followed by a comma in a list](tel-link-examples/v-0029-view.png) | ![tap: A number followed by a comma in a list](tel-link-examples/v-0029-tap.png) | ![long-press: A number followed by a comma in a list](tel-link-examples/v-0029-longpress.png) |

## A number followed by an emoji

- Stored: `tel:+4930123😀`
- Linked: `+4930123`
- Tap, the dialer holds: `+4930123`
- Dialled on the Android 9 emulator: `+4930123`
- Long-press selects: `tel:+4930123` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number followed by an emoji](tel-link-examples/v-0035-view.png) | ![tap: A number followed by an emoji](tel-link-examples/v-0035-tap.png) | ![long-press: A number followed by an emoji](tel-link-examples/v-0035-longpress.png) |

## A number with a line break inside it

- Stored: `tel:+493023125503<U+000A>301234`
- Linked: `+493023125503`
- Tap, the dialer holds: `+493023125503`
- Dialled on the Android 9 emulator: `+493023125503`
- Long-press selects: `tel:+493023125503` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number with a line break inside it](tel-link-examples/v-0039-view.png) | ![tap: A number with a line break inside it](tel-link-examples/v-0039-tap.png) | ![long-press: A number with a line break inside it](tel-link-examples/v-0039-longpress.png) |

## The prefix in capital letters

- Stored: `TEL:+493023125567`
- Linked: `+493023125567`
- Tap, the dialer holds: `+493023125567`
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: `+493023125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: The prefix in capital letters](tel-link-examples/v-0005-view.png) | ![tap: The prefix in capital letters](tel-link-examples/v-0005-tap.png) | ![long-press: The prefix in capital letters](tel-link-examples/v-0005-longpress.png) |

## The prefix with a capital first letter

- Stored: `Tel:+493023125567`
- Linked: `+493023125567`
- Tap, the dialer holds: not tested
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: not tested

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: The prefix with a capital first letter](tel-link-examples/v-0006-view.png) | ![tap: The prefix with a capital first letter](tel-link-examples/v-0006-tap.png) | ![long-press: The prefix with a capital first letter](tel-link-examples/v-0006-longpress.png) |

## A plus and a country code, no number

- Stored: `tel:+1`
- Linked: `+1`
- Tap, the dialer holds: `+1`
- Dialled on the Android 9 emulator: no call
- Long-press selects: `tel:+1` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A plus and a country code, no number](tel-link-examples/v-0003-view.png) | ![tap: A plus and a country code, no number](tel-link-examples/v-0003-tap.png) | ![long-press: A plus and a country code, no number](tel-link-examples/v-0003-longpress.png) |

## More digits than a telephone number can have

- Stored: `tel:+123456789012345678901234567890`
- Linked: `+123456789012345678901234567890`
- Tap, the dialer holds: `+123456789012345678901234567890`
- Dialled on the Android 9 emulator: `+123456789012345`
- Long-press selects: `tel:+123456789012345678901234567890` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: More digits than a telephone number can have](tel-link-examples/v-0004-view.png) | ![tap: More digits than a telephone number can have](tel-link-examples/v-0004-tap.png) | ![long-press: More digits than a telephone number can have](tel-link-examples/v-0004-longpress.png) |

## A plus followed by zero: no country starts with 0

- Stored: `tel:+03023125567`
- Linked: `+03023125567`
- Tap, the dialer holds: `+03023125567`
- Dialled on the Android 9 emulator: `+03023125567`
- Long-press selects: `+03023125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A plus followed by zero: no country starts with 0](tel-link-examples/v-0007-view.png) | ![tap: A plus followed by zero: no country starts with 0](tel-link-examples/v-0007-tap.png) | ![long-press: A plus followed by zero: no country starts with 0](tel-link-examples/v-0007-longpress.png) |

## Two plus signs

- Stored: `tel:++49`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Two plus signs](tel-link-examples/v-0017-view.png) | ![tap: Two plus signs](tel-link-examples/v-0017-tap.png) | ![long-press: Two plus signs](tel-link-examples/v-0017-longpress.png) |

## The plus written as %2B, as in a web address

- Stored: `tel:%2B49301234`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: The plus written as %2B, as in a web address](tel-link-examples/v-0019-view.png) | ![tap: The plus written as %2B, as in a web address](tel-link-examples/v-0019-tap.png) | ![long-press: The plus written as %2B, as in a web address](tel-link-examples/v-0019-longpress.png) |

## The plus written as a full width character

- Stored: `tel:＋49301234`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: The plus written as a full width character](tel-link-examples/v-0018-view.png) | ![tap: The plus written as a full width character](tel-link-examples/v-0018-tap.png) | ![long-press: The plus written as a full width character](tel-link-examples/v-0018-longpress.png) |

## An invisible control character after the number

- Stored: `tel:+4930123<U+202E>`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: An invisible control character after the number](tel-link-examples/v-0099-view.png) | ![tap: An invisible control character after the number](tel-link-examples/v-0099-tap.png) | ![long-press: An invisible control character after the number](tel-link-examples/v-0099-longpress.png) |

## A no-break space inside the number

- Stored: `tel:+49<U+00A0>301234`
- Linked: `+49`
- Tap, the dialer holds: `+49`
- Dialled on the Android 9 emulator: `+49`
- Long-press selects: `tel:+49` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A no-break space inside the number](tel-link-examples/v-0104-view.png) | ![tap: A no-break space inside the number](tel-link-examples/v-0104-tap.png) | ![long-press: A no-break space inside the number](tel-link-examples/v-0104-longpress.png) |

## A tab inside the number

- Stored: `tel:+49<U+0009>301234`
- Linked: `+49`
- Tap, the dialer holds: nothing happens
- Dialled on the Android 9 emulator: `+49`
- Long-press selects: `301234` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A tab inside the number](tel-link-examples/v-0105-view.png) | ![tap: A tab inside the number](tel-link-examples/v-0105-tap.png) | ![long-press: A tab inside the number](tel-link-examples/v-0105-longpress.png) |
