# Kasuvia shared workflows

This repository contains reusable GitHub Actions workflows for service CI,
staging deployments, and production release promotion.

## Reusable workflows

### `reusable-ci.yml`

Inputs: `service_name` and `language` (`python`, `go`, or `node`). The Python
path runs pytest, Ruff, Bandit, and pip-audit. The Go path runs tests with
the race detector, `go vet`, module verification, and govulncheck. The Node
path builds with pnpm and audits dependencies. All paths scan source,
dependencies, Docker configuration, and the validation image with Trivy.
High and critical findings fail the workflow.

Each repository must have the manifests, lockfiles, tests, and commands
required by its selected language path. A failing or unavailable test suite
must be fixed explicitly; do not mask test failures or mark empty suites as
successful.

### `deploy-staging.yml`

The caller supplies `service_name`, `language`, `swarm_service`,
`infisical_path`, `secret_variable`, `image_variable`, and `healthcheck_url`.
After CI succeeds, the workflow builds a `linux/arm64` image, scans it,
publishes it to private OCIR by commit tag, resolves the digest, fetches
runtime configuration from Infisical using GitHub OIDC, and deploys the
digest to the staging Swarm service. A manager-side health check gates
completion. `additional_swarm_services` can target a related worker that
shares the same image and runtime configuration.

### `deploy-production.yml`

The caller supplies `version_tag`, `service_name`, `swarm_service`,
`infisical_path`, `secret_variable`, `image_variable`, and `healthcheck_url`.
The workflow requires a `vMAJOR.MINOR.PATCH` release tag whose commit is on
`main`. It resolves and scans the matching staging image, tags the same
digest for release without rebuilding, fetches production configuration
through OIDC, and deploys by digest. A manager-side health check gates
completion. `additional_swarm_services` supports related workers.

### `create-release.yml`

Creates a draft release from `main`; a release manager should verify the
version and notes before publishing it. Publishing the release triggers
production promotion.

## Caller setup

Each service repository should call the reusable workflows from its own
`.github/workflows/` directory and pass the service-specific arguments.
Use an immutable version tag or commit SHA when referencing this shared
workflow repository. The service callers currently reference `@main`; pin
them before relying on the workflows for production because `main` can
change without a service-repository change.

Configure separate protected `staging` and `production` GitHub Environments.
Required variables are `OCI_REGISTRY`, `OCI_NAMESPACE`,
`INFISICAL_IDENTITY_ID`, `INFISICAL_OIDC_AUDIENCE`, `INFISICAL_DOMAIN`,
`INFISICAL_PROJECT_SLUG`, and `INFISICAL_ENV_SLUG`. Required secrets are
`OCI_PUSH_USERNAME`, `OCI_PUSH_AUTH_TOKEN`, `OCI_PULL_USERNAME`,
`OCI_PULL_AUTH_TOKEN`, `SWARM_MANAGER_HOST`, `SWARM_SSH_USER`,
`SWARM_SSH_PRIVATE_KEY`, `SWARM_SSH_KNOWN_HOSTS`, and `SWARM_ENV_FILE`.
Use least-privilege, environment-specific credentials and bind Infisical
identities to the expected repository and GitHub Environment.

The current pipelines use third-party actions by version tag rather than
full commit SHA. Pin those actions to verified SHAs and enable Dependabot or
equivalent update automation before treating supply-chain pinning as
complete.

## Release flow

1. Merge reviewed changes to `staging`; CI and security checks run.
2. Verify the staging deployment and application behavior.
3. Merge the approved change to `main`.
4. Publish an immutable `vX.Y.Z` GitHub release from a commit on `main`.
5. Approve the production Environment and promote the exact staging-tested
   digest.

Release branches and mutable `latest` production tags are not used. See
[`branch-protection-rules.md`](.github/branch-protection-rules.md) for branch,
tag, and Environment protection guidance.

## Operations

Docker builds and Swarm deployments are run by the operator in the approved
Vagrant environment. These workflows require the stacks, networks, external
bootstrap secrets, and manager-side interpolation files to exist before the
first automated service update. See the infrastructure
[Swarm guide](../kasuvia-infra/swarm/README.md).
