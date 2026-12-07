---
type: Architecture
description: How the single-file X Mass Unfollow userscript is built.
tags: [userscript, x, architecture]
generated:
  by: claude-code
  at: 2026-12-07
---

# Architecture

- One IIFE in `x-mass-unfollow.user.js`. Matches x.com and twitter.com. `@grant none`, `@noframes`, `document-idle`.
- `api()` calls X v1.1 endpoints with a bearer (from page state, or a fallback web-client bearer) and `x-csrf-token` from the `ct0` cookie.
- `ownUserId()` uses `__INITIAL_STATE__`, else `users/show.json`.
- `listFollowing()` pages `friends/list.json` at 200 per page, up to 100 pages. It records id, handle, name, protected and followed_by.
- `scan()` builds the dry-run queue and marks held-back rows (whitelist, protected, mutual).
- `runQueue()` runs workers (default 3) with 150-400 ms jitter. `unfollow()` posts `friendships/destroy.json`; a 429 is retried once after 2.5 s.
- `mount()` builds the panel. A `setInterval` watches `location.href` and re-mounts on SPA navigation.
- Shortcut Alt+Shift+U toggles the panel, ignored while typing.
- Settings live in `localStorage` key `xmu.settings.v1`.
