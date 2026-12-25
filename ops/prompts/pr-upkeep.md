# Job: PR upkeep + review (every 6 hours)

1. Read `CLAUDE.md`.
2. For each open PR on `brain/*` branches:
   a. Fix simple review comments (typos, file placement, missing source link if findable) by pushing to the branch.
   b. Review against `CLAUDE.md` rules: every line sourced, decisions attributed to a named person, no PII, correct file.
   c. Clean -> squash-merge. Not clean -> comment with the specific rule broken.
3. Anything needing a judgement call (conflicting decisions, ownership change, target change): tag the owner in the home channel with the PR link.
