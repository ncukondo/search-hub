---
name: review-pr
description: Reviews a GitHub PR by checking CI status, running tests, and posting review. Always reports findings to user. Use when reviewing PRs or when the user says "review PR".
---

# PR Review: #$ARGUMENTS

PR #$ARGUMENTS をレビューします。

**重要**: 発見した全ての問題点（minor含む）を必ずユーザーに報告してください。

レビューは PR のブランチの worktree の中で行う。**worktree は自分で作らない。** reviewer として起動されていれば、すでに worktree の中にいる（`.agent-role` が `review` なら `spec/roles/review.md` にも従う）。本体の checkout から頼まれたときは、worktree-flow の [references/review.md](../worktree-flow/references/review.md) のとおり reviewer のスレッドを起動する（`/review`）。レビュー本文は英語で書く。

## PR Context
!`gh pr view $ARGUMENTS --json title,author,body,additions,deletions,changedFiles --jq '"Title: \(.title)\nAuthor: \(.author.login)\nChanges: +\(.additions)/-\(.deletions) in \(.changedFiles) files\n\nDescription:\n\(.body)"' 2>/dev/null`

## CI Status
!`gh pr checks $ARGUMENTS 2>/dev/null || echo "(CI checks not available yet)"`

## 手順

### 1. CI完了待機

CIが未完了の場合は完了まで待機（最大5分）：
```bash
max_attempts=10
attempt=0
while [ $attempt -lt $max_attempts ]; do
  pending=$(gh pr checks $ARGUMENTS --json bucket --jq 'any(.bucket == "pending")' 2>/dev/null || echo "unknown")
  if [ "$pending" = "false" ]; then
    echo "CI completed."
    break
  fi
  attempt=$((attempt + 1))
  echo "Waiting for CI... ($attempt/$max_attempts)"
  sleep 30
done
if [ $attempt -ge $max_attempts ]; then
  echo "CI still pending after 5 minutes. Proceeding with review."
fi
```

### 2. 変更内容の確認
```bash
gh pr diff $ARGUMENTS
```

### 3. レビュー観点

以下の全ての観点でチェックし、**問題があればminorでも記録**すること：

#### 必須チェック（問題あれば changes_requested）
- [ ] タスクファイルの要件を満たしているか
- [ ] テストが十分に書かれているか
- [ ] 型チェック・lintが通るか
- [ ] 既存の機能に影響がないか
- [ ] セキュリティ上の問題がないか

#### 推奨チェック（問題あれば報告、approve可）
- [ ] コードスタイルがプロジェクトの規約に沿っているか
- [ ] 変数名・関数名が適切か
- [ ] コメント・ドキュメントが必要な箇所にあるか
- [ ] 不要なコード（console.log等）が残っていないか
- [ ] パフォーマンス上の懸念がないか

### 4. テスト実行
```bash
npm run test:all
npm run lint
npm run typecheck
```

### 5. レビュー結果の作成

**必ず以下の形式でレビュー本文を作成**：

```markdown
## Summary
[変更内容の要約]

## Findings

### Critical/Major (if any)
- [修正必須の問題]

### Minor/Suggestions (if any)
- [軽微な問題や提案]

## Verdict
[APPROVE / CHANGES REQUESTED / COMMENT]
```

### 6. GitHubに投稿

#### 承認する場合（minorな指摘があっても可）
```bash
gh pr review $ARGUMENTS --approve --body "レビュー本文"
```

#### 修正を要求する場合（critical/majorな問題がある場合）
```bash
gh pr review $ARGUMENTS --request-changes --body "レビュー本文"
```

#### 自分のPRの場合
```bash
gh pr review $ARGUMENTS --comment --body "レビュー本文"
```

### 7. ユーザーへの報告

**必ず以下を報告**：

1. **レビュー結果**: APPROVE / CHANGES REQUESTED / COMMENT
2. **発見した問題（全て）**:
   - Critical/Major: [リスト]
   - Minor/Suggestions: [リスト]
3. **推奨アクション**:
   - approveの場合: マージ可能
   - changes_requestedの場合: 修正待ち
   - commentの場合: 確認待ち

**Minor な問題も省略せず報告すること。** ユーザーが最終判断を行うために、全ての情報が必要です。

報告したら止まる（`/exit` しない。コードは直さない。マージしない）。
