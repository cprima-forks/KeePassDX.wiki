> **Status:** draft  
> **Audience:** both  
> **Last verified:** 2026-10-02  
> **Issues:** fork #2

**Read at:** fork commit `52561b5e6` (`cprima-fork/tools/`, `justfile`), one real run on Windows 11 on 2026-10-02.

How to set up, check and use the build environment of this fork. Everything here was run once on one machine. Where something was not run, it says so.

Paths are written as placeholders: `<SDK_ROOT>`, `<GRADLE_HOME>`, `<BUILD_TMP>`, `<JDK_21>`. Choose any folders with enough space.

## What you need

| Tool | Version used | Evidence |
|---|---|---|
| Windows PowerShell | 7 (`pwsh`) | verified, the scripts require it |
| JDK | 21 (Temurin 21.0.12) | verified |
| [just](https://github.com/casey/just) | 1.58.0 | verified |
| Gradle | 8.14.2 (fetched by the wrapper) | verified |
| Android Gradle Plugin / Kotlin | 8.13.2 / 2.0.0 (from `gradle/libs.versions.toml`) | read from the repo |
| Android SDK packages | `platform-tools`, `platforms;android-36`, `build-tools;36.0.0`, `ndk;25.2.9519653`, `cmake;3.22.1` | verified, all five installed |
| Android SDK command-line tools | any recent `cmdline-tools` with `sdkmanager` | verified |

Not covered: Linux and macOS.

## Disk space

Measured after the first successful build:

| Folder | Size |
|---|---|
| `<SDK_ROOT>` | about 1.8 GB |
| `<GRADLE_HOME>` | about 1.2 GB |
| Build output inside the repository (`app`, `crypto`, `database`) | about 0.12 GB |
| `<BUILD_TMP>` | about 1 MB at the end of the build |

The setup script refuses to install when the target drive has less than 6 GB free. That figure is a safety margin of the script, not a measured need.

## Set up

1. Install PowerShell 7, JDK 21 and `just`.
2. Copy `cprima-fork/tools/.env.example` to `cprima-fork/tools/.env` and set:

   | Variable | Meaning |
   |---|---|
   | `JAVA_HOME` | `<JDK_21>` |
   | `ANDROID_HOME` | `<SDK_ROOT>` |
   | `GRADLE_USER_HOME` | `<GRADLE_HOME>` |
   | `BUILD_TMP` | `<BUILD_TMP>` |
   | `ANDROID_SERIAL` | your test device (optional; keep it out of git) |

   Use forward slashes and double quotes around every value. `just` rejects unquoted values with spaces. `.env` is git-ignored.
3. Look at what would be installed: `just fork dry`. It changes nothing.
4. Install the missing SDK packages by running the script directly:
   `pwsh cprima-fork/tools/Setup-AndroidBuild.ps1 -AcceptLicenses -WriteLocalProperties`
   Licenses are never accepted unless you pass `-AcceptLicenses`. The script is idempotent: a second run installs nothing.
   Passing flags through `just fork setup` was **not tested**.
5. Optional: create `<GRADLE_HOME>/gradle.properties` by hand with
   `org.gradle.jvmargs=-Xmx2048M -Djava.io.tmpdir=<BUILD_TMP>` and
   `kotlin.daemon.jvmargs=-Xmx2048M -Djava.io.tmpdir=<BUILD_TMP>`.
   A user-level `org.gradle.jvmargs` replaces the project's whole line, so repeat the heap size. The script does not create this file.

## Check it

| Command | Expected |
|---|---|
| `just env` | the five variables, with the serial shown only as `<set>` |
| `just fork dry` | every package `present`, then `Would install nothing.` |
| `just build` | `BUILD SUCCESSFUL` |

`just build` runs `assembleFreeDebug`. The `free` flavor has the package id `com.kunzisoft.keepass.free`, so it installs next to an existing KeePassDX without replacing it.

## First build, measured

| | |
|---|---|
| Result | `BUILD SUCCESSFUL in 13m 29s`, 143 tasks executed, no failures |
| Machine | 4 cores (Intel Celeron N5105), 64 GB RAM, one NVMe SSD |
| Conditions | cold start: no Gradle daemon, no configuration cache, dependencies downloaded during the run |
| Output | `app/build/outputs/apk/free/debug/app-free-debug.apk`, 18.2 MB |
| Native code | compiled for all four ABIs (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`) |
| Temp folder | the daemon ran with `-Djava.io.tmpdir=<BUILD_TMP>` (read from its command line) |

The build prints a note that the native libraries `libaes.so` and `libargon2.so` could not be stripped and were packaged as they are. It is a normal note for a debug build.

Later builds were **not** measured. Building a single ABI to save time was not tried; the Gradle property that would select one ABI has not been verified with this Android Gradle Plugin.

## Known problems

- **"USB device not recognized"** on the development machine. Windows logged "Device Descriptor Request Failed" for a device behind a chain of USB hubs; the phone itself showed no failure. It stopped after two cables were unplugged. The cause is not established.
- Wireless debugging as an alternative to the cable was **not tried**.
- The package names in the setup script were marked unverified before the first run. All five installed, so they are verified now.

## Not covered

- Installing the built app on a device and testing it.
- Unit tests and lint.
- Incremental and warm-cache build times.
