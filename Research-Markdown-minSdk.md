> **Status:** draft  
> **Audience:** the owner of this fork; upstream later  
> **Last verified:** 2026-10-05  
> **Issues:** upstream [#2702](https://github.com/Kunzisoft/KeePassDX/issues/2702)

Research notes on whether the Markdown library of the spike (`commonmark-java`) runs on the oldest Android version that KeePassDX supports, API 19 (Android 4.4), the `minSdk` of the app. Nothing here is a decision.

Evidence: **measured** means observed in a run on one emulator, described under Method. **Read** means read from the library's code, not run. Anything not marked is **not measured**.

## 1. The question

[Requirements-Notes-Markdown](Requirements-Notes-Markdown) asks (MD-052) that the Markdown rendering runs on Android 4.4 and newer. The library `commonmark-java` 0.30.0 is built for Java 11 and calls newer Java APIs. The suspicion from reading it was `List.of`, `Set.of` and `Map.of`, which Android has only from API 30. The question: does the library run on API 19?

## 2. Method

- **Environment (measured):** three emulators with the AOSP image without Google services, `lab19` (Android 4.4.2, API 19, x86), `lab24` (Android 7.0, API 24, x86_64) and `lab28` (Android 9, API 28, x86_64). The Fairphone FP4 (Android 13, API 33) is the comparison. Each emulator was started alone and closed after its run.
- **Build:** the debug build of the fork, version `cprima-fork-bc066065e-dirty`, with `commonmark-java` 0.30.0, built by the Android Gradle plugin 8.13.2 without core library desugaring.
- **Procedure:** the MarkdownLab renders every case of `markdown-cases` (65 cases) without a screen and writes one record per case: the shown text, the spans, the time, and the exception if there was one. The same run was made on the FP4.
- **Repeat it:** `just cprima lab-batch-on emulator-5554 <folder> api19` after `just cprima install`. The emulator is started with `ANDROID_HOME`, `ANDROID_SDK_ROOT` and `ANDROID_AVD_HOME` set, as for the other emulator runs.

## 3. Result (measured)

| Where | Cases | Rendered without error | Failed |
|---|---:|---:|---:|
| FP4, Android 13 (API 33) | 65 | 65 | 0 |
| Emulator, Android 9 (API 28) | 65 | 65 | 0 |
| Emulator, Android 7.0 (API 24) | 65 | 65 | 0 |
| Emulator, Android 4.4.2 (API 19) | 65 | 4 | 61 |

- On API 24, 28 and 33 the shown text and the spans of all 65 cases are identical to each other (compared record by record). The calls to `List.of`, `Set.of` and `Map.of` did not break API 24 or API 28, so the build tool rewrites them for old Android; this is measured for those two versions.
- Every one of the 61 failures on API 19 is the same exception: `java.lang.NoClassDefFoundError: org.commonmark.internal.InlineParserImpl$$ExternalSyntheticLambda2`.
- The 4 cases that did not fail never reach the inline parser: `M-PS-006` (empty text), `M-LM-001` (above the size limit), `M-EX-001` (fenced code) and `M-EX-006` (an HTML block).
- On the FP4, 63 of the 65 cases give exactly the shown text and spans that the case files expect (the instrumented run). The other two are the known defects `M-EX-003` (table) and `M-EX-010` (footnote), which are listed as differing. The 61 failed cases give no result on the emulator. For the 4 that passed on the emulator, the text equals the FP4's.
- Render time, median of the cases (each case rendered once): FP4 0.79 ms, API 28 2.5 ms, API 24 0.69 ms. On each device one single render in the middle of a run was much slower (FP4 544 ms for `M-CC-009`, API 28 879 ms, API 24 316 ms), and the first case of the FP4 run took 9.9 ms. I did not find out why.

## 4. Cause

- **Measured (the log of the emulator):**
  `Failed resolving Lorg/commonmark/internal/InlineParserImpl$$ExternalSyntheticLambda2; interface 2000 'Ljava/util/function/Function;'`
  followed by `Link of class … failed`. A lambda of the library implements `java.util.function.Function`, an interface that Android has only from API 24. The class cannot be linked on API 19.
- **Read (disassembly of the 0.30.0 jar):** `InlineParserImpl` creates that lambda with `invokedynamic` and passes it to `HashMap.computeIfAbsent(Object, Function)`. `computeIfAbsent` is also a method that Android has only from API 24. The only other class of the jar that uses `java.util.function` is `NodeRendererMap`, which belongs to the HTML renderer that the spike does not use.
- **Not reached on API 19:** the calls to `List.of`, `Set.of` and `Map.of`. The run fails earlier there, so whether they work on API 19 is **not measured**. On API 24 and 28 they work (section 3).

## 5. Side result: the test runner

The Android test runner (`AndroidJUnitRunner`) does not start on API 19: `java.lang.NoClassDefFoundError: androidx.tracing.Trace` in `AndroidJUnitRunner.onCreate`. The instrumented tests of the spike can therefore not run on API 19 as they are set up, and Gradle waits for them without a message (28 minutes before I stopped it). The MarkdownLab batch needs no test runner, and it is the way to run the cases on API 19. The 63 normal cases run on the FP4 (API 33) and on the desktop JVM.

## 6. The gate (decided by the owner, 2026-10-05)

The rendering is shown only from Android 7.0 (API 24), the lowest version on which it was measured to work. Below it the Notes field shows its text as it is, with upstream's normal link detection, and the Markdown library is never loaded. The minimum is a constant in `MarkdownConfig` (`minSdk = 24`), like the other flags, and `MarkdownNotesUtil.shows()` checks it. The checks of `TextFieldViewMarkdownChecks` cover it, including one on Android 4.4 in Robolectric. Robolectric cannot show a missing class of the real Android, so the proof on API 19 is the failing MarkdownLab batch above, which calls the renderer directly and not through the gate.

The gate is option 3 below. It is a limit on the feature, not a fix: phones below API 24 see the notes as plain text.

## 7. Options that were considered

1. **Core library desugaring:** `coreLibraryDesugaring` with Google's `desugar_jdk_libs`, and the flag in `compileOptions` of `app/build.gradle.kts`. It adds the missing `java.util.function` and the `computeIfAbsent` method for old Android. It changes upstream's build file, adds a second library and some APK size, and needs the maintainers' approval (CONTRIBUTING, "Dependencies").
2. **An older `commonmark-java`:** Markwon uses 0.13.0, which was built for old Android. It avoids the new dependency, but it is an older parser, and the renderer uses source positions that I have not checked in older versions.
3. **A higher minimum for the feature:** Markdown only from API 24, plain notes below. A smaller change, but a feature that depends on the age of the phone. **This is what the spike does (section 6).**
4. **A small parser of our own,** with no library. The most work.

Options 1, 2 and 4 are not tried.

## 8. Not measured

- Android 5.0 to 6.0 (API 21 to 23). The cause above says that they fail like API 19, because `java.util.function` is missing there too, but I did not run them. They are below the gate anyway.
- Android 8.0, 8.1, and 10 to 12 (API 26, 27, 29 to 32). API 24, 28 and 33 work, so they probably do, but I did not run them.
- Whether `List.of`, `Set.of` and `Map.of` work on API 19.
- Options 1, 2 and 4.
- Other devices, and the F-Droid build.

## Related

[Requirements-Notes-Markdown](Requirements-Notes-Markdown), [Research-Upstream-Fit](Research-Upstream-Fit), [Test-Strategy](Test-Strategy).
