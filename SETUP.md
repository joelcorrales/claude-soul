# Setting up a computer

Paste this into Claude Code on the new computer:

> Clone https://github.com/joelcorrales/claude-soul into ~/claude-soul (or pull it if it's already there), then follow ~/claude-soul/SETUP.md.

Claude does the rest. The steps below are written for Claude; a person can follow them by hand just as well.

---

## Steps (for Claude)

Run every step even if it looks done already: each one is safe to repeat. Don't use `sudo` without asking. At the end, report every step as done, skipped (with why) or failed (with the error).

### 1. Link the soul
- If `~/.claude/CLAUDE.md` exists and is not already a link to `~/claude-soul/CLAUDE.md`, move it to `~/.claude/CLAUDE.md.bak-<YYYY-MM-DD>`. Tell the user if it held anything the soul doesn't cover.
- Then run `mkdir -p ~/.claude && ln -sfn ~/claude-soul/CLAUDE.md ~/.claude/CLAUDE.md`.

### 2. Create the folders
`mkdir -p ~/claude-vault ~/.claude/skills`

### 3. Settings
Merge these into `~/.claude/settings.json`. Create the file if it is missing. Back it up first to `settings.json.bak-<YYYY-MM-DD>`. Keep every other key exactly as it is, and use `jq` or careful editing rather than overwriting the file.
- `permissions.additionalDirectories`: add the absolute path of `~/claude-vault` (e.g. `/home/<user>/claude-vault`) if it isn't there. Leave the other entries alone.
- `cleanupPeriodDays`: if it is missing or below 90, set it to `90`. Session transcripts are the raw record the soul searches, and the default deletes them after 30 days.

### 4. Browser "eyes"
- Check that Node.js 20 or newer is installed (`node --version`). If it isn't, skip this step and tell the user.
- Run `npm install -g @playwright/cli@0.1.25`. The version is pinned; only bump it on purpose.
- Smoke test: `playwright-cli open https://example.com`, then `playwright-cli snapshot`, then `playwright-cli close`. If it asks for a browser download, follow its message.
- Don't run `playwright-cli install --skills`. The soul reads `playwright-cli --help` instead, and that command writes skill files into the current folder.

### 5. Optional: sync notes and skills between computers
Ask the user whether `~/claude-vault` and `~/.claude/skills` should be synced through private git repos. Only if they say yes and give the repo URLs: clone each into place, or `git init` and add the remote if the folder already has content.
- Notes can contain company or client details. These repos must be private, and never part of `claude-soul`, which is public.

### 6. Finish
Tell the user to restart Claude Code so the new CLAUDE.md and settings load. Report the result of each step.

---

## Updating later
`git -C ~/claude-soul pull`. The link from step 1 means there is nothing to copy.
To improve the rules, edit `~/claude-soul/CLAUDE.md`, commit with the reason and push. The other computers get the change on their next pull.
