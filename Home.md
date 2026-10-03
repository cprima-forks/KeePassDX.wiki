> **Status:** draft  
> **Audience:** both  
> **Last verified:** 2026-10-02  
> **Issues:** fork #2

**This is an unofficial personal fork of [KeePassDX](https://github.com/Kunzisoft/KeePassDX), the Android password manager.** It exists to develop small improvements and propose them upstream. It has no releases and no published builds.

**Current work:** making `tel:` phone numbers tappable in the URL field of an entry. Requirements, research and the design of the first iteration are done. A first implementation exists (one new file and one added line) and has been tried on one phone; the clean test run is still open. No pull request has been opened; the work was announced in the upstream issue on 2026-10-02.

## Where do you want to go?

### For the KeePassDX maintainers

No pull request has been opened, and nothing is asked of you here. The work was announced in [upstream issue #1852](https://github.com/Kunzisoft/KeePassDX/issues/1852) on 2026-10-02. When a proposal is ready, it will be on one page with its evidence, its decisions and its test results, checked against your contribution requirements. Everything below is written for you to review at your own pace.

- [Proposal: tel: links](Proposal-1852-tel-links): the case in one place (placeholder)
- [PR checklist](Upstream-PR-Checklist): your contribution requirements, as a checklist
- [Decisions](Decisions): what was decided and why (placeholder)
- [AI disclosure](AI-Disclosure): how the code is produced (placeholder)
- Evidence: [RFC 3966](Research-RFC-3966), [ITU-T E.123](Research-E123), [Android linkify](Research-Android-Linkify), [prior art](Research-Prior-Art), [code notes](Code-Notes-URL-Field)

### For users

**There is nothing to install here yet.** If you want a working password manager, use the official [KeePassDX](https://github.com/Kunzisoft/KeePassDX). This fork changes nothing for you today. When something can be tried, [Try it](Try-It) will say so, with what to expect and how to tell us what happened.

- [Features](Features): what this fork changes (placeholder, nothing released)
- [Try it](Try-It): get a build (placeholder, no build exists)
- [Known limitations](Known-Limitations) (placeholder)
- [Report a problem](Report-a-Problem) (placeholder)

## Status at a glance

| Item | State (2026-10-02) |
|---|---|
| Upstream issue [#1852](https://github.com/Kunzisoft/KeePassDX/issues/1852) | open since 2024-06-19; announcement comment posted 2026-10-02; no written reply |
| Requirements and research | done |
| Design | done for iteration 1 ([fork #5](https://github.com/cprima-forks/KeePassDX/issues/5)) |
| Code | iteration 1, URL field only: [one commit](https://github.com/cprima-forks/KeePassDX/commit/8d8edbf32), 13 unit tests pass ([fork #6](https://github.com/cprima-forks/KeePassDX/issues/6)) |
| Tested on | one device (Fairphone FP4, Android 13); the clean run with the final test data is still open |
| Released builds | none |

## About this wiki

- [Content strategy](Content-Strategy): what is published here and how
- [Fork workflow](Fork-Workflow) and [Fork status](Fork-Status) (placeholders)
- Source code and issues: [the fork on GitHub](https://github.com/cprima-forks/KeePassDX)

Pages marked *placeholder* exist so that links work. They contain no claims yet.
