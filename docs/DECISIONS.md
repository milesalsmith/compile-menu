# Decisions

Index of decisions that already exist in the repository. The canonical wording is the linked file. This page does not restate it and does not invent dates or rationale that were never written down.

Status values: **accepted**, **superseded**, **unresolved**.

## Accepted product constraints

Recorded in [`.cursor/rules/000-project.mdc`](../.cursor/rules/000-project.mdc). Original calendar dates are not in git as a decision log. Do not relitigate them in an implementation session.

- **D1. ID3-style information gain.** Not a heuristic score. Not C4.5. Rule 000 item 1. Definitions in [`.cursor/rules/010-engine.mdc`](../.cursor/rules/010-engine.mdc).
- **D2. Asking cost.** A question is asked only when its gain clears the bar. Rule 000 item 2. Constant and tests: `src/lib/entropy.ts`, `src/lib/entropy.test.ts`, `src/lib/flow.test.ts`.
- **D3. Heat, portion, and sides are settings.** Must fall out of the maths. Rule 000 item 3.
- **D4. Vegetarian and vegan are constraints** applied before ranking. Rule 000 item 4.
- **D5. Allergens and gluten-free are out.** Rule 000 item 5. Schema and fence must not grow those fields. Hook coverage is `src/lib/redline.test.ts` and `.cursor/hooks/redline.mjs`, which is editor-only.
- **D6. Names depend on provenance.** Generic demo dataset. Verbatim names on uploads, with a component `plain` line, never persisted as a directory. Rule 000 item 6.
- **D7. One probabilistic step.** Extraction only. Recommendation stays deterministic. Rule 000 item 7. Boundary detail: [`.cursor/rules/020-worker-api.mdc`](../.cursor/rules/020-worker-api.mdc).
- **D8. No expert bypass.** Rule 000 item 8.

## Accepted technical choices

- **D10. Extraction uses Workers AI, not a third-party API key.** Documented in the README, `wrangler.jsonc`, and rule 020. Commit `c305d6d` moved extraction to Workers AI. Commit `1ba0b02` names that provider in the rules. No `ANTHROPIC_API_KEY` in `worker-configuration.d.ts`.
- **D11. Uploaded menus are not stored by the application.** Rule 020 and the header comment in `worker/index.ts`. See the implemented-versus-unverified split in [`ARCHITECTURE.md`](ARCHITECTURE.md).
- **D12. JSON object mode, with the schema checked in TypeScript.** Rule 020. Constrained decoding of the nested item schema was tried and hit the platform inference clock. Do not undo that without a new accepted decision.
- **D13. Deploy is a separate act from git.** `package.json` script `deploy` builds and runs `wrangler deploy`. Nothing in `.github/` triggers it. Authorisation rules: [`OPERATIONS.md`](OPERATIONS.md) and [`../AGENTS.md`](../AGENTS.md).

## Superseded

- **D14. Anthropic API for extraction.** Described in [`BUILD.md`](../BUILD.md). Superseded by D10. `BUILD.md` remains as history. Do not follow its stack, secrets, or ship checklist.

## Unresolved

- **D9. Paste text versus PDF-only.** Rule 000 item 9 forbids live URL scraping and names paste text and PDF upload. The README "What's out" section says PDF upload only, with no paste-text path in this release. The code implements PDF upload and does not implement paste text. **Status: unresolved.** Do not change either document or the app as a side effect of another task.

## Explicitly not decisions

Telemetry in rule 020 is a sketch "only if built." It is not accepted work. The Cursor tool-mapping notes are a capability catalogue, not product approval.
