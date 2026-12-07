# Checkpoint

## Current state

- `.agents/agent-standard.md` is the byte-for-byte copy of `docs/agent-standard.md` from `lumina-w/engineering-standards` v1.6.0 (issue #122). `CLAUDE.md` and `AGENTS.md` name `v1.6.0`.
- The engineering-standards refs in `package.json` (`@lumina-w/dev-standards`), `pnpm-lock.yaml`, `.devcontainer/install-standards.sh` and the workflows (`pr-title.yml`, `commit-lint.yml`) still read `v0.31.0`. Workflow refs are upgraded in PR #121.

## This change

- Recopied the agent standard from v1.6.0: adds the "User interface" section (the product's UI library, `@lumina-w/w-ui` here, is the only source of the interface; a missing component is proposed as an issue in the library and built there after owner approval, never in the product). This repo's `CLAUDE.md` and `AGENTS.md` already carried the same rule, so no code change is needed.
- Updated the version mention in `CLAUDE.md` and `AGENTS.md`.

## Pending

- Bump `@lumina-w/dev-standards` in `package.json` and the lockfile, and `STANDARDS_REF` in `.devcontainer/install-standards.sh`, once PR #121 lands.
- Adopt engineering-standards v1.7.0 ("Branches and commits" section in `CONTRIBUTING.md`) in its own task.
- Earlier release adoptions not yet done here: the `docs` table-of-contents check (1.2.0), the documentation files of 1.3.0 (`SECURITY.md`, `CONTRIBUTING.md`, `LICENSE` set to proprietary), the `@/` path rule and `paths` job (0.35.0).
