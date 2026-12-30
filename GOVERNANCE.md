# InkTwin Project Governance

This document defines how **InkTwin** (`Primmius/Ink-Twin`) is maintained, how decisions are made, and how contributors can earn greater responsibility in the project.

## 1. Roles & Responsibilities

### Project Lead / BDFL
* **Rahul Kasturiya** ([@Primmius](https://github.com/Primmius) / [@Primuez](https://github.com/Primuez))
* Responsible for overall project direction, release management, security coordination, and final approval on architectural changes.

### Maintainers
* Maintainers have write access to the repository, review and merge pull requests, triage issues, and help enforce [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) and [`SECURITY.md`](./SECURITY.md).
* Active contributors who demonstrate consistent, high-quality code reviews, issue triage, or feature contributions may be invited by the Project Lead to become Maintainers.

### Contributors
* Anyone who submits issues, bug reports, documentation improvements, or pull requests following [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## 2. Decision-Making Process

* **Routine Changes (Bug Fixes, Docs, UI Polish):** Proposed via Pull Request, reviewed against `npm run lint` and `npm run build`, and merged by a Maintainer or the Project Lead.
* **Major Features & Architectural Changes:** Proposed first in a [GitHub Issue](https://github.com/Primmius/Ink-Twin/issues) so community feedback can be gathered before implementation.
* **Consensus & Tie-Breaking:** We aim for lazy consensus on GitHub Issues and PRs. If consensus cannot be reached, the Project Lead makes the final call with a clear written rationale on the thread.

## 3. Security & Release Policy

* **Security Disclosures:** All security vulnerabilities must be reported privately following [`SECURITY.md`](./SECURITY.md). Maintainers prioritize security patches and coordinate disclosure responsibly.
* **Client-Side Privacy Invariant:** Core handwriting vectorization and `.ttf` compilation must remain 100% client-side with zero unauthorized cloud storage of user handwriting samples.
* **Licensing:** The open-source repository is distributed under **AGPL-3.0** (see [`LICENSE`](./LICENSE)).

## 4. Amendments

Changes to this governance document may be proposed via Pull Request and require approval from the Project Lead.
