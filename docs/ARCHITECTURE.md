# Architecture

What is implemented today. Proposed and abandoned ideas are labelled. Operational steps live in [`OPERATIONS.md`](OPERATIONS.md). Product rules stay in `.cursor/rules/`.

## Two boundaries

```mermaid
flowchart LR
  visitor[Visitor]
  spa[React SPA]
  engine[Deterministic engine]
  worker[Worker POST /api/extract]
  ai[Workers AI]
  fence[TypeScript fence]

  visitor --> spa
  spa --> engine
  visitor -->|PDF beta| worker
  worker --> ai
  ai --> fence
  fence --> spa
  spa --> engine
```

**Deterministic engine.** `src/lib/entropy.ts` (`H`, `gain`, `ASK_COST`), `src/lib/flow.ts` (`nextQuestion`), `src/lib/recommend.ts` (tie-break only, disclosed as such). Pure functions. No React. No network. The UI asks the engine what to show; it does not invent question order.

**Probabilistic extraction.** `worker/ai.ts` is the only module that calls `env.AI`. `src/lib/extraction/` parses, grounds, and rejects model output. Invalid output is dropped, not repaired. After the fence, an uploaded menu is just another `CompiledMenu` for the same engine.

Workers AI is an application dependency used at runtime for that one step. Engineering sessions may use any coding agent. Switching coding agents does not require replacing Workers AI, and the agent-agnostic standard does not ask anyone to wrap it in a second provider layer.

## Request path for an upload

1. The browser sends one PDF as `multipart/form-data` to `POST /api/extract`.
2. The Worker applies the platform rate limit (`EXTRACT_LIMIT`) before reading the body.
3. Size cap and `%PDF-` signature checks run before conversion. Client MIME is advisory.
4. Workers AI converts the PDF to markdown, then a pinned model returns a JSON object. The nested schema is enforced afterwards in TypeScript, not by constrained decoding. The reason is recorded in rule 020: constrained JSON against the nested item schema hit the platform inference clock.
5. `validateExtraction` grounds names and dietary flags in the converted markdown, collapses portion variants only when the deciding attributes agree, and refuses a menu that cannot support a real question (`no_variety` and the minimum item count).
6. The JSON response, including a trace, returns to the browser. The compiled menu stays in that tab. Closing the tab drops it. There is no menu table and no object storage.

Static pages are Worker assets. `/api/*` hits the Worker script first. Other paths fall through to the SPA (`not_found_handling: single-page-application` in `wrangler.jsonc`).

## Data the engine sees

Three filter slots — format, protein, style — plus settings that should not change which product you get: heat, portion, sides. Slot names are fixed. Option labels are per menu. The demo vocabulary is not forced onto an uploaded pizza or curry menu. See rule 010.

The demo dataset is `src/data/demo-menu.ts` (21 items, generic names). Uploaded items keep the source `name` and a component sentence `plain`.

## What is implemented

- Demo compiler, acceptance tests, and the numbers in the README and rule 010.
- PDF beta: conversion, JSON extraction, fence, rate limit, sparse-text refusal, oversized-markdown refusal.
- Session UI for the flow and an extraction trace. Drop samples with item names are for that tab. Worker logs go through `traceForLog`, which keeps stage, timings, byte size, markdown length, proposed and kept counts, and drop-reason tallies. It does not include document text.
- Cursor hooks that refuse some forbidden edits and ask before a deploy from a branch other than `main`. Those hooks run inside Cursor. They are not part of the website.

## What is not implemented

- Paste-text upload. See the unresolved conflict in [`VISION.md`](VISION.md).
- Telemetry. Rule 020 describes it only as "if built." No `/api/telemetry` route is in `worker/` or `src/`.
- Allergen fields. The fence and `src/lib/redline.test.ts` reject that shape. The hook is an editor backstop, not a runtime allergen feature.
- A database, queue, or stored menu archive.
- GitHub Actions.

## Abandoned

[`BUILD.md`](../BUILD.md) describes an Anthropic API key and `wrangler secret put ANTHROPIC_API_KEY`. That is not the current system. `worker-configuration.d.ts` exposes `AI` and `EXTRACT_LIMIT` only. Do not reintroduce that secret.

## Privacy boundary

Implemented in this repo:

- No `localStorage`, `sessionStorage`, or `indexedDB` usage under `src/`.
- `worker/index.ts` states that the PDF lives in the request and the compiled menu is returned to the sender. Rule 020 forbids logging, persisting, or writing the upload or derived document content to disk.
- Rate limiting uses Cloudflare's binding keyed by `CF-Connecting-IP` (or `anonymous`). The Worker does not keep its own counter.
- Logs use `traceForLog` (counts and timings, plus markdown character length and file size, not the menu text).

Not verified by this repository, so not claimed:

- How long Cloudflare retains Worker logs, analytics, or the connecting IP used as a rate-limit key.
- A tested backup or rollback drill for the deployed Worker.
- That observability (`observability.enabled` in `wrangler.jsonc`) stores nothing beyond what `traceForLog` prints. The code controls what we print. It does not document the platform's retention.

Uploaded menu contents are the visitor's data for one session. This project does not operate an account system.
