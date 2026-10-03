> **Status:** draft  
> **Audience:** KeePassDX maintainers now; users later  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#14](https://github.com/cprima-forks/KeePassDX/issues/14)

# Test environments

The environments in which the `tel:` link feature is tested, and the rules for defining them. This page is the one definition; [Test-Strategy](../Test-Strategy), the run pages and issue #14 refer to it and do not repeat it.

## What an environment is

An environment is one executable configuration in which a case can run. Its identity is made of four parts:

| Part | Meaning | Example |
|---|---|---|
| Platform | the kind of place the case runs in | physical phone, emulator, desktop JVM |
| Android version | the API level the app sees; for a simulated Android, the level that is simulated | Android 13 (API 33) |
| Receiving app | the app that gets what the link hands over, where the level involves one; `none` at the `code` level | Fossify Phone |
| Runtime | the test runtime, where it matters | Robolectric 4.11.1; the instrumented test runner |

Results and coverage are reported per environment. Two configurations with the same four parts are one environment.

## What is not part of the identity

These are recorded with every run, because they explain a result, but they do not make a new environment:

- **The device model.** A device is evidence of an environment and never the basis of a requirement. Two phones with the same platform, Android version, receiving app and runtime are one environment until a run shows that they behave differently.
- **The app build:** version, git commit, APK checksum and test APK checksum. If the build were part of the identity, every commit would be a new environment and results could not be compared over time. If the build were not recorded, a result could not be reproduced. So the build is a fact of the run.
- **The system image type** (AOSP, Google APIs, Google Play) and the architecture, for emulators and phones alike. The preinstalled dialer and the text classifier can differ between image types.
- **The manufacturer variant** of the system and of the text classifier, which supplies the long-press selection and the *Call* action.
- **The version of the receiving app.**
- **The data set** (ID, version, SHA-256) and the git commit of the case files.

When a run shows that something recorded here changes a result (two image types of the same Android version give different results, say), it becomes part of the identity from then on. The new combination gets a new ID. The old environment keeps its old runs.

## Rules for IDs

- An ID has the form `E-001`. It is never reused and never deleted.
- Only a concrete configuration gets an ID. A planned configuration may have one before it has a run.
- A set or a category that is not a configuration ("other Android versions") is a coverage gap. It has no ID and is listed under *Known coverage gaps*.
- Every environment has a coverage state: `covered`, `partly` or `not covered`, with the last run that covered it. The state is stated for the levels the environment serves.

## An emulator

An emulator is an environment like a phone. Its platform is `emulator`. The run page names it as "Android Emulator" with the virtual device name and the system image where a phone has a device model. An emulator can reach every API level from 19 to 36, which is the main gap below, and its configuration can be reproduced. That the device run (`phonectl` and the fixture install) works on an emulator has not been tried. The two emulators of this fork run from AVDs on `T:\Android\avd` with the system images under `O:\android-sdk`; they use the plain AOSP (`default`) image, not Google APIs or Play. The image type is a recorded fact of the run and not part of the ID.

## The environments

| ID | Platform | Android (API level) | Receiving app | Runtime | Serves | State |
|---|---|---|---|---|---|---|
| E-001 | physical phone | 13 (33) | Fossify Phone | the device run, driven by `phonectl` | `device`, `manual` | partly: the 50 fixture entries ran in [run 2026-10-03-01](../Test-Evidence-2026-10-03-01-Full-Run-Flags), before the case format; none of the 26 `device` and `manual` cases is executed as a case |
| E-002 | physical phone | 13 (33) | Linphone (a SIP client) | the device run | `device`, `manual` | not covered; planned |
| E-003 | desktop JVM | 14 (34), simulated | none | Robolectric 4.11.1 with `@Config(sdk = [34])` | `code` | covered: [run 2026-10-03-04](runs/2026-10-03-04) |
| E-004 | physical phone | 13 (33) | none | the instrumented test runner (`AndroidJUnitRunner`) | `code` | covered: [run 2026-10-03-04](runs/2026-10-03-04) |
| E-005 | emulator `lab28`, AOSP image (`system-images;android-28;default;x86_64`) | 9 (28) | none | LinkLab batch (an observation, outside the three levels); the instrumented runner is planned | `code` (planned) | partly: the LinkLab batch ran on 2026-10-03 (115 code cases, 851 records) and showed D-017; the instrumented run has not been done |
| E-006 | emulator `lab24`, AOSP image (`system-images;android-24;default;x86_64`) | 7 (24) | none | LinkLab batch; the instrumented runner is planned | `code` (planned) | not covered; planned. The AVD exists. There is no text classifier before API 26, so those probes are expected to be recorded as `skipped`. |
| E-007 | desktop JVM | 9 (28), simulated | none | Robolectric 4.11.1 with `@Config(sdk = [28])` (`RequirementCasesApi28Test`) | `code` | covered: [run 2026-10-03-04](runs/2026-10-03-04). 88 normal cases pass; 27 known-difference cases fail, the 26 of E-003 and `C-CC-001` (D-017). |

Sources: Robolectric 4.11.1 and `sdk = [34]` are read from `gradle/libs.versions.toml` and the test classes. The instrumented runner is read from `app/build.gradle.kts`. Android 13 (API 33) on the Fairphone FP4 was read from the device on 2026-10-03. Fossify Phone as the default dialer is recorded in the tooling profile of the phone; its version is not recorded.

## Known coverage gaps

These are sets or categories, not configurations, so they have no ID until a concrete configuration is chosen.

- other Android versions between API 19 and 36, in particular the older `LinkifyCompat` branch (below API 28) and the versions without a text classifier
- manufacturer variants of the system text classifier and of the default dialer
- other receiving dialers, such as the Google dialer
- an emulator
- the mask based and the platform phone detectors, as a comparison for the research

## Where else the word is used

- **The tooling profile** `cprima-fork/test-fixtures/tel/environments/cprima-dev.json` and the files next to it describe one phone and the apps on it for the device run: the model, the target app, the handlers of `tel:` seen in the chooser, and the element maps of each app. It is the input of the device tooling. It is not an environment in the sense of this page; it is evidence for E-001 and E-002.
- **The build environment** ([Build-Environment](../Build-Environment)) is how the app is built. It is a different thing.
- **`Test-Environments`** in the wiki root is an older stub. This page replaces it.

## Related

[Test-Strategy](../Test-Strategy), [Test-Device-Automation](../Test-Device-Automation), [Vision](../Vision).
