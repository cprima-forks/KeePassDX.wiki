> **Status:** draft  
> **Audience:** maintainers of this fork; upstream later  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#2](https://github.com/cprima-forks/KeePassDX/issues/2), fork [#5](https://github.com/cprima-forks/KeePassDX/issues/5)

# Upstream fit: criteria

What the pull request record ([findings](findings)) and upstream's own rules say a pull request to `Kunzisoft/KeePassDX` has to meet, and where this fork stands. The rules of `CONTRIBUTING.md` are already listed as boxes on [Upstream-PR-Checklist](../Upstream-PR-Checklist) and are not repeated here. This page adds what the record shows and ties each criterion to what this fork can show for it.

All criteria are **proposed**. A criterion is only as good as its evidence, and the evidence is one project and one maintainer ([method](method)). A criterion never changes a requirement of [Expected-Behaviour-Tel-Links](../Expected-Behaviour-Tel-Links).

**Basis:** *record* = observed in the pull requests; *rule* = written in `CONTRIBUTING.md`; *both*.
**Status** (as of 2026-10-03): `met`, `partly`, `not met`, `open` (needs a decision or a fact), `later` (only decidable when the pull request exists).

| ID | Criterion | Basis | Evidence | Status | Where this fork shows it |
|---|---|---|---|---|---|
| PF-001 | The change needs no network access and no new permission. | both | Rule "no unnecessary permissions and no internet connection". Not merged for this reason: [#1146](https://github.com/Kunzisoft/KeePassDX/pull/1146), [#2093](https://github.com/Kunzisoft/KeePassDX/pull/2093). | **met** | The change hands a `tel:` link to Android. Against `develop` (`f799098c9`) the app manifest is unchanged. The `queries` entry for `tel:` is in the debug-only LinkLab. |
| PF-002 | The change keeps KeePassDX a viewer of stored data: it does not place a call or rewrite the value. | record | The maintainer's refusals are about what the app should be: [#2568](https://github.com/Kunzisoft/KeePassDX/pull/2568), [#2107](https://github.com/Kunzisoft/KeePassDX/pull/2107). | **met** | [Vision](../Vision) states it ("KeePassDX never places a call"). R-048 (the copy button copies the whole value) and R-049 (viewing, tapping or long-pressing never changes the stored text), both proposed. |
| PF-003 | Where a standard defines the behaviour, the change follows it and says which clause. | record | [#2391](https://github.com/Kunzisoft/KeePassDX/pull/2391) was refused because it departed from WebAuthn. | **met** | 62 requirements, each with a basis of `standard` or `owner-decision`, from RFC 3966 and E.123. |
| PF-004 | The need and the design were discussed in an issue before code was written. | both | Rule "discussed in a dedicated issue". The maintainer's first objection to [#2612](https://github.com/Kunzisoft/KeePassDX/pull/2612). The numbers show no difference ([findings](findings) section 4). | **partly** | Upstream issue [#1852](https://github.com/Kunzisoft/KeePassDX/issues/1852) exists and is open with 2 comments. The design (one file, one line, feature flags) has not been put to the maintainer yet. |
| PF-005 | The pull request holds the author's own change and nothing else. | both | [#79](https://github.com/Kunzisoft/KeePassDX/pull/79), [#110](https://github.com/Kunzisoft/KeePassDX/pull/110), [#917](https://github.com/Kunzisoft/KeePassDX/pull/917), [#1176](https://github.com/Kunzisoft/KeePassDX/pull/1176). Rule "avoid unrelated changes". | **partly** | In `app/src/main` the fork differs from `develop` by one new file (`SpikeLinkify.kt`) and one line in `TextFieldView.kt`. The fork also carries the build lines, `cprima-fork/` and the tests. A pull request has to be cut from the first two. |
| PF-006 | The change is small. | record | Code pull requests that were merged: median 86 lines. Closed: 190. [#2438](https://github.com/Kunzisoft/KeePassDX/pull/2438) (+3040) and [#2612](https://github.com/Kunzisoft/KeePassDX/pull/2612) (+1787) are examples of the large ones. | **met** | 112 lines in `app/src/main`. The tests are separate and are not counted here. |
| PF-007 | The description says what the change does and why. | record | Merged code pull requests: 16 of 25 say what and why; one-line descriptions: 3 merged, 9 closed. | **later** | [Proposal-1852-tel-links](../Proposal-1852-tel-links) and [Expected-Behaviour-Tel-Links](../Expected-Behaviour-Tel-Links) hold the material. The description is written when the pull request is. |
| PF-008 | The description says how the change was tested, under which conditions. | rule | Rule "Provide as much detail as possible about the conditions under which tests were run". In the record 7 code pull requests state how they were tested; 1 of them was merged, and the group shows no pattern ([findings](findings) section 3). | **partly** | 141 cases on the JVM and on a phone, requirements to cases to results in [traceability](../test-management/traceability). Run pages name the environment. Only one phone and one Android version have run; the emulator comparison is open. |
| PF-009 | The author answers every request of the maintainer. | record | Authors who answered all requests: 8 of 13 merged. Authors who answered none: 3 of 18 merged. | **later** | A property of the conversation, not of the code. |
| PF-010 | One pull request, not a series of near-identical ones. | record | Eight duplicates within two days, [#2709](https://github.com/Kunzisoft/KeePassDX/pull/2709) to [#2722](https://github.com/Kunzisoft/KeePassDX/pull/2722), were closed as duplicate or spam. | **later** | The plan is one pull request. |
| PF-011 | The pull request names the tools that produced the code, and the author states that every line was reviewed, tested and understood. | both | Rule "Development Assistance". Raised in [#2438](https://github.com/Kunzisoft/KeePassDX/pull/2438), [#2544](https://github.com/Kunzisoft/KeePassDX/pull/2544), [#2583](https://github.com/Kunzisoft/KeePassDX/pull/2583), [#2612](https://github.com/Kunzisoft/KeePassDX/pull/2612). | **open** | See below. [AI-Disclosure](../AI-Disclosure) is still a stub. |
| PF-012 | The code is not the product of a brute-force generation loop and is not bloated. | rule | Rule "Development Assistance". [#2612](https://github.com/Kunzisoft/KeePassDX/pull/2612): "automatic generation" before discussion. | **open** | See below. |
| PF-013 | The change can be audited in a manual review: every line, including dependencies, is readable and testable. | rule | Rule "Security". | **met**, as far as the size shows | No new dependency. 111 lines in one file. |
| PF-014 | The branch is based on `develop` and is up to date when the pull request is made. | rule | Rule "up to date with the develop branch". 37 of the 62 merged pull requests had `master` as the base and the maintainer merged them into `develop` himself; the rule is the newer one. | **later** | The branch `feature/1852-tel-scheme` is based on `develop` at `f799098c9`. |
| PF-015 | The pull request can wait. | record | [#1074](https://github.com/Kunzisoft/KeePassDX/pull/1074) was open four years; [#2086](https://github.com/Kunzisoft/KeePassDX/pull/2086) was planned for a later major version; the maintainer took over 18 of 60 closed pull requests. Rule "No pressure". | **later** | The plan is that the evidence package is useful if the maintainer implements the idea himself. |

## PF-011 and PF-012: the open decisions

`CONTRIBUTING.md` asks for three things about code that was produced with an assistant: every tool, model and service is named; the author states that every line was reviewed, tested and understood; and generation tools are used with models trained on data with proper usage rights, preferably with a fully open-source value chain. It says a pull request may be refused for an excessive estimated energy footprint, and that brute-force generation loops are to be avoided.

This fork's code, tests, tooling and documentation were produced with the help of an AI assistant (Claude Code), over many sessions. That is a fact the pull request has to state if it is made. Whether it meets the rule on models and energy is a judgement for upstream's maintainer, and nothing in the record tells how he would decide for this case. The record shows that the topic is raised, and that [#2544](https://github.com/Kunzisoft/KeePassDX/pull/2544) was held until the author answered the questions, not until the code was changed.

Two decisions are the owner's:

1. **What the disclosure says, and how detailed it is** (tool, model, what it produced, what was reviewed by hand and how). To be written on [AI-Disclosure](../AI-Disclosure).
2. **Whether to ask the maintainer first**, in upstream issue [#1852](https://github.com/Kunzisoft/KeePassDX/issues/1852), before any pull request, whether the contribution is acceptable under that rule.

## How this page is kept

- A criterion is added only with evidence in [findings](findings) or a rule in `CONTRIBUTING.md`.
- A status changes when its evidence does, and `Last verified` changes with it.
- The data is regenerated from the API; the figures here are then checked against [findings](findings).

## Related

[Research-Upstream-Fit](../Research-Upstream-Fit), [method](method), [findings](findings), [Upstream-PR-Checklist](../Upstream-PR-Checklist), [Test-Strategy](../Test-Strategy).
