---
name: pr-comments
description: Responds to PR comments and review feedback in the PR's worktree. Use when addressing specific comments on a PR.
---

# PR Comments: #$ARGUMENTS

**手順は worktree-flow の [references/pr-comments.md](../worktree-flow/references/pr-comments.md) に従う。** 指揮役から頼むときは [references/fix-reviews.md](../worktree-flow/references/fix-reviews.md) の表（実装のスレッドに送るか、`spawn-agent.sh --pr <PR> --role implement`）。

## PR Info
!`gh pr view $ARGUMENTS --json title,headRefName,state,reviewDecision --jq '"\(.title)\nBranch: \(.headRefName)\nState: \(.state)\nReview: \(.reviewDecision)"' 2>/dev/null`

## search-hub での決まり

- 返信・コミットメッセージは英語。`git add` はファイル名を指定する
- 終わったら `PR <URL>, head <SHA>, checks <state>` の 1 行で報告して止まる。マージはしない
