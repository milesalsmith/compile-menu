# Status

Living handover. Not a session transcript. Last updated: 4 December 2026, after the Engineering Standard 2027 documentation pass. Validation commands were run in that same session; results are below and must be updated when they go stale.

## Phase

Engineering Standard 2027 is in place for this repository. No product feature is in progress. The running product remains the deterministic demo plus PDF extraction beta, as described in the README.

This documentation pass started from `1ba0b02` (`docs(rules): name Workers AI as the extraction provider`) on `main`. Committing these docs does not deploy production.

## Recently completed

From git history on `main`, not from chat memory:

- PDF extraction on Workers AI, fenced in TypeScript, with rate limiting and a beta label in the UI.
- Engine invariants and extraction rules in `.cursor/rules/`.
- Cursor redline and deploy hooks, with `src/lib/redline.test.ts`.
- README runbook for install, test, build, deploy, and the PDF path.

The standardisation commit adds `AGENTS.md`, `CLAUDE.md`, `docs/VISION.md`, `docs/ARCHITECTURE.md`, `docs/DECISIONS.md`, `docs/OPERATIONS.md`, `docs/ROADMAP.md`, this file, and `.cursor/rules/050-session.mdc`, plus a documentation link in the README and a superseded banner on `BUILD.md`.

## In progress

Nothing in the application.

## Outstanding

- Maintainer decision on paste-text versus PDF-only ([`DECISIONS.md`](DECISIONS.md) D9). Do not "fix" it unasked.
- License file: not chosen.
- CI: not set up. Not assigned.
- Node pin mismatch (`.nvmrc` versus `engines`): recorded, not scheduled.
- Production rollback has not been drilled. See [`OPERATIONS.md`](OPERATIONS.md).

## Known issues

- Rule 000 item 9 and the README disagree on paste-text. The app matches the README (PDF only).
- `BUILD.md` still contains the abandoned Anthropic plan below its banner. That is intentional history.
- `docs/cursor-tool-mapping.md` had uncommitted edits before this documentation pass. Those edits are unrelated. Do not stage them with the standardisation commit.

## Validation

Run on 4 December 2026 from a clean docs-only tree (no application edits in this session).

- `pnpm test`: passed. 9 files, 117 tests. Vitest does not call Workers AI.
- `pnpm lint`: failed. 6 errors in `src/lib/extraction/validate.test.ts` (`_ignored` unused) and 2 unused-disable warnings in `worker-configuration.d.ts`. Those files were not part of this change. Not fixed here.
- `pnpm run build`: passed (`tsc -b` and both Vite builds). Wrangler printed `EACCES` writing its own log under `~/.config/.wrangler/logs` in this sandbox. The build still exited 0. That log path is not a product failure.

Not run, on purpose: `pnpm run dev`, `pnpm run deploy`. Both can call remote Cloudflare services. Deploy needs separate authorisation.

`pnpm test` triggered a lockfile-verified `pnpm install` because dependencies were not already present in that environment. `pnpm-lock.yaml` was not modified.

## Next actions

1. Optional: open a fresh agent with no prior chat and resume from `AGENTS.md` and this file.
2. Do not deploy as a follow-on to the documentation commit. Production deploy still needs its own authorisation.
3. Leave the pre-existing uncommitted edit in `docs/cursor-tool-mapping.md` alone until that work has its own review.

## Decisions waiting

- D9 paste-text versus PDF-only.
- Whether to add a license.
- Whether any dashboard Git integration deploys this Worker outside `pnpm run deploy`.
