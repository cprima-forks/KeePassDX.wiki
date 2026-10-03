> **Status:** draft  
> **Audience:** upstream  
> **Last verified:** 2026-10-02  
> **Issues:** fork [#6](https://github.com/cprima-forks/KeePassDX/issues/6), upstream [#1852](https://github.com/Kunzisoft/KeePassDX/issues/1852)

**Read at:** the screenshots listed below, the unit-test report and the state of the phone, all on 2026-10-02.

# Run 2026-10-02-03: first device run of the spike, edited fixture copy

**Result.** `tel:+1234567` in the URL field of `tel-url` is shown as a link (green, underlined). A tap opens Android's "Open with" sheet and, through the Phone app, a dialpad with the number filled in. `tel-custom` and `tel-notes` look exactly as before the change. **This run is not clean:** the fixture was an edited copy, and three checks were not captured. [Run 04](Test-Evidence-2026-10-02-04-Clean-Fixture) repeats the checks on the pristine fixture.

## Run record

| | |
|---|---|
| Date and time | 2026-10-02, 08:45 to 08:47 (screenshots 08:46:04 to 08:46:54) |
| Build | `freeDebug` `4.6.0_beta01`, package `com.kunzisoft.keepass.free`, installed 08:45:15 |
| Code state | based on commit `52561b5e6` plus three files that were then uncommitted and are now commit [`8d8edbf32`](https://github.com/cprima-forks/KeePassDX/commit/8d8edbf32) |
| APK | SHA-256 `507f1100d6155185c4603268e68ae52ea517847fe39927f61f6f6fa7a6d133a8`, built 08:44:43 |
| Device | Fairphone FP4, Android 13 (API 33), `arm64-v8a` |
| Fixture | **an edited copy** of [the fixture](Test-Fixture-Tel-Kdbx), SHA-256 `ac121d5275544240f552a3d725ac5e8de331850585cfcc2c3809273425615ae1`. An edit-mode save on 2026-10-01 changed `tel-url` to `tel:+1234567`; the other entries are unmodified |
| Automated tests | `SpikeLinkifyTest`: 13 tests, 0 failures (Robolectric, Android 34) |
| Build time | incremental, 50 s |

## Results

The cases are the checklist of [fork #6](https://github.com/cprima-forks/KeePassDX/issues/6).

| Check | Result | Evidence |
|---|---|---|
| `tel-url` is a link | yes | image 1; 3,701 green pixels in the value, none before the change |
| a tap opens the dialer with the number intact | yes, through the "Open with" sheet | images 2 and 3 |
| `tel-custom` is not a link | yes | image 4 |
| `tel-notes` is not a link | yes | image 5 |
| `ctl-https`, `ctl-mailto`, `ctl-bare` as before | **not captured** | |
| long-press selection | **not captured** | |
| link survives reopening the entry | **not captured** | |

## Evidence

**1. `tel-url` as a link** (the same entry before the change is in [run 02](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-02-baseline/tel-url-plain.png))

![tel-url after the change: the value is green and underlined](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-03-spike/tel-url-link.png)

**2. The tap: Android asks which app opens `tel:`.** Four apps on this phone handle it.

![The Open with sheet lists Phone, Linphone, ChatLaunch and OpenContacts](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-03-spike/tel-url-tap-chooser.png)

**3. After choosing the Phone app:** the dialpad holds `+1234567`; the text cursor sits after the 7 and the call button is idle.

![The dialpad shows +1234567](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-03-spike/tel-url-tap-dialpad.png)

**4. `tel-custom`**, custom field `phone`: plain text.

![tel-custom: plain text](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-03-spike/tel-custom-plain.png)

**5. `tel-notes`**: plain text.

![tel-notes: plain text](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/images/runs/2026-10-02-03-spike/tel-notes-plain.png)

**Build identity.** No About screenshot was taken during this run. The build is identified by the phone's package data, read after the run: `versionName=4.6.0_beta01`, `lastUpdateTime=2026-10-02 08:45:15` for `com.kunzisoft.keepass.free`, and by the APK checksum above.

## Provenance of the images

Capture time, embedded UUID and firmware build string were removed before publishing. The pixel data is unchanged; the hash is of the image data.

| Published file (`images/runs/2026-10-02-03-spike/`) | Taken | Pixel hash (first 16) |
|---|---|---|
| `tel-url-link.png` | 08:46:04 | `d3537fc178800b02` |
| `tel-url-tap-chooser.png` | 08:46:12 | `ab92186abed6df57` |
| `tel-url-tap-dialpad.png` | 08:46:22 | `46e93596967ac59c` |
| `tel-custom-plain.png` | 08:46:48 | `317efcdc6857ca36` |
| `tel-notes-plain.png` | 08:46:54 | `7f12bc636b670757` |

The `tel-custom` and `tel-notes` images have the same pixel hash as the screenshots taken before the change, so those entries render identically.

## Not covered

- the three checks marked "not captured" above
- taps on `https` and `mailto` links
- the detail that the first `linkify()` call runs before the view tag is set (only its consequence, the link, is seen)
- other devices, other dialer apps, other Android versions
