# Vision

Why compile.menu exists, who it is for, and what it refuses to become. Product constraints in detail stay in [`.cursor/rules/000-project.mdc`](../.cursor/rules/000-project.mdc). This file does not restate them as a second source of truth.

## Why it exists

Restaurants show a list of products. A customer still has to decide. compile.menu recovers the decisions hiding under the products: it measures how uncertain the menu is, in bits, and asks the question that removes the most uncertainty, until one order remains.

The recommendation is computed. It is not a scripted quiz and not a model guessing a favourite dish.

## Who it is for

A person looking at a menu who would rather answer a few sharp questions than scan the whole list. The shipped demo is a generic chicken-shop menu so the engine can be shown without publishing a restaurant's branded names. A visitor can also upload their own text-based menu PDF. That path is labelled beta in the README.

This is a personal product and a portfolio implementation, not a multi-tenant restaurant platform.

## Design stance

- Show the working. Question order, skipped questions, and the extraction trace are visible. The product does not pretend a stage happened if it did not.
- The engine's numbers are a contract. If a change breaks a verified figure, the change is wrong.
- Dietary requirements that the product does support (vegetarian and vegan) shrink the menu before any question is ranked. They are constraints, not extra products.
- Heat, portion, and sides are settings. That has to fall out of the entropy maths rather than a special case bolted on in the UI.
- One probabilistic step, then the same deterministic compiler as the demo.

## Non-goals

These are deliberate, not backlog items waiting for a quieter week:

- Allergen and gluten-free data, including asking a model to infer them.
- An "I know what I want" path that skips the compiler.
- Live scraping of restaurant websites.
- Persisting or publishing uploaded menus, or building a branded directory from them.
- Using a model for recommendation, ranking, or tie-breaks.
- Queues, object storage, or a database for menu contents.

## Unresolved, not a non-goal and not a commitment

Rule 000 item 9 names paste text and PDF upload as the allowed inputs, and forbids live URL scraping. The README says this release is PDF upload only, with no paste-text path. The application implements PDF upload. Neither document has been amended to match the other. Do not treat paste-text as shipped, and do not treat the rule as repealed.

## Ambition

Keep the thesis intact as the menu source changes: demo dataset or an uploaded PDF, same compiler afterwards. Broader distribution, more restaurants, or more input types are not committed product scope. See [`ROADMAP.md`](ROADMAP.md).
