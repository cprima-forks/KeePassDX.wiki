> **Status:** draft  
> **Run:** 2026-10-04, FP4 with Android 13, KeePassDX `cprima-fork-862f4976c-dirty`  

# Telephone links as people write them: pictures

The pictures behind [Tel-Link-Examples](Tel-Link-Examples). Per entry: the entry view, the dialer after a tap on the link, and a long-press on the link (the toolbar above it). A grey picture with "-" means that there is no link to press. "not tested" means that the run did not press it: the step was not run, or the run could not find the link on the screen.

## Germany, international form, written without separators

- Stored: `tel:+493023125567`
- Linked: `+493023125567`
- Tap, the dialer holds: `+493023125567`
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: `+493023125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Germany, international form, written without separators](tel-link-examples/hotel-lindenhof-front-desk-view.png) | ![tap: Germany, international form, written without separators](tel-link-examples/hotel-lindenhof-front-desk-tap.png) | ![long-press: Germany, international form, written without separators](tel-link-examples/hotel-lindenhof-front-desk-longpress.png) |

## Germany, international form, written with hyphens

- Stored: `tel:+49-30-231-25567`
- Linked: `+49-30-231-25567`
- Tap, the dialer holds: `+49-30-231-25567`
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: `tel:+49-30-231-25567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Germany, international form, written with hyphens](tel-link-examples/praxis-dr-beispiel-view.png) | ![tap: Germany, international form, written with hyphens](tel-link-examples/praxis-dr-beispiel-tap.png) | ![long-press: Germany, international form, written with hyphens](tel-link-examples/praxis-dr-beispiel-longpress.png) |

## Germany, international form, written with dots

- Stored: `tel:+49.30.231.25567`
- Linked: `+49.30.231.25567`
- Tap, the dialer holds: `+49.30.231.25567`
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: `tel:+49.30.231.25567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Germany, international form, written with dots](tel-link-examples/buchhandlung-sonnenschein-view.png) | ![tap: Germany, international form, written with dots](tel-link-examples/buchhandlung-sonnenschein-tap.png) | ![long-press: Germany, international form, written with dots](tel-link-examples/buchhandlung-sonnenschein-longpress.png) |

## Germany, the area code in brackets, no spaces

- Stored: `tel:+49(30)231-25567`
- Linked: `+49(30)231-25567`
- Tap, the dialer holds: `+49(30)231-25567`
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: `tel:+49(30)231-25567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Germany, the area code in brackets, no spaces](tel-link-examples/taxi-musterstadt-view.png) | ![tap: Germany, the area code in brackets, no spaces](tel-link-examples/taxi-musterstadt-tap.png) | ![long-press: Germany, the area code in brackets, no spaces](tel-link-examples/taxi-musterstadt-longpress.png) |

## Germany, international form with spaces between the groups

- Stored: `tel:+49 30 23125567`
- Linked: `+49`
- Tap, the dialer holds: `+49`
- Dialled on the Android 9 emulator: `+49`
- Long-press selects: `+49 30 23125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Germany, international form with spaces between the groups](tel-link-examples/stadtwerke-hotline-view.png) | ![tap: Germany, international form with spaces between the groups](tel-link-examples/stadtwerke-hotline-tap.png) | ![long-press: Germany, international form with spaces between the groups](tel-link-examples/stadtwerke-hotline-longpress.png) |

## Germany, international form with the national prefix (0) in brackets and spaces

- Stored: `tel:+49 (0) 30 23125567`
- Linked: `+49`
- Tap, the dialer holds: `+49`
- Dialled on the Android 9 emulator: `+49`
- Long-press selects: `tel:+49` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Germany, international form with the national prefix (0) in brackets and spaces](tel-link-examples/reisebuero-nordlicht-view.png) | ![tap: Germany, international form with the national prefix (0) in brackets and spaces](tel-link-examples/reisebuero-nordlicht-tap.png) | ![long-press: Germany, international form with the national prefix (0) in brackets and spaces](tel-link-examples/reisebuero-nordlicht-longpress.png) |

## Germany, international form with the national prefix (0) in brackets, no spaces

- Stored: `tel:+49(0)3023125567`
- Linked: `+49(0)3023125567`
- Tap, the dialer holds: `+49(0)3023125567`
- Dialled on the Android 9 emulator: `+4903023125567`
- Long-press selects: `tel:+49(0)3023125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Germany, international form with the national prefix (0) in brackets, no spaces](tel-link-examples/autohaus-weber-view.png) | ![tap: Germany, international form with the national prefix (0) in brackets, no spaces](tel-link-examples/autohaus-weber-tap.png) | ![long-press: Germany, international form with the national prefix (0) in brackets, no spaces](tel-link-examples/autohaus-weber-longpress.png) |

## Germany, national form with a slash after the area code

- Stored: `tel:030/1234567`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Germany, national form with a slash after the area code](tel-link-examples/friseur-haarscharf-view.png) | ![tap: Germany, national form with a slash after the area code](tel-link-examples/friseur-haarscharf-tap.png) | ![long-press: Germany, national form with a slash after the area code](tel-link-examples/friseur-haarscharf-longpress.png) |

## Germany, national form, only digits

- Stored: `tel:03023125567`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Germany, national form, only digits](tel-link-examples/baeckerei-korn-view.png) | ![tap: Germany, national form, only digits](tel-link-examples/baeckerei-korn-tap.png) | ![long-press: Germany, national form, only digits](tel-link-examples/baeckerei-korn-longpress.png) |

## Germany, written with the international call prefix 00

- Stored: `tel:00493023125567`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Germany, written with the international call prefix 00](tel-link-examples/nachbar-sued-view.png) | ![tap: Germany, written with the international call prefix 00](tel-link-examples/nachbar-sued-tap.png) | ![long-press: Germany, written with the international call prefix 00](tel-link-examples/nachbar-sued-longpress.png) |

## Germany, national form with the area code in brackets and a space

- Stored: `tel:(030) 23125567`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Germany, national form with the area code in brackets and a space](tel-link-examples/zahnarzt-lachen-view.png) | ![tap: Germany, national form with the area code in brackets and a space](tel-link-examples/zahnarzt-lachen-tap.png) | ![long-press: Germany, national form with the area code in brackets and a space](tel-link-examples/zahnarzt-lachen-longpress.png) |

## Germany, international form with the trunk zero kept after the country code

- Stored: `tel:+49030231255567`
- Linked: `+49030231255567`
- Tap, the dialer holds: `+49030231255567`
- Dialled on the Android 9 emulator: `+49030231255567`
- Long-press selects: `tel:+49030231255567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Germany, international form with the trunk zero kept after the country code](tel-link-examples/kanzlei-recht-und-ordnung-view.png) | ![tap: Germany, international form with the trunk zero kept after the country code](tel-link-examples/kanzlei-recht-und-ordnung-tap.png) | ![long-press: Germany, international form with the trunk zero kept after the country code](tel-link-examples/kanzlei-recht-und-ordnung-longpress.png) |

## USA, international form with hyphens

- Stored: `tel:+1-201-555-0123`
- Linked: `+1-201-555-0123`
- Tap, the dialer holds: `+1-201-555-0123`
- Dialled on the Android 9 emulator: `+12015550123`
- Long-press selects: `tel:+1-201-555-0123` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: USA, international form with hyphens](tel-link-examples/pizzeria-bella-roma-new-jersey-view.png) | ![tap: USA, international form with hyphens](tel-link-examples/pizzeria-bella-roma-new-jersey-tap.png) | ![long-press: USA, international form with hyphens](tel-link-examples/pizzeria-bella-roma-new-jersey-longpress.png) |

## USA, international form with the area code in brackets and spaces

- Stored: `tel:+1 (201) 555-0100`
- Linked: `+1`
- Tap, the dialer holds: nothing happens
- Dialled on the Android 9 emulator: no call
- Long-press selects: `+1 (201) 555-0100` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: USA, international form with the area code in brackets and spaces](tel-link-examples/diner-route-nine-view.png) | ![tap: USA, international form with the area code in brackets and spaces](tel-link-examples/diner-route-nine-tap.png) | ![long-press: USA, international form with the area code in brackets and spaces](tel-link-examples/diner-route-nine-longpress.png) |

## An extension carried as a parameter of the link

- Stored: `tel:+4930123;ext=12`
- Linked: `+4930123`
- Tap, the dialer holds: `+4930123`
- Dialled on the Android 9 emulator: `+4930123`
- Long-press selects: `tel:+4930123;ext=12` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: An extension carried as a parameter of the link](tel-link-examples/switchboard-with-extension-view.png) | ![tap: An extension carried as a parameter of the link](tel-link-examples/switchboard-with-extension-tap.png) | ![long-press: An extension carried as a parameter of the link](tel-link-examples/switchboard-with-extension-longpress.png) |

## An ISDN subaddress carried as a parameter of the link

- Stored: `tel:+4930123;isub=12345`
- Linked: `+4930123`
- Tap, the dialer holds: `+4930123`
- Dialled on the Android 9 emulator: `+4930123`
- Long-press selects: `+4930123` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: An ISDN subaddress carried as a parameter of the link](tel-link-examples/hospital-desk-with-subaddress-view.png) | ![tap: An ISDN subaddress carried as a parameter of the link](tel-link-examples/hospital-desk-with-subaddress-tap.png) | ![long-press: An ISDN subaddress carried as a parameter of the link](tel-link-examples/hospital-desk-with-subaddress-longpress.png) |

## A comma after the number: a pause, then the extension digits

- Stored: `tel:+493023125567,12`
- Linked: `+493023125567`
- Tap, the dialer holds: not tested
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: not tested

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A comma after the number: a pause, then the extension digits](tel-link-examples/office-with-pause-and-extension-view.png) | ![tap: A comma after the number: a pause, then the extension digits](tel-link-examples/office-with-pause-and-extension-tap.png) | ![long-press: A comma after the number: a pause, then the extension digits](tel-link-examples/office-with-pause-and-extension-longpress.png) |

## An extension written as a last group of the number

- Stored: `tel:+49-30-2312-5567-12`
- Linked: `+49-30-2312-5567-12`
- Tap, the dialer holds: `+49-30-2312-5567-12`
- Dialled on the Android 9 emulator: `+49302312556712`
- Long-press selects: `tel:+49-30-2312-5567-12` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: An extension written as a last group of the number](tel-link-examples/office-extension-with-hyphens-view.png) | ![tap: An extension written as a last group of the number](tel-link-examples/office-extension-with-hyphens-tap.png) | ![long-press: An extension written as a last group of the number](tel-link-examples/office-extension-with-hyphens-longpress.png) |

## A number with an extension inside a sentence

- Stored: `Call tel:+4930123;ext=12 now`
- Linked: `+4930123`
- Tap, the dialer holds: `+4930123`
- Dialled on the Android 9 emulator: `+4930123`
- Long-press selects: `tel:+4930123;ext=12` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number with an extension inside a sentence](tel-link-examples/sentence-with-extension-view.png) | ![tap: A number with an extension inside a sentence](tel-link-examples/sentence-with-extension-tap.png) | ![long-press: A number with an extension inside a sentence](tel-link-examples/sentence-with-extension-longpress.png) |

## Both parameters in one link: not allowed by the standard

- Stored: `tel:+4930123;ext=12;isub=3`
- Linked: `+4930123`
- Tap, the dialer holds: not tested
- Dialled on the Android 9 emulator: `+4930123`
- Long-press selects: not tested

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Both parameters in one link: not allowed by the standard](tel-link-examples/extension-and-subaddress-view.png) | ![tap: Both parameters in one link: not allowed by the standard](tel-link-examples/extension-and-subaddress-tap.png) | ![long-press: Both parameters in one link: not allowed by the standard](tel-link-examples/extension-and-subaddress-longpress.png) |

## A local number with an extension and the context of its country

- Stored: `tel:03023125567;ext=12;phone-context=+49`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A local number with an extension and the context of its country](tel-link-examples/office-local-number-with-context-view.png) | ![tap: A local number with an extension and the context of its country](tel-link-examples/office-local-number-with-context-tap.png) | ![long-press: A local number with an extension and the context of its country](tel-link-examples/office-local-number-with-context-longpress.png) |

## A local number with the context of its country

- Stored: `tel:03023125567;phone-context=+49`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A local number with the context of its country](tel-link-examples/local-number-with-context-view.png) | ![tap: A local number with the context of its country](tel-link-examples/local-number-with-context-tap.png) | ![long-press: A local number with the context of its country](tel-link-examples/local-number-with-context-longpress.png) |

## An internal number with the domain of the company as its context

- Stored: `tel:7042;phone-context=example.com`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: An internal number with the domain of the company as its context](tel-link-examples/company-internal-number-view.png) | ![tap: An internal number with the domain of the company as its context](tel-link-examples/company-internal-number-tap.png) | ![long-press: An internal number with the domain of the company as its context](tel-link-examples/company-internal-number-longpress.png) |

## An emergency number with the context of its country

- Stored: `tel:112;phone-context=+49`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: An emergency number with the context of its country](tel-link-examples/emergency-number-with-context-view.png) | ![tap: An emergency number with the context of its country](tel-link-examples/emergency-number-with-context-tap.png) | ![long-press: An emergency number with the context of its country](tel-link-examples/emergency-number-with-context-longpress.png) |

## The European emergency number, written alone

- Stored: `tel:112`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: The European emergency number, written alone](tel-link-examples/emergency-number-europe-view.png) | ![tap: The European emergency number, written alone](tel-link-examples/emergency-number-europe-tap.png) | ![long-press: The European emergency number, written alone](tel-link-examples/emergency-number-europe-longpress.png) |

## The emergency number of the USA, written alone

- Stored: `tel:911`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: The emergency number of the USA, written alone](tel-link-examples/emergency-number-usa-view.png) | ![tap: The emergency number of the USA, written alone](tel-link-examples/emergency-number-usa-tap.png) | ![long-press: The emergency number of the USA, written alone](tel-link-examples/emergency-number-usa-longpress.png) |

## A four digit service number, written alone

- Stored: `tel:4711`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A four digit service number, written alone](tel-link-examples/short-number-view.png) | ![tap: A four digit service number, written alone](tel-link-examples/short-number-tap.png) | ![long-press: A four digit service number, written alone](tel-link-examples/short-number-longpress.png) |

## A number inside text, followed by opening hours in brackets

- Stored: `Hotline: tel:+493023125567 (Mo–Fr 8–18 Uhr)`
- Linked: `+493023125567`
- Tap, the dialer holds: `+493023125567`
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: `+493023125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number inside text, followed by opening hours in brackets](tel-link-examples/hotline-with-opening-hours-view.png) | ![tap: A number inside text, followed by opening hours in brackets](tel-link-examples/hotline-with-opening-hours-tap.png) | ![long-press: A number inside text, followed by opening hours in brackets](tel-link-examples/hotline-with-opening-hours-longpress.png) |

## Two numbers in one field, each with its label

- Stored: `Büro tel:+493023125567, Mobil tel:+491713920012`
- Linked: `+493023125567`, `+491713920012`
- Tap, the dialer holds: `+493023125567`
- Dialled on the Android 9 emulator: `+493023125567`, `+491713920012`
- Long-press selects: `+493023125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Two numbers in one field, each with its label](tel-link-examples/two-numbers-office-and-mobile-view.png) | ![tap: Two numbers in one field, each with its label](tel-link-examples/two-numbers-office-and-mobile-tap.png) | ![long-press: Two numbers in one field, each with its label](tel-link-examples/two-numbers-office-and-mobile-longpress.png) |

## A number followed by a web address

- Stored: `tel:+493023125509 https://example.com`
- Linked: `+493023125509`
- Tap, the dialer holds: `+493023125509`
- Dialled on the Android 9 emulator: `+493023125509`
- Long-press selects: `+493023125509` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number followed by a web address](tel-link-examples/number-then-web-address-view.png) | ![tap: A number followed by a web address](tel-link-examples/number-then-web-address-tap.png) | ![long-press: A number followed by a web address](tel-link-examples/number-then-web-address-longpress.png) |

## A web address followed by a number

- Stored: `https://example.com/a tel:+493023125508`
- Linked: `+493023125508`
- Tap, the dialer holds: `+493023125508`
- Dialled on the Android 9 emulator: `+493023125508`
- Long-press selects: `+493023125508` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A web address followed by a number](tel-link-examples/web-address-then-number-view.png) | ![tap: A web address followed by a number](tel-link-examples/web-address-then-number-tap.png) | ![long-press: A web address followed by a number](tel-link-examples/web-address-then-number-longpress.png) |

## An e-mail address followed by a number

- Stored: `a@example.com tel:+493023125510`
- Linked: `+493023125510`
- Tap, the dialer holds: not tested
- Dialled on the Android 9 emulator: `+493023125510`
- Long-press selects: not tested

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: An e-mail address followed by a number](tel-link-examples/number-after-e-mail-address-view.png) | ![tap: An e-mail address followed by a number](tel-link-examples/number-after-e-mail-address-tap.png) | ![long-press: An e-mail address followed by a number](tel-link-examples/number-after-e-mail-address-longpress.png) |

## A number inside a short sentence

- Stored: `call tel:+4930123 now`
- Linked: `+4930123`
- Tap, the dialer holds: `+4930123`
- Dialled on the Android 9 emulator: `+4930123`
- Long-press selects: `tel:+4930123` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number inside a short sentence](tel-link-examples/call-now-view.png) | ![tap: A number inside a short sentence](tel-link-examples/call-now-tap.png) | ![long-press: A number inside a short sentence](tel-link-examples/call-now-longpress.png) |

## A number in round brackets

- Stored: `(tel:+493023125567)`
- Linked: `+493023125567)`
- Tap, the dialer holds: not tested
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: not tested

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number in round brackets](tel-link-examples/number-in-brackets-view.png) | ![tap: A number in round brackets](tel-link-examples/number-in-brackets-tap.png) | ![long-press: A number in round brackets](tel-link-examples/number-in-brackets-longpress.png) |

## A number in quotation marks

- Stored: `"tel:+493023125502"`
- Linked: `+493023125502`
- Tap, the dialer holds: not tested
- Dialled on the Android 9 emulator: `+493023125502`
- Long-press selects: not tested

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number in quotation marks](tel-link-examples/number-in-quotation-marks-view.png) | ![tap: A number in quotation marks](tel-link-examples/number-in-quotation-marks-tap.png) | ![long-press: A number in quotation marks](tel-link-examples/number-in-quotation-marks-longpress.png) |

## A number at the end of a sentence

- Stored: `tel:+49301234567.`
- Linked: `+49301234567.`
- Tap, the dialer holds: `+49301234567.`
- Dialled on the Android 9 emulator: `+49301234567`
- Long-press selects: `+49301234567.` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number at the end of a sentence](tel-link-examples/number-with-full-stop-view.png) | ![tap: A number at the end of a sentence](tel-link-examples/number-with-full-stop-tap.png) | ![long-press: A number at the end of a sentence](tel-link-examples/number-with-full-stop-longpress.png) |

## A number followed by a comma in a list

- Stored: `tel:+493023125567,`
- Linked: `+493023125567`
- Tap, the dialer holds: `+493023125567`
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: `+493023125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number followed by a comma in a list](tel-link-examples/number-with-comma-view.png) | ![tap: A number followed by a comma in a list](tel-link-examples/number-with-comma-tap.png) | ![long-press: A number followed by a comma in a list](tel-link-examples/number-with-comma-longpress.png) |

## A number followed by an emoji

- Stored: `tel:+4930123😀`
- Linked: `+4930123`
- Tap, the dialer holds: `+4930123`
- Dialled on the Android 9 emulator: `+4930123`
- Long-press selects: `tel:+4930123` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number followed by an emoji](tel-link-examples/number-then-emoji-view.png) | ![tap: A number followed by an emoji](tel-link-examples/number-then-emoji-tap.png) | ![long-press: A number followed by an emoji](tel-link-examples/number-then-emoji-longpress.png) |

## A number with a line break inside it

- Stored: `tel:+493023125503<U+000A>301234`
- Linked: `+493023125503`
- Tap, the dialer holds: `+493023125503`
- Dialled on the Android 9 emulator: `+493023125503`
- Long-press selects: `tel:+493023125503` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A number with a line break inside it](tel-link-examples/number-split-by-line-break-view.png) | ![tap: A number with a line break inside it](tel-link-examples/number-split-by-line-break-tap.png) | ![long-press: A number with a line break inside it](tel-link-examples/number-split-by-line-break-longpress.png) |

## The prefix in capital letters

- Stored: `TEL:+493023125567`
- Linked: `+493023125567`
- Tap, the dialer holds: `+493023125567`
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: `+493023125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: The prefix in capital letters](tel-link-examples/upper-case-tel-view.png) | ![tap: The prefix in capital letters](tel-link-examples/upper-case-tel-tap.png) | ![long-press: The prefix in capital letters](tel-link-examples/upper-case-tel-longpress.png) |

## The prefix with a capital first letter

- Stored: `Tel:+493023125567`
- Linked: `+493023125567`
- Tap, the dialer holds: not tested
- Dialled on the Android 9 emulator: `+493023125567`
- Long-press selects: not tested

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: The prefix with a capital first letter](tel-link-examples/capitalised-tel-view.png) | ![tap: The prefix with a capital first letter](tel-link-examples/capitalised-tel-tap.png) | ![long-press: The prefix with a capital first letter](tel-link-examples/capitalised-tel-longpress.png) |

## A plus and a country code, no number

- Stored: `tel:+1`
- Linked: `+1`
- Tap, the dialer holds: `+1`
- Dialled on the Android 9 emulator: no call
- Long-press selects: `tel:+1` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A plus and a country code, no number](tel-link-examples/country-code-only-view.png) | ![tap: A plus and a country code, no number](tel-link-examples/country-code-only-tap.png) | ![long-press: A plus and a country code, no number](tel-link-examples/country-code-only-longpress.png) |

## More digits than a telephone number can have

- Stored: `tel:+123456789012345678901234567890`
- Linked: `+123456789012345678901234567890`
- Tap, the dialer holds: `+123456789012345678901234567890`
- Dialled on the Android 9 emulator: `+123456789012345`
- Long-press selects: `tel:+123456789012345678901234567890` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: More digits than a telephone number can have](tel-link-examples/too-many-digits-view.png) | ![tap: More digits than a telephone number can have](tel-link-examples/too-many-digits-tap.png) | ![long-press: More digits than a telephone number can have](tel-link-examples/too-many-digits-longpress.png) |

## A plus followed by zero: no country starts with 0

- Stored: `tel:+03023125567`
- Linked: `+03023125567`
- Tap, the dialer holds: `+03023125567`
- Dialled on the Android 9 emulator: `+03023125567`
- Long-press selects: `+03023125567` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A plus followed by zero: no country starts with 0](tel-link-examples/leading-zero-country-code-view.png) | ![tap: A plus followed by zero: no country starts with 0](tel-link-examples/leading-zero-country-code-tap.png) | ![long-press: A plus followed by zero: no country starts with 0](tel-link-examples/leading-zero-country-code-longpress.png) |

## Two plus signs

- Stored: `tel:++49`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: Two plus signs](tel-link-examples/double-plus-view.png) | ![tap: Two plus signs](tel-link-examples/double-plus-tap.png) | ![long-press: Two plus signs](tel-link-examples/double-plus-longpress.png) |

## The plus written as %2B, as in a web address

- Stored: `tel:%2B49301234`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: The plus written as %2B, as in a web address](tel-link-examples/percent-encoded-plus-view.png) | ![tap: The plus written as %2B, as in a web address](tel-link-examples/percent-encoded-plus-tap.png) | ![long-press: The plus written as %2B, as in a web address](tel-link-examples/percent-encoded-plus-longpress.png) |

## The plus written as a full width character

- Stored: `tel:＋49301234`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: The plus written as a full width character](tel-link-examples/full-width-plus-view.png) | ![tap: The plus written as a full width character](tel-link-examples/full-width-plus-tap.png) | ![long-press: The plus written as a full width character](tel-link-examples/full-width-plus-longpress.png) |

## An invisible control character after the number

- Stored: `tel:+4930123<U+202E>`
- Linked: no link
- Tap, the dialer holds: -
- Dialled on the Android 9 emulator: -
- Long-press selects: -

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: An invisible control character after the number](tel-link-examples/hidden-right-to-left-control-view.png) | ![tap: An invisible control character after the number](tel-link-examples/hidden-right-to-left-control-tap.png) | ![long-press: An invisible control character after the number](tel-link-examples/hidden-right-to-left-control-longpress.png) |

## A no-break space inside the number

- Stored: `tel:+49<U+00A0>301234`
- Linked: `+49`
- Tap, the dialer holds: `+49`
- Dialled on the Android 9 emulator: `+49`
- Long-press selects: `tel:+49` (*Call* offered: no)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A no-break space inside the number](tel-link-examples/no-break-space-inside-view.png) | ![tap: A no-break space inside the number](tel-link-examples/no-break-space-inside-tap.png) | ![long-press: A no-break space inside the number](tel-link-examples/no-break-space-inside-longpress.png) |

## A tab inside the number

- Stored: `tel:+49<U+0009>301234`
- Linked: `+49`
- Tap, the dialer holds: nothing happens
- Dialled on the Android 9 emulator: `+49`
- Long-press selects: `301234` (*Call* offered: yes)

| Entry view | Tap | Long-press |
|---|---|---|
| ![view: A tab inside the number](tel-link-examples/tab-inside-view.png) | ![tap: A tab inside the number](tel-link-examples/tab-inside-tap.png) | ![long-press: A tab inside the number](tel-link-examples/tab-inside-longpress.png) |
