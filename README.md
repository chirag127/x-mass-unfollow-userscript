> Maintained in [chirag127/x-mass-unfollow-userscript](https://github.com/chirag127/x-mass-unfollow-userscript). [Install](https://raw.githubusercontent.com/chirag127/x-mass-unfollow-userscript/main/x-mass-unfollow.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# X Mass Unfollow

Bulk-unfollow on X with a reviewable queue, whitelist and protected-account skip rule.

## What it does

Lists everyone you follow, builds a dry-run queue, applies a whitelist and skip rules, then unfollows in bulk through X's own `friendships/destroy` endpoint.

## Install

Read the shared **[userscript install guide](https://github.com/chirag127/userscript-install-guide)** once (ScriptCat / Tampermonkey setup), then install:

**[Install x-mass-unfollow.user.js](https://raw.githubusercontent.com/chirag127/x-mass-unfollow-userscript/main/x-mass-unfollow.user.js)**

## Use

1. Open x.com signed in and press **Alt+Shift+U** (or reload; the panel is on the top right).
2. Set the cap, the whitelist and whether protected / mutual accounts are held back.
3. Press **Scan following** - this is the dry run. Every row shows why it is held back.
4. Untick or tick rows to override, then press **Unfollow N** once to confirm.
5. Watch per-row status and the log; **Pause** / **Stop** work mid-run.

Everything runs in a floating panel: drag it by the header, resize from the corner, collapse it to a chip. The dry run always comes first; exactly one confirm starts the work.

## Limits

- Protected accounts can be unfollowed, but they must approve you again - they are skipped by default.
- Hard cap of 1000 per run; the queue is built from `friends/list` pages of 200.
- Legacy v1.1 endpoints. A 429 is retried once after ~2.5 s, then reported as failed.
- There is no undo. Re-following is manual and a protected account must re-approve.

## Risk note

Unfollowing is immediate and irreversible from the script's side. Scan, read the queue, and keep a whitelist of accounts you care about before pressing the confirm button.

The script acts with your own signed-in session against your own account. It is not an anti-bot bypass - it uses the same endpoints the site's own page uses.

## Configuration

Settings persist in `localStorage` under `xmu.settings.v1`: `cap` (default 100, hard cap 1000), `skipProtected` (true), `skipMutual` (true), `concurrency` (3), `whitelist` (empty).

## Test

```bash
node --check x-mass-unfollow.user.js
```

This checks syntax only. Live behavior needs a signed-in x.com session; try a small cap first.

## Project layout

- `x-mass-unfollow.user.js` - the whole product (IIFE, `@grant none`).
- `x-mass-unfollow-userscript.user.js` - byte-identical copy.
- `AGENTS.md` - agent rules. `okf/` - knowledge bundle.

## Documentation

See the [migration documentation](../../docs/migration.md) for source provenance, installation migration, and verification commands.

## License

[MIT](LICENSE) (c) 2026 chirag127
