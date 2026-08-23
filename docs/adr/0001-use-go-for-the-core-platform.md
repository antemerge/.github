# ADR 0001: Use Go for the core platform

* Status: Accepted
* Date: 2026-08-23
* Owners: @antemerge/maintainers
* Related issues:
* Supersedes:
* Superseded by:

## Context

AnteMerge is a platform for automated Pull Request review before merge.

The core platform is expected to perform responsibilities such as:

* exposing HTTP APIs;
* integrating with Git providers;
* authenticating through provider-specific mechanisms;
* retrieving Pull Requests, diffs, and changed files;
* coordinating review execution;
* processing concurrent external API requests;
* executing background and asynchronous work as the platform evolves;
* running as a containerized service;
* eventually supporting multiple customers as a SaaS.

The initial implementation needs to remain operationally simple while establishing a foundation that can grow without requiring an early rewrite of the core service.

The language chosen for the core platform therefore affects:

* runtime and deployment characteristics;
* concurrency;
* maintainability;
* type safety;
* testing;
* dependency management;
* container size;
* build and release processes;
* cloud-native integration;
* long-term service architecture.

The project considered languages suitable for backend services and infrastructure-oriented software.

## Decision drivers

* Produce a simple deployable artifact.
* Keep runtime dependencies minimal.
* Provide strong compile-time type checking.
* Support concurrency without introducing unnecessary complexity.
* Integrate well with HTTP APIs and cloud-native infrastructure.
* Provide a mature standard library for networking and service development.
* Support straightforward unit and integration testing.
* Produce efficient containerized workloads.
* Keep operational resource consumption predictable.
* Maintain a relatively small dependency surface.
* Support long-lived backend services suitable for future SaaS operation.
* Avoid premature architectural complexity.

## Considered options

1. Go.
2. Python.
3. Rust.

## Decision

AnteMerge will use **Go** as the primary programming language for the core platform.

The core service, Git provider integrations, Pull Request ingestion, review orchestration, and other backend capabilities will be implemented in Go unless a future architectural decision establishes a justified exception.

This decision does not require every future AnteMerge component to use Go.

A future component may use another language when its technical requirements materially justify doing so, but such a choice should be evaluated independently and must not implicitly redefine the language of the core platform.

The initial Go module is:

```text
github.com/antemerge/antemerge
```

Go applications will be compiled into deployable binaries and packaged as containers for production execution.

## Rationale

### Simple deployment model

Go compiles applications into native binaries.

For AnteMerge, this makes it possible to produce an application artifact without requiring a language runtime or application dependency environment in the final container.

The current container strategy already demonstrates this model:

```text
Go source
    │
    ▼
Go build
    │
    ▼
antemerge-api binary
    │
    ▼
minimal runtime container
```

This reduces the number of runtime components that need to be installed, configured, patched, and monitored.

### Strong standard library

Go provides standard-library support for capabilities that are central to AnteMerge, including:

* HTTP clients and servers;
* JSON encoding and decoding;
* context propagation and cancellation;
* cryptography;
* TLS;
* testing;
* synchronization;
* time handling.

These capabilities allow the project to implement substantial portions of the platform without introducing large dependency frameworks.

This aligns with the AnteMerge preference for small, explicit, incremental components.

### Concurrency model

AnteMerge will communicate with Git providers, AI providers, and other external systems.

Many of these operations are I/O-bound and may execute concurrently.

Go's goroutines, channels, synchronization primitives, and `context.Context` provide a direct model for handling concurrent work while maintaining cancellation and timeout semantics.

The project does not need to introduce an asynchronous application framework solely to perform concurrent network operations.

### Compile-time type safety

AnteMerge will model data from multiple external APIs and transform those payloads into internal domain structures.

Static typing helps identify interface and data-shape errors during compilation rather than only during execution.

This is particularly valuable for contracts such as:

```go
type TokenProvider interface {
	Token(ctx context.Context) (string, error)
}
```

Small interfaces can define boundaries between components without requiring a large dependency injection or application framework.

### Testing

Go provides built-in support for unit tests through the standard `testing` package.

The standard library also includes facilities such as `httptest`, which are well suited to AnteMerge's external API integrations.

Provider behavior can therefore be tested against local HTTP servers without requiring Internet access or live provider credentials.

The expected development validation remains:

```text
gofmt
go test ./...
go vet ./...
```

Additional validation may be introduced as the codebase grows.

### Cloud-native ecosystem

Go is widely used in the cloud-native ecosystem and integrates naturally with technologies likely to be part of AnteMerge's operational environment.

Its deployment model is well suited to:

* containers;
* Kubernetes;
* CI/CD pipelines;
* stateless services;
* command-line tooling;
* observability libraries;
* HTTP and gRPC services.

The language therefore aligns with both the development and likely production environments of AnteMerge.

### Operational footprint

Compiled Go applications can run without a separate runtime installation.

AnteMerge can use multi-stage container builds and very small runtime images.

This provides benefits including:

* fewer runtime packages;
* reduced image size;
* reduced container attack surface;
* simpler dependency management;
* predictable startup behavior.

Small containers are not a security mechanism by themselves, but reducing unnecessary runtime software supports the project's broader security posture.

## Consequences

### Positive

* AnteMerge has one primary language for its core platform.
* Applications can be distributed as compiled binaries.
* Runtime containers can remain small.
* Many core requirements can be implemented using the standard library.
* Static typing provides compile-time validation of internal interfaces.
* Go provides a straightforward concurrency model for external API workloads.
* `context.Context` provides consistent cancellation and timeout propagation.
* Testing external HTTP integrations can rely on `httptest`.
* The platform fits naturally into container and Kubernetes environments.
* Dependency management remains explicit through Go modules.
* The project avoids requiring a large application framework at the MVP stage.
* The language is suitable for both API services and future background workers.

### Negative

* Developers unfamiliar with Go need to learn its conventions and tooling.
* Go favors explicit code and may require more boilerplate than dynamic languages for some tasks.
* Some AI and data-science libraries are more mature in Python.
* Complex generic or highly expressive domain modeling may be less concise than in some alternative languages.
* Compilation adds a build step that interpreted languages do not require.

These tradeoffs are accepted because AnteMerge's core workload is primarily service integration, networking, orchestration, and concurrent I/O rather than interactive data science.

### Risks and mitigations

* Risk: the codebase accumulates unnecessary abstractions inspired by larger Go systems.

  * Mitigation: prefer small packages and interfaces introduced only when there is a concrete boundary or testing need.

* Risk: Go's easy concurrency model leads to uncontrolled goroutine creation.

  * Mitigation: introduce bounded concurrency, cancellation, and worker patterns only where workloads require them.

* Risk: the project adds third-party dependencies for capabilities already available in the standard library.

  * Mitigation: evaluate dependencies explicitly and prefer the standard library when it provides a sufficiently clear implementation.

* Risk: AI-related functionality becomes significantly easier to implement in another ecosystem.

  * Mitigation: keep AI provider boundaries explicit. A future specialized service may use another language if justified without requiring the AnteMerge core to be rewritten.

* Risk: developers incorrectly assume compiled binaries make source code impossible to reverse engineer.

  * Mitigation: treat compilation as a deployment characteristic rather than a mechanism for protecting secrets or proprietary logic. Secrets must never be embedded in binaries.

## Security and privacy impact

Using Go allows AnteMerge to produce runtime containers containing primarily the application binary and required trust material rather than a complete language runtime and package environment.

This can reduce unnecessary runtime dependencies and therefore reduce part of the software supply-chain and container attack surface.

However, the choice of Go does not itself provide security guarantees.

AnteMerge must still:

* avoid embedding secrets in source code or binaries;
* validate untrusted external data;
* use secure TLS configuration;
* maintain dependencies;
* scan artifacts and dependencies;
* control runtime permissions;
* protect customer source code;
* apply least privilege to external integrations.

Go modules and third-party dependencies must be reviewed and updated as part of normal software supply-chain maintenance.

Sensitive data must not be treated differently solely because the application is compiled.

## Operational impact

The core AnteMerge application will be built using the Go toolchain.

Build environments therefore need an appropriate Go version.

Production environments do not need the Go compiler or Go runtime installed when executing the resulting binary.

Container builds may use a multi-stage pattern:

```text
Go build image
      │
      ▼
compiled binary
      │
      ▼
minimal runtime image
```

The current AnteMerge container follows this approach and builds with `CGO_ENABLED=0`, allowing the API binary to run in a minimal `scratch` runtime image.

CI should validate at minimum:

```text
gofmt
go test ./...
go vet ./...
```

As the codebase matures, static analysis, vulnerability scanning, race detection, and additional quality checks may be introduced independently of this ADR.

Upgrading Go versions does not require a new ADR unless the upgrade materially changes architecture or platform requirements.

## Validation

This decision is already being validated through the implementation of the AnteMerge core.

Evidence includes:

1. The AnteMerge API is implemented as a Go module.
2. The service can be compiled into a standalone application binary.
3. The application can run in a minimal container image.
4. HTTP APIs can be implemented using Go's standard networking libraries.
5. GitHub API integrations can be implemented with explicit interfaces and `context.Context`.
6. External API integrations can be tested locally with `httptest`.
7. Unit tests can run without external service dependencies.
8. The project can enforce formatting, tests, and static validation through standard Go tooling.

This ADR should be revisited if:

* the core workload changes substantially away from backend service and orchestration responsibilities;
* Go creates a demonstrated technical limitation that materially blocks the product;
* another runtime provides a measurable architectural advantage that outweighs migration cost;
* the core platform is intentionally decomposed into language-specific services.

Developer preference alone is not sufficient reason to replace the core language.

## Follow-up actions

* [x] Initialize the AnteMerge Go module.
* [x] Implement the initial HTTP API in Go.
* [x] Add unit tests using the Go testing package.
* [x] Add CI validation for the Go project.
* [x] Build the AnteMerge API as a containerized Go binary.
* [x] Establish the initial GitHub integration in Go.
* [ ] Continue keeping package boundaries small and responsibility-oriented.
* [ ] Evaluate third-party dependencies before introducing them.
* [ ] Add additional Go quality and security checks as the project matures.
