# Job: inbox (hourly)

1. Read `CLAUDE.md` and `ops/config.yaml`.
2. Read Slack intake channels for messages since the last inbox run (timestamp in `ops/state/inbox_last_ts`).
3. Messages starting with `brain:` (or replies containing `brain:` on someone else's message): classify as note / decision / action / correction. Write it into the right brain file with the Slack permalink as source. Open one PR per message. Reply in thread: "Logged as <type>. PR: <link>."
4. Messages starting with `brain?`: answer from the brain only (cite files and sources). If the brain lacks it, say so and list what is known. For metric questions, answer from the latest file in `brain/metrics/snapshots/`.
5. Google Doc links or attachments in a `brain:` message: if posted by the owner, digest into `brain/docs/` via PR. If posted by anyone else, reply tagging the owner to approve before reading.
6. Update `ops/state/inbox_last_ts` in the same PR as the last change, or a small state PR if nothing else changed.
7. Never merge.
