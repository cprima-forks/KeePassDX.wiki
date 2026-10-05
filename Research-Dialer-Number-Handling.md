> **Status:** draft  
> **Audience:** upstream  
> **Last verified:** 2026-10-05  
> **Issues:** fork #4, upstream #1852

Research notes on what Android does with the characters of a `tel:` link that are not digits, once the link has been handed to it. Nothing here is a decision or a recommendation.

Evidence: **measured** means observed in a run on one emulator, described under Method. Nothing on this page is **verified** in the Android source; the behaviour of other Android versions and of other dialers is **not measured**.

## 1. The question

KeePassDX makes a link of the number in a `tel:` value and hands the link to Android. The number in the link may still hold separators such as hyphens or brackets. The dialer's input field shows the string as it was handed over, so it does not say which number is dialled. The question is which number the telephony of Android dials from that string.

## 2. Method (measured)

- **Environment:** an Android 9 (API 28) emulator from the AOSP image, with the dialer and telecom service of that image. The modem of an emulator is simulated: no call leaves the computer. This is not the Fossify Phone that is the default dialer on the Fairphone FP4 used for the other runs.
- **Input:** the link targets that KeePassDX makes of the values of the near-life database (the spans of the LinkLab run), 50 entries, [Tel-Link-Examples](Tel-Link-Examples).
- **Procedure:** each target is handed to Android as a call (`ACTION_CALL`). The emulator console (`gsm list`) lists the call with the number that the telephony gave the modem. The call is ended at once. An emergency number is never dialled.
- **Repeat it:** `just fixture dial-out` (`cprima-fork/test-fixtures/tel/dial_out_test.py`), run 2026-10-04.

## 3. Result: what was stripped (measured)

| Link target handed over | Dialled | What happened |
|---|---|---|
| `tel:+49-30-231-25567` | `+493023125567` | hyphens stripped |
| `tel:+49.30.231.25567` | `+493023125567` | dots stripped |
| `tel:+49(30)231-25567` | `+493023125567` | brackets and hyphen stripped |
| `tel:+49301234567.` | `+49301234567` | trailing dot stripped |
| `tel:+493023125567)` | `+493023125567` | trailing closing bracket stripped |

## 4. Result: what was not stripped, or changed the number (measured)

| Link target handed over | Dialled | What happened |
|---|---|---|
| `tel:+49(0)3023125567` | `+4903023125567` | the 0 inside the brackets is kept as a digit: another number |
| `tel:+49-30-2312-5567-12` | `+49302312556712` | the last group is appended to the number |
| `tel:+123456789012345678901234567890` | `+123456789012345` | cut after 15 digits |
| `tel:+03023125567` | `+03023125567` | a leading zero after the plus is dialled as it is |
| `tel:+49030231255567` | `+49030231255567` | a zero after the country code is dialled as it is |
| `tel:+1` | no call | no digits after the country code: no call was placed |
| `tel:+49` | `+49` | a country code alone is dialled as it is |

The plus sign is kept in every row.

## 5. What did not reach the dialer

The link made by KeePassDX ends before a space, a tab, a no-break space, a line break, a semicolon (`;ext=12`, `;isub=…`) and a comma, so the part after it is not handed over and the dialer never saw those characters. A value without a plus, a second plus, `%2B`, a full-width plus and letters are not made into a link. See [Tel-Link-Examples](Tel-Link-Examples) for each case.

## 6. Not measured

- Spaces, slashes, letters, `*`, `#`, `,` and `;` handed directly to the dialer. They can be tested on the emulator with the same script.
- Other Android versions, other dialers, and the Fossify Phone on the FP4. A real call has not been placed with any of them.
- Whether a number that is dialled reaches a person: this page only says which digits were passed on.

## Related

[Tel-Link-Examples](Tel-Link-Examples), [Tel-Link-Examples-Evidence](Tel-Link-Examples-Evidence), [Research-Android-Linkify](Research-Android-Linkify), [Research-RFC-3966](Research-RFC-3966), [Test-Strategy](Test-Strategy).
