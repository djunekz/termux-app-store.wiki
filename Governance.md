# Governance

How decisions are made. Official text: [GOVERNANCE.md](https://github.com/djunekz/termux-app-store/blob/master/GOVERNANCE.md).

Termux App Store is community-driven infrastructure for building, validating and distributing Termux packages. It is a foundation layer, not a general-purpose app store.

## Roles

| Role | Does |
|---|---|
| **Project Lead** ([@djunekz](https://github.com/djunekz)) | Sets direction, has the final say when there is no consensus, oversees releases |
| **Maintainers** | Review PRs, enforce standards, manage CI, triage issues. Do not act alone on breaking changes |
| **Contributors** | Submit PRs, report issues, propose features, improve docs |

## How changes are made

| Kind | Process |
|---|---|
| Normal (bug fixes, package updates, docs) | Review and merge by maintainers |
| Significant (CI, tooling behavior, policy, refactors) | Issue or discussion, maintainer review, Project Lead approval if needed |
| Breaking | Proposed in an issue with rationale and migration guidance. Final approval by the Project Lead |

## Packages

Packages must follow the packaging standards and pass automated validation. A package that fails CI may be rejected or reverted. Malicious or low-quality packages are removed immediately.

## Maintainers

New maintainers are chosen for consistent, high-quality contributions and approved by the Project Lead. Maintainers can be removed for inactivity, rule violations or loss of trust.

Related: [Contributing Guide](Contributing-Guide) · [Code of Conduct](Code-of-Conduct) · [Security Policy](Security-Policy)
