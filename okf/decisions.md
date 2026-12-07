---
type: Reference
description: Design decisions evident in the X Mass Unfollow code and AGENTS.md.
tags: [decisions]
generated:
  by: claude-code
  at: 2026-12-07
---

# Decisions

- Single file, zero dependencies, no build. Install from raw `main`.
- API first; DOM clicking only as a fallback.
- Dry run first, then exactly one confirm. Scanning never unfollows.
- Protected and mutual accounts are held back by default; protected ones must re-approve a follow.
- Hard cap of 1000 per run to limit damage and rate limits.
- Small concurrency (3) with jitter to stay close to normal page traffic.
- Why two identical .user.js files exist is not documented. [GUESS] The second name keeps an older install URL working.
