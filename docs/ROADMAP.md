# Roadmap

Committed direction versus ideas that are not obligations. Non-goals live in [`VISION.md`](VISION.md). Do not promote a bullet on this page into implementation without an accepted decision.

## Now

The demo compiler and the PDF beta described in the README are the product. Engineering continuity (agent entry, status, operations) is documentation, not a feature milestone.

No product feature is authorised solely by the existence of this page.

## Not committed

- **Paste-text input.** Unresolved against rule 000 item 9 and the README. See [`DECISIONS.md`](DECISIONS.md). Do not build it as a drive-by.
- **Telemetry.** Rule 020 sketches a beacon with no identifiers, only if it is built. It is not scheduled.
- **CI.** There is no `.github/workflows` pipeline. Adding one would be a new decision, not a gap this page assigns to the next session.
- **A license file.** The README says all-rights-reserved until one exists. Choosing a license needs the maintainer.
- **Reconciling Node pins.** `engines` is `>=22.13`. `.nvmrc` is `24.18.0`. Leave them until a deliberate change.
- **OCR or scanned menus.** The product refuses sparse text. Support for photos of menus is not planned here.
- **Allergen data.** A non-goal, not a future milestone.

## Open questions

- Is paste-text still intended, or is rule 000 item 9 stale?
- Is production deployment only the manual `pnpm run deploy` from a logged-in machine, or does the Cloudflare dashboard also build on push? This repository cannot answer that.
