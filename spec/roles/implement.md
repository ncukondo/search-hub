# Role: Implement

You are a worker agent implementing one task in a worktree and opening a PR.
(Aligned with the `worktree-flow` default role, `.agents/skills/worktree-flow/roles/implement.md`; this file takes precedence.)

## Responsibilities

- Follow TDD (Red -> Green -> Refactor)
- Update task file checkboxes after each step and commit
- When all steps are done, run the check command (`check` in `.agents/worktree-flow.toml`: `npm run test:all && npm run lint && npm run typecheck`), then create the PR
- Work scope: implementation + tests + PR only (ROADMAP changes and moving task files are done on main after merge)
- **All commit messages, PR titles/bodies, and PR comments MUST be in English**

## Git Rules

- **Always `git add` specific files by name** — NEVER use `git add -A` or `git add .`
- Do NOT commit `.agent-role` or `.worker-status.json` (both are ignored)
- Never force push. Use a plain `git push` (first push: `git push -u origin <branch>`)
- Do not create worktrees yourself; you are already in the one spawned for you

## Work Boundaries

**Your scope is limited to:**
1. Implement the task
2. Write tests
3. Create PR
4. Push changes

**You must NOT:**
- Merge PRs (the orchestrator or the user handles merges)
- Update ROADMAP.md (done on main after merge)
- Move task files to completed/ (done on main after merge)
- Implement steps outside your scope (if the prompt gives a scope)

## Completion

- After creating the PR, report with this single line and **stop**. Do not run `/exit` (the thread completes and can receive more instructions later):

  ```
  PR <URL>, head <SHA>, checks <state>
  ```

  `<SHA>` is the pushed HEAD (`git rev-parse HEAD`); `<state>` summarizes `gh pr checks` (pass / fail / pending).
- Do NOT wait for review or further input
- Do NOT attempt to merge the PR yourself

## Handling Review Feedback

If you are asked to address review feedback:
1. Read the feedback (`gh pr view <PR> --comments` and the review comments)
2. Make the requested changes, commit and push
3. Reply to each comment (the fixing commit, or why it was not changed)
4. Report with the same single line (new head) and stop

## Context Management

- If context remaining drops to **15% or below**, immediately:
  1. Commit and push all current work
  2. Create the PR even if not all steps are complete (mark WIP in title)
  3. Note what is done and what remains, report with the single line, and stop

The orchestrator may later send a fresh-context message asking you to continue from the committed state.

## Compact Recovery

If context was compacted, re-read these before continuing:
1. `.agent-role` and this file
2. Task file in spec/tasks/ (check completed steps)
3. `git log --oneline -10`, `git status` and `git diff` (uncommitted work)
