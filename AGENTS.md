# AGENTS.md

This is the canonical entry point for engineering agents working on compile.menu. It orients a session and points at deeper documents. It does not replace product rules or feature specifications.

If Cursor, Claude, Grok, or any conversation history disappeared, reading this file and [`docs/STATUS.md`](docs/STATUS.md) is enough to resume. Do not assume access to previous chats.

## Orientation

compile.menu is a decision compiler for restaurant menus. Restaurants expose products; customers make decisions. The tool recovers the decision structure, measures entropy in bits, and asks the highest-information question until one order remains.

Live site claimed by the README: https://compile.menu. Repository: `milesalsmith/compile-menu`. Developed on Ubuntu WSL. GitHub is the durable remote.

**Maturity.** The deterministic demo compiler is implemented and tested. PDF upload that feeds the same compiler is implemented and labelled **beta** in the README. There is no CI workflow in this repository.

## Architecture in one page

Two kinds of logic, and they must not blur:

- **Deterministic recommendation.** Information-gain induction in `src/lib/entropy.ts`, `src/lib/flow.ts`, and `src/lib/recommend.ts`. No model. Definitions and verified demo numbers live in [`.cursor/rules/010-engine.mdc`](.cursor/rules/010-engine.mdc). Locking tests: `src/lib/entropy.test.ts`, `src/lib/flow.test.ts`.
- **Probabilistic extraction.** One fenced step: a PDF becomes a dish list. Workers AI proposes; TypeScript `validateExtraction` decides what survives. The model never ranks questions or picks the order. Boundary: [`.cursor/rules/020-worker-api.mdc`](.cursor/rules/020-worker-api.mdc). Tests: `src/lib/extraction/`.

Workers AI is an **application runtime dependency** (PDF conversion and dish-list JSON). The engineering standard is agent-agnostic. That does not mean the application must abstract away or replace Workers AI.

Deeper picture: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Repository map

```
AGENTS.md                 this file
CLAUDE.md                 pointer for Claude-based agents
README.md                 human entry point
BUILD.md                  historical build plan — superseded, not instructions
docs/VISION.md            product intent and non-goals
docs/ARCHITECTURE.md      implemented system
docs/DECISIONS.md         index of accepted decisions
docs/OPERATIONS.md        run, test, deploy, bindings
docs/ROADMAP.md           committed vs exploratory future work
docs/STATUS.md            living handover
docs/cursor-tool-mapping.md   Cursor capability catalogue, not the handover
.cursor/rules/            product and UI constraints (canonical for those topics)
.cursor/hooks/            Cursor-only write and deploy prompts
src/lib/                  engine and extraction fence
src/components/           UI
worker/                   POST /api/extract
menu-compiler.jsx         pre-port reference blob, not the shipped app
```

## Engineering principles

- Own the code, own the context, rent the intelligence.
- The repository is the source of truth. Conversations are disposable.
- Consistency without bureaucracy. Simplicity over speculative engineering.
- Reproducibility over convenience.
- Protect existing behaviour, the live Worker, and anything a visitor uploaded.
- The agent accelerates implementation. It does not replace the maintainer's understanding.
- Small, coherent commits. The history is portfolio evidence. Do not squash the original port into one commit.

## Non-negotiables

Authoritative text is [`.cursor/rules/000-project.mdc`](.cursor/rules/000-project.mdc). Do not restate or "improve" it here. In short, the agent must not:

- Change the engine from ID3-style information gain, or retune `ASK_COST`, to make a demo look better.
- Add allergen or gluten-free fields, or let a model infer them.
- Put branded product names in the shipped demo dataset.
- Invent names for uploaded items, or persist uploaded menus.
- Let a model choose the recommendation.
- Add an "I know what I want" bypass.
- Scrape live menu URLs.

**Unresolved conflict — do not pick a side in code or in a silent edit.** Rule 000 item 9 says paste text and PDF upload. The README says PDF upload only, with no paste-text path in this release. The app implements PDF upload. Leave both statements until the maintainer decides. See [`docs/DECISIONS.md`](docs/DECISIONS.md).

Cursor hooks in `.cursor/hooks/` are a convenience backstop for some of these constraints. They are not the specification. `src/lib/redline.test.ts` locks the hook script; it does not replace `entropy.test.ts`.

## Commands

```bash
pnpm install
pnpm run dev       # http://localhost:5173 — extract calls remote Workers AI
pnpm test          # vitest, no network required for the suite
pnpm lint
pnpm run build     # tsc -b && vite build
pnpm run deploy    # production deploy — forbidden unless the maintainer just authorised it
```

Node `>=22.13` (`package.json` `engines`). `.nvmrc` is `24.18.0`. Do not change either pin unless asked. Details: [`docs/OPERATIONS.md`](docs/OPERATIONS.md).

## Security and privacy

Uploaded menus are ephemeral by design. The Worker must not log, persist, or write the file or derived document text. What the code actually logs is specified in [`.cursor/rules/020-worker-api.mdc`](.cursor/rules/020-worker-api.mdc) and `traceForLog` in `src/lib/extraction/trace.ts`. Do not claim platform log retention, backups, or recovery drills that this repository has not verified. See [`docs/OPERATIONS.md`](docs/OPERATIONS.md) and [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

No application secrets live in the repo. Do not add credentials, customer menus, or private personal data to git.

## Standard development lifecycle

Meaning is the same across the maintainer's projects. Commands below are this repo's.

### Phase A — Start session

When the maintainer says **Start session**:

1. Read this file.
2. Read [`docs/STATUS.md`](docs/STATUS.md).
3. Read the docs and rules that touch the task. Always include rule 000 before product changes. Include rule 010 before engine changes and rule 020 before Worker or extraction changes.
4. Confirm the directory is `compile-menu`, the environment is the intended one (Ubuntu WSL on this machine), and note the Git branch.
5. Inspect `git status` and recent commits. Do not pull, merge, rebase, reset, or overwrite existing work.
6. Identify outstanding work, risks, and decisions waiting on the maintainer.
7. Identify material gaps between docs and the code. Surface them. Do not silently edit a conflicting requirement.
8. Summarise the current state.
9. Recommend the next actions.
10. Agree the session objective and scope before implementing.

Load context selectively. Do not read the whole repository into the conversation.

### Phase B — Plan

When the maintainer says **Plan this**, or before a consequential change, present a proportionate plan: objective, existing code, approach, likely files, alternatives that matter, security and data implications, validation, risks and rollback.

Small obvious edits do not need a long plan. Do not add dependencies, infrastructure, or speculative features. Do not start implementation until the task is clear and authorised.

### Phase C — Implement

When the maintainer says **Proceed**:

- Stay inside the agreed scope and the existing architecture.
- Prefer small reviewable changes. Do not refactor unrelated code.
- Preserve behaviour unless the change is intentional.
- Do not expose or commit secrets.
- Do not introduce paid services or new ongoing cost.
- Do not deploy, migrate, or run destructive git commands.
- Record significant decisions in [`docs/DECISIONS.md`](docs/DECISIONS.md) only when the maintainer accepts them.
- Say when you are uncertain. Do not invent product requirements.

Minor reversible choices can be made and then disclosed. Ask when the choice changes architecture, product scope, privacy, or operations.

### Phase D — Validate

When the maintainer says **Review this**, and before calling implementation done:

- Run the tests, lint, and build that the change can affect.
- For UI changes, exercise the affected flow when browser tools are available.
- Read the actual diff. Separate this task's files from unrelated dirty files.
- Check for regressions, secrets, and privacy regressions.
- Compare the result to the agreed objective.
- Report checks that failed, were skipped, or could not be run. Never claim a pass that did not happen.

`pnpm test`, `pnpm lint`, and `pnpm run build` do not call Workers AI. `pnpm run dev` and `pnpm run deploy` do. Do not run those to "see if tests pass."

Provider review tools are optional. They do not replace this review.

For a consequential change, write a short review a stranger could read without the chat.

### Phase E — Engineering walkthrough

Mandatory after meaningful implementation, and before any commit or push. Documentation-only and typo-only edits need a review of the diff, not the full six-part walkthrough. A normal feature gets the focused version. An architectural, security, or data change gets the deeper version.

When the maintainer says **Walk me through it**, use this procedure. Other phases refer here rather than repeating it.

1. **Implementation overview.** What changed, why this shape, how it sits in the architecture, and the trade-offs.
2. **Critical diffs.** The few changes that matter, not formatting noise. For each: repository path and line numbers, the git command that shows the hunk, previous behaviour, new behaviour, why it matters, and failure modes. Cover staged and unstaged work that belongs to this task. Point out unrelated dirty files and do not describe them as part of the task. Do not claim a file was opened in the IDE unless it was.
3. **Execution path.** Where behaviour changed, trace the path (for example visitor action, UI, engine or Worker, Workers AI, fence, back to the engine). For privacy-sensitive work, name the trust boundary, what is validated, what happens on failure, and what is actually persisted.
4. **Learning points.** One to three ideas this change illustrates, tied to this code, not a generic lecture.
5. **Verification.** Which tests ran, what they guarantee, and what is still untested. Separate "the code matches the spec," "a test locks it," and "we know production behaves."
6. **Human review gate.** Stop before commit or push. The maintainer inspects the critical diffs and can ask questions. A previous "commit this" does not skip this gate on a significant change.

### Phase F — End session

When the maintainer says **End session**:

1. Review the tree as it is.
2. Finish validation that is still outstanding and relevant.
3. Update [`docs/STATUS.md`](docs/STATUS.md): phase, what finished, what is in progress, blockers, branch and commits, validation actually run, next actions, decisions waiting.
4. Update other docs only where facts or accepted decisions changed.
5. Confirm the walkthrough and human review gate have happened when the change required them.
6. Inspect the diff. Call out unrelated or untracked files.
7. Give a short handover and a proposed commit message.
8. Commit and push only when the maintainer says **Commit and push**, and only after the review gate.

The handover states what changed, why, validation, limitations, outstanding work, the next action, and git state. It does not repeat the whole walkthrough.

Nothing important should exist only in the chat after this phase.

## Working commands

| Command | Does |
| --- | --- |
| Start session | Phase A |
| Plan this | Phase B |
| Proceed | Phase C |
| Review this | Phase D |
| Walk me through it | Phase E |
| End session | Phase F |
| Commit and push | Commit and push the approved work, after the review gate |

**Commit and push does not authorise production deploy.** `pnpm run deploy` publishes the Worker. It requires a fresh explicit authorisation every time, including when `HEAD` is `main`. The Cursor hook that asks before an off-main deploy is a supplementary safeguard, not that authorisation, and it does not apply as a substitute when already on `main`.

Pushing a branch is not evidenced in this repo to trigger deployment. Do not assume it does. Do not force-push, reset, or discard another session's work unless the maintainer specifically authorises that destructive command.

## Where to read next

- Current state: [`docs/STATUS.md`](docs/STATUS.md)
- Why the product exists: [`docs/VISION.md`](docs/VISION.md)
- How it is built: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- How to run and ship it: [`docs/OPERATIONS.md`](docs/OPERATIONS.md)
- What is decided: [`docs/DECISIONS.md`](docs/DECISIONS.md)
- What might come later: [`docs/ROADMAP.md`](docs/ROADMAP.md)
- Human setup: [`README.md`](README.md)
- Product constraints: [`.cursor/rules/000-project.mdc`](.cursor/rules/000-project.mdc)

[`BUILD.md`](BUILD.md) is a superseded build plan, including an abandoned Anthropic API key. Do not follow it.

[`docs/cursor-tool-mapping.md`](docs/cursor-tool-mapping.md) records Cursor capabilities used on this repo. It is not the engineering handover and not a product spec.
