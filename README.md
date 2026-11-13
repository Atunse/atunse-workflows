# MySchoolHR shared workflows

This repository contains reusable GitHub Actions workflows for service CI,
staging deployments, and production release promotion.

## Reusable workflows

### `reusable-ci.yml`

Inputs: `service_name` and `language` (`python`, `go`, or `node`). The Python
path selects its test framework with `test_runner`: `django` runs
`python -m manage test`, while `pytest` runs `python -m pytest -q` (the
default for Python services such as FastAPI/Media). Django requires
`test_settings_module`; unsupported combinations fail explicitly. Python
lint uses Ruff, Bandit, and pip-audit. The Go path runs
tests with the race detector, `go vet`, module verification, and govulncheck.
The Node path builds with pnpm and audits dependencies. All paths scan
source, dependencies, Docker configuration, and the validation image with
Trivy. High and critical findings fail the workflow.

Each repository must have the manifests, lockfiles, tests, and commands
required by its selected language path. Backend tests use job-local,
digest-pinned PostgreSQL, Redis, and RabbitMQ containers. Their data and
credentials are discarded with the GitHub-hosted runner. The workflow
overrides the runtime database, Redis, and RabbitMQ URLs so tests cannot
reach Development backing services.

Media tests require a separate R2 test bucket. Store only
`MEDIA_R2_ENDPOINT_URL`, `MEDIA_R2_BUCKET_NAME`, `MEDIA_R2_ACCESS_KEY_ID`,
and `MEDIA_R2_SECRET_ACCESS_KEY` in Infisical at `/shared/ci/media-r2` in the
selected `ci_env_slug` environment. Do not use the Development R2 bucket.
The test writes and deletes a probe object, so this path must point to a
dedicated disposable bucket.

Platform's response-size test reads upstream limits from sibling `.env`
files. Store only `CORE_UPSTREAM_MAX_BYTES`, `PAYMENT_UPSTREAM_MAX_BYTES`,
and `NOTIFICATION_UPSTREAM_MAX_BYTES` in Infisical at
`/shared/ci/platform-answer-limits` in the selected `ci_env_slug`
environment. CI copies those non-secret values into temporary sibling files
and removes them after the test. The test also needs
`PLATFORM_SCHOOL_LIST_MAX_PAGE` from Platform's service configuration. The CI
identity does not need read access to the other services' configuration.

Set the repository Actions variable `CI_SKIP_TESTS` to the exact string
`"true"` to skip backend test commands and avoid starting the test
containers. Lint, builds, and source/image scans remain enabled according
to their separate settings. If the variable is missing, empty, or any value
other than exact lowercase `true`, tests run. Do not use this bypass to
promote untested changes.

### `deploy-staging.yml`

The caller supplies `service_name`, `language`, `swarm_service`,
`infisical_path`, `secret_variable`, `image_variable`, and `healthcheck_url`.
Optional inputs: `shared_infisical_path` fetches an additional shared
Infisical folder (for example `/shared/security/internal`) and merges it
with the service export; `runtime_env_allowlist` (comma-separated keys)
filters the merged file for services with strict env loaders such as the
Gateway. Infisical's quoted `KEY='value'` export is normalized to
`KEY=value`, and duplicate keys are deduplicated with the service-specific
value winning over the shared one.
Python callers may also supply `test_runner` and `test_settings_module`;
Auth uses `django` with `myschoolhr_auth.settings.local`.
After CI succeeds, the workflow reads the provider-neutral image name for
the caller repository from the pinned `myschoolhr-infra` inventory, builds
and scans the image, publishes it to the selected cloud registry by commit
tag, resolves the digest, fetches runtime configuration from Infisical using
GitHub OIDC, and deploys the digest to the staging Swarm service. A
manager-side health check gates completion. `additional_swarm_services` can
target a related worker that shares the same image and runtime configuration.
For AWS Staging, `aws_initial_service_resources` supplies the per-service
CPU and memory limits used only when its Swarm service is missing.
`aws_initial_service_extra_environment` optionally adds service-specific
container settings, such as the Gateway's config path. The reusable workflow
generates the rest of the initial Swarm spec, including the service alias,
Staging placement, runtime-secret mount, restart/update policies, and
logging. Without resource settings, a missing service fails explicitly.
This supports deploying one service without bootstrapping the full stack.
The caller runs only for a merged pull request into `staging` whose source
branch is neither `staging`, `main`, nor `release/*`. It checks out and tags
the pull request's `merge_commit_sha`; the deployment's temporary secret and
object identifiers use that same commit SHA.

### `deploy-production.yml`

The caller supplies `release_branch`, `release_commit`, `service_name`,
`swarm_service`, `infisical_path`, `secret_variable`, `image_variable`, and
`healthcheck_url`. Production runs after a merged `release/x.y.z` PR into
`main`, or by manual dispatch from `main` for the confirmation gate. It
validates the branch and commit, requires the matching `sha-${RELEASE_COMMIT}`
staging image, scans it, adds a `release-x.y.z` image alias without
rebuilding, fetches production configuration through OIDC, and deploys by
digest. Manual dispatch also verifies that the release branch still points
to the requested commit and that the commit is merged into `main`. A
manager-side health check gates completion. `additional_swarm_services`
supports related workers.

OCI and GCP image paths use the canonical image name from the shared
inventory, not the GitHub repository name. Existing staging images published
under the previous GitHub-repository paths must be rebuilt before they can
be promoted by this workflow.

### `create-release.yml`

Cuts `release/x.y.z` at a supplied commit only when the commit is on
`staging` and a successful staging deployment job exists for that exact
commit. It refuses to cut a release when staging infrastructure was disabled
and deployment was skipped. Run the caller from the `staging` branch after
staging deployment succeeds. The workflow does not open or merge the PR;
create a PR from the new release branch to `main`.

## Caller setup

Each service repository should call the reusable workflows from its own
`.github/workflows/` directory and pass the service-specific arguments.
Use an immutable version tag or commit SHA when referencing this shared
workflow repository. Gateway callers currently use `@main` by founder
decision to follow shared changes automatically; this is mutable, so a change
to `main` affects the next Gateway run. Other service callers still use
`@v1`, which must exist and be accessible to each private caller repository.

Configure separate `staging` and `production` GitHub Environments. Configure
`INFRA_REPOSITORY_READ_TOKEN` as described in `ONBOARDING.md` so deployment
jobs can read the private image inventory. Staging reads the infra
repository's `staging` branch; production reads `main`. No
`MYSCHOOLHR_INFRA_REF` variable is required. Protect the infra `main` branch
with review requirements because production deployments consume its latest
inventory commit.

## Skipping lint/security-scan steps (`CI_SKIP_LINT`, `CI_SKIP_SCAN`)

Set the repository variable `CI_SKIP_LINT` to the exact string `"true"` on a
calling service repository to skip `reusable-ci.yml`'s lint/security-scan steps
(ruff+bandit+pip-audit / `go vet`+govulncheck / `pnpm audit`) while tests run
unless `CI_SKIP_TESTS` is separately enabled, and the Docker build + Trivy
image scan still run independently.
Meant as a temporary unblock for a repo with a large, pre-existing
lint/dependency backlog (added 2026-10-26 for exactly that reason) - unset
it once that backlog is actually addressed, not left on indefinitely.

Set the repository variable `CI_SKIP_SCAN` to the exact string `"true"` the
same way to skip both reusable CI Trivy steps
(filesystem scan + built-image scan) - added 2026-10-26 after a live
failure in Trivy's binary installer. All MySchoolHR Trivy scans explicitly
pin the scanner to `v0.76.1` because the action's default `v0.63.0` release
assets are unavailable. This variable skips the reusable CI scans only;
the separate staging and production deployment image scans still run.
Deployment image scans explicitly select the image's Linux architecture,
so ARM64 images are scanned correctly on GitHub's AMD64 runners. The Docker
build itself always runs either way.

Both variables are opt-in bypasses. If a variable is missing, empty, set to
`false`, or has any value other than the exact lowercase string `true`, the
corresponding checks remain enabled. Add them separately in each private
service repository under **Settings -> Secrets and variables -> Actions ->
Variables**. Do not add them to the shared workflow repository's `.env` file.

## Deployment process

For staging, a feature or fix PR runs CI before merge. After it is merged
into `staging`, the deployment workflow runs CI again on the merge result:

1. Runs the service tests and reusable CI checks.
2. Reads the canonical image inventory from `myschoolhr-infra` using
   `INFRA_REPOSITORY_READ_TOKEN` (staging branch for staging; `main` for
   production).
3. Reads the active provider, architecture, registry, deployment role,
   deployment bucket, SSM document, and manager ID from Infisical.
4. Builds the service image for the configured architecture.
5. Runs the staging deployment image scan.
6. Pushes the image, resolves its digest, and invokes the staging SSM
   deployment document.
7. Runs the manager-side health check.

For production, after staging deployment succeeds, dispatch the service's
`Cut Release Branch` workflow from `staging` with the semantic version and
the deployed commit SHA. It verifies a successful staging deployment for
that SHA and creates `release/x.y.z` at that exact commit. Open a PR from
that branch to `main`. The production workflow verifies the merged release
branch, finds the already-tested staging image, runs the production image
scan, promotes the same digest, reads the `prod` Infisical environment,
invokes the production SSM document, and runs the manager-side health check.
It does not rebuild the image. When
`PRODUCTION_MANUAL_GATE_REQUIRED=true`, the merged PR is held; manually run
production from `main` with the release branch and SHA to confirm deployment.

The `CI_SKIP_TESTS`, `CI_SKIP_LINT`, and `CI_SKIP_SCAN` variables only affect
reusable CI. They do not skip staging or production deployment image scans.

`CLOUD_PROVIDER` (`oci`/`gcp`/`aws`) and `IMAGE_ARCH` (`arm64`/`amd64`) pick
which registry branch runs and what architecture gets built. **Neither is a
GitHub variable anymore (2026-10-27)** - both are fetched from Infisical at
run time, along with every `AWS_*`/`GCP_*`/`OCI_*`/`SWARM_*` value. See
`ONBOARDING.md` for the complete reference; the short version:

**Nothing cloud-specific is set in GitHub at all, for any repo, anymore.**
The only things left in GitHub are four non-secret Variables
(`INFISICAL_IDENTITY_ID`/`INFISICAL_OIDC_AUDIENCE`/`INFISICAL_DOMAIN`/
`INFISICAL_PROJECT_SLUG`, identical on every repo) plus
`PRODUCTION_MANUAL_GATE_REQUIRED` on the `production` Environment. Both
deploy workflows fetch everything else - `CLOUD_PROVIDER`, `IMAGE_ARCH`,
the active cloud's registry identifiers, and the Swarm manager/SSH
material - from Infisical's `/shared/infra` folder via the same OIDC
identity that already fetches each service's own runtime secrets. This
replaced the old per-repo GitHub Variables/Secrets design specifically
because this GitHub plan doesn't support organization-level secrets for
private repos (confirmed 2026-10-27) - duplicating ~14 values by hand into
13 repos was the actual problem being solved, not just a preference.

Operators maintain the shared deployment values in `/shared/infra/deploy`
and Swarm values in `/shared/infra/swarm` directly in Infisical, in both
the `staging` and `prod` environments. Use Terraform outputs as the source
for infrastructure-derived values such as registry names, role ARNs, and
the Swarm manager host, then enter or update them in Infisical. Terraform
does not create or update these shared values. OCI registry values and
Swarm-specific values such as `SWARM_SSH_KNOWN_HOSTS`,
`SWARM_STAGING_ENV_FILE`, and `SWARM_PROD_ENV_FILE` are also maintained
there, never per-repository. Each workflow uses the environment-specific
Swarm env-file key.

Authentication itself is unchanged: GCP and AWS both still use Workload
Identity Federation / OIDC role assumption (no long-lived credential ever
exists), OCI still uses the registry username/token pair (its one
exception, since OCIR has no Workload Identity equivalent). **Do not also
enable `modules/github_oidc`** (an existing, unused module in
`myschoolhr-infra`, built for a different purpose) in the same AWS account -
AWS allows only one IAM OIDC provider per issuer URL per account, and
`modules/aws_registry` creates its own.

Use least-privilege, environment-specific credentials and bind the
Infisical identity to the expected repository subject.

Every third-party action in these workflows is pinned to a full commit SHA
(not a mutable tag), with Dependabot configured to keep those pins current -
see `GOVERNANCE.md` for the rationale.

## How to trigger each workflow

**1. Run CI** - open a PR into `staging` from a feature/fix branch:
```bash
git checkout -b my-feature staging
# ...commit...
git push origin my-feature
gh pr create --base staging --title "..." --body "..."
```

**2. Deploy to staging** - merge the PR after its CI checks pass. The
merged-PR event reruns CI on the merge result and starts staging deployment:
```bash
gh pr merge --merge
```

**3. Cut the release branch** - after the staging deployment succeeds,
dispatch `Cut Release Branch` from `staging`, using the successful staging
run's SHA and the semantic version (for example `1.2.3`). Then open a PR from
`release/1.2.3` to `main`:
```bash
gh pr create --base main --head release/1.2.3 --title "Release 1.2.3" --body "..."
```

Merge the PR using a merge commit so the tested release commit remains in
`main` history. Its merged-PR event triggers production promotion, unless
the manual gate is enabled. No `push` trigger or GitHub tag release is used.
See [`GOVERNANCE.md`](GOVERNANCE.md) for the policy and environment
protection guidance.

## Operations

Docker builds and Swarm deployments are run by the operator in the approved
Vagrant environment. These workflows require the stacks, networks, external
bootstrap secrets, and manager-side interpolation files to exist before the
first automated service update. See the infrastructure
[Swarm guide](../myschoolhr-infra/swarm/README.md).
