---
name: merge-pr
description: Merges an approved PR and cleans up its thread, worktree, branch and task file (worktree-flow merge-pr.sh). Use when merging approved PRs.
---

# Merge PR #$ARGUMENTS

**手順は worktree-flow の [references/merge.md](../worktree-flow/references/merge.md) に従う。** ユーザーが承認した PR だけを、本体の checkout で 1 件ずつマージする。

```bash
.agents/skills/worktree-flow/scripts/merge-pr.sh $ARGUMENTS            # CI 待ち → squash → 後片付け
.agents/skills/worktree-flow/scripts/merge-pr.sh $ARGUMENTS --dry-run  # 確認だけ
```

## PR Status
!`gh pr view $ARGUMENTS --json headRefName,state,mergeable,reviewDecision --jq '"Branch: \(.headRefName)\nState: \(.state)\nMergeable: \(.mergeable)\nReview: \(.reviewDecision)"' 2>/dev/null`

## CI Status
!`gh pr checks $ARGUMENTS 2>/dev/null`

## マージの後（main で）

1. `spec/tasks/ROADMAP.md` の該当タスクを Done にする
2. `merge-pr.sh` が `git mv` したタスクファイル（`spec/tasks/completed/`）と ROADMAP をまとめて commit し、push する（英語のメッセージ、`git add` はファイル名を指定）

複数の PR は順に実行する（並列にしない）。herdr の worktree（移行期間）は herdr 版 `./scripts/merge-pr.sh` で片付ける。
