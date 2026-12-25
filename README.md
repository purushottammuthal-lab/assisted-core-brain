# assisted-core-brain

Team brain for assisted core at ShopDeck: Sales, OB, SMB, Enterprise. Owner: Purushottam.

## What it does
1. Answers questions: decisions, open items, owners, reasons; day or week catch-ups. Post `brain? <question>` in #assisted-org-core.
2. Takes in context: post `brain: <note / decision / action / correction>`, or reply `brain:` on someone else's message. Written up as a PR, reviewed and merged if clean.
3. Reads calls: Granola folders "Assisted core", "Founder's calls", "OB Team Daily-catchup".
4. Reads docs: Google Docs or attachments in a `brain:` message. Docs shared by others need owner approval first.
5. Daily sweep, 09:00 IST: brain update, pace-to-target digest, overdue actions, posted in #assisted-org-core.
6. Missing call-notes check, 19:00 IST.
7. PR upkeep and review, every 6 hours.
8. Metabase read access: one daily pull of saved questions into `brain/metrics/snapshots/`; metric answers come from that snapshot.
9. Action and owner tracker: `brain/actions/actions.md`, nudges in the daily digest.

## What it can't do
Read product code, write to Metabase, or store seller PII.

## Layout
See `CLAUDE.md`. Job prompts: `ops/prompts/`. Config: `ops/config.yaml`.
