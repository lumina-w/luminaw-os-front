# Checkpoint

## Current state
- Branch `chore/adopt-engineering-standards-v1` off `dev`, PR into `dev` for issue #101 (adopt engineering-standards v1.0.0).
- Workflow refs still pin `lumina-w/engineering-standards` at `v0.31.0` on `dev`; the upgrade to `v1.0.1` is PR #102 (opened by `propagate-release.yml`).

## What this change did
- Recopied `.claude/shared-git-flow.md` byte for byte from `docs/claude-git-flow.md` of engineering-standards v1.0.1 (adoption step 3): auto-merge and promotion run only as the `lumina-w-automerge` App, no `PROMOTE_TOKEN` fallback, updated push allowlists.

## Pending
- Merge PR #102: it bumps the refs to v1.0.1 and already does adoption steps 1 and 2 (drops `PROMOTE_TOKEN` from `promote-dev-to-stg.yml`, which keeps `AUTOMERGE_APP_PRIVATE_KEY`; `automerge-dev.yml` uses `secrets: inherit`).
- After the refs move: recopy `.agents/agent-standard.md` from the pinned release (it still matches v0.31.0) and update the `v0.31.0` mentions in `CLAUDE.md`, `AGENTS.md` and the `dev-standards-ref` inputs of `commit-lint.yml` and `pr-title.yml`.
- Owner: delete `PROMOTE_TOKEN` and `DEV_STANDARDS_DEPLOY_KEY` secrets once every caller is on 1.x.
