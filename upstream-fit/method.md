> **Status:** draft  
> **Audience:** upstream, maintainers of this fork  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#2](https://github.com/cprima-forks/KeePassDX/issues/2), fork [#5](https://github.com/cprima-forks/KeePassDX/issues/5)

# Upstream fit: method

How the data of [Research-Upstream-Fit](../Research-Upstream-Fit) was gathered, and what it cannot show.

## Source

- Repository: `Kunzisoft/KeePassDX`, all pull requests in every state, read from the GitHub REST API on **2026-10-03**: 134 pull requests (numbers 24 to 2724).
- **Non-maintainer** means `author_association` is `CONTRIBUTOR` or `NONE`: 130 pull requests (77 and 53). The 4 pull requests of the association `MEMBER` are left out. The maintainer who answers is `J-Jamet`.
- For each of the 130: size (additions, deletions, files, commits), the file names, the commit titles, the description, and **every comment** (conversation comments, review comments, reviews). 291,654 characters in all.

## Outcome

Read from the API, not from the comments:

| Outcome | Rule |
|---|---|
| merged | `merged_at` is set |
| open | state is open |
| closed | state is closed and `merged_at` is empty |

**A closed pull request is not a rejected one.** The maintainer often takes the idea over: he applies the patch to `develop`, implements it himself, or opens his own pull request from the author's branch. GitHub then shows the original as closed. The coding records this as `taken_over`.

## Coding of the comments

Each of the 130 pull requests was read by a model, which filled the same record for all of them:

`kind`, `maintainer_stated_reason`, `maintainer_requests` (a list), `author_responded_to_requests`, `taken_over`, `discussed_before`, `body_quality`, `process_notes`, `lessons`.

Rules given to the reader: facts only; a reason comes from what someone wrote; "not stated" when no comment gives one; quotes of at most 25 words, verbatim.

Checks made afterwards:

- 130 records, none missing, none twice, every record has all keys.
- The outcome in every record equals the outcome from the API.
- Of the 98 quotes, **95 occur verbatim** in the comments. Three do not: #170 (a paraphrase), #190 and #711 (shortened). For those three the quoted part of the reason is the reader's wording or an abbreviation, not the maintainer's exact words.

**What was not checked:** the other fields (kind, whether the author responded, whether the maintainer "took over") are the reader's judgement. They were **not** compared with the comments one by one. A figure in the findings that depends on them says so, and none of them is a measurement.

## Limits

- **One project, one maintainer.** The record says what happened in this project. It is not a statement about pull requests in general.
- **Small groups.** After excluding duplicates there are 60 pull requests that change code. A difference of two or three is not a result.
- **Association is not cause.** Larger pull requests have longer descriptions and also more problems. The tables show what goes together, and the findings say so.
- **What is not written is not here.** A decision taken in a chat, a release plan, or a mail is invisible. "Not stated" means not stated in the pull request.
- **Time.** The project's rules changed. `CONTRIBUTING.md` has a section on development assistance that older pull requests could not have known.
- **Eight near-identical pull requests** by one author in two days (#2709 to #2722) are counted as one group where it matters, and the table lists them anyway.

## Reproduce

Scripts are in `cprima-fork/tools/upstream_fit/` of the fork: `fetch_prs.py` (the API data) and `make_pr_table.py` (the table). The coding is not a script: it is the reading described above. The result is [pull-requests.csv](pull-requests.csv), regenerated from the API data and the coding.

## Related

[Research-Upstream-Fit](../Research-Upstream-Fit), [findings](findings), [pr-criteria](pr-criteria), [Upstream-PR-Checklist](../Upstream-PR-Checklist).
