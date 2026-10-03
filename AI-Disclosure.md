> **Status:** draft  
> **Audience:** upstream  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#2](https://github.com/cprima-forks/KeePassDX/issues/2), fork [#5](https://github.com/cprima-forks/KeePassDX/issues/5)

# AI disclosure

How an AI assistant was used for the `tel:` link work in this fork. Upstream's `CONTRIBUTING.md` asks that a pull request identifies every code-generation tool and states how the code was reviewed ([Upstream-PR-Checklist](Upstream-PR-Checklist), "Development assistance"). This page holds the facts. **Sentences marked "Owner:" can only be made by the owner of the fork. They are open and are not yet written.**

## The rule, in short

`CONTRIBUTING.md` section "Development Assistance" asks for:

1. A statement that the contributor manually reviewed, tested and understood every line.
2. No infringement of intellectual property; tools should use models trained on data with proper usage rights, preferably with a fully open-source value chain.
3. Efficient, ethical and pragmatic use of resources; no brute-force generation loops; no bloated code. A pull request may be refused for an excessive estimated energy footprint.
4. Every code-generation tool named: specific model (preferably local and open-source), agent, service. The contributor stays responsible for every piece of code submitted.
5. Architectural choices discussed beforehand where possible.

## What was used

| Item | Fact |
|---|---|
| Tool | Claude Code (Anthropic's command-line coding agent), run on the owner's computer |
| Service | Anthropic's hosted API. The model does not run locally. |
| Model | Claude models of Anthropic; the session this page was written in used `claude-sonnet-5-5`. The models of the earlier sessions are not recorded in the repository. Owner: list them from the session records, or state that they are unknown. |
| Open-source or local | **No.** The models are proprietary and hosted. Upstream prefers local and open-source ones. |
| Training data and usage rights | Not known to the owner of the fork. The provider's statements are the only source. Owner: state what is referred to. |

## What the assistant was used for

| Area | Where | Use of the assistant |
|---|---|---|
| Feature code | `app/src/main/.../view/SpikeLinkify.kt` (new, 111 lines) and one added line in `TextFieldView.kt` | Owner: state who wrote it, and how it was changed after generation. |
| Tests | `app/src/test`, `app/src/androidTest`, `cprima-fork/app/sharedTest` | Written and run with the assistant. |
| Test data and requirements | 62 requirements, 141 cases, 115 values (`tel-values.json`, `tel-cases/*.json`, `requirements.csv`) | Drafted with the assistant from RFC 3966 and ITU-T E.123, then decided by the owner: the requirement basis (`standard` or `owner-decision`) and the scope are the owner's decisions. |
| Debug tooling | `cprima-fork/app/debug` (LinkLab), `cprima-fork/test-fixtures`, `cprima-fork/tools` | Written with the assistant. Debug build only; **not part of a pull request**. |
| Documentation | this wiki | Drafted with the assistant and revised by the owner. |
| Research | PR record of upstream ([Research-Upstream-Fit](Research-Upstream-Fit)) | The comments were read and coded by a model. The method page says which checks were made. |

What a pull request would contain is only the first two rows: one new file and one added line in `app/src/main`, and the tests. The debug tooling and the wiki stay in the fork.

## How the output was checked

These are controls that exist and can be inspected. **None of them is a manual line-by-line review**, and this page does not claim one.

- **Requirements before code.** Requirements follow the standards and are written down first. Test results never change a requirement ([Test-Strategy](Test-Strategy)).
- **Tests.** The normal test task passes on the desktop JVM and on a Fairphone FP4 (Android 13). The cases that are expected to fail are kept as evidence, not removed ([traceability](test-management/traceability), [defects](test-management/defects)).
- **Evidence from a phone.** Screenshots with their sidecar files record what Android did on a real device ([Test-Evidence](Test-Evidence)).
- **Workflow rules for the assistant.** No code edits until requirements and design are approved. No commit without the owner's request. Run pages and screenshots are written only on request.
- **Delta to upstream.** The difference to upstream `develop` in `app/src/main` is small enough to read in full: 112 lines in two files.

## Open items (owner)

- [ ] **Review statement.** Owner: the sentence "I manually reviewed, tested and understood every line" can only be made after that review has happened. It is not made here. If it is made, say which files were read line by line and when.
- [ ] **By-hand share.** Owner: which parts of the 112 lines of feature code were written by hand and which were generated, if the distinction exists.
- [ ] **Models.** Owner: the models of the earlier sessions.
- [ ] **Training data and licensing of the models.** Owner: whether a statement is possible beyond the provider's own.
- [ ] **Energy.** No measurement exists, and no estimate has been made. The number of sessions, the volume of generated code and the test runs are not recorded in the repository. Owner: state whether an estimate is wanted and on what basis, or say so plainly.
- [ ] **Authorship in the commits.** The owner's setting keeps author and co-author lines out of commit messages, so the history of the fork does not mark which commits were produced with the assistant. Upstream asks that "all code in the Pull Request clearly identifies its author and any code-generation tools". For a pull request the identification would therefore have to be in the description of the pull request, or the setting would have to change for those commits. Owner: decide.
- [ ] **Ask first.** Whether to ask the maintainer, in upstream issue [#1852](https://github.com/Kunzisoft/KeePassDX/issues/1852), whether a contribution produced this way is acceptable, before a pull request is made ([pr-criteria](upstream-fit/pr-criteria), PF-011 and PF-012).

## Related

[Upstream-PR-Checklist](Upstream-PR-Checklist), [Research-Upstream-Fit](Research-Upstream-Fit), [Test-Strategy](Test-Strategy), [Proposal-1852-tel-links](Proposal-1852-tel-links).
