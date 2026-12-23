## What

<!-- In one or two sentences: what this PR changes for a user or for the team. -->

## Why

<!-- Where the task comes from: an issue, a review or design finding, a reglament clause (§N.M), an owner decision (D-NN). -->

## Spec change

- OpenSpec change: `openspec/changes/<id>/` (or «behaviour does not change»)
- Contract `api/openapi.yaml`: <!-- fields, codes, version; «unchanged» -->
- Generated code regenerated: <!-- backend/scripts/gen.sh, the frontend client -->

## How it was verified

- [ ] `python3 tools/check_refs.py`
- [ ] `npx -y @fission-ai/openspec@2.2.0 validate --all --strict`
- [ ] `npx -y @redocly/cli@2.85.0 lint api/openapi.yaml`
- [ ] `cd backend && uv run pytest -q` — <!-- the test count; which ones are new; was there a red run before the implementation -->
- [ ] A mutation or a manual boundary check: <!-- what was broken and what went red -->

<!-- Window availability changes only: link the owner ruling and both spec scenarios.
Show the state-map row and evidence for a stale POST after closure and for reopening
with and without an independent restriction. List unresolved decisions below. -->

## Not done / risks

<!-- What is left for the next PR, what touches other parts (frontend, documentation). -->

<!-- Rules: AGENTS.md. One PR — one change; a defect fix and a new feature go in separate PRs. -->
