# ADR-007: worktree 並行開発を herdr/tmux から T3 Code のスレッドへ移行する（案）

## Status

Proposed（2026-12-18 作成。調査と移行案のみ。実装は近藤先生の承認後）

対象: search-hub と reference-manager の両方（同じ設計にする）。reference-manager は読んだだけで、編集していない。

## Context

### 現状の仕組み（search-hub, 0.25.0 / 086bf1f 時点）

担当ごとに worktree を作り、別の Claude agent を herdr の pane で起動して、実装 → PR → レビュー → マージを回している。
メインの agent（`/implement`）は指揮だけを行い、`orchestrate.sh` が状態をポーリングしてメインの pane に通知する。

調査時点で herdr の worktree（`~/.herdr/worktrees/search-hub/`）は空、`git worktree list` は main だけ。
**動いている worker は無いので、移行で中断される作業は無い。**

#### herdr / tmux に依存している箇所（機能別）

| 機能 | 現在の実装 | herdr/tmux 依存の中身 |
|---|---|---|
| worktree の作成 | `spawn-worker.sh` / `spawn-reviewer.sh` / `spawn-agent.sh` が `git worktree add ~/.herdr/worktrees/<repo>/<branch の / を - に>` + `npm install` | 置き場所が herdr の規約（`herdr-lib.sh` の `WORKTREE_BASE`） |
| agent の起動 | `launch-agent.sh`: `.claude/settings.local.json`（serena 有効化）を書く → `herdr worktree open` → `herdr pane split` → `herdr agent start --kind claude -- --permission-mode auto "<prompt>"`、env `CLAUDE_WORKER_ID` | 全面的に herdr |
| 役割の付与 | `set-role.sh` が worktree の **CLAUDE.md（追跡ファイル）末尾**に `<!-- role: implement/review -->` を追記。`spawn-worker.sh` は Worker Scope も CLAUDE.md に挿入 | herdr 非依存。ただし追跡ファイルを汚す |
| 指示の送信 | `send-to-agent.sh`: `herdr pane run` + Enter が飲まれたときの再送（最大 3 回） | 全面的に herdr。TUI 入力の競合対策が必要だった |
| 状態の監視 | `check-agent-state.sh` / `monitor-agents.sh`: `herdr agent get/list` の idle/working/blocked/done | 全面的に herdr。起動時ダイアログが idle に見える問題あり |
| 完了の検知 | `orchestrate.sh`（537 行）: 15 秒ごとに全 worktree を走査、idle になったら `check-task-completion.sh`（gh で PR/CI/レビュー）で判定 → `/tmp/claude-orchestrator/events/*.md` を書き、`herdr pane run` でメイン pane に 1 行通知 | 状態取得と通知が herdr。判定ロジック（gh）は非依存 |
| 停止 | `kill-agent.sh`: `herdr pane close`、または Escape + `/exit` | 全面的に herdr |
| 後片付け | `merge-pr.sh`: CI 待ち → `gh pr merge --squash` → main を pull → worktree 内の agent を kill → `herdr worktree remove` → `git worktree remove` → ブランチ削除 → タスクファイルを `completed/` へ | agent の kill と workspace の削除が herdr |
| 手動起動の防止 | SessionStart hook `check-worker-launch.sh`: `~/.herdr/worktrees/*` か `*--worktrees*` で `CLAUDE_WORKER_ID` が無ければ止める | パスと env が herdr 規約 |
| worktree の置き場所の強制 | PreToolUse hook `validate-worktree-path.sh`: `git worktree add` の先を `~/.herdr/worktrees/<repo>/` に限定 | パスが herdr 規約 |
| 権限 | `.claude/settings.json`: `Bash(herdr …)` の allow 8 件、`Read(~/.herdr/worktrees/search-hub/**)` | herdr |
| 説明 | `CLAUDE.md` の「Agent Orchestration (herdr)」節、`scripts/README.md`、skills（implement, orchestrate, review, fix-reviews, merge-pr, spawn-agent, code-with-task, status, pr-comments）の手順とコマンド例 | 文書 |
| devcontainer | `.devcontainer/Dockerfile` が tmux を入れて `.tmux.conf` を COPY、`devcontainer.json` の postStartCommand で tmux セッション `main` を作る | tmux。**search-hub には `.devcontainer/.tmux.conf` が無く、COPY が失敗するはず**（reference-manager にはある） |
| 古い記述 | `spec/README.md` の手順 5 が `git worktree add /workspaces/search-hub--<branch>`（devcontainer 時代のパス） | — |

herdr/tmux に依存しないもの（そのまま残す）: `check-task-completion.sh`（gh）、`block-force-push.sh`、`build-binary.sh`、`statusline.sh`、`spec/roles/*.md` の中身（終わり方の記述を除く）、skills のうち create-task / review-task / test / review-pr / pr-comments の本体。

#### reference-manager との差（同じ設計にするときに揃えるもの）

- スクリプト 16 本のうち 11 本は同一。差は `launch-agent.sh`（reference-manager は herdr 0.9 以前の `agent start --cwd --workspace`。search-hub の d7e5d9d の修正が入っていない）、`send-to-agent.sh`（Enter 再送が無い）、`merge-pr.sh`（`--autostash` とタスクファイルの曖昧一致が無い）、`spawn-worker.sh`（二重起動チェックが無い）、`build-binary.sh`。
- reference-manager だけにあるもの: hook `validate-vitest.sh`、skills `code-with-task-local`（`.worker-status.json` による IPC）、`review-pr-local`、`cleanup-roadmap`、`readme-update`、`update-spec`。入口が `spec/_index.md`（search-hub は `spec/README.md`）。
- **すでに 2 つのリポジトリで内容が少しずつずれている。** 移行のときに、共通部分を 1 か所から配る形にすると、このずれを止められる（後述「要確認 3」）。

### T3 Code で使える仕組み（t3 v0.1.16 で確認）

**CLI（`t3 thread`）**
- `t3 thread start <project> <message> --worktree <base> --branch <name> [--title] [--provider --model --option k=v] [--wait] [--json] [--output-schema]`: T3 が worktree を作ってスレッドを起動し、id を出す。
- `t3 thread send <thread> <message> [--wait]`: 動いているスレッドには次のターンとして入る（中断しない）。質問待ちのスレッドにはその答えとして入る。
- `t3 thread show <thread> [--messages N] [--json]`、`t3 thread list --project <path>`、`t3 thread configure`。
- CLI に無いもの: 中断、アーカイブ/削除、全プロジェクトの一覧、既存 worktree へのスレッドの割り当て、プロジェクトの setup script の設定。

**MCP ツール（T3 のスレッドの中の agent が使える。この画面で確認）**
- `t3_thread_launch`: トップレベルのスレッドを作る。`workspaceStrategy` で `worktree`（`baseRef`・`branch`・`startFromOrigin`）／`existing_worktree`（`worktreePath`）／`root` を選べる。`notifyOnCompletion: true` で最初の run の終わりに呼び出し元を起こす。`runtimeMode`・`modelSelection`・`title` も指定できる。
- `t3_thread_send`（`mode: auto|queue|steer|restart`、**`freshContext: true` で /clear 相当**、`outputSchema`）、`t3_thread_wait`（最大 45 秒、`untilDelegatedWorkSettled`）、`t3_thread_read`、`t3_thread_list`（状態・`waitingForInput` で絞れる）、`t3_thread_interrupt`（`stop`）、`t3_thread_organize`（archive/settle）、`t3_thread_update`（改名）。
- `delegate_task`（`isolation: "worktree"`）: 親のコミットから作った checkout で子 agent を動かす。ブランチ名は指定できず、結果は親に返る。サブエージェント扱いでサイドバーには出ない。
- `t3_worktree_status` / `t3_worktree_list` / `t3_worktree_handoff`（このスレッド自身を worktree に移す）。
- `watch_pull_request`: CI の失敗・成功、コメント・レビュー、コンフリクト、マージ/クローズでスレッドを起こす。`pull_request_merge` / `pull_request_review` / `ci_logs` もある。
- `t3_project_update` の `scripts[]` に **`runOnWorktreeCreate: true`** のスクリプトを登録でき、worktree の作成時に実行される（`npm install` と `settings.local.json` の書き込みの置き場所）。
- スレッドが削除されても worktree は残る（`t3_worktree_handoff` の説明）。後片付けは自分で行う必要がある。
- T3 のスレッドの中では環境変数 `T3CODE_THREAD_ID` が入る（`CLAUDE_WORKER_ID` の代わりになる）。

**agent-manager の `bin/t3ctl`**（`~/src/github.com/ncukondo/agent-manager`）
- `status [--all] [--json]`（全プロジェクト。非公開のローカル API を使う）、`read`、`send`、`interrupt`（CLI に無いのを WebSocket RPC で補う）、`wait [--timeout 秒]`（時間切れは終了コード 2）、`spawn <cwd> --label --task [--model --effort]`、`trust`。
- タイトルは `<label>_<hostname>` で、ListAgents / SendMessage の宛先になる。
- spawn は `~/.claude.json` で信頼済みのフォルダかを確かめ、信頼されていなければ止まる。**`--worktree` にはまだ対応していない。**

**この画面で確かめた事実**
- このリポジトリの T3 プロジェクトは `62070c0f-…`、タイトルは `search-hub-t3-migration`（このスレッドを起動したときに登録されたもの）。setup script は未登録、`defaultModelSelection` は未設定。
- `~/.t3/worktrees/` はあるが空。T3 で worktree を作った実績はまだ無い（状態 DB のスレッド 42 件すべて `worktreePath: null`）。
- `~/.claude.json` で信頼済みなのは `~/src/github.com/ncukondo/search-hub` と `…/reference-manager` そのもの。`~/.herdr/worktrees/…` と `~/.t3/…` は**登録も信頼も無い**。それでも herdr の worker では CLAUDE.md が読まれていたので、Claude Code は git worktree を本体のリポジトリと同じプロジェクトとして扱っているとみられる。T3（Agent SDK）経由で同じになるかは**未検証**。

## Decision（案）

### 基本方針

1. **起動・指示・監視・停止は T3 のスレッドに置き換える。** worker と reviewer は「サイドバーに出るトップレベルのスレッド」とする。先生が画面から直接見て話しかけられ、指揮役のスレッドが終わっても残るため。
2. **入口はこれまでどおり `scripts/` のラッパーにする。** 中身を `t3 thread start --worktree` / `t3ctl` に差し替える。理由:
   - 指揮役が T3 の中（MCP あり）でも外（herdr の claude、タイマー）でも同じ手順で動く。
   - skill に「MCP の `t3_thread_launch` を呼べ」と書くと、agent が `delegate_task` を選ぶなど揺れやすい。スクリプトなら決定的で、テストもしやすい。
   - 2 つのリポジトリで同じ設計を保ちやすい。
3. **通知はポーリングをやめ、T3 の待ち合わせに寄せる。** `orchestrate.sh` とイベントファイルは廃止する。
4. **役割は、追跡されている CLAUDE.md ではなく `CLAUDE.local.md`（gitignore）に書く。** 最初の指示で agent 自身に書かせる。CLAUDE.local.md は Claude Code が自動で読み込むので、compact の後も役割が消えない。最初のメッセージで伝えるだけだと、compact で失われるおそれがある。
5. **herdr は移行期間だけ残し、恒久的な二重実装にはしない**（要確認 1）。

### 機能ごとの置き換え

| 機能 | 移行後 | 残す/捨てる |
|---|---|---|
| worktree の作成 | `t3 thread start . "<prompt>" --worktree origin/main --branch <branch> --title <title> --json`（t3ctl 対応後は `t3ctl spawn --worktree`）。置き場所は T3 の既定（`~/.t3/worktrees/…` の見込み。試行で確定） | `WORKTREE_BASE` の計算は捨て、パスは `git worktree list --porcelain` でブランチから引く |
| npm install / serena の有効化 | T3 プロジェクトの setup script（`runOnWorktreeCreate: true`）: `npm ci && mkdir -p .claude && printf '{"enableAllProjectMcpServers":true,"enabledMcpjsonServers":["serena"]}' > .claude/settings.local.json` | `launch-agent.sh` の該当部分は捨てる |
| agent の起動 | 上と同じ 1 コマンド。権限は T3 の `auto`。モデルは t3ctl の継承規則に従う | `launch-agent.sh` は捨てる（`spawn-*.sh` に吸収） |
| 役割の付与 | 最初の指示の冒頭に「`CLAUDE.local.md` に `<!-- role: implement -->` を書いてから `spec/roles/implement.md` に従え」。Worker Scope も同じ場所に書く。`.gitignore` に `CLAUDE.local.md` を追加。CLAUDE.md の「Agent Role」節は、CLAUDE.local.md を見るように書き換える | `set-role.sh` は捨てる |
| reviewer の起動 | 実装の worktree をそのまま使う（今と同じ）: MCP なら `t3_thread_launch` の `existing_worktree`。CLI に無いため、t3ctl への要望 R2 が入るまでは、**同じスレッドに `freshContext` で review を送る**か、MCP で起動する。worktree の無い PR（`/review` で一括）は `--worktree origin/<branch>` で別ブランチ名の checkout を作る（試行で確かめる） | `spawn-reviewer.sh` は残して中身を差し替え |
| 指示の送信 | `t3ctl send <thread> "<text>"`（中では `t3 thread send`）。動いていれば次のターンに入るので、Enter の再送も状態確認も不要 | `send-to-agent.sh` は t3ctl を呼ぶ薄いラッパーとして残す（名前互換のため） |
| 状態の監視 | `t3ctl status --json` をこのプロジェクト・タイトル接頭辞で絞る。`waiting`（承認・質問待ち）が今の `permission` に当たる | `monitor-agents.sh` / `check-agent-state.sh` は残して中身を差し替え |
| 完了の検知 | (a) 指揮役が T3 の中: worker 1 つごとに `t3ctl wait <thread> --timeout 7200` をバックグラウンドで走らせ、終わったら起こされる（あるいは MCP の `t3_thread_wait` / `notifyOnCompletion`）。CI とレビューは `watch_pull_request`。(b) 外から: `t3ctl wait`。run の終わりがはっきりわかるので、「起動ダイアログが idle に見える」問題は無くなる。完了の判定（PR・CI・レビュー）は今の `check-task-completion.sh` をそのまま使う | `orchestrate.sh`・イベントファイル・`/orchestrate` skill は捨てる |
| 終わり方 | roles の「`/exit` で終了」は「最後に結果を要約して止まる（`/exit` しない）」に変える。スレッドは completed になり、後から指示を足せる | roles を少し直す |
| 文脈の枯渇 | kill → 再起動 の代わりに `t3_thread_send(freshContext: true)` で「commit 済みの状態から再開」を送る | 手順を簡単にする |
| 停止 | `t3ctl interrupt <thread>` → アーカイブ（CLI に無い。要望 R3。それまでは MCP の `t3_thread_organize archive` か画面で） | `kill-agent.sh` は残して中身を差し替え |
| 後片付け | `merge-pr.sh`: herdr の部分を「ブランチのスレッドを interrupt・archive → `git worktree remove <git worktree list で引いたパス>`」に置き換える。それ以外（CI 待ち・squash・ブランチ削除・タスクファイルの移動）はそのまま | 残して一部を差し替え |
| 手動起動の防止 hook | 判定を「T3 の worktree の下で、`T3CODE_THREAD_ID` も `CLAUDE_WORKER_ID` も無ければ止める」に変える。T3 経由なら必ず通る | 残して差し替え（不要なら削除も可） |
| worktree の置き場所 hook | 許可する親を T3 の worktree の置き場所に変える（移行期間は herdr と両方を許可） | 残して差し替え |
| settings.json | `Bash(herdr …)` を消し、`Bash(t3 thread:*)`・t3ctl・`Read(<T3 の worktree の置き場所>/**)` を足す | 差し替え |
| 上限 4 worker | `t3ctl status` で、このプロジェクトの running/waiting のスレッドを数える | 規則は残す |
| devcontainer の tmux | herdr の仕組みとは無関係（VS Code のコンテナ用）。search-hub は `.tmux.conf` が無く壊れている | 要確認 4 |
| `spec/README.md` の古いパス | 新しい手順（spawn-worker.sh）を指すように直す | 直す |

### スレッドの名前（タイトル）

`<repo>-<role>-<branch の / を - に>`（例: `search-hub-impl-feat-provider-omits`、`search-hub-review-156`）。t3ctl 経由では `_<hostname>` が付き、ListAgents / SendMessage の宛先にもなる。ブランチとスレッドの対応は、タイトルか、スレッドの `branch`/`worktreePath` で引く（要望 R4）。

### 小さく試す順番（どれも実行には承認が要る）

0. **準備（T3 の設定の変更）**: このプロジェクトに setup script を登録する。プロジェクトのタイトルを `search-hub` に直すかも決める（要確認 5）。
   戻し方: `t3_project_update` で `scripts: []` に戻す。
1. **捨てスレッドで worktree を 1 つ作る**:
   `t3 thread start . "<確認用の指示>" --worktree origin/main --branch chore/t3-trial --title search-hub-t3-trial --json`
   確かめること: worktree のパス、setup script が動いたか、**CLAUDE.md と .claude/skills が読み込まれているか**（role の節を引用させ、skill の一覧を出させる）、hooks（validate-worktree-path / check-worker-launch / block-force-push）が動くか、`gh` が使えるか、auto で承認待ちにならないか、`T3CODE_THREAD_ID` が入っているか。
   後片付け: スレッドを archive → `git worktree remove <パス>` → `git branch -D chore/t3-trial`（push はしない）。
2. **既存の worktree への 2 本目のスレッド（reviewer）と、既存のリモートブランチの checkout** を試す（`existing_worktree`、`--worktree origin/<branch>`）。`freshContext` での役割の切り替えも試す。後片付けは 1 と同じ。
3. **小さな本物のタスクを 1 件**、この画面から手で回す: worker → PR → reviewer → `merge-pr.sh`（herdr 部分は手作業で代替）。
4. **search-hub のスクリプト・skills・hooks・settings・CLAUDE.md を差し替える PR**を作り、`/implement` を 1 周回す。herdr の版は `AGENT_BACKEND=herdr` で一時的に選べるようにしておく（要確認 1）。
5. **reference-manager に同じ変更を移す**（このときに、前述のずれも揃える）。
6. 2 つのリポジトリで問題が無ければ、herdr の分岐・`herdr-lib.sh`・`orchestrate.sh`・`set-role.sh`・`launch-agent.sh` を削除する。

### agent-manager（t3ctl）への要望

- **R1** `spawn --worktree <base> --branch <name>`: `t3 thread start --worktree/--branch` を渡す。出力に `WORKTREE: <パス>` と `BRANCH:` を足す。
- **R2** `spawn --existing-worktree <path>`: 既存の worktree に 2 本目のスレッドを起動する（reviewer 用。CLI に無いので、ローカル API の `existing_worktree`）。
- **R3** `archive <target>`（と、要るなら `unarchive`）: CLI に無いのを補う。可能なら `--remove-worktree` で、スレッドの worktree を `git worktree remove` まで行う。
- **R4** `status --project <path>` と、`--json` に `branch`・`worktreePath`・`waitingForInput` を入れる。ブランチからスレッドを引けるようにする。
- **R5** worktree の信頼の判定: `trust` が worktree のパスを `git rev-parse --git-common-dir` で本体のリポジトリに読み替えて判定する（今のままだと `~/.t3/worktrees/…` は「信頼されていない」で止まる見込み）。合わせて、T3 の worktree で CLAUDE.md と skills が読まれることを、t3ctl の検証記録に足す。
- **R6** `send --fresh`（`freshContext`）: 文脈を消して続きをやらせる（kill + 再起動の代わり）。
- **R7** `wait` の終了理由を終了コードで分ける（completed / failed・interrupted / waiting（承認・質問待ち）/ 時間切れ）。指揮役のバックグラウンド待ちで使う。
- **R8** 同じパスに T3 プロジェクトが複数あるときの選び方を決める（今のプロジェクトは `search-hub-t3-migration` という名前）。

### リスク

- **worktree で CLAUDE.md と skills が読まれないおそれ**（最重要）。T3 の worktree は信頼済みのフォルダの外にできる。読まれないと役割も hooks も効かないまま、auto モードで動く。→ 手順 1 で最初に確かめる。だめなら、T3 の worktree の置き場所を信頼済みのフォルダの下にできるか、`~/.claude.json` の扱いを先生と相談する。
- **t3ctl の status/interrupt は非公開のローカル API に頼っている**。`t3 update` で壊れうる。→ 監視は公開 CLI（`t3 thread show/list`）と MCP を主にし、t3ctl の検証（`bash test/t3ctl.sh`）を更新のたびに行う。
- **T3 のサーバーが止まると全 agent が止まる**（herdr も同じだが、T3 は systemd のサービス）。
- **worktree が残る**。スレッドを消しても worktree は残る。→ `merge-pr.sh` で必ず消す。`/status` に「スレッドの無い worktree」の一覧を足す。
- **同じ worktree で 2 本のスレッドが同時に動く**と衝突する（reviewer と fixer など）。→ 今と同じく「1 worktree につき動いているスレッドは 1 本」をスクリプトで確かめる。
- **通知は best effort**（`notifyOnCompletion` など）。→ `t3ctl wait` と `watch_pull_request` を併用し、`/status` で取りこぼしを拾える形にする。
- **CLI と MCP の 2 つの道**ができる。→ 手順書はスクリプトを正とし、MCP は CLI に無い操作（existing_worktree、archive）の補いだけに使う。要望が入ったら MCP の手順は消す。
- 役割を CLAUDE.local.md に書かせる方式は、agent が書き忘れるおそれがある。→ spawn のスクリプトが数十秒後に `CLAUDE.local.md` の有無を確かめて警告する。

## Consequences

### Positive

- TUI 入力の競合（Enter が飲まれる、ダイアログが idle に見える）が無くなり、`send-to-agent.sh` の再送や `orchestrate.sh` のポーリングが要らなくなる。
- worker のやり取りを T3 の画面で先生が直接見て、話しかけられる。
- 追跡されている CLAUDE.md を役割の書き換えで汚さなくなる。
- 2 つのリポジトリの共通部分を作り直す機会になり、ずれを止められる。

### Negative

- agent-manager（t3ctl）の改修が前提になる部分がある（R1〜R5）。
- T3 の非公開 API と、T3 の版の更新に追従する手間が増える。
- 移行期間は herdr と T3 の 2 系統を説明する必要がある。

### Neutral

- PR・CI・レビュー・マージの判定（gh）とタスクファイルの扱いは変わらない。

## 要確認（先生の判断が要る点）

1. herdr を代替としてどこまで残すか: (a) 移行期間だけ `AGENT_BACKEND=herdr` で選べるようにして、両リポジトリで動いたら削除（推奨）／(b) agent-manager と同じく恒久的な代替として残す。
2. 指揮役（`/implement`）を、これからも「メインのスレッドは指揮だけ」とするか。T3 なら、先生が各スレッドを直接見られるので、指揮役を置かず `/implement` を「起動と後片付けのコマンド集」に軽くする選択肢もある。
3. 共通のスクリプトと skills を、`ncukondo/agent-skills` の 1 つの skill（例: `worktree-dev`）にまとめ、`gh skill install` で両リポジトリに配るか。今は 2 つのリポジトリに複製されていて、すでにずれている。
4. devcontainer の tmux: 残す／消す。search-hub の `.devcontainer/.tmux.conf` が無いこと（ビルドが失敗するはず）を直すかも含めて。
5. T3 のプロジェクト名（今は `search-hub-t3-migration`）を `search-hub` に直すか。
6. メモの置き場所: 開発の進め方の決定として `spec/decisions/`（ADR）に置いた。開発用の別の場所が良ければ移す。
