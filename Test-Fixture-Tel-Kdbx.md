> **Status:** draft  
> **Audience:** upstream  
> **Last verified:** 2026-10-02  
> **Issues:** fork #3, fork #6

**Read at:** the file below (SHA-256 `28886359868dcf9f51491b02f3adda706f9c5605e1daf65865f1905b84a2f3be`), read with pykeepass 4.2.0 on 2026-10-02.

A throwaway KeePass database for testing how `tel:` values are shown. It contains no real data.

## Download

[**kp-test-tel-28886359.kdbx**](https://raw.githubusercontent.com/wiki/cprima-forks/KeePassDX/files/fixtures/kp-test-tel-28886359.kdbx) (2,542 bytes)

| | |
|---|---|
| SHA-256 | `28886359868dcf9f51491b02f3adda706f9c5605e1daf65865f1905b84a2f3be` |
| Password | `test123` (not secret, no key file) |
| Format | KDBX 3.1, AES-256, 5,747,126 transform rounds |

**The version of this fixture is its SHA-256.** A changed copy is a different fixture. Check the checksum before a test run, on the device if that is where the file is:
`adb shell sha256sum <path on the phone>`

Opening the file in KeePassDX and saving anything rewrites it. On 2026-10-01 an edit-mode save changed `tel-url` from `tel:+1234567890` to `tel:+1234567` and the file's checksum with it.

## Contents

Six entries in the group `Database`, plus the seven template entries (`Email`, `Wi-Fi`, `Notes`, `ID Card`, `Debit / Credit Card`, `Bank`, `Cryptocurrency wallet`) that KeePassDX puts in a new database in the group `Templates`. Each of the six entries has a password set by `populate.py` (the screenshots show a masked password of 7 characters).

| Entry | Where | Value |
|---|---|---|
| `tel-url` | URL | `tel:+1234567890` |
| `tel-custom` | custom field `phone` | `tel:+1234567890` |
| `tel-notes` | Notes | `tel:+1234567890` |
| `ctl-https` | URL | `https://example.com` |
| `ctl-mailto` | URL | `mailto:a@example.com` |
| `ctl-bare` | Notes | `0301234567` |

The `ctl-` entries are controls: values whose behaviour is known and should not change.

## Where it comes from

1. A new database was created in the KeePassDX app on the test phone on 2026-10-01 (the F-Droid build installed there at the time).
2. `populate.py` added the six entries. It is idempotent: a second run changes nothing and does not rewrite the file.
3. The script empties the element `Meta/HeaderHash`. Saving with pykeepass renews the file header but keeps the old hash, and KeePassDX then refuses to load the file ("Could not load the database").

Source in the fork repository, at commit `4744a01e3`:
[`cprima-fork/test-fixtures/tel/kp-test-tel.kdbx`](https://github.com/cprima-forks/KeePassDX/blob/4744a01e3/cprima-fork/test-fixtures/tel/kp-test-tel.kdbx), with `populate.py`, `check_headerhash.py` and a README in the same folder.

## What is not in it yet

These cases cannot be tested with this version:

- a URL field marked as protected in the database settings
- a value with a space (`tel:+49 30 123`), a parameter (`;ext=12`) or a trailing dot
- two numbers in one value
- `TEL:` in capitals
- a value with a bidirectional control character

## Not verified

- **This exact file has not been opened in the app yet.** An edited copy derived from it was opened in KeePassDX 4.5.4 (2026-10-01) and in 4.6.0_beta01 (2026-10-02).
- Other KeePass programs were not tried.
