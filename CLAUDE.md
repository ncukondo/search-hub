@AGENTS.md

# Claude Code notes

- Skills live in `.agents/skills/`; `.claude/skills` is a symlink to it (Claude Code does not read `.agents/skills` directly). Install shared skills with `gh skill install ncukondo/agent-skills <name>`; never edit `t3-worktree` or `worktree-flow` here.
- Hooks are registered in `.claude/settings.json` and point to `.claude/skills/t3-worktree/hooks/` (worktree location, force-push block, manual-launch check, worktree setup). They only apply to Claude Code; `.husky/pre-push` also blocks force pushes for every agent.
- herdr fallback (migration period): `scripts/set-role.sh` appends a `<!-- role: <role> -->` marker to the bottom of this file in herdr worktrees. Treat it like `.agent-role`.
