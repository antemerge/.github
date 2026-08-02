# Contributing to AnteMerge

Thank you for contributing to AnteMerge.

AnteMerge is currently in private MVP development. The contribution process is intentionally lightweight, but every change should remain traceable, reviewable, and safe.

## Working language

Use English for:

- Source code and identifiers
- Commit messages
- Pull request titles and descriptions
- Issues
- Architecture Decision Records
- Technical documentation

User-facing product content may be localized later.

## Before starting

Every non-trivial change should be associated with a GitHub issue.

The issue should describe:

- The problem or objective
- The expected outcome
- Acceptance criteria
- Dependencies or known constraints
- Security or architecture implications, when relevant

Small documentation corrections and obvious maintenance fixes may be opened directly as pull requests.

## Branch strategy

The default branch is `main`.

Create short-lived branches from an up-to-date `main` branch.

Accepted prefixes:

```text
feat/<short-description>
fix/<short-description>
chore/<short-description>
docs/<short-description>
refactor/<short-description>
test/<short-description>

Examples:

feat/github-app-authentication
feat/read-pull-request-diff
fix/webhook-signature-validation
chore/bootstrap-go-module
docs/record-github-integration-decision

Do not create a long-lived develop branch.

Commit messages

Use concise Conventional Commit-style messages:

feat: add GitHub App authentication
fix: reject invalid webhook signatures
docs: document repository strategy
chore: initialize Go workspace
refactor: isolate pull request provider interface
test: cover diff parser edge cases

Keep each commit focused on one logical change. Do not include unrelated formatting or generated files unless they are required by the change.

Pull requests

All changes to main should be introduced through a pull request, including changes created by maintainers.

A pull request should:

Reference the related issue

Explain why the change is needed

Describe what changed

Explain how the change was validated

Identify risks, migrations, or follow-up work

Remain small enough to review safely

Draft pull requests are encouraged for early technical alignment.

The preferred merge strategy is squash merge. The final pull request title should be suitable as the squash commit message.

Pull request titles

Use the same prefixes as commit messages:

feat: add GitHub App authentication
fix: handle deleted files in pull request diffs
docs: add ADR process
chore: configure repository governance

Code quality

When Go code is present, changes should normally pass:

gofmt -w .
go test ./...
go vet ./...

Additional linting and security checks will be added to CI as the repository evolves.

New behavior should include automated tests whenever practical. Bug fixes should include a regression test when the failure can be reproduced reliably.

Definition of done

A change is considered complete when:

Its acceptance criteria are satisfied

Relevant tests have been added or updated

Existing tests pass

Documentation has been updated when behavior or architecture changed

No secrets or sensitive customer data were committed

Security implications were considered

Required ADRs were created or updated

Pull request conversations were resolved

Required repository checks pass

Architecture decisions

Create an Architecture Decision Record when a change introduces or materially changes:

Service or component boundaries

Persistence or queueing technologies

Authentication or authorization models

Git provider abstractions

AI provider abstractions

Public APIs or event contracts

Tenant isolation

Source-code retention

Deployment architecture

Security-sensitive data flows

Follow the process in docs/adr/README.md.

Security requirements

Never commit:

GitHub App private keys

OAuth client secrets

API tokens

Webhook secrets

Cloud credentials

Customer source code or pull request payloads

Production configuration containing sensitive values

Local environment files such as .env

Use environment variables or an approved secret manager for sensitive configuration.

GitHub webhook requests must be authenticated before their payload is trusted or processed.

Request the minimum GitHub App permissions required for the implemented capability.

Report vulnerabilities according to SECURITY.md.

Generated and third-party code

Avoid committing generated files unless they are required to build, test, distribute, or operate the project.

Third-party dependencies must have a clear purpose and compatible licensing. Prefer standard library functionality when it provides a simpler and sufficiently reliable solution.

Maintainer review

The @antemerge/maintainers team owns the repository by default through CODEOWNERS.

During the single-maintainer phase, pull requests are still required for traceability, even when an independent approval cannot yet be enforced.