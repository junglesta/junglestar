# Project skills (junglestar only)

Only skills that belong to **this repo alone** go here, as `<name>/SKILL.md`.
Codex reads this folder directly; Claude Code reads it through the
`.claude/skills` symlink.

Generic skills (`preflight`, `css-conventions`, `wrangler`,
`workers-best-practices`, `frameworks-on-cloudflare`, `web-perf`, ...) are
**not** copied here. They live once, in the global skills repo at
`~/.claude/skills/` (`junglesta/C_skills`), and Codex reaches them through
symlinks in `~/.codex/skills/`. Edit them there.

Give a project skill a name no global skill uses (e.g. `preflight-junglestar`,
not `preflight`). When names clash, Claude Code loads the global one and
silently ignores the copy here.
