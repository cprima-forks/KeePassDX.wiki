> **Status:** draft  
> **Audience:** upstream  
> **Last verified:** 2026-10-02  
> **Issues:** fork [#6](https://github.com/cprima-forks/KeePassDX/issues/6), fork [#3](https://github.com/cprima-forks/KeePassDX/issues/3), upstream [#1852](https://github.com/Kunzisoft/KeePassDX/issues/1852)

**Read at:** the screenshots listed below and the state of the phone and the repository, all on 2026-10-02.

# Run 2026-10-02-04: the spike on the pristine fixture

**Result.** With the pristine fixture, `tel:+1234567890` in the URL field of `tel-url` is shown as a link, and a tap leads through Android's "Open with" sheet to the Phone dialpad with `+1234567890`. `tel-custom` and `tel-notes` are plain text. In the controls, `https://example.com` is a link as a whole, in `mailto:a@example.com` only the address part is a link, and `0301234567` is plain. **Not covered:** the result of tapping the `https` and `mailto` links. **Added at 09:20 (see the addendum below):** a long-press on the `tel-url` value selects the whole `tel:+1234567890`, and *Call* opens the dialpad with `tel:+1234567890`, prefix included. The unchanged app does not do that ([run 05](Test-Evidence-2026-10-02-05-Baseline-4-5-4-Long-Press)).

## Run record

| | |
|---|---|
| Date and time | 2026-10-02, 09:09 to 09:11 (screenshots 09:09:39 to 09:11:07) |
| Build | `freeDebug` `4.6.0_beta01`, package `com.kunzisoft.keepass.free`, installed 08:45:15 (same build as [run 03](Test-Evidence-2026-10-02-03-Spike-Edited-Fixture)) |
| Code state | commit [`8d8edbf32`](https://github.com/cprima-forks/KeePassDX/commit/8d8edbf32); the APK was built from the same files before they were committed |
| APK | SHA-256 `507f1100d6155185c4603268e68ae52ea517847fe39927f61f6f6fa7a6d133a8`, checked again after the run |
| Device | Fairphone FP4, Android 13 (API 33), `arm64-v8a` |
| Fixture | the **pristine** [fixture](Test-Fixture-Tel-Kdbx) `kp-test-tel-fixture.kdbx`, SHA-256 `28886359868dcf9f51491b02f3adda706f9c5605e1daf65865f1905b84a2f3be`. Checked on the phone when it was copied (08:45) and again after the run (09:12:58): identical, so nothing was saved |
| Tester | the repository owner, on the device; the images were collected over adb afterwards |

## Results

The cases are the checklist of [fork #6](https://github.com/cprima-forks/KeePassDX/issues/6).

| Check | Result | Evidence |
|---|---|---|
| `tel-url` is a link | yes, the whole value `tel:+1234567890` | image 3 |
| a tap opens the dialer with the number intact | yes, through the "Open with" sheet; the dialpad holds `+1234567890` | images 4 and 5 |
| `tel-custom` is not a link | yes | image 6 |
| `tel-notes` is not a link | yes | image 7 |
| `ctl-https` as before | the whole value is a link | image 8 |
| `ctl-mailto` as before | only `a@example.com` is a link, `mailto:` is plain | image 9 |
| `ctl-bare` as before | plain text | image 10 |
| long-press selection | works, but selects the whole `tel:+1234567890`; *Call* then gives the dialpad `tel:+1234567890` (the unchanged app: `+1234567890`) | images 11 and 12, [run 05](Test-Evidence-2026-10-02-05-Baseline-4-5-4-Long-Press) |
| link survives reopening the entry | yes, **reported by the tester**, no screenshot | |

"As before" means: as seen on 4.5.4 in [fork #1](https://github.com/cprima-forks/KeePassDX/issues/1) and unchanged by the code, which touches no `https` or e-mail handling. These three controls were not photographed on this build before the change.

How link styling was decided: by counting green pixels in the value area, not by eye. `tel-url`: 5,001; `tel-custom`, `tel-notes`, `ctl-bare`: 0; `ctl-https`: 6,026 across the whole value; `ctl-mailto`: 4,523, starting only at the address.

## Evidence

**1. The entries of the fixture** (group `Database`)

![The entry list shows tel-url, tel-custom, tel-notes, ctl-https, ctl-mailto and ctl-bare](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-04-clean-fixture/01-entry-list.png)

**2. Build identity** (About screen)

![About: Version 4.6.0_beta01, Build free](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-04-clean-fixture/02-about-build.png)

**3. `tel-url`: the value is a link**

![tel-url: tel:+1234567890 is green and underlined](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-04-clean-fixture/03-tel-url-link.png)

**4. The tap: Android asks which app opens `tel:`**

![The Open with sheet lists Phone, Linphone, ChatLaunch and OpenContacts](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-04-clean-fixture/04-tel-url-tap-chooser.png)

**5. The Phone app dialpad**

![The dialpad holds +1234567890](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-04-clean-fixture/05-tel-url-tap-dialpad.png)

**6. `tel-custom`: plain text**

![tel-custom: plain text](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-04-clean-fixture/06-tel-custom-plain.png)

**7. `tel-notes`: plain text**

![tel-notes: plain text](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-04-clean-fixture/07-tel-notes-plain.png)

**8. `ctl-https`: a link**

![ctl-https: https://example.com is green and underlined](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-04-clean-fixture/08-ctl-https-link.png)

**9. `ctl-mailto`: only the address is a link**

![ctl-mailto: mailto: is plain, a@example.com is green and underlined](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-04-clean-fixture/09-ctl-mailto-address-link.png)

**10. `ctl-bare`: plain text**

![ctl-bare: 0301234567 is plain](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-04-clean-fixture/10-ctl-bare-plain.png)

## Addendum: long-press (09:20)

Same build, same fixture, same phone, taken 9 minutes after the checks above. The fixture's checksum was unchanged afterwards (09:28:14). This finding belongs to the next iteration and is tracked in [fork #8](https://github.com/cprima-forks/KeePassDX/issues/8), not in iteration 1 (#6).

**11. After a long-press: the whole value is selected.** The toolbar shows Call, Copy, Share and no "Select all", because everything is selected.

![Long-press with the spike: the highlight covers tel:+1234567890](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-04-clean-fixture/11-long-press-selection.png)

**12. After *Call*: the dialpad holds the prefix too.** The call button was not pressed.

![The dialpad holds tel:+1234567890](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-04-clean-fixture/12-long-press-call-dialpad.png)

**Why, from the Android source.** `Editor.selectCurrentWord()` (AOSP `main`, lines 1245 to 1251) selects the **whole link span** when the long-press lands on one. Without a link, it selects the word and the text-selection assistant extends it to the number. The spike's link covers `tel:+1234567890`, so *Call* receives all of it. In `ctl-mailto` the link covers only the address, so its selection does not contain `mailto:`. The source file is from the `main` branch, not from the Android 13 branch; the behaviour on the phone matches it.

## Provenance of the images

Capture time, embedded UUID and firmware build string were removed before publishing. The pixel data is unchanged; the hash is of the image data. The unlock screen with the on-screen keyboard (09:09:39) was taken but not published.

| Published file (`images/runs/2026-10-02-04-clean-fixture/`) | Taken | Pixel hash (first 16) |
|---|---|---|
| `01-entry-list.png` | 09:09:49 | `b4dde393dbd3f8a8` |
| `02-about-build.png` | 09:09:58 | `c71dd219e6f3da56` |
| `03-tel-url-link.png` | 09:10:07 | `2d9c4de52b32bae8` |
| `04-tel-url-tap-chooser.png` | 09:10:12 | `e37335230e8c4d92` |
| `05-tel-url-tap-dialpad.png` | 09:10:19 | `3afdaf0d6cb99215` |
| `06-tel-custom-plain.png` | 09:10:28 | `317efcdc6857ca36` |
| `07-tel-notes-plain.png` | 09:10:36 | `7f12bc636b670757` |
| `08-ctl-https-link.png` | 09:10:43 | `d7d202cf7b55e4af` |
| `09-ctl-mailto-address-link.png` | 09:10:59 | `6eee96fdc3963c57` |
| `10-ctl-bare-plain.png` | 09:11:07 | `0fe7ba9dc6a91c20` |
| `11-long-press-selection.png` | 09:20:17 | `3003d7869578c0b1` |
| `12-long-press-call-dialpad.png` | 09:20:31 | `ef9c05b92b5e5d44` |

Images 6 and 7 have the same pixel hash as the screenshots of the same entries taken before the change and in run 03, so those entries render identically in all three.

## Not covered

- a screenshot of reopening an entry (only the tester's report)
- the result of tapping the `https` and `mailto` links
- the detail that the first `linkify()` call runs before the view tag is set (only its consequence, the link, is seen)
- other devices, other dialer apps, other Android versions
