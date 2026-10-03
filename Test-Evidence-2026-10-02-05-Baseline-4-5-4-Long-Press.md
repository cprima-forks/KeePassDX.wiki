> **Status:** draft  
> **Audience:** upstream  
> **Last verified:** 2026-10-02  
> **Issues:** fork [#8](https://github.com/cprima-forks/KeePassDX/issues/8), upstream [#1852](https://github.com/Kunzisoft/KeePassDX/issues/1852)

**Read at:** the screenshots listed below and the state of the phone, all on 2026-10-02.

# Run 2026-10-02-05: long-press on the unchanged app (F-Droid 4.5.4)

**Result.** In the released app, a long-press on the `tel-url` value selects only the number `+1234567890`; the selection toolbar offers *Call · Copy · Share · Select all*; and *Call* opens the Phone dialpad with `+1234567890`, **without** the `tel:` prefix. This is the reference for [run 04](Test-Evidence-2026-10-02-04-Clean-Fixture#addendum-long-press-0920), where the same steps with the spike build give a different result.

## Run record

| | |
|---|---|
| Date and time | 2026-10-02, 09:24 to 09:25 (screenshots 09:24:47 to 09:25:23) |
| Build | the released app, package `com.kunzisoft.keepass.libre`, versionName `4.5.4` (code 45400), installed by F-Droid, last updated 2026-09-20. The About screen reads "Version 4.5.4, Build libre" (image 1). No code of this fork is in it |
| Device | Fairphone FP4, Android 13 (API 33), `arm64-v8a` |
| Fixture | the entry shows `tel:+1234567890`, which is the value of the pristine [fixture](Test-Fixture-Tel-Kdbx) (the edited copy holds `…567`). The name of the opened database was not captured. The pristine file's checksum on the phone was `28886359…f3be` at 09:28:14, after this run; it was not read before the run |
| Tester | the repository owner, on the device; the images were collected over adb afterwards |

## Results

| Check | Result | Evidence |
|---|---|---|
| the `tel:` value is plain text (no link) | yes | image 2 |
| long-press selects | only `+1234567890`; `tel:` is not highlighted | image 3 |
| toolbar after the long-press | Call, Copy, Share, Select all (the last because the selection is partial) | image 3 |
| *Call* | opens the Phone dialpad holding `+1234567890`; the call button is idle | image 4 |

The call button was not pressed.

## Evidence

**1. Build identity** (About screen)

![About: Version 4.5.4, Build libre](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-05-baseline-4-5-4-long-press/01-about-build.png)

**2. `tel-url` in the unchanged app: plain text**

![tel-url in 4.5.4: tel:+1234567890 is plain text](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-05-baseline-4-5-4-long-press/02-tel-url-plain.png)

**3. After a long-press: only the number is selected**

![Long-press in 4.5.4: the highlight covers +1234567890, the toolbar shows Call, Copy, Share, Select all](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-05-baseline-4-5-4-long-press/03-long-press-selection.png)

**4. After *Call*: the dialpad holds the number only**

![The dialpad holds +1234567890](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-05-baseline-4-5-4-long-press/04-long-press-call-dialpad.png)

## Provenance of the images

Capture time, embedded UUID and firmware build string were removed before publishing. The pixel data is unchanged; the hash is of the image data.

| Published file (`images/runs/2026-10-02-05-baseline-4-5-4-long-press/`) | Taken | Pixel hash (first 16) |
|---|---|---|
| `01-about-build.png` | 09:24:47 | `a111577d2b6a198a` |
| `02-tel-url-plain.png` | 09:24:55 | `bd709e0fcf661d0f` |
| `03-long-press-selection.png` | 09:25:14 | `fc60e74fc686b755` |
| `04-long-press-call-dialpad.png` | 09:25:23 | `9de1389563c4dcf3` |

## Not covered

- the other entries of the fixture
- where on the value the finger was; the result may depend on it
- other devices, other dialer apps, other Android versions
