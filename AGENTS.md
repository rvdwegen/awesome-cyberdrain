# AGENTS.md

Instructions for AI agents editing this Awesome CyberDrain list.

## Workflow

1. Required details
2. Duplicates
3. Lint

If any step fails, stop and tell the human. Do not invent missing facts. A human reviews and submits the PR.

## Required details

- Edit `readme.md`.
- Use an existing `##` section; add the new item at the **bottom** of that section.
- Format: `- [Name](url) - Description.`
- Description starts with an uppercase letter, ends with `.`, and stays objective (no marketing).
- Do not start the description by repeating the item name.
- If you add or rename a section, update **Contents** (GitHub slug anchors).

## Duplicates

- Before adding, search `readme.md` for the URL and an obvious name/host match.
- **No duplicate URLs anywhere** in `readme.md` (header badges count — e.g. do not re-add the Discord invite).

## Lint

- After editing, run: `npx --yes awesome-lint`
- Fix all reported issues before finishing.
