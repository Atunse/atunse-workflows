# STATUS.md: atunse-workflows

Updated by the agent after every milestone and whenever it stops. Keep it short and factual. If it disagrees with git or tests, trust git and tests and fix this file.

Last updated: 2026-12-12 by Copilot

## Current position
- Current milestone: WF1 Atunse service adaptation
- Next milestone: WF1 validation and caller integration

## Budgets for auto mode (editable by the owner)
- Per milestone: about 3 hours or 300 tool calls before stopping to report.
- Retry limit on the same failure: 3 attempts.

## Done (with evidence)
| Milestone | Date | Evidence |
| --- | --- | --- |
| Atunse branding and service mapping | 2026-12-12 | Replaced inherited product, repository, runtime and service names across reusable CI/deploy workflows and setup docs. Adapted Python CI for `uv.lock`, the media CI R2 credential names, and the Atunse service set. YAML and end-to-end caller validation remain outstanding. |

## In progress
- Verify YAML/actionlint and validate against the actual Atunse service manifests and workflow callers.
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
