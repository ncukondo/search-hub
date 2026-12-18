---
name: status
description: Shows current project status including tasks, threads, worktrees and PRs. Use when checking project health.
---

# Project Status

**手順と報告の形は worktree-flow の [references/status.md](../worktree-flow/references/status.md) に従う。** 指揮役を作り直したときの状態の拾い直しにも使う。

## Current State
!`git branch --show-current && git status --short | head -20`

## Worktrees
!`git worktree list`

## Tasks
!`grep -E '^\|' spec/tasks/ROADMAP.md | grep -c 'Done' ; grep -E '^\|' spec/tasks/ROADMAP.md | grep -cE 'Pending|Planned'`

## Open PRs
!`gh pr list --state open --json number,headRefName,title,reviewDecision --jq '.[] | "#\(.number) \(.headRefName) \(.reviewDecision) \(.title)"' 2>/dev/null`

スレッドの状態は `"$(.agents/skills/worktree-flow/scripts/flow-config.sh --t3-worktree)/monitor-agents.sh"`。テストとビルドを見るときは `/test`（指揮役は自分で実行せず worker に頼む）。移行期間は herdr の agent も `./scripts/monitor-agents.sh` で確かめる。
