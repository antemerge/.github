# Architecture Decision Records

This directory stores Architecture Decision Records (ADRs) for AnteMerge.

An ADR captures a significant technical decision, the context that led to it, the alternatives considered, and the consequences accepted by the project.

ADRs are not implementation tutorials. They preserve the reasoning behind decisions that would otherwise be lost in issues, pull requests, or chat conversations.

## When an ADR is required

Create or update an ADR when a change introduces or materially changes:

- Service or component boundaries
- Monorepo or multi-repository strategy
- Git provider abstractions
- GitHub App authentication and permission models
- Webhook processing and delivery guarantees
- Pull request ingestion or diff-processing architecture
- Persistence technology or data model boundaries
- Queues, jobs, or asynchronous processing
- AI provider abstractions and data-sharing rules
- Public APIs, internal contracts, or event schemas
- Tenant isolation
- Source-code storage or retention
- Secrets management
- Deployment platform or runtime model
- Observability architecture
- A security-sensitive data flow
- A decision that would be expensive to reverse

An ADR is usually not necessary for:

- Small bug fixes
- Routine dependency updates
- Formatting or naming changes
- Local refactoring that preserves existing boundaries
- Implementation details already covered by an accepted ADR

When uncertain, open the pull request with the ADR marked as proposed and let the review determine whether it should remain.

## File naming

Use a four-digit sequence followed by a short kebab-case title:

```text
0001-use-go-for-the-core-platform.md
0002-start-with-a-monorepo.md
0003-use-a-github-app-for-integration.md

Do not reuse numbers from rejected, deprecated, or superseded ADRs.

Status values

Each ADR must use one of these statuses:

Proposed: under discussion and not yet binding

Accepted: approved and expected to guide implementation

Rejected: evaluated but not selected

Deprecated: no longer recommended, but not directly replaced

Superseded: replaced by another ADR

A superseded ADR must link to its replacement. The replacement should link back to the previous decision.

Decision process

Create the ADR as Proposed.

Link it to the relevant issue and pull request.

Describe the context and constraints.

Document realistic alternatives.

State the decision clearly.

Record positive and negative consequences.

Merge the ADR with the implementing change or before implementation begins.

Change its status to Accepted, Rejected, or another final state during review.

Do not rewrite the history of an accepted ADR to make a later decision appear inevitable. Create a new ADR when the decision changes.

ADR template

Copy the following template into a new numbered file:

# ADR NNNN: Decision title

- Status: Proposed
- Date: YYYY-MM-DD
- Owners: @antemerge/maintainers
- Related issues:
- Supersedes:
- Superseded by:

## Context

Describe the problem, constraints, assumptions, and forces that make a decision necessary.

## Decision drivers

- Driver one
- Driver two
- Driver three

## Considered options

1. Option one
2. Option two
3. Option three

## Decision

State the selected option and the boundaries of the decision.

## Rationale

Explain why this option best satisfies the decision drivers.

## Consequences

### Positive

- Positive consequence

### Negative

- Negative consequence or accepted tradeoff

### Risks and mitigations

- Risk: ...
  - Mitigation: ...

## Security and privacy impact

Describe changes to permissions, authentication, secrets, source-code handling, tenant isolation, logs, retention, or external providers.

## Operational impact

Describe deployment, monitoring, support, migration, rollback, and cost implications.

## Validation

Explain how the decision will be validated and what evidence would justify revisiting it.

## Follow-up actions

- [ ] Follow-up task

Initial ADR candidates

The first architecture decisions expected for AnteMerge are:

Use Go for the core platform.

Start with a monorepo.

Use a GitHub App for GitHub integration.

Define the initial modular boundaries for pull request ingestion, diff processing, and review execution.

Define whether customer source code is processed transiently or persisted.

Define the abstraction and data-sharing policy for AI providers.