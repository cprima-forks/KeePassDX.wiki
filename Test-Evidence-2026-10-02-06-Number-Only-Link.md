> **Status:** draft  
> **Audience:** upstream  
> **Last verified:** 2026-10-02  
> **Issues:** fork [#9](https://github.com/cprima-forks/KeePassDX/issues/9), fork [#8](https://github.com/cprima-forks/KeePassDX/issues/8)

**Read at:** the screenshots and test reports listed below, and the state of the phone, all on 2026-10-02.

# Run 2026-10-02-06: the link covers only the number (iteration 2)

**Result.** In the URL field only the number `+1234567890` is the link; `tel:` is plain text. A long-press selects only the number, like the unchanged app 4.5.4 ([run 05](Test-Evidence-2026-10-02-05-Baseline-4-5-4-Long-Press)); with the previous build the whole `tel:+1234567890` was selected ([run 04](Test-Evidence-2026-10-02-04-Clean-Fixture#addendum-long-press-0920)). The tap, the other fields and the controls behave as before, and the link survives reopening the entry. All 35 test cases pass on the desktop JVM and on the phone. **Not captured:** what *Call* in the selection toolbar puts into the dialer.

## Run record

| | |
|---|---|
| Automated tests | desktop JVM (Robolectric, Android 34): 35 of 35 cases pass, 12:19 to 12:21. On the phone (`am instrument`, 12:25:46): `OK (35 tests)`, 1.4 s |
| Manual checks | 2026-10-02, 12:26 to 12:29 (screenshots 12:26:57 to 12:29:11) |
| Build | `freeDebug` `4.6.0_beta01`, package `com.kunzisoft.keepass.free`, built 12:24:55, installed 12:25:34 |
| APK | SHA-256 `b4a7705dbaa435952257abad19328603c669f96bf470294da3c49d3f990368c2` |
| Test APK | package `com.kunzisoft.keepass.tests`, SHA-256 `3b02380278e491c82d0e23ac1b20a08934a52f6ce1034bc7ff126003f128f69e` |
| Code state | based on commit `7685ac0d4` plus the iteration 2 changes, which were not committed yet when the run was made: the new pattern in `SpikeLinkify.kt`, the case file and its checks under `app/src/sharedTest`, the two runner classes, and nine lines in `app/build.gradle.kts` that share the test folders |
| Device | Fairphone FP4, Android 13 (API 33), `arm64-v8a` |
| Fixture | the [fixture](Test-Fixture-Tel-Kdbx) `kp-test-tel-fixture.kdbx`. Pristine (`28886359…f3be`) when checked at 12:25:46, before the run. The tester then edited and saved the entry `ctl-bare` at 12:29, after the last check (12:28:36); the file then read `4b527363…55fa` (12:29:36). It was reset to the pristine file and verified at 12:31:12 |
| Tester | the repository owner, on the device; the images were collected over adb afterwards |

## Automated tests

- The cases are in one file, `tel-link-cases.json`: 21 inputs that must work and 14 that must fail, each with the complete list of expected links and a note naming the decision or RFC section. Test code contains no `tel:` number.
- **Negative control:** with the previous pattern put back temporarily, exactly the 21 "must work" cases failed (linked text `tel:+49301234567`, expected `+49301234567`), and the 14 "must fail" cases still passed.
- **On the phone** the same file runs as an instrumented test, so the pattern is compiled and matched by the phone's own regular expression engine, which the desktop run cannot show.

## Results of the manual checks

| Check | Result | Evidence |
|---|---|---|
| `tel-url`: only the number is the link | yes; the link pixels span x=224 to 564 (3,887 px), `tel:` before them is plain. With the previous build they started at x=100 | image 2 |
| the tap opens the dialer | yes: the "Open with" sheet, then the Phone dialpad holding `+1234567890`, call button idle | images 3 and 4 |
| long-press selects | only `+1234567890`; the toolbar shows Call, Copy, Share, Select all (a partial selection) | image 5 |
| *Call* in the toolbar | **not captured** | |
| `tel-custom`, `tel-notes` | plain text | images 6 and 7 |
| `ctl-https` | the whole value is a link | image 8 |
| `ctl-mailto` | only the address is a link | image 9 |
| `ctl-bare` | plain text | image 10 |
| reopening `tel-url` | the link is still there; the view is pixel-identical to the first visit | image 11 |
| extra check by the tester: `ctl-bare` edited to `+0301234567` | still plain: a number without the `tel:` prefix is not linked | image 12 |

## Evidence

**1. Build identity** (About screen)

![About: Version 4.6.0_beta01, Build free](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-06-number-only-link/01-about-build.png)

**2. `tel-url`: only the number is the link**

![tel-url: tel: is plain, +1234567890 is green and underlined](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-06-number-only-link/02-tel-url-number-link.png)

**3. The tap: Android asks which app opens `tel:`**

![The Open with sheet lists Phone, Linphone, ChatLaunch and OpenContacts](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-06-number-only-link/03-tap-chooser.png)

**4. After choosing the Phone app: the dialpad holds the number**

![The dialpad holds +1234567890](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-06-number-only-link/04-tap-dialpad.png)

**5. After a long-press: only the number is selected.** The highlight starts at the `+`.

![Long-press: the highlight covers +1234567890 only, the toolbar shows Call, Copy, Share, Select all](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-06-number-only-link/05-long-press-selection.png)

**6. `tel-custom`: plain**

![tel-custom: plain text](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-06-number-only-link/06-tel-custom-plain.png)

**7. `tel-notes`: plain**

![tel-notes: plain text](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-06-number-only-link/07-tel-notes-plain.png)

**8. `ctl-https`: a link**

![ctl-https: https://example.com is green and underlined](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-06-number-only-link/08-ctl-https-link.png)

**9. `ctl-mailto`: only the address is a link**

![ctl-mailto: mailto: is plain, a@example.com is green and underlined](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-06-number-only-link/09-ctl-mailto-address-link.png)

**10. `ctl-bare`: plain**

![ctl-bare: 0301234567 is plain](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-06-number-only-link/10-ctl-bare-plain.png)

**11. `tel-url` after leaving and reopening the entry**

![tel-url reopened: the number is still the link](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-06-number-only-link/11-tel-url-reopened.png)

**12. `ctl-bare` after the tester's edit: `+0301234567` is plain**

![ctl-bare edited: +0301234567 is plain](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-06-number-only-link/12-ctl-bare-edited-plain.png)

## Provenance of the images

Capture time, embedded UUID and firmware build string were removed before publishing. The pixel data is unchanged; the hash is of the image data. The entry list (12:26:50) was taken but not published.

| Published file (`images/runs/2026-10-02-06-number-only-link/`) | Taken | Pixel hash (first 16) | Same pixels as |
|---|---|---|---|
| `01-about-build.png` | 12:26:57 | `c71dd219e6f3da56` | the About screen of run 04, image 2 |
| `02-tel-url-number-link.png` | 12:27:12 | `293ec72054b1d1f4` | image 11 |
| `03-tap-chooser.png` | 12:27:20 | `4bab5d9bc1208833` | |
| `04-tap-dialpad.png` | 12:27:26 | `9de1389563c4dcf3` | the dialpad of run 05 (4.5.4, after *Call*) |
| `05-long-press-selection.png` | 12:27:44 | `b3a3fc5a2d580a89` | |
| `06-tel-custom-plain.png` | 12:27:58 | `317efcdc6857ca36` | run 04, image 6 |
| `07-tel-notes-plain.png` | 12:28:05 | `7f12bc636b670757` | run 04, image 7 |
| `08-ctl-https-link.png` | 12:28:14 | `d7d202cf7b55e4af` | run 04, image 8 |
| `09-ctl-mailto-address-link.png` | 12:28:20 | `6eee96fdc3963c57` | run 04, image 9 |
| `10-ctl-bare-plain.png` | 12:28:28 | `0fe7ba9dc6a91c20` | run 04, image 10 |
| `11-tel-url-reopened.png` | 12:28:36 | `293ec72054b1d1f4` | image 2 |
| `12-ctl-bare-edited-plain.png` | 12:29:11 | `c01f4bf15f46178f` | |

## Not covered

- what *Call* in the selection toolbar puts into the dialer (the selection is the same as in 4.5.4, but the dialpad after *Call* was not photographed in this run)
- taps on the `https` and `mailto` links
- other devices, other dialer apps, other Android versions
- whether the fixture was untouched during the manual checks: no save happened before 12:29 according to the file's modification time, which is an inference and not a checksum measured between the checks
