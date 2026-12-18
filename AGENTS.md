# Agent Instructions

Shared instructions for every coding agent (Claude Code, Codex, ...). Claude Code reads this file through `CLAUDE.md`.

## Project Overview

search-hub: CLI tool for systematic literature searching across multiple academic databases.

## Work Guidelines

1. **Starting Point**: Always begin work from `spec/README.md` to understand current tasks and priorities.

2. **Commit Frequently**: Make commits at small, logical units of work. Do not accumulate large changes.

3. **Context Management**: If compact (context summarization) appears likely before completing the current task, report this to the user and pause work to avoid losing important context.

## Agent Role

If a `.agent-role` file exists at the repository root (gitignored, written when a worker is spawned), it names your role. Read `spec/roles/<role>.md` and follow its instructions. Re-read both after a compact.

Available roles:
- `implement` — TDD implementation worker (`spec/roles/implement.md`)
- `review` — PR reviewer (`spec/roles/review.md`)

## Agent Orchestration (T3 Code)

Worker and reviewer agents run as top-level T3 Code threads, one git worktree per branch (under `~/.t3/worktrees/search-hub/`). Use the shared skills in `.agents/skills/` (installed from `ncukondo/agent-skills`; do not edit them here):

- **`t3-worktree`** (lower layer): spawn a thread in a new worktree (the spawn script runs the worktree setup before sending the prompt), monitor, wait, send, stop, and remove worktrees. Settings: `.agents/t3-worktree.toml`.
- **`worktree-flow`** (upper layer): task → PR → review → merge. Its `references/` describe each operation (`/implement`, `/review`, `/fix-reviews`, `/merge-pr`, `/status`, `/pr-comments`); the repository skills of the same names point there. Settings: `.agents/worktree-flow.toml`.

Rules:
- Agents never create worktrees themselves (`git worktree add`); the spawn scripts do. The worktree folder name contains a random suffix, so get the branch from `git branch --show-current` and paths from `git worktree list --porcelain`.
- Keep the orchestrator small: it only handles dependency order, the `max_workers` limit, main-branch cleanup (merge, ROADMAP, task files) one PR at a time, and a combined report. It does not write code, run tests, or review. Merge only after the user approves.
- Wait for events (`wait-agents.sh` in the background, or the T3 MCP waits); never write polling loops.
- Model choice: same as the caller by default; see `worktree-flow`'s `references/model-policy.md`. Do not write model names into skills or task files.
- Codex (and other non-Claude providers) is limited to read-only work for now (review comments, second opinions): Claude Code hooks do not apply to it. Tell it not to commit, push, approve or request changes.

Migration period (ADR-007): the herdr-based scripts in `scripts/` (`spawn-worker.sh`, `send-to-agent.sh`, ...) remain as a fallback and will be removed once the T3 flow is proven in both search-hub and reference-manager. See `scripts/README.md`.
