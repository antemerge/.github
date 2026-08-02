```markdown
# Security Policy

Security is a core requirement of AnteMerge because the platform may process source code, repository metadata, pull request content, webhook payloads, and integration credentials.

## Supported versions

AnteMerge has not published a production release yet.

During private MVP development, security fixes are applied to the latest state of the `main` branch. Older commits, experimental branches, and local development builds are not supported.

| Version | Supported |
| --- | --- |
| Latest `main` | Yes |
| Older commits or branches | No |
| Public production releases | Not available yet |

## Reporting a vulnerability

Do **not** open a public GitHub issue for a suspected vulnerability.

Use the repository's private **Report a vulnerability** or **Security advisory** option when available:

```text
Repository → Security → Advisories → New draft security advisory

If that option is unavailable, contact an AnteMerge organization owner privately through GitHub and provide only enough information to establish a secure reporting channel.

Information to include

A useful report should include:

A clear description of the vulnerability

The affected component or workflow

Reproduction steps or a proof of concept

The expected and observed behavior

The potential impact

Required permissions or preconditions

Suggested remediation, when available

Whether the issue has been disclosed elsewhere

Do not include real customer source code, credentials, tokens, or personal data in the report.

Response process

During the private MVP phase, reports are handled on a best-effort basis and no formal response SLA is guaranteed.

The maintainers will attempt to:

Confirm receipt through the private reporting channel.

Reproduce and assess the issue.

Classify its severity and affected scope.

Prepare and validate a remediation.

Coordinate disclosure when a public release is affected.

Credit the reporter when requested and appropriate.

Disclosure expectations

Please allow the maintainers a reasonable opportunity to investigate and remediate the issue before public disclosure.

Do not exploit a vulnerability beyond what is necessary to demonstrate it. Do not access, modify, download, or disclose data belonging to other users or organizations.

Security design principles

AnteMerge development should follow these principles:

GitHub App permissions must follow least privilege.

Webhook signatures must be verified before processing events.

Secrets must never be stored in source control.

Sensitive values must not be written to logs.

Repository source code should be retained only when technically necessary and explicitly defined.

Tenant data and execution contexts must be isolated.

Review findings should remain traceable to the analyzed commit.

External AI providers must receive only the minimum context required for the requested analysis.

Security-sensitive architecture decisions must be recorded through ADRs.

Dependency and supply-chain risks must be evaluated continuously.

Out of scope

The following are generally not considered security vulnerabilities unless they create a meaningful security impact:

Missing features in the private MVP

Vulnerabilities that require access to an already-compromised maintainer account

Social engineering against project members

Denial-of-service testing that could disrupt shared services

Automated scanner output without a reproducible impact