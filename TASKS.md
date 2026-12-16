# TASKS.md: atunse-workflows

Pick the first milestone that is not done and whose `Depends` are done. Read only its `Read` docs. Finish with the `Done when` evidence. `Auto: continue` means go on; `Auto: STOP` means stop and report. Update this file and `STATUS.md` after each milestone. Protocol: `../atunse-docs/AUTO_MODE.md`.

Start from the earlier workflows repo and adapt.

Status key: [ ] not started, [~] in progress, [x] done, [!] blocked.

## Wave 0
- [~] **WF1 Atunse service adaptation.** Depends: none. Read: `../atunse-docs/reuse/infra-playbook.md`, `../atunse-docs/DEPLOYMENT.md`, Atunse service manifests and lockfiles. Do: Adapt CI, release, staging and production reusable workflows to Atunse repository/service names and real service dependencies while retaining the approved CI, digest promotion, secret-handling and rollback ideas. Done when: workflow syntax validates; service identifiers and dependencies match Atunse; sample Go, Python/uv and Node callers pass CI. Auto: continue.
- [ ] **WF2 Security steps.** Depends: WF1. Read: `../atunse-docs/SECURITY.md`, `../atunse-docs/DEPLOYMENT.md`. Do: Add secrets scan, dependency audit (pip-audit, npm audit, govulncheck), image scan, SHA-pinned actions and OIDC auth. Done when: Pipeline fails on a seeded vulnerable dependency and a seeded secret. Auto: continue.
- [ ] **WF3 Release and deploy.** Depends: WF2. Read: `../atunse-docs/DEPLOYMENT.md`. Do: Versioned releases, staging auto-deploy, production deploy with approval, migration pre-deploy job, rollback by previous tag. Done when: Deploy and rollback demonstrated against a sample service in staging. Auto: continue.
- [ ] **WF4 Docs and versioning.** Depends: WF3. Read: `../atunse-docs/DEPLOYMENT.md`. Do: Document usage, version the workflows with tags, add upgrade notes. Done when: A new repo can adopt the workflows from the README in under 30 minutes. Auto: continue.
