---
name: fix-reviews
description: Detects PRs with changes requested and has worker threads fix them. Use when addressing review feedback.
---

# Fix Review Requests

**手順は worktree-flow の [references/fix-reviews.md](../worktree-flow/references/fix-reviews.md) に従う。** 実装のスレッドが残っていれば `send-to-agent.sh` で送り、worktree が無ければ `spawn-agent.sh --pr <PR> --role implement` で起動する。

## PRs with changes requested
!`gh pr list --state open --json number,headRefName,title,reviewDecision --jq '.[] | select(.reviewDecision == "CHANGES_REQUESTED") | "#\(.number) \(.headRefName) \(.title)"' 2>/dev/null`

## search-hub での決まり

- worker の役割は `spec/roles/implement.md`（返信とコミットは英語）
- 直したらユーザーに報告し、もう一度レビューするかマージするかを尋ねる
