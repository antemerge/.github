# ADR 0002: Start with a monorepo

* Status: Accepted
* Date: 2026-08-23
* Owners: @antemerge/maintainers
* Related issues:
* Supersedes:
* Superseded by:

## Context

AnteMerge is being developed as a new product with a small codebase, a small engineering team, and architecture that is still evolving.

The platform is expected to contain multiple capabilities over time, including:

* HTTP APIs;
* Git provider integrations;
* pull request ingestion;
* diff and changed-file processing;
* automated review execution;
* AI provider integrations;
* webhook processing;
* persistence;
* background workers;
* observability;
* shared domain models and internal contracts.

These capabilities will evolve together during the early stages of the product.

The repository strategy must therefore optimize for:

* low coordination overhead;
* simple local development;
* straightforward CI;
* atomic changes across components;
* consistent tooling and conventions;
* easy refactoring while architectural boundaries are still evolving.

At this stage, separating product capabilities into multiple repositories would introduce coordination and operational overhead without a demonstrated requirement for independent repository ownership.

## Decision drivers

* Keep the initial development workflow simple.
* Allow cross-cutting changes to be implemented atomically.
* Maintain consistent Go tooling and dependency management.
* Avoid premature repository and release coordination.
* Keep CI and development conventions centralized.
* Make architectural refactoring inexpensive while the product is evolving.
* Reduce administrative overhead for a small engineering team.
* Avoid creating artificial boundaries before real ownership boundaries exist.
* Preserve the ability to split repositories later if justified by concrete requirements.

## Considered options

1. Start with a monorepo for AnteMerge product source code.
2. Create multiple repositories immediately based on technical components.
3. Create multiple repositories based on anticipated future services.

## Decision

AnteMerge will **start with a monorepo for its product source code**.

The primary application and closely related product components will live in the same repository while this structure provides the simplest and most effective development model.

The initial repository is:

```text
github.com/antemerge/antemerge
```

The monorepo may contain multiple packages, commands, internal modules, and eventually multiple deployable processes if required.

For example:

```text
antemerge/
├── cmd/
│   ├── api/
│   └── ...
├── internal/
│   ├── config/
│   ├── github/
│   ├── review/
│   ├── diff/
│   └── ...
├── go.mod
├── Dockerfile
└── Makefile
```

Repository organization and runtime architecture are separate concerns.

Using a monorepo does not require all AnteMerge components to remain a single executable, service, or deployment unit.

Likewise, this decision does not require AnteMerge to remain a monorepo permanently.

Repository boundaries may change when concrete organizational or technical requirements justify the additional complexity.

## Rationale

### Atomic changes

AnteMerge capabilities will frequently evolve together during the early stages of the product.

A change to GitHub ingestion may affect:

```text
GitHub integration
        │
        ▼
internal domain model
        │
        ▼
diff processing
        │
        ▼
review execution
```

With a monorepo, such a change can be implemented, reviewed, and validated in a single pull request.

A multi-repository structure could require coordinated pull requests, temporary compatibility layers, dependency version releases, or ordered deployments even when the change conceptually represents one unit of work.

### Shared tooling

The initial platform is primarily implemented in Go.

A monorepo allows the project to share:

* Go module configuration;
* formatting standards;
* test commands;
* static analysis;
* CI workflows;
* development tooling;
* dependency versions;
* repository conventions.

This keeps the development experience predictable and reduces duplicated configuration.

### Architectural evolution

The internal architecture of AnteMerge is still evolving.

Package and component boundaries should be allowed to change as product understanding improves.

Repository boundaries are significantly more expensive to change than package boundaries.

Starting with a monorepo allows AnteMerge to discover natural boundaries through implementation before committing to independent repositories.

### Small-team efficiency

Multiple repositories introduce recurring administrative costs, including:

* repository configuration;
* branch protection;
* CI pipelines;
* dependency management;
* release coordination;
* permissions;
* ownership policies;
* cross-repository changes;
* version compatibility.

Those costs may be justified later, but they do not currently solve a demonstrated AnteMerge problem.

### Future flexibility

This decision intentionally says **start with a monorepo**, not **always use a monorepo**.

Growth alone is not sufficient reason to move to multiple repositories.

A repository split should happen only when it solves a concrete problem more effectively than the additional coordination cost it introduces.

## Consequences

### Positive

* Cross-component changes can be implemented in one pull request.
* CI can validate the complete codebase consistently.
* Dependency versions can be managed centrally.
* Refactoring across package boundaries remains straightforward.
* Development setup remains simple.
* Repository conventions are easier to enforce consistently.
* Shared code does not require premature package publishing or versioning.
* Architectural boundaries can evolve before becoming repository boundaries.
* The engineering team has less repository administration overhead.
* Future components can still become separate deployables without immediately requiring separate repositories.

### Negative

* Repository size will grow as the product grows.
* CI may eventually need path-aware or incremental execution.
* Access control cannot easily be restricted by repository when all product code is colocated.
* Teams may become coupled through shared repository conventions.
* Poorly defined internal boundaries could allow unrelated components to become unnecessarily coupled.
* A future repository split may require migration work.

These tradeoffs are accepted because the current priority is reducing development and coordination complexity.

### Risks and mitigations

* Risk: the monorepo becomes an unstructured collection of tightly coupled packages.

  * Mitigation: maintain explicit package boundaries and responsibility-oriented modules.

* Risk: every change triggers increasingly expensive CI.

  * Mitigation: introduce caching, parallel execution, and path-aware CI only when build time demonstrates the need.

* Risk: shared repository access becomes inappropriate as the organization grows.

  * Mitigation: reevaluate repository boundaries if security or organizational ownership requires stronger isolation.

* Risk: modules become coupled simply because they share a repository.

  * Mitigation: treat package APIs and internal contracts as architectural boundaries regardless of repository location.

* Risk: the project remains in a monorepo only because migration appears difficult.

  * Mitigation: define explicit signals that justify revisiting this ADR.

* Risk: repositories are split prematurely based on anticipated future growth.

  * Mitigation: require a demonstrated technical, operational, security, or organizational need before introducing a new product repository.

## Security and privacy impact

A monorepo means contributors with access to the main AnteMerge product repository may have visibility into multiple product components.

This is acceptable during the initial stage of the project.

The repository must never be used as a storage location for production secrets, credentials, customer source code, or other sensitive runtime data.

Secrets must remain external to source control regardless of repository strategy.

If future security, regulatory, or organizational requirements require different access controls for different parts of the system, repository boundaries should be reconsidered.

Repository separation must not be treated as the only security boundary. Runtime permissions, tenant isolation, secret management, and infrastructure access controls remain independent concerns.

## Operational impact

The primary AnteMerge product code will share one repository and initially one primary CI workflow structure.

Common development validation can remain centralized, including:

```text
gofmt
go test ./...
go vet ./...
```

As the repository grows, CI may evolve to support:

* caching;
* parallel jobs;
* path-based execution;
* independent build artifacts;
* multiple commands or deployable applications.

None of those changes inherently require moving away from a monorepo.

The monorepo may eventually produce multiple artifacts, for example:

```text
antemerge repository
        │
        ├── antemerge-api
        ├── antemerge-worker
        └── other future components
```

Whether those artifacts should remain in the same repository is a separate decision from whether they are independently deployed.

## Validation

The decision is validated while the monorepo continues to provide lower overall coordination cost than multiple repositories.

Evidence supporting the current decision includes:

1. Most product changes can be reviewed atomically.
2. Shared tooling remains simple.
3. CI remains reasonably fast and maintainable.
4. Repository access requirements remain compatible across product components.
5. Package boundaries provide sufficient ownership and architectural isolation.
6. Teams do not require independent repository governance.
7. Cross-component refactoring remains beneficial.

This ADR should be revisited if one or more of the following become significant:

* independent teams require materially different repository ownership;
* access-control requirements require source-code isolation;
* components have strongly independent release lifecycles;
* CI or repository scale becomes a persistent engineering bottleneck;
* cross-component changes become rare while coordination within the monorepo becomes expensive;
* a component becomes an independently owned product or platform;
* compliance requirements require repository-level isolation;
* repository governance requirements materially diverge between components.

**Growth alone is not a reason to leave the monorepo.**

A move to multiple repositories must identify the specific problem being solved and demonstrate that repository separation provides greater value than the coordination overhead it introduces.

If this decision changes, a new ADR should supersede this one rather than rewriting its history.

## Follow-up actions

* [x] Create the initial `antemerge/antemerge` product repository.
* [x] Initialize the Go module in the primary repository.
* [x] Centralize initial CI with the application code.
* [x] Keep the API and GitHub integration within the same product repository.
* [ ] Maintain clear internal package boundaries as new capabilities are introduced.
* [ ] Avoid creating new product repositories without a concrete architectural or organizational requirement.
* [ ] Reevaluate the repository strategy when explicit validation criteria in this ADR are reached.
