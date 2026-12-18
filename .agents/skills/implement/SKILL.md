---
name: implement
description: Analyzes ROADMAP and implements tasks in parallel with T3 Code worker threads (small orchestrator). Use when starting implementation work.
---

# Parallel Implementation

**手順は worktree-flow の [references/implement.md](../worktree-flow/references/implement.md) に従う。** 読んでから始めること。設定は `.agents/worktree-flow.toml`（`max_workers = 4`、`check`、`roadmap`）。

```bash
F=.agents/skills/worktree-flow/scripts
S=$("$F/flow-config.sh" --t3-worktree)        # t3-worktree の scripts/
"$F/spawn-worker.sh" <branch> <task-keyword>     # worker を 1 本起動（THREAD: を控える）
"$S/wait-agents.sh" <thread> --timeout 7200      # バックグラウンドで完了待ち
```

## Planned Tasks
!`grep "Planned\|Pending" spec/tasks/ROADMAP.md`

## Active Worktrees
!`git worktree list`

## search-hub での決まり

- 指揮役（このスレッド）は**小さく**保つ: 依存順・上限の順番待ち・main での後片付け（マージ・ROADMAP・タスクファイル）・まとめた報告だけ。コードを書かない・テストを実行しない・レビューしない・調査しない
- worktree は自分で作らない（`spawn-worker.sh` が t3-worktree 経由で作る）
- モデルは起動元と同じが基本。タスクファイルの `Agent:` 行があればそれに従う（[references/model-policy.md](../worktree-flow/references/model-policy.md)）
- レビューの結果は軽微なものも含めて全件ユーザーに報告し、マージか修正かを尋ねる。マージはユーザーの承認後だけ
- 移行期間の代替: T3 が使えないときは herdr 版 `./scripts/spawn-worker.sh`（`scripts/README.md`）
