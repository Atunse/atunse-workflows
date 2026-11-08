# MySchoolHR CI/CD Governance

Solo-maintained platform (2026-10-27) - adjust the "Team size" items below the
moment a second person gets write access to any of these repos; everything
else already holds regardless of team size.

## Branch strategy

Two environments, not three. "Pilot" or "canary" releases are handled with a
feature flag inside production, not a separate branch/environment - a third
tier would mean a third Swarm worker, a third Infisical environment, and a
third GitHub Environment, which triples configuration for a distinction
`staging` already covers in standard terminology. Revisit only if a concrete
need shows up (e.g. showing a release to a limited set of real customers
before full rollout).

- Feature branches - short-lived, branch off `staging`, PR back into
  `staging`. Never merge a feature branch directly into `main`.
- `main` - production source of truth.
- `staging` - pre-production. PRs run CI before merge. A merged PR reruns CI
  on the merge result, then attempts a staging deploy - see "Independent
  environment availability" below for what happens when staging compute
  isn't currently provisioned.
- After a successful staging deployment, cut `release/x.y.z` at the exact
  deployed commit using the service's `Cut Release Branch` workflow. It
  verifies that the commit is on `staging` and has a successful
  deployment job in `deploy-staging.yml`; a green run with a skipped deploy
  because staging infrastructure is disabled does not qualify.
- Promote by opening and merging a PR from `release/x.y.z` into `main`.
  Merge commits are required so the exact staging-tested commit remains in
  `main` history. CI and production promotion run only for merged release
  branches targeting `main`; staging-to-main and other branches are rejected.
- Keep release branches unchanged after they are cut. The production workflow
  validates the branch format, source commit, CI result, and staging image
  before deploying the same immutable digest. No GitHub Release or Git tag
  triggers production.

## Independent environment availability (2026-10-27)

Staging and production are each controlled by their own on/off switch -
`staging_worker_enabled` / `production_worker_enabled` in `myschoolhr-infra`'s
Terraform - with no shared "which environment is active" toggle to manage.
Turning either off only tears down that environment's own Swarm worker; the
other is completely unaffected.

Both reusable deploy workflows read that same state at deploy time (via a
`STAGING_INFRA_ENABLED`/`PRODUCTION_INFRA_ENABLED` flag Terraform writes into
Infisical from the same toggle - never hand-maintained separately) and
**skip with a clear `::notice::` message instead of failing** when their
environment's infra isn't currently provisioned. A PR merged to `staging`
while staging compute is off is expected, visible, successful-looking
behavior, not a build failure to chase.

## Branch protection (`main`, `staging`)

Required on both branches:
- Required status check: the `ci` job (from `reusable-ci.yml`) must pass.
- "Do not allow bypassing the above settings" - **enabled**, including for
  repo admins. The CI gate is the actual review gate here; it must not be
  skippable, solo or not.
- No required PR approvals (**team size: solo** - a second-approval
  requirement with no second person just blocks every merge). Raise this to
  1+ the moment another engineer has write access.
- No direct pushes - all changes go through a PR, even solo, so CI always
  runs before anything lands.

## Environment protection (`staging`, `production` GitHub Environments)

- `staging`: no protection rules - it's meant to deploy fast and often.
- `production`: **required reviewers, always, no exception for team
  size.** Corrected 2026-10-27 - the earlier version of this doc argued
  self-approval is "no real gate" and recommended a wait timer instead.
  That was wrong: a required-reviewer rule still forces a deliberate,
  logged, affirmative click before anything deploys - a wait timer doesn't
  require any action at all, it just delays. Solo today means you are the
  required reviewer; add a second one the moment another engineer joins.
  Production must never deploy without someone actively reviewing and
  approving that specific deployment, solo or not.
- **Confirmed blocked on this plan (2026-10-27)**: branch Rulesets show
  "Your rulesets won't be enforced on this private repository until you
  upgrade this organization account to GitHub Team" - Environment
  protection rules (required reviewers, wait timers) are gated the same
  way. Configure rulesets now anyway with `Enforcement status: Disabled` -
  the day the org upgrades to Team, flipping that one dropdown to `Active`
  is the entire migration, no rework. Same principle for the `production`
  Environment: add the "Required reviewers" rule now even though it won't
  be enforced yet, so the day the plan changes there's nothing left to
  configure.
- **Stopgap while on this plan**: a job can't pause mid-run for approval
  without the paid reviewer feature - the only real substitute is requiring
  a separate, deliberate trigger instead of deploying automatically.
  `deploy-production.yml` reads a `PRODUCTION_MANUAL_GATE_REQUIRED`
  Environment variable: when `true`, a merged release PR is held. The owner
  must re-run the workflow manually via `workflow_dispatch` from `main` with
  the merged release branch and commit SHA, a genuine logged, deliberate
  action. Set this `true` now. The day Required Reviewers is actually
  enforced, flip it to `false` (or remove it) - merging a release PR goes
  back to deploying immediately, with the real reviewer gate now providing
  the pause instead. No other change needed anywhere.

## Dependency / action updates

- `myschoolhr-workflows/.github/dependabot.yml` (github-actions ecosystem,
  weekly) opens PRs for action updates automatically, including re-pinning
  SHA references with the version comment kept in sync.
- Review and merge Dependabot PRs within 2 weeks unless a given update is
  flagged as breaking - don't let them pile up unreviewed.

## Action pinning

- Every third-party `uses:` in `myschoolhr-workflows` is pinned to a full
  commit SHA, not a mutable tag (`uses: owner/repo@<sha> # vX` convention).
  This is the whole platform's single point of compromise if ever done
  wrong - a bad tag here would hit all 13 service repos' CI/CD at once, so
  this one is non-negotiable regardless of team size.

## Secrets

- No long-lived cloud credentials anywhere - AWS, GCP, and Infisical auth
  all go through short-lived OIDC tokens.
- The only GitHub Secret is `INFRA_REPOSITORY_READ_TOKEN`, a fine-grained,
  read-only token for the private `myschoolhr-infra` repository. It lets
  deployment workflows read the canonical image inventory; it has no cloud
  permissions. Staging checks out the infra `staging` branch and production
  checks out `main`, so no `MYSCHOOLHR_INFRA_REF` variable is required. See
  `ONBOARDING.md` for the token's scope and repository setup.
- The Swarm SSH key/known_hosts/env-file path lives in Infisical under
  `/shared/infra/swarm`, fetched through OIDC. The Infisical bootstrap
  settings remain non-secret GitHub Variables.
- Application runtime secrets (per-service) and shared deploy/Swarm config
  both live in Infisical, pulled at deploy time via the
  `myschoolhr-github-actions` OIDC identity (read-only / "viewer" role -
  deploy workflows only ever read secrets, never write them).

## Rollback / incident handling

- Already automatic: the remote deploy script traps failures and runs
  `docker service rollback` + removes the orphaned secret before exiting,
  and only skips rollback once a deployment is actually committed (see
  `deploy-staging.yml`'s `handle_error` function).
- If the automatic rollback itself fails: SSH to the manager directly
  (`SWARM_MANAGER_HOST`/`SWARM_SSH_USER` from the GitHub secrets) and run
  `docker service rollback <service>` by hand.

## Ownership (CODEOWNERS)

- Not added yet - **team size: solo**, there's no one else to assign as a
  required reviewer, so a CODEOWNERS file would have no real effect beyond
  documentation. Add one the moment a second engineer gets write access,
  naming at minimum: `myschoolhr-workflows` itself (the highest-leverage repo
  in the platform - every other repo's CI/CD depends on it).
