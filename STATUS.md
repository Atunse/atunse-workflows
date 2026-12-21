# STATUS.md: atunse-workflows

Updated by the agent after every milestone and whenever it stops. Keep it short and factual. If it disagrees with git or tests, trust git and tests and fix this file.

Last updated: 2026-12-21 by Devin

## Current position
- Current milestone: WF1 Atunse service adaptation (continued)
- Next milestone: WF1 validation and caller integration

## Budgets for auto mode (editable by the owner)
- Per milestone: about 3 hours or 300 tool calls before stopping to report.
- Retry limit on the same failure: 3 attempts.

## Done (with evidence)
| Milestone | Date | Evidence |
| --- | --- | --- |
| Atunse branding and service mapping | 2026-12-12 | Replaced inherited product, repository, runtime and service names across reusable CI/deploy workflows and setup docs. Adapted Python CI for `uv.lock`, the media CI R2 credential names, and the Atunse service set. YAML and end-to-end caller validation remain outstanding. |
| Caller workflows across backends | 2026-12-13 | `reusable-ci.yml` gained `skip_integration_tests` (pytest `-m "not integration"`); `deploy-staging.yml` forwards it. Caller workflows now exist for nine repos: deploy trio + `ci.yml` for auth, billing, control-plane, media, gateway, platform; `ci.yml` only for audit, notification (no Dockerfile yet) and go-kit (`validate_container: false`). Gateway/platform callers moved off `MySchoolHR/myschoolhr-workflows` to `jamesadewara/atunse-workflows` with `atunse-*` service/swarm/Infisical names; gateway kept its env allowlist and staging config mount. All 37 workflow YAMLs parse. Deploys remain gated on `STAGING_INFRA_ENABLED` and the missing `atunse-infra` image inventory. |
| Workflow trigger governance and CI integration | 2026-12-21 | Removed all `push:` triggers from CI workflows. Moved CI into deploy-staging and deploy-production as reusable jobs. Deleted standalone `ci.yml` files from all services (CI now only runs as part of deploy workflows). Made `infisical_path` optional in reusable workflows and removed service-specific Infisical paths from callers (dev environment not provisioned). Fixed atunse-infra repository reference from `jamesadewara/atunse-infra` to `Atunse/atunse-infra`. Added atunse-contracts cloning and go.mod update for Go services in CI (for local replace directive). Updated all Go service Dockerfiles to copy atunse-contracts before `go mod download`. Removed `validate-candidate` jobs from service deploy-production workflows (CI now handled by reusable workflow). |

## In progress
- Deploy callers are unverified end-to-end: `atunse-infra` has no `terraform/container-image-inventory.json` yet, Infisical `/services/atunse-*` paths and `/shared/ci/media-r2` are unprovisioned, and GitHub vars/secrets (`INFISICAL_*`, `ATUNSE_*_IMAGE`, `ATUNSE_*_RUNTIME_SECRET`, `INFRA_REPOSITORY_READ_TOKEN`) must be set per repo.
- Shared workflows currently target the renamed Atunse infra inventory and retain AWS/Swarm/Infisical deployment behavior at the owner's direction.

## Blocked
(Milestone, reason, what unblocks it.)

## Prior art used
(What was reused from earlier projects and where.)

## Decisions (link ADRs)
(None yet.)

## Open questions needing the owner
See `../atunse-docs/OPEN_QUESTIONS.md` and this repo's notes.

## Notes for the next session
(Concrete first step; useful commands; gotchas.)

## Known issues and risks
(Noticed but not fixed.)
