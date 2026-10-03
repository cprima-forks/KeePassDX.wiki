> **Status:** draft  
> **Audience:** upstream, maintainers of this fork  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#2](https://github.com/cprima-forks/KeePassDX/issues/2), fork [#5](https://github.com/cprima-forks/KeePassDX/issues/5)

Research notes. Nothing here is a decision.

# Upstream fit

The question: **what happens to pull requests from people who do not maintain `Kunzisoft/KeePassDX`, and what does that mean for a pull request about `tel:` links?**

Data: all 134 pull requests of the project, read on 2026-10-03. 130 are by non-maintainers, with every comment read: **62 merged, 60 closed, 8 open**. 18 of the 60 closed were taken over by the maintainer, so "closed" is not "rejected".

## What the record shows, in short

- When a pull request is not merged, the reason is most often **about the project's scope** (no network, a file editor, a separate app or module, a standard to follow), **about what the pull request contains** (more than the author's own change), or **about the design not being discussed first**. Several reasons at once are normal.
- Merged code pull requests are **smaller** (median 86 lines against 190 for the closed ones) and their descriptions say **what and why**; one-line descriptions were mostly closed.
- Authors who **answered the maintainer's requests** were mostly merged (8 of 13); authors who answered none, rarely (3 of 18).
- A prior issue or discussion makes **no visible difference** in the numbers, while upstream's rules ask for one.
- **AI assistance is a live topic**: four pull requests have it in the discussion, and `CONTRIBUTING.md` has a section on it.

All with the limits of [method](upstream-fit/method): one project, one maintainer, small groups, association and not cause.

## Pages

| Page | What it holds |
|---|---|
| [method](upstream-fit/method) | where the data comes from, how outcomes and reasons were determined, what was checked, what is weak |
| [findings](upstream-fit/findings) | the observations, with counts and pull request numbers; no advice |
| [pr-criteria](upstream-fit/pr-criteria) | criteria PF-001 to PF-015, each with its basis, evidence and the status of this fork |
| [pull-requests.csv](upstream-fit/pull-requests.csv) | one row per pull request: facts from the API and the coding of the comments |
| [Upstream-PR-Checklist](Upstream-PR-Checklist) | the rules of `CONTRIBUTING.md` as boxes (not repeated in the pages above) |

## What this means for the fork, as of today

- Of the 15 criteria, 5 are met, 3 partly, 5 are decidable only when the pull request exists, and **2 are open decisions of the owner**: how to disclose the use of an AI assistant, and whether to ask the maintainer first ([pr-criteria](upstream-fit/pr-criteria)).
- The size of the change in `app/src/main` (one new file, one added line in `TextFieldView.kt`) is within what the record shows is merged.
- Nothing has been proposed upstream beyond the existing issue [#1852](https://github.com/Kunzisoft/KeePassDX/issues/1852).

## Related

[Vision](Vision), [Proposal-1852-tel-links](Proposal-1852-tel-links), [Upstream-PR-Checklist](Upstream-PR-Checklist), [AI-Disclosure](AI-Disclosure), [Test-Strategy](Test-Strategy).
