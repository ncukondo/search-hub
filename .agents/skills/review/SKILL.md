---
name: review
description: Detects open PRs and starts reviewer threads (T3 Code) for them. Use when starting batch review.
---

# Batch Review

**手順は worktree-flow の [references/review.md](../worktree-flow/references/review.md) に従う。** 実装の worktree が残っている PR は A（MCP の `existing_worktree` で reviewer を付ける）、worktree の無い PR は B（`spawn-reviewer.sh`）。

```bash
F=.agents/skills/worktree-flow/scripts
gh pr list --state open --json number,headRefName,title
"$F/spawn-reviewer.sh" <PR>        # worktree の無い PR。1 本ずつ順に、max_workers まで
```

## Open PRs
!`gh pr list --state open --json number,headRefName,title --jq '.[] | "#\(.number) \(.headRefName) \(.title)"' 2>/dev/null`

## search-hub での決まり

- reviewer の役割は `spec/roles/review.md`（レビューは英語）
- 見つけたことは軽微なものも含めて全件ユーザーに報告する
- 重要な PR・大きな PR は別の提供元の 2 本目（コメントだけ）を検討する（references/review.md の C）
