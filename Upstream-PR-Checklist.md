> **Status:** draft  
> **Audience:** upstream  
> **Last verified:** 2026-10-02  
> **Issues:** fork #5

Requirements for a pull request to upstream [Kunzisoft/KeePassDX](https://github.com/Kunzisoft/KeePassDX), taken from upstream's `CONTRIBUTING.md` (as of `develop` at `f799098c9`, read 2026-10-02). If the two differ, upstream's file wins.

This page is fork-only. It is a wiki page, so that it does not clash with upstream's root `CONTRIBUTING.md`. How we work in this fork is in [FORK-WORKFLOW.md](Fork-Workflow).

Use the boxes as the pre-PR checklist.

## Before writing code

- [ ] The feature has been discussed in a dedicated issue and the need is established. (Feature Contributions)
- [ ] Architectural choices are discussed beforehand where possible. (Development Assistance)
- [ ] The change does not need a network connection or new permissions. (General Guidelines)
- [ ] The app stays a file-editing application using the Storage Access Framework. (General Guidelines)

## Code

- [ ] Follows the existing architectural patterns and Android best practices of the project. (Code Quality)
- [ ] Nothing is duplicated: no concept, function or piece of code. (Code Quality)
- [ ] Style, formatting and conventions match the rest of the code base. (Code Quality)
- [ ] Code is simple and manageable; complexity is delegated to managers or modules. (General Guidelines)
- [ ] Lightweight: no bloated or overly verbose code. (General Guidelines, Development Assistance)
- [ ] Every change is auditable: no obfuscation, no non-deterministic behavior. (Security)
- [ ] Where usability and security conflict, security wins, with minimal user frustration. (General Guidelines)

## Dependencies

- [ ] No unnecessary dependency. A new library needs strong justification and maintainer approval. (Dependencies)
- [ ] Version increments of existing libraries are in a separate commit. (Dependencies)

## Tests and documentation

- [ ] Thorough tests: the more unit and UI tests, the better. (Tests)
- [ ] Regressions checked. (Tests)
- [ ] Test conditions are described: Android version, reproduction steps. (Tests)
- [ ] Changes are documented with code comments or updated documentation. (Documentation)

## Commits

- [ ] Small logical steps, no monolithic commit. (Commits)
- [ ] Descriptive commit messages. (Commits)
- [ ] Branch is up to date with `develop`. (Commits)
- [ ] No unrelated changes, such as CI/CD files. (Commits)

## Pull request description

- [ ] States the expected outcome and how it integrates with existing features. (Submission Requirements)
- [ ] Includes implementation details and the technical and architectural decisions made. (Submission Requirements)

## Development assistance (must be stated in the PR)

- [ ] Explicit statement that every line was manually reviewed, tested and understood. (Development Assistance)
- [ ] The code and materials do not infringe on intellectual property rights. (Development Assistance)
- [ ] Every code-generation tool used is identified: model, agent and service. Upstream prefers a local, fully open-source model. (Development Assistance)
- [ ] The author of all code is clearly identified. (Development Assistance)
- [ ] No brute-force generation loops or excessive resource consumption. (Development Assistance)

## Licensing

- [ ] The contributor is the original author or has the right to submit the code. (Licensing)
- [ ] The contribution is compatible with GPL-3.0 and is licensed under it. (Copyleft, Licensing)

## Process facts from upstream

- Pull requests undergo a manual review. "Just having a feature work as expected is not enough for approval."
- A PR may be refused for substandard code quality, unnecessary technical debt, architectural inefficiency or an excessive estimated energy footprint.
- No pressure on approval is acceptable: reviews are meant to be unhurried.
- As a maintainer-led project, a PR may be modified or rejected to keep the app's standards.

## Not for the PR

Fork-only material must stay out of the PR diff: `FORK-WORKFLOW.md`, `docs/`, `cprima-fork/test-fixtures/`, `cprima-fork/tools/`. See [FORK-WORKFLOW.md](Fork-Workflow).
