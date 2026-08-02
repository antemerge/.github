# AnteMerge

**Automated pull request review platform for engineering teams.**

AnteMerge is an early-stage SaaS product designed to reduce the time and effort required to review pull requests while preserving human ownership of engineering decisions.

> Project status: private MVP planning and initial development.

## Product goal

AnteMerge analyzes proposed code changes before they are merged and turns the analysis into clear, actionable review findings.

The platform is focused on the pull request lifecycle. It is not intended to replace CI/CD pipelines, deployment platforms, code owners, or human reviewers.

## Initial MVP scope

The first version should be able to review a pull request from beginning to end:

1. Authenticate through a GitHub App.
2. Receive or retrieve pull request information.
3. Read the pull request diff.
4. Download or access the changed files required for analysis.
5. Execute deterministic and AI-assisted review checks.
6. Produce structured, traceable findings.
7. Present the review result in the pull request workflow.

GitHub is the first supported source control platform. GitLab support is planned after the initial GitHub flow is stable.

## Product principles

- **Review before merge:** findings must help engineers make decisions before code reaches production.
- **Human ownership:** AnteMerge supports reviewers; it does not silently approve or merge changes.
- **Least privilege:** integrations must request only the permissions required for each capability.
- **Actionable findings:** every finding should explain the problem, its impact, and a reasonable next action.
- **Traceability:** results should be linked to the analyzed repository, pull request, commit, file, and line whenever possible.
- **Deterministic core:** critical processing should remain testable and reproducible, with AI used as an augmentation layer.
- **Provider independence:** external Git and AI providers should be isolated behind clear interfaces.
- **Secure by default:** source code, credentials, webhook payloads, and customer metadata must be handled conservatively.

## Technical direction

The initial backend and core services will be implemented in **Go**.

The project starts as a **monorepo** to reduce operational complexity during the MVP. Components may be separated later only when ownership, scaling, deployment, or security boundaries justify it.

Current decisions:

- Language: Go
- Source control integration: GitHub App
- Default branch: `main`
- Development model: short-lived branches and pull requests
- Merge strategy: squash merge
- Architecture records: ADRs under [`docs/adr`](docs/adr/README.md)

Still to be defined through implementation issues and ADRs:

- Persistence technology
- Asynchronous processing and queueing
- AI provider strategy
- Public API design
- Frontend architecture
- Deployment platform
- Observability stack
- Billing and tenant isolation

## Repository status

The repository is currently being prepared before the first production code is added.

The first development milestone is:

> **Epic 01 — Git Integration:** authenticate with GitHub, read pull requests, read diffs, and access changed files.

## Contributing

Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a pull request.

Security vulnerabilities must not be reported through public issues. Follow [`SECURITY.md`](SECURITY.md).

## License

This repository is private and no open-source license has been granted. Do not copy, redistribute, or publish its contents without authorization from the AnteMerge maintainers.