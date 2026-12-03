---
name: preflight
description: Pre-deploy checklist — format, lint, changelog, version bump, build. Stops before commit.
---

# Preflight

Pre-deploy checklist. Run this before every production push.

## 🛑 Always run preflight — no plain commits

Every commit to this repo goes through preflight, even when the user only
says "commit this", and even for chores, cleanups or docs-only changes.
Never make a plain `chore:`/`fix:` commit that skips it. That leaves
`CHANGELOG.md` and `package.json` out of step with the code.

- "Commit" means: run these steps, stop at step 8 for approval, then commit
  as `X.Y.Z | short description`.
- If an earlier non-preflight commit already exists, run preflight on top of
  it and give it its own changelog entry.

## Steps

1. **Format** — run the project's format command (e.g. `pnpm format`)
2. **Lint** — run the project's lint command (e.g. `pnpm lint`)
3. **Breaking changes** — run `/breaking-changes` if any public API, class, token, file, or HTML pattern changed incompatibly since last tag; writes/updates `UPGRADE.md`
4. **Changelog is the source of truth** — write the new `CHANGELOG.md` entry FIRST:
   - Read the top `## X.Y.Z` heading to know the current version
   - Decide next version: **patch** = fix, **minor** = feature, **major** = breaking
   - Prepend the new entry with the correct version and today's date
   - If breaking changes exist, add `> See [UPGRADE.md](./UPGRADE.md) for migration steps.`
5. **Version bump** — AFTER writing the changelog, sync `package.json` `version` to match the top heading just written
6. **Build** — run the project's build command (e.g. `pnpm build`)
7. **Preview** — manual spot-check by the user
8. **Stop** — report a summary of all changes and propose the commit message. Do NOT commit or push. Wait for human approval.
9. **After approval** — commit, push, tag:
   ```sh
   git add <files>
   git commit -m "X.Y.Z | short description"
   git push
   git tag vX.Y.Z && git push origin vX.Y.Z
   ```
10. **Deploy** — run the project's deploy command (see project `CLAUDE.md` for exact commands)

## Commit message format

```
3.5.7 | short description of what changed
```

Version number, pipe, what changed. One line.

## Include the user's concurrent edits — the working tree is shared

The user often edits the repo in parallel while you work (data, copy, deps, content, config). Those edits MUST ship in this release — never stage only the files *you* touched and leave the user's hanging. This is the #1 source of orphaned work.

Before staging, run `git status` and **account for every modified/untracked file** — decide include-or-exclude for each:

- **Include** all genuine source / content / config / dependency edits, whether you or the user made them. Give the user's edits their own `CHANGELOG.md` bullet — don't bury them.
- **Exclude** only build artifacts / junk: `.astro/`, `dist/`, `node_modules/`, `Icon`, `*.log` — unless the repo commits them by convention.
- If a modified file looks like **unfinished WIP**, or is unexpectedly large/unrelated, **surface it and ask** — don't silently sweep it in, and don't silently drop it.
- Never `git add -A` blindly — stage by reviewing `git status`, file by file.

## Notes

- Changelog is written first — `package.json` version follows from it, never the reverse
- Only deploy packages/services that had changes in this release
- If the project has no `CLAUDE.md`, ask the user for the deploy command before running it
