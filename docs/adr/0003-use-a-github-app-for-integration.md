 # ADR 0003: Use a GitHub App for GitHub integration

* Status: Proposed
* Date: 2026-08-23
* Owners: @antemerge/maintainers
* Related issues:
* Supersedes:
* Superseded by:

## Context

AnteMerge needs authenticated access to GitHub repositories in order to read pull requests, diffs, changed files, and eventually publish automated review results.

The current GitHub integration already separates authentication from API operations through the `TokenProvider` interface:

```go
type TokenProvider interface {
	Token(ctx context.Context) (string, error)
}
```

The GitHub `Client` depends on this abstraction instead of storing a credential directly.

A `StaticTokenProvider` currently exists for development and testing. While a static token is useful in those scenarios, a personal credential is not suitable as the primary production authentication model.

AnteMerge is intended to evolve into a multi-tenant SaaS serving multiple engineering teams and GitHub organizations. Each customer may install AnteMerge on a different GitHub organization, account, or set of repositories.

The authentication architecture therefore needs to support:

* credentials that are not tied to an individual developer account;
* least-privilege repository access;
* short-lived access credentials;
* independent GitHub App installations;
* future multi-tenant operation;
* credential rotation without changes to GitHub API consumers.

GitHub distinguishes between authentication as a GitHub App and authentication as one installation of that GitHub App.

AnteMerge must preserve that distinction.

## Decision drivers

* Avoid coupling production authentication to an individual GitHub user.
* Support multiple customer organizations in a future SaaS architecture.
* Use short-lived credentials for repository access.
* Follow GitHub's native integration and permission model.
* Apply least privilege to repository access.
* Keep authentication lifecycle management outside the GitHub API client.
* Allow credentials to be renewed without changing API operations such as `GetPullRequest`.
* Keep the MVP implementation small and testable.
* Avoid introducing tenant-specific values as global application configuration.

## Considered options

1. GitHub App with Installation Access Tokens.
2. Personal Access Tokens.
3. OAuth App with user access tokens.

## Decision

AnteMerge will use a **GitHub App** as the primary production authentication mechanism for GitHub.

The authentication flow will be:

```text
GitHub App
    │
    │ Client ID + Private Key
    ▼
GitHub App JWT
    │
    ▼
GitHub API
    │
    │ POST /app/installations/{installation_id}/access_tokens
    ▼
Installation Access Token
    │
    ▼
InstallationTokenProvider
    │
    ▼
GitHub Client
```

The GitHub App JWT and Installation Access Token are separate credentials with separate responsibilities.

### GitHub App JWT

The JWT authenticates **the AnteMerge GitHub App itself**.

AnteMerge will generate the JWT using the GitHub App private key.

The JWT will:

* use the `RS256` signing algorithm;
* contain `iat`, `exp`, and `iss`;
* use a short lifetime within GitHub's allowed maximum;
* account for reasonable clock skew;
* use the GitHub App Client ID as the preferred `iss` value.

The JWT is an application-level credential.

It will be used for GitHub App-level API operations, including requesting Installation Access Tokens.

It will not be used as the normal repository credential by the AnteMerge GitHub `Client`.

### Installation Access Token

An Installation Access Token authenticates **one specific installation** of the AnteMerge GitHub App.

AnteMerge will request it using:

```text
POST /app/installations/{installation_id}/access_tokens
```

The resulting token is limited by the repositories and permissions granted to that installation.

The Installation Access Token is the credential supplied to the existing GitHub `Client` through a `TokenProvider`.

Installation Access Tokens are short-lived and must be treated as opaque strings.

AnteMerge must not depend on their length or internal format.

### Installation ID

`InstallationID` will not be global AnteMerge application configuration.

The GitHub App identity belongs to AnteMerge globally, but a GitHub App installation belongs to a specific GitHub account or organization.

A future AnteMerge deployment may have multiple installations concurrently:

```text
AnteMerge GitHub App
    │
    ├── Installation 1001 → Organization A
    ├── Installation 1002 → Organization B
    └── Installation 1003 → Organization C
```

The installation ID is runtime or domain data associated with a GitHub account and, in the future, an AnteMerge tenant.

For the MVP, an installation ID may be explicitly supplied when constructing the component responsible for that installation.

It must not be introduced as a single global environment variable for the AnteMerge process.

### TokenProvider

The existing authentication boundary will remain:

```go
type TokenProvider interface {
	Token(ctx context.Context) (string, error)
}
```

The GitHub API `Client` will remain unaware of:

* GitHub App private keys;
* JWT generation;
* installation IDs;
* Installation Access Token expiration;
* token refresh;
* token caching.

A future `InstallationTokenProvider` will implement this interface.

Conceptually:

```text
InstallationTokenProvider
    │
    ├── Installation ID
    ├── GitHub App JWT generator
    └── GitHub HTTP access
           │
           ▼
Token(ctx)
           │
           ▼
Installation Access Token
```

Existing operations such as `GetPullRequest` must not need to change when GitHub App authentication is introduced.

## Rationale

### GitHub App

GitHub Apps are designed for integrations and automation that operate against repositories and organizations.

An installation gives AnteMerge a GitHub-native boundary for repository access and permissions.

This maps naturally to the AnteMerge SaaS model because one AnteMerge GitHub App can have many independent installations.

### Personal Access Token

A Personal Access Token is associated with a GitHub user.

Making PATs the production authentication model would couple AnteMerge to individual identities and create problems around:

* employee offboarding;
* credential ownership;
* credential rotation;
* organization access;
* permission management;
* customer onboarding;
* multi-tenant operation.

`StaticTokenProvider` remains useful for isolated development and tests, but static personal credentials are not the production architecture.

### OAuth App

OAuth Apps primarily authorize access through a GitHub user.

That model is useful when software needs to act on behalf of a user, but AnteMerge's primary use case is repository automation installed by engineering organizations.

GitHub App installations provide a better ownership, permission, and multi-tenant boundary for this use case.

### TokenProvider abstraction

Keeping authentication behind `TokenProvider` prevents token lifecycle concerns from leaking into repository API operations.

It also allows development, tests, GitHub App authentication, and future authentication implementations to coexist without changing the GitHub `Client`.

## Consequences

### Positive

* Production authentication is not tied to a developer's personal GitHub account.
* Repository access follows GitHub App installation permissions.
* Repository credentials are short-lived.
* Authentication lifecycle remains separated from GitHub API operations.
* The existing `TokenProvider` abstraction remains valid.
* `GetPullRequest` and future GitHub API methods do not need to manage authentication internals.
* The architecture naturally supports multiple GitHub organizations.
* Installation-specific identity is separated from global application configuration.
* Token renewal and caching can evolve behind the `TokenProvider` boundary.
* Future tenant onboarding can associate a GitHub installation with an AnteMerge tenant without redesigning the GitHub API client.

### Negative

* GitHub App authentication introduces more moving parts than a static token.
* AnteMerge must securely manage a GitHub App private key.
* AnteMerge must generate JWTs.
* AnteMerge must exchange JWTs for Installation Access Tokens.
* Installation Access Token expiration must be handled.
* Future SaaS operation will require persistence of GitHub installation-to-tenant relationships.
* GitHub App permission changes will require deliberate product and security review.

### Risks and mitigations

* Risk: GitHub App private key compromise could allow authentication as the AnteMerge GitHub App.

  * Mitigation: never commit the private key, never log it, load it through external secret configuration, restrict runtime access, and support key rotation.

* Risk: expired Installation Access Tokens cause authentication failures.

  * Mitigation: make token lifecycle the responsibility of `InstallationTokenProvider` and renew tokens based on their expiration.

* Risk: unnecessary GitHub App permissions increase the impact of credential compromise.

  * Mitigation: request the minimum permissions required by each AnteMerge capability and expand permissions incrementally.

* Risk: implementation accidentally treats one installation as global.

  * Mitigation: keep `InstallationID` outside global application configuration and pass or resolve it at runtime.

* Risk: concurrent requests cause redundant token generation.

  * Mitigation: keep caching and concurrency control internal to `InstallationTokenProvider`. Introduce synchronization when required by actual usage.

* Risk: code depends on a particular Installation Access Token representation.

  * Mitigation: treat generated tokens as opaque strings.

## Security and privacy impact

The GitHub App private key is a high-value application secret.

It must:

* never be committed to any AnteMerge repository;
* never appear as a real value in example configuration;
* never be logged;
* never be included in error messages;
* be provided through external runtime configuration;
* be replaceable without application code changes.

For the initial implementation, AnteMerge will prefer receiving a **path to a private key file** rather than embedding the complete PEM value directly in normal application configuration.

This supports local development, containers, Kubernetes Secret volume mounts, and future secret-management integrations without introducing a secret-management abstraction during the MVP.

A future production environment may use a dedicated key-management system capable of signing without exposing private-key material directly to the application.

Private keys require explicit operational rotation.

Rotation should support overlapping keys:

```text
generate new private key
        ↓
deploy AnteMerge with new key
        ↓
verify authentication
        ↓
revoke old private key
```

JWTs must remain short-lived and must not be persisted as durable application state.

Installation Access Tokens are temporary credentials and must not be stored as permanent tenant credentials.

Logs and error handling must not expose JWTs, Installation Access Tokens, or private-key contents.

GitHub App permissions must follow least privilege.

Permissions should be expanded only as AnteMerge introduces capabilities that require them.

## Operational impact

AnteMerge deployments will require global GitHub App authentication configuration.

The initial global configuration is expected to contain:

```text
GitHub App Client ID
GitHub App Private Key location
```

Installation IDs are explicitly excluded from global configuration.

For future SaaS deployments, AnteMerge will need to discover and persist installation metadata during GitHub App installation, onboarding, or webhook processing.

JWTs will be generated on demand.

Installation Access Tokens expire and will need renewal.

The `InstallationTokenProvider` is responsible for this lifecycle.

Installation tokens should be reused while valid. An expiration-aware cache may therefore be introduced inside the provider without affecting GitHub API consumers.

Caching and concurrency behavior are implementation concerns behind the `TokenProvider` boundary and do not require a new architectural interface.

Monitoring should eventually distinguish:

* JWT generation failures;
* installation-token exchange failures;
* expired or revoked credentials;
* missing repository permissions;
* suspended or unavailable installations;
* GitHub API failures.

No token or private-key material may be included in logs, metrics, or error messages.

## Validation

The decision will initially be validated by implementing GitHub App authentication without changing the public behavior of the existing GitHub `Client`.

The implementation should demonstrate that:

1. AnteMerge can load GitHub App identity and private-key configuration without embedding secrets in the repository.
2. AnteMerge can generate a GitHub-compatible JWT.
3. AnteMerge can exchange the JWT for an Installation Access Token.
4. `InstallationTokenProvider` satisfies the existing `TokenProvider` interface.
5. The existing GitHub `Client` can use the provider without modification to `GetPullRequest`.
6. Authentication components can be tested without Internet access.
7. HTTP interactions can be tested with `httptest.Server`.
8. Different installation IDs can be represented independently.
9. `go test ./...` passes.
10. `go vet ./...` passes.

This ADR should be revisited if:

* GitHub materially changes its GitHub App authentication model;
* AnteMerge needs a different authentication model for GitHub Enterprise;
* installation-level isolation becomes insufficient for tenant isolation;
* private-key signing moves to an external KMS or signing service in a way that changes architectural boundaries;
* `TokenProvider` proves insufficient for the required authentication lifecycle.

## Follow-up actions

* [ ] Implement global GitHub App Client ID configuration.
* [ ] Implement GitHub App private-key location configuration.
* [ ] Implement GitHub App JWT generation.
* [ ] Add unit tests for JWT generation and claims.
* [ ] Implement `InstallationTokenProvider`.
* [ ] Test Installation Access Token exchange using `httptest.Server`.
* [ ] Define the minimum GitHub App permissions required for Pull Request ingestion.
* [ ] Add Installation Access Token caching when justified by provider usage and request volume.
* [ ] Define how GitHub installation metadata will be persisted when tenant onboarding is introduced.
