# Job: daily sweep + pace digest (09:00 IST)

1. Read `CLAUDE.md`, `ops/config.yaml`, `brain/metrics/targets.md`, `brain/people/owners.md`.
2. Calls: list Granola notes from the configured folders created since the last sweep. Digest each into `brain/calls/` (decisions -> `brain/decisions/`, open items -> `brain/open/`, actions -> `brain/actions/actions.md` with owner and due).
3. Metabase: run each saved question in `metabase.cards` once. Save results as `brain/metrics/snapshots/YYYY-MM-DD-<metric>.csv`. If `cards` is empty, skip and flag it in the report.
4. Pace digest for Revenue ARR, Enterprise ARR, Enterprise NRR, Sales, OB, 0-10K bucket health: value, required pace vs actual pace to AOP target, RCA for good and bad moves, sized opportunity, owner, action.
5. Actions: list overdue actions; tag each owner once in the digest thread.
6. Write `brain/daily/YYYY-MM-DD.md` with what changed. Open one PR with all changes.
7. Post to the home channel: (a) brain changes, (b) pace digest, (c) overdue actions by owner, (d) PR link. Numbered lists, no emojis.
8. Never merge.
