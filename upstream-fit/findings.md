> **Status:** draft  
> **Audience:** upstream, maintainers of this fork  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#2](https://github.com/cprima-forks/KeePassDX/issues/2), fork [#5](https://github.com/cprima-forks/KeePassDX/issues/5)

# Upstream fit: findings

What the pull requests of non-maintainers to `Kunzisoft/KeePassDX` show. **Observations only**: what is concluded for this fork is on [pr-criteria](pr-criteria). Method and limits: [method](method). Data: [pull-requests.csv](pull-requests.csv). The pull request numbers link to upstream.

## 1. The record

130 pull requests by non-maintainers: **62 merged, 60 closed, 8 open**. 130 is every pull request of the project that was not written by a member.

Of the 60 closed, **18 were taken over** by the maintainer: he applied the idea himself, merged it into `develop`, or reworked the author's branch. That is read from his comments and is the reader's judgement ([method](method)). Examples: [#110](https://github.com/Kunzisoft/KeePassDX/pull/110), [#984](https://github.com/Kunzisoft/KeePassDX/pull/984), [#1282](https://github.com/Kunzisoft/KeePassDX/pull/1282), [#1551](https://github.com/Kunzisoft/KeePassDX/pull/1551), [#1683](https://github.com/Kunzisoft/KeePassDX/pull/1683), [#2107](https://github.com/Kunzisoft/KeePassDX/pull/2107), [#2696](https://github.com/Kunzisoft/KeePassDX/pull/2696). "Closed" is therefore not "rejected".

For **11 of the 52 closed** pull requests (not counting the duplicates in section 5) no comment gives a reason.

## 2. The reasons given when a pull request was not merged

Every reason below was written in the pull request. A pull request can appear under more than one.

| Reason | Pull requests |
|---|---|
| **Against the project's stated scope**: no network access, a file editor that does not handle files itself, sync or import belongs in a separate app or module, no library for it, no setting wanted | [#1146](https://github.com/Kunzisoft/KeePassDX/pull/1146) (no internet permission), [#2093](https://github.com/Kunzisoft/KeePassDX/pull/2093) (sync in a separate app), [#2568](https://github.com/Kunzisoft/KeePassDX/pull/2568) (a file editor, no backups in the app), [#2577](https://github.com/Kunzisoft/KeePassDX/pull/2577) (no QR library, no research), [#2107](https://github.com/Kunzisoft/KeePassDX/pull/2107) (no setting), [#2355](https://github.com/Kunzisoft/KeePassDX/pull/2355) (no hard-coded lists), open: [#1449](https://github.com/Kunzisoft/KeePassDX/pull/1449), [#2612](https://github.com/Kunzisoft/KeePassDX/pull/2612) (import as a separate module) |
| **Against a standard**: the change would make the app non-compliant | [#2391](https://github.com/Kunzisoft/KeePassDX/pull/2391) (WebAuthn: "cannot accept the pull request as it stands if it is not compliant") |
| **More than the author's own change**: unrelated commits, release tags, build output | [#79](https://github.com/Kunzisoft/KeePassDX/pull/79), [#110](https://github.com/Kunzisoft/KeePassDX/pull/110), [#917](https://github.com/Kunzisoft/KeePassDX/pull/917) ("I don't even see what you've done"), [#1176](https://github.com/Kunzisoft/KeePassDX/pull/1176) (the text asked for something else than the code did) |
| **Design not discussed first, or not generic** | [#2612](https://github.com/Kunzisoft/KeePassDX/pull/2612), [#2438](https://github.com/Kunzisoft/KeePassDX/pull/2438) (polling, a duplicated abstraction), [#2544](https://github.com/Kunzisoft/KeePassDX/pull/2544) |
| **Technically insufficient or based on a wrong assumption** | [#1363](https://github.com/Kunzisoft/KeePassDX/pull/1363) ("too simple to work properly"), [#1348](https://github.com/Kunzisoft/KeePassDX/pull/1348) (the "typo" was intentional), [#1282](https://github.com/Kunzisoft/KeePassDX/pull/1282) (a Google Drive limit) |
| **Priority and capacity** | [#1074](https://github.com/Kunzisoft/KeePassDX/pull/1074) (open four years, then moved to an issue), [#1164](https://github.com/Kunzisoft/KeePassDX/pull/1164) ("not an urgent feature"), [#2086](https://github.com/Kunzisoft/KeePassDX/pull/2086) (planned for 5.0.0), [#1449](https://github.com/Kunzisoft/KeePassDX/pull/1449) ("a big merge request") |
| **Artificial-intelligence assistance involved in the discussion** | [#2438](https://github.com/Kunzisoft/KeePassDX/pull/2438), [#2544](https://github.com/Kunzisoft/KeePassDX/pull/2544) (the maintainer cites `CONTRIBUTING.md` and asks for answers before new code), [#2583](https://github.com/Kunzisoft/KeePassDX/pull/2583), [#2612](https://github.com/Kunzisoft/KeePassDX/pull/2612) (asks for the choice of tool, ethics and energy to be explained) |
| **Duplicate or spam** | eight pull requests by one author in two days, [#2709](https://github.com/Kunzisoft/KeePassDX/pull/2709) to [#2722](https://github.com/Kunzisoft/KeePassDX/pull/2722); the maintainer named [#2713](https://github.com/Kunzisoft/KeePassDX/pull/2713) the one to keep |

**Several reasons at once are normal.** [#2612](https://github.com/Kunzisoft/KeePassDX/pull/2612) (CSV import, +1787 lines, 83 files) has four separate requests: discuss the design before generating code; implement the import as a separate module or app; make the parser generic; explain the choice of AI tools, ethics and energy. Of the 68 pull requests that are not merged, 30 have at least one request from the maintainer and 21 have two or more.

## 3. What a pull request that was merged looks like

Counted over the 60 pull requests that change code (features, fixes, refactoring), without the eight duplicates: **25 merged, 28 closed, 7 open**.

| Aspect | Merged | Closed | Open |
|---|---|---|---|
| Median size (lines added plus removed), merged and closed | 86 | 190 | not counted |
| Description of one line or empty | 3 | 9 | 0 |
| Description says what and why | 16 | 9 | 4 |
| Description says what, why **and how it was tested** | 1 | 5 | 1 |

The last row has seven pull requests, sized from 0 to 1837 lines (two of them above 1000). No pattern can be read from it. Descriptions are the reader's classification ([method](method)).

**When the maintainer asked for something.** 46 pull requests received at least one request (16 merged, 27 closed, 3 open). By how the author answered:

| The author answered | Pull requests | Merged | Closed | Open |
|---|---|---|---|---|
| all requests | 13 | 8 | 5 | 0 |
| some | 14 | 4 | 8 | 2 |
| none | 18 | 3 | 14 | 1 |

(One further pull request is merged with a request that needed no answer.) Of the 5 closed after the author answered all requests, 3 were taken over by the maintainer. This is association only: an author who has left does not answer, and an author who is asked for little answers little.

## 4. Things that make no visible difference

- **A prior issue or discussion.** Among the pull requests that change code, with a prior issue or discussion: 14 merged, 18 closed, 3 open; without: 11 merged, 10 closed, 4 open. The share merged is about the same (14 of 35, 11 of 25). The rule in `CONTRIBUTING.md` exists regardless, and the maintainer holds it against [#2612](https://github.com/Kunzisoft/KeePassDX/pull/2612). The numbers neither support nor contradict it. Whether a discussion existed is the reader's judgement from the text.
- **The base branch.** Many older pull requests were opened against `master` and merged by the maintainer into `develop` himself ([#24](https://github.com/Kunzisoft/KeePassDX/pull/24), [#166](https://github.com/Kunzisoft/KeePassDX/pull/166), [#1683](https://github.com/Kunzisoft/KeePassDX/pull/1683)). 37 of 62 merged pull requests had `master` as the base. The current `CONTRIBUTING.md` asks for `develop`.

## 5. The batch of duplicates

Eight small refactoring pull requests by one author were closed as duplicates or spam within two days. They are counted once in section 3 and they make the "refactoring" row of any per-kind table misleading: 8 of the 12 refactoring pull requests are in this group.

## 6. What the table does not contain

- The time from opening to the first answer of the maintainer. It can be read from the data and has not been.
- Pull requests of members. They are merged without this process.
- Anything said outside the pull request.

## Related

[Research-Upstream-Fit](../Research-Upstream-Fit), [method](method), [pr-criteria](pr-criteria), [Upstream-PR-Checklist](../Upstream-PR-Checklist).
