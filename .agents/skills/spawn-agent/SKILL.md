---
name: spawn-agent
description: Spawns a generic agent thread (T3 Code) in a worktree for research, PR comments, or custom tasks. Use when you need a worker for non-standard tasks.
---

# Spawn Agent

**t3-worktree の [SKILL.md](../t3-worktree/SKILL.md) の `spawn-agent.sh` を使う。** worktree は自分で作らない（spawn が作り、準備 `npm ci` なども実行してから指示を送る）。

```bash
S=.agents/skills/t3-worktree/scripts
"$S/spawn-agent.sh" <branch> --create -- "<指示>"                       # 新しいブランチで調査など
"$S/spawn-agent.sh" <branch> --pr <PR> --role implement -- "<指示>"    # PR のブランチで作業（コメント対応など）
"$S/spawn-agent.sh" <branch> --create --ending report -- "<指示>"      # PR を作らず報告で終える
"$S/spawn-agent.sh" <branch> --create --dry-run -- "<指示>"            # 起動せずに確かめる
```

- 役割を付けるときは `--role implement|review --role-file spec/roles/<役割>.md`
- 完了待ちは `"$S/wait-agents.sh" <thread>` をバックグラウンドで。後片付けは `"$S/remove-worktree.sh" <branch> --delete-branch`
- PR のコメント対応は `/pr-comments`、実装タスクは `/implement`（`spawn-worker.sh`）を使う
