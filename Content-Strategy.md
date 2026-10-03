> **Status:** draft, awaiting owner approval  
> **Audience:** both  
> **Last verified:** 2026-10-02  
> **Issues:** none yet

# Content strategy policy

This policy says what the wiki is for, who reads it, what may be published, and how a page is written, reviewed and retired. Until the owner approves it, it is a proposal.

## 1. Purpose

The wiki is how this fork communicates with two groups:

| Reader | What the wiki gives them |
|---|---|
| **Upstream maintainers** | A reviewable case for each proposal: the problem, the evidence, the decisions, the test results and how the code was written |
| **Users** | What this fork does differently, what state it is in, how to try it, and where to report a problem |

It is not a replacement for upstream's documentation, and it is not a task tracker.

## 2. Principles

1. **Reader first.** Every page names its audience in the header. A page that serves nobody is not published.
2. **One source of truth per kind of information.**
   - Issues track work and decisions in progress.
   - The wiki publishes results and settled decisions.
   - The repository holds code, tests and test fixtures.
   - A wiki page links to the issue it comes from and copies nothing that will go stale.
3. **Findings are not decisions.** Research and test pages contain what was found and how. They contain no recommendation. Decisions live only in `Decisions` and in the proposal page, each with a reason, a date and who decided.
4. **Every claim has an evidence level.** Mark claims as *verified* (read or run at the primary source), *reported* (from a secondary source, not checked) or *unknown* (not examined). Never write a reported claim as fact.
5. **Honest status.** A page says whether it is a draft, a proposal or settled. Nothing is called "done" that has not been tested.
6. **Human accountability.** A named person is responsible for every page. How tools helped is disclosed (section 8).
7. **No pressure.** Pages written for upstream do not argue for urgency or push for approval. They present evidence and leave the decision to the maintainers.

## 3. Page types

| Type | Name prefix | Contains | Must not contain |
|---|---|---|---|
| Proposal | `Proposal-<upstream issue#>-<slug>` | Problem, evidence, scope, decisions taken, patch size, test results, status | Unlabelled opinions |
| Research | `Research-<topic>` | Findings with evidence level, sources, what was not covered | Decisions, recommendations |
| Test report | `Test-<topic>` | Setup, steps, results, evidence, what was not tested | Conclusions beyond the data |
| Code notes | `Code-Notes-<topic>` | What the code does, with file and line references and the commit read | Plans or opinions |
| Decision log | `Decisions` | ID, decision, reason, date, who decided | Discussion |
| Feature | `Features` (one section per feature) | What it does, how to use it, limits, upstream status | Internal design detail |
| Process | `Fork-Workflow`, `Upstream-PR-Checklist`, this page | Rules and checklists | Project-specific findings |

New types need an entry in this table first.

## 4. Page header

Every page starts with this block:

```
> **Status:** stub | draft | proposed | accepted | merged-upstream | superseded
> **Audience:** upstream | users | both
> **Last verified:** YYYY-MM-DD
> **Issues:** fork #n, upstream #n
```

Research and test pages add: `**Read at:** <source and commit or version>`.

## 5. Naming and structure

- File names use `Type-Topic-Words` with hyphens, matching the table above. A name never changes after publication. A renamed page leaves a short redirect page behind, so existing links keep working.
- The wiki has no folders in the page list. The prefix is the hierarchy, and `_Sidebar` is the navigation.
- A page is linked from `_Sidebar` or from a parent page. A page without an inbound link is unfinished.
- Pages in the sidebar exist. A planned page that is not written yet is created as a **stub** (status `stub`), so that links work. A stub says it is a placeholder, lists what it will contain, and makes no claims. It has no "last verified" date (`never`). A stub is replaced by a real page, or removed with its sidebar entry.
- Images live in an `images/` folder in the wiki repository, with a descriptive file name and alt text on every use.

## 6. Writing rules

- English, plain sentences, active voice. Short pages beat long ones; split a page that covers two topics.
- State results before method. The first three lines of a page give its answer.
- Quote the source when quoting a standard or a maintainer, and name the section.
- Give file and line references with the commit they refer to. Lines move.
- Say what was **not** covered. A page ends with a "Not covered" list when relevant.
- Dates are absolute (`2026-10-02`), never "yesterday" or "recently".

## 7. Privacy and safety

Published pages never contain:

- real credentials, keys, tokens or database contents;
- device serial numbers, personal file paths, account names or e-mail addresses beyond what is public;
- logs or screenshots before they were checked for such data;
- exploit details for an unreported vulnerability. A suspected vulnerability goes to upstream's security channel first.

Test material is created for the purpose, labelled as such, and uses documented, non-secret passwords.

## 8. Tool use disclosure

For pages about code or research that tools helped produce, `AI-Disclosure` records the tools and models used, what they were used for, and what was reviewed by hand and how. A page that rests on a tool's output says so, and the claim keeps its evidence level until a person has checked it at the source.

## 9. Review and publication

The wiki has no pull-request review, so review is a step the author performs:

1. Check the page against its type's "must not contain" column.
2. Check every claim for its evidence level and every link.
3. Check section 7 (privacy) line by line.
4. Check that the issue links in the header are current.
5. Commit with a message that names the page and the change. One page or one concern per commit.

A proposal or decision page needs the owner's explicit approval before it is pushed. Research and test pages are pushed after steps 1 to 4.

## 10. Maintenance

- A page's **Last verified** date is updated only when someone has rechecked it, never as a side effect of editing.
- A page that depends on a code version names that version. When upstream changes the relevant code, the page is marked *superseded* or re-verified.
- Retired pages are marked *superseded* with a link to the replacement. They are not deleted, so that citations stay valid.
- A page not verified for six months, and still marked *accepted*, is reviewed or marked *superseded*. (The six months is a proposal.)

## 11. Open points

- [ ] Is a licence statement for wiki text needed beyond the footer's GPL-3.0 reference?
- [ ] Who may edit the wiki, and is a second reviewer ever required?
- [ ] Is the six-month review interval right?
- [ ] Does `Changelog` follow a standard format?
