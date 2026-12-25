# Assisted core brain — operating rules

This repo is the assisted core team's brain: Sales, OB, SMB and Enterprise at ShopDeck.
Owner: Purushottam (Slack: tag him for any decision call). Config: `ops/config.yaml`.

## What lives where
- `brain/decisions/` — one file per decision: what, why, who decided, date, source link.
- `brain/open/` — open questions and unresolved threads, with owner and since-date.
- `brain/people/owners.md` — who owns what. Source of truth for routing and nudges.
- `brain/actions/actions.md` — open action table: id, action, owner, due, status, source.
- `brain/calls/` — one file per call digest (Granola), named `YYYY-MM-DD-<slug>.md`.
- `brain/docs/` — one file per doc digest (Google Doc / attachment).
- `brain/daily/` — one file per day: what changed in the brain, digest posted.
- `brain/metrics/targets.md` — AOP targets and definitions. `brain/metrics/snapshots/` — daily Metabase pulls (CSV).

## Rules
1. Every fact carries a source link (Slack permalink, Granola note URL, Doc URL, Metabase card id). No source, no line.
2. Changes land only via pull request on a branch `brain/<yyyy-mm-dd>-<slug>`. Never commit to `main` directly.
3. Corrections replace the old line and keep history in the PR description, not in the file.
4. Decisions vs suggestions: record a decision only when a named person decided. Otherwise it goes to `brain/open/`.
5. Google Docs shared by anyone other than the owner: ask the owner in thread before reading.
6. Metabase: read-only, saved questions only, at most one pull per metric per day into `brain/metrics/snapshots/`. Answer metric questions from the latest snapshot; never re-query to answer a question.
7. Never read product code, never write to Metabase, never touch seller-level PII in the brain (seller ids allowed, names/phones not).
8. Every metric reported carries: value, pace vs AOP target, RCA (good moves too), sized opportunity, owner, action.
9. Style for Slack posts: neutral, brief, numbered lists, no emojis, no pleasantries.

## Roles
- Writer jobs (inbox, sweep, call check) open PRs and never merge.
- Reviewer job (pr-upkeep) reviews writer PRs against these rules; merges clean ones; comments and tags the owner otherwise.
