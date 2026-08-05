# Add an Awesome CyberDrain entry

Paste this prompt into ChatGPT or Claude with your link.

## Input

- URL:
- Name (optional):
- Section (optional):
- Short description hint (optional):

## Instructions

Follow `AGENTS.md` in this repo. Do only:

1. **Required details** — Propose one markdown line: `- [Name](url) - Description.` Place it at the bottom of an existing `readme.md` section. Description starts uppercase, ends with `.`, objective, and must not start by repeating the item name.
2. **Duplicates** — Confirm the URL is not already in `readme.md` (including header badges).
3. **Lint** — After editing, run `npx --yes awesome-lint` (or note that the human should) and fix issues.

If anything is missing, duplicated, or lint fails, stop and say so. A human reviews and opens the PR.
