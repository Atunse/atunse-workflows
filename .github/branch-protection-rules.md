# Branch and release protection

Configure these rules in GitHub repository settings. Required status-check
names must match the check names emitted by the repository's current
workflows; verify them from a completed pull request before enforcing them.

## `staging`

- Require a pull request and at least one approval.
- Require the current CI and security checks to pass.
- Dismiss stale approvals when the pull request receives new commits.
- Require review from CODEOWNERS for workflow, Docker, and infrastructure
  changes.
- Block force pushes and branch deletion.
- Deployments to the `staging` GitHub Environment run only after checks pass.

## `main`

- Require a pull request and at least two approvals, including CODEOWNERS
  review for protected paths.
- Require current CI and security checks to pass and the branch to be
  up-to-date before merge.
- Dismiss stale approvals and block force pushes and branch deletion.
- Do not allow direct pushes or routine administrator bypass.
- Protect the `production` GitHub Environment with required human approval.

## Release tags

Releases are immutable `vMAJOR.MINOR.PATCH` tags, not release branches.
Create a GitHub tag ruleset for `v*.*.*` that prevents tag updates and
deletions and limits tag creation to authorized release managers or the
release automation. The production workflow independently verifies the tag
format and that its commit is an ancestor of `main`.

The release workflow promotes the exact staging-tested OCI image digest. It
must not rebuild the image or deploy a mutable `latest` tag.

## GitHub Environments

Create `staging` and `production` Environments. Configure separate
environment-scoped values in each:

Variables:

- `OCI_REGISTRY`
- `OCI_NAMESPACE`
- `INFISICAL_IDENTITY_ID`
- `INFISICAL_OIDC_AUDIENCE`
- `INFISICAL_DOMAIN`
- `INFISICAL_PROJECT_SLUG`
- `INFISICAL_ENV_SLUG`

Secrets:

- `OCI_PUSH_USERNAME` and `OCI_PUSH_AUTH_TOKEN`
- `OCI_PULL_USERNAME` and `OCI_PULL_AUTH_TOKEN`
- `SWARM_MANAGER_HOST`
- `SWARM_SSH_USER`
- `SWARM_SSH_PRIVATE_KEY`
- `SWARM_SSH_KNOWN_HOSTS`
- `SWARM_ENV_FILE`

`SWARM_ENV_FILE` is the absolute path on the Swarm manager to the
environment-specific stack interpolation file. Use a separate file and
distinct Infisical identity, OCI access scope, and SSH access for staging
and production. The production environment should require reviewers; staging
may also use a reviewer or wait timer depending on operational risk.

Infisical identities must use GitHub OIDC and restrict the subject to the
expected repository and Environment. Grant each identity only the service
paths and environment it deploys. Store separate OCIR credentials as GitHub Environment secrets. The publisher
credential needs read/write access to the service repositories; the Swarm
manager credential should have read-only access.

## CODEOWNERS

Add a repository-level `.github/CODEOWNERS` file and assign the teams that
actually exist in the organization. Protect at least:

```text
.github/workflows/ @kasuvia/devops-team
Dockerfile* @kasuvia/devops-team
docker-compose*.yml @kasuvia/devops-team
```

Do not copy these example team names without confirming that those GitHub
teams exist and have the intended membership.

## Operational sequence

1. Open a pull request to `staging`; run CI, dependency/code scans, and
   container scanning.
2. Merge only after required checks pass. Staging builds and deploys an
   immutable digest, then runs its manager-side health check.
3. Verify staging behavior and logs before promoting.
4. Merge the approved change to `main`, then publish a `vX.Y.Z` GitHub
   release from a commit on `main`.
5. Approve the protected production Environment. The production workflow
   resolves and promotes the staging-tested digest, deploys it, and checks
   service health.
6. If deployment or health checks fail, confirm the workflow rollback
   succeeded and investigate before retrying.

Do not create `release/*` branches as part of this process.
