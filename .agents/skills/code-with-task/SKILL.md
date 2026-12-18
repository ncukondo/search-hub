---
name: code-with-task
description: Implements a task from spec/tasks in a git worktree following TDD. Use when working on a specific task by keyword.
---

# Task Implementation: $ARGUMENTS

CLAUDE.md, spec/README.mdを起点として必要事項を確認後、spec/tasks内の `[prefix]-*$ARGUMENTS*.md` に一致するタスクファイルの実装に取り組みます（ファイルは該当のブランチ内, worktree内にしか無いことがあります）。

## Prerequisites

まず以下を確認:
- CLAUDE.md
- spec/README.md

## Worktree

作業は git worktree の中で行うが、**worktree は自分で作らない**（`git worktree add` しない）。

- worker として起動されたとき: t3-worktree の `spawn-agent.sh`（`/implement` の `spawn-worker.sh`）が worktree を作り、準備（`npm ci` と serena の有効化）も済ませてある。`.agent-role` があれば `spec/roles/<役割>.md` に従う
- 本体の checkout（main）にいるとき: 実装を始めずに、`.agents/skills/worktree-flow/scripts/spawn-worker.sh <branch> $ARGUMENTS` で worker を起動する（[worktree-flow の references/implement.md](../worktree-flow/references/implement.md)）
- ブランチ名は `git branch --show-current` で取る（worktree のフォルダ名には乱数が付くので、そこから作らない）

## Implementation Flow

### TDD Cycle
1. **Red**: 失敗するテストを書く
2. **Green**: テストを通す最小限の実装
3. **Refactor**: リファクタリング
4. 各ステップ完了後にcommit

### Progress Tracking
- ステップ完了毎にcommit
- 次の作業前にcontext残量を確認
- compact が必要になりそうなら作業を中断して報告

## Completion Checks

```bash
npm run test:all
npm run lint
npm run typecheck
```

## PR Creation

全テスト通過後（タイトル・本文は英語）:
```bash
git push -u origin "$(git branch --show-current)"
gh pr create --title "feat: ..." --body "..."
```

PR を作ったら `PR <URL>, head <SHA>, checks <state>` の 1 行で報告して止まる（`/exit` しない。マージしない）。

## Work Boundaries

並列作業時のconflict回避のため:

- **worktree内での作業**: 実装 → テスト → PR作成まで
- **マージ後にmainブランチで**: ROADMAP.md更新とタスクファイル移動
