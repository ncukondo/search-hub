# Task: Invoke t3-worktree hooks with bash

## Purpose

`gh skill install` drops the executable bit of installed files (they land as 0644). The t3-worktree hooks are registered in `.claude/settings.json` by path, so after a reinstall they would fail with `Permission denied`. agent-skills PR #24 changes the shared skills to always call scripts and hooks as `bash "<path>"`. This task applies the same rule to search-hub's hook registration.

This is also the first trial cycle of the T3-based workflow (ADR-007).

## Related Specs

- [spec/decisions/007-t3-code-agent-orchestration.md](../decisions/007-t3-code-agent-orchestration.md) - ADR-007 (T3 migration)
- `.agents/skills/t3-worktree/SKILL.md` - "hooks の登録例"

## Related Source Files

- `.claude/settings.json`

## Agent (optional)

Agent: lighter, second-opinion: no

## Implementation Steps

- [x] Step 1: In `.claude/settings.json`, change the four t3-worktree hook commands (check-worker-launch, ensure-setup, validate-worktree-path, block-force-push) from `"\"$CLAUDE_PROJECT_DIR/...sh\""` to `"bash \"$CLAUDE_PROJECT_DIR/...sh\""`. Keep timeouts and status messages.
- [x] Step 2: Verify each hook still works when invoked the same way, e.g. `echo '{"tool_input":{"command":"git push --force"}}' | bash .claude/skills/t3-worktree/hooks/block-force-push.sh` exits 2, and a normal command exits 0. Run validate-worktree-path from inside the worktree as well.
- [x] Step 3: Check that `.claude/settings.json` is valid JSON (`jq . .claude/settings.json`).

No TypeScript changes; unit tests are not affected, but the pre-commit checks must pass.

## Notes

- Do not reinstall the skills in this task (agent-skills PR #24 is not merged yet).
