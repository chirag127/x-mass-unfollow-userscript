---
type: Reference
description: Local checks for the userscript and their healthy output.
tags: [commands, verification]
generated:
  by: claude-code
  at: 2026-12-07
---

# Commands

There is no build, package manager or test suite.

## Syntax check

```bash
node --check x-mass-unfollow.user.js
```

Healthy output: nothing, exit code 0. Verified 2026-12-07.

## Copy check

```bash
cmp x-mass-unfollow.user.js x-mass-unfollow-userscript.user.js
```

Healthy output: nothing, exit code 0 (files are identical). Verified 2026-12-07.

Live testing needs a signed-in browser; see AGENTS.md (sctl flow).
