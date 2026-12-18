# ADR-007: worktree 並行開発を herdr/tmux から T3 Code のスレッドへ移行する（案）

## Status

Proposed（2026-12-18 作成。調査と移行案のみ。実装は近藤先生の承認後）

対象: search-hub と reference-manager の両方（同じ設計にする）。reference-manager は読んだだけで、編集していない。

### 決定事項（2026-12-18、近藤先生の回答）

1. herdr は**移行期間だけ**残す。両リポジトリで T3 版が動いたら削除する。
2. 指揮役のスレッドを置くかどうかは、比較して決める（→「指揮役を置くか」の節。推奨は「小さな指揮役を置く」）。
3. 共通部分は、**ほかのリポジトリでも使える共通の skill**にする（→「共通 skill の設計」の節）。
4. devcontainer の tmux は**残さない**。
5. T3 のプロジェクト名は **`search-hub` に直した**（`t3 project rename`。MCP の `t3_project_update` は、auto モードのスレッドからは断られた）。
6. このメモをいつまで残すかは「このメモの扱い」の節。

追加の決定（2026-12-18、近藤先生の回答）:

7. 指揮役は **C（小さな指揮役）** にする。
8. 共通 skill は **2 層**（`t3-worktree` と `worktree-flow`）にする。
9. 移行が終わったら、このメモは**短くして ADR として残す**。
10. モデルは**起動元と同じものを基本にし、タスクに応じて柔軟に変える**。プロジェクトの既定モデルは固定しない（→「モデルの選び方」の節）。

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
2. **入口はスクリプトのラッパーにする。** 置き場所はリポジトリの `scripts/` ではなく、共通 skill の `scripts/` にする（決定 3）。中身は `t3 thread start --worktree` / `t3ctl` を呼ぶ。理由:
   - 指揮役が T3 の中（MCP あり）でも外（herdr の claude、タイマー）でも同じ手順で動く。
   - skill に「MCP の `t3_thread_launch` を呼べ」と書くと、agent が `delegate_task` を選ぶなど揺れやすい。スクリプトなら決定的で、テストもしやすい。
   - 2 つのリポジトリで同じ設計を保ちやすい。
3. **通知はポーリングをやめ、T3 の待ち合わせに寄せる。** `orchestrate.sh` とイベントファイルは廃止する。
4. **役割は、追跡されている CLAUDE.md ではなく `CLAUDE.local.md`（gitignore）に書く。** 最初の指示で agent 自身に書かせる。CLAUDE.local.md は Claude Code が自動で読み込むので、compact の後も役割が消えない。最初のメッセージで伝えるだけだと、compact で失われるおそれがある。
5. **herdr は移行期間だけ残し、恒久的な二重実装にはしない**（決定 1）。

### 機能ごとの置き換え

この表の「残す」は、共通 skill（後述）に移したうえで残すという意味。リポジトリの `scripts/` に残すという意味ではない。

| 機能 | 移行後 | 残す/捨てる |
|---|---|---|
| worktree の作成 | `t3 thread start . "<prompt>" --worktree origin/main --branch <branch> --title <title> --json`（t3ctl 対応後は `t3ctl spawn --worktree`）。置き場所は T3 の既定（`~/.t3/worktrees/…` の見込み。試行で確定） | `WORKTREE_BASE` の計算は捨て、パスは `git worktree list --porcelain` でブランチから引く |
| npm install / serena の有効化 | T3 プロジェクトの setup script（`runOnWorktreeCreate: true`）: `npm ci && mkdir -p .claude && printf '{"enableAllProjectMcpServers":true,"enabledMcpjsonServers":["serena"]}' > .claude/settings.local.json` | `launch-agent.sh` の該当部分は捨てる |
| agent の起動 | 上と同じ 1 コマンド。権限は T3 の `auto`。モデルは t3ctl の継承規則に従う | `launch-agent.sh` は捨てる（`spawn-*.sh` に吸収） |
| 役割の付与 | 最初の指示の冒頭に「`CLAUDE.local.md` に `<!-- role: implement -->` を書いてから `spec/roles/implement.md` に従え」。Worker Scope も同じ場所に書く。`.gitignore` に `CLAUDE.local.md` を追加。CLAUDE.md の「Agent Role」節は、CLAUDE.local.md を見るように書き換える | `set-role.sh` は捨てる |
| reviewer の起動 | 実装の worktree をそのまま使う（今と同じ）: `spawn-agent.sh <branch> --attach`（t3ctl の `spawn --existing-worktree`。R2 は 2026-12-18 に入った）。同じスレッドに `send-to-agent.sh --fresh` で review を送ってもよい。t3ctl が古い環境では MCP の `t3_thread_launch`（`existing_worktree`）。worktree の無い PR（`/review` で一括）は `--worktree origin/<branch>` で別ブランチ名の checkout を作る（試行で確かめる） | `spawn-reviewer.sh` は残して中身を差し替え |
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
| devcontainer の tmux | Dockerfile の tmux のインストールと `.tmux.conf` の COPY、`devcontainer.json` の postStartCommand を消す（reference-manager は `.devcontainer/.tmux.conf` と postCreateCommand の ln も消す） | 捨てる（決定 4） |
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
2. **既存の worktree への 2 本目のスレッド（reviewer）と、既存のリモートブランチの checkout** を試す（`existing_worktree`、`--worktree origin/<branch>`）。`freshContext` での役割の切り替えも試す。あわせて、Codex のスレッドを worktree で起動し、CLAUDE.md・skills・hooks のどれを読むかを確かめる（読むだけの作業を頼む）。後片付けは 1 と同じ。
3. **小さな本物のタスクを 1 件**、この画面から手で回す: worker → PR → reviewer → `merge-pr.sh`（herdr 部分は手作業で代替）。
4. **agent-skills に共通 skill（`t3-worktree` と `worktree-flow`）を作る PR**（agent-skills の main に入れる）。1〜3 で分かったことを反映する。
5. **search-hub に共通 skill を入れ、差し替える PR**を作る。`gh skill install` で入れ、`.agents/worktree-flow.toml`・hooks の登録・settings・CLAUDE.md を差し替える。devcontainer の tmux も消す。そのあと `/implement` を 1 周回す。移行期間は herdr 版の scripts/ を消さずに残す（決定 1）。
6. **reference-manager に同じ変更を入れる**。リポジトリごとの差は設定ファイルに寄せる。
7. 2 つのリポジトリで問題が無ければ、herdr 版を削除する（両リポジトリの `scripts/` の herdr 系、`orchestrate` などの skill、devcontainer の tmux）。agent-skills の `herdr-worktree` は、使っている yaml-form-cli を移すまで残す。

### 試行 1 の結果（2026-12-18 実施、後片付け済み）

`t3 thread start . - --worktree origin/main --branch chore/t3-trial --title search-hub-t3-trial --provider claudeAgent --model claude-opus-5-5 --json` で、捨てスレッドを起動した。run は約 35 秒で completed になった。

| 確かめたこと | 結果 |
|---|---|
| worktree の場所 | `~/.t3/worktrees/search-hub/chore-t3-trial-1263aac45c441b46`（`<プロジェクト名>/<ブランチの / を - に>-<ハッシュ>`）。**パスはブランチ名から計算できない**ので、`git worktree list --porcelain` かスレッドの `worktreePath` で引く必要がある。`--git-common-dir` は本体の `.git` |
| CLAUDE.md の読み込み | **読み込まれた。** `~/.claude.json` では信頼済みのフォルダの外だが、本体のリポジトリの信頼が効いている。最大のリスクは解消した |
| skills | code-with-task・implement・review-pr とも使えた |
| hooks | validate-worktree-path と block-force-push は効いた（PreToolUse）。SessionStart の check-worker-launch でも止まらなかった |
| `npm ci` | 約 6 秒で成功。作業ツリーは汚れない |
| gh | 認証も PR の一覧も使えた |
| 承認待ち | 一度も止まらなかった（auto） |
| `T3CODE_THREAD_ID` | 設定されていた（`CLAUDE_WORKER_ID` は無い） |
| `.claude/settings.local.json` | 無い。serena の MCP は接続に失敗していた |

分かった直すべき点:

- **プロジェクトに既定のモデルが無いと、`t3 thread start` は `--provider` と `--model` を求める。** スクリプトでは t3ctl の継承の規則を使うか、プロジェクトの既定モデルを決めておく。
- **`validate-worktree-path.sh` は、worktree の中では許可先を誤る。** `$CLAUDE_PROJECT_DIR` のフォルダ名からリポジトリ名を作っているため、worktree のフォルダ名（`chore-t3-trial-…`）が入ってしまう。herdr の worktree でも同じだった（既存の不具合）。共通 skill では、`git rev-parse --git-common-dir` から本体のリポジトリ名を取る。
- **setup で `.claude/settings.local.json` を書く必要がある**（serena の有効化）。共通 skill の spawn で書くか、プロジェクトの setup script で書く。
- 後片付けは `t3_thread_organize archive` → `git worktree remove` → `git branch -D` の順で問題なかった。スレッドのアーカイブは MCP からしかできない（CLI に無い。要望 R3）。
- R5（worktree の信頼の判定）の正しさが確かめられた。t3ctl の `trust` は、`--git-common-dir` で本体に読み替えて判定すればよい。

### 試行 2 の結果（2026-12-18 実施、後片付け済み）

土台の worktree（`chore/t3-trial2`、origin/main から）に、試験用の `AGENTS.md`（合言葉 MOMIJI-19）と `.agents/skills/trial-marker` を commit せずに置いた。そこに Claude のスレッド 2 本と Codex のスレッド 1 本を起動した。別に、既存のリモートブランチからも worktree を 1 つ作った。

| 確かめたこと | 結果 |
|---|---|
| 既存の worktree に 2 本目のスレッドを起動（MCP `t3_thread_launch` の `existing_worktree`） | できた。同じパス・同じブランチで動き、別のスレッドの会話は知らない（独立した文脈） |
| `freshContext: true` で送る | 前の会話（合言葉 KURI-7）を「知らない」と答えた。/clear 相当として使える |
| Claude は AGENTS.md を読むか | CLAUDE.md があるリポジトリでは**読まない**（CLAUDE.md だけ読む）。→ CLAUDE.md から `@AGENTS.md` で取り込む形が必要 |
| Claude は `.agents/skills` を読むか | **読まない**（`trial-marker` は一覧に無く、`code-with-task` はある）。→ `.claude/skills` を symlink にする形が必要 |
| Codex（gpt-6-luna、reasoningEffort=low） | **AGENTS.md を読む**（合言葉を答えた）。**`.agents/skills` を読む**（`trial-marker` がある）。CLAUDE.md と `.claude/skills` は読まない。承認待ちで止まらなかった |
| Codex に Claude の hooks は効くか | **効かない**（`echo git push --force` が止められなかった）。→ ブランチ保護と husky の pre-push が必要という見立てが確かめられた |
| Codex のシェル | `.zshenv` で「キャッシュ先が読み取り専用」という警告が出た（Codex の sandbox が worktree の外への書き込みを制限しているとみられる）。実装を任せる前に、`npm` のキャッシュなどが書けるかを確かめる |
| 既存のリモートブランチの checkout（`t3 thread start --worktree origin/feat/check-command --branch feat/check-command`） | できた。HEAD は `origin/feat/check-command` と同じ。ただし **upstream が設定されない**。→ spawn のスクリプトで `git branch --set-upstream-to=origin/<branch>` を実行する（そうしないと、agent の `git push` が失敗するか、別の場所へ行く） |

後片付け: 4 本のスレッドをアーカイブし、worktree 2 つを削除（試験ファイルの残る方は `--force`）、試行で作ったローカルのブランチ 2 つを削除した（reflog で、試行の時刻に作られたことを確かめてから）。リモートの `feat/check-command` は前からあるもので、触っていない。

### ほかのリポジトリでの確認（bluewind、2026-12-18、t3 v0.1.16）

bluewind のスレッドからの連絡（先生の承認済み）。T3 の worktree（`~/.t3/worktrees/bluewind/<ブランチ>-<16 桁>`）で、CLAUDE.md、`.claude/settings.json` の deny 規則、PreToolUse の hook がすべて効いた。プロジェクトの既定モデルは設定しない（決定 10 と同じ）。bluewind は `t3-worktree` だけを使い、`worktree-flow` は使わない（マージは先生だけが行い、流れも違うため。根拠は bluewind の `plans/active/t3-parallel-work.md` 3.6 節、ブランチ t3-parallel-work-2）。

### T3 の setup script は agent が作る worktree では動かない（bluewind、2026-12-18）

bluewind の試行 C・D（t3 v0.1.16）で、プロジェクトの setup script（`runOnWorktreeCreate`）が、`t3 thread start --worktree` と MCP の `t3_thread_launch`（workspaceStrategy worktree）で作った worktree では実行されないことがわかった。30 秒待っても結果が無く、サーバーの trace にも実行の記録が無い。先生が画面から作るスレッドで動くかは未確認。

これを受けて、`npm ci` や serena の `settings.local.json` を T3 の setup script に任せる案はやめた。`t3-worktree` の起動スクリプトが、準備を確実に実行する形に変える。

1. スレッドを「待機して」という短い指示で起動する（CLI は指示が必須のため）。
2. worktree で、設定の `setup` コマンドを起動スクリプト自身が実行する（ログは worktree の git ディレクトリに残す）。失敗したら、本来の指示は送らずに止める。
3. 待機の返事が終わってから、本来の指示を送る。
4. 成功したら、worktree の git ディレクトリに「準備済み」の印を置く。SessionStart の hook（任意）は、印が無ければ準備を実行する（画面から作ったスレッド用の安全網）。

設定の `setup` は `auto`（lockfile で判定）、任意のコマンド、`none` の 3 つにする。`project`（T3 に任せる）はやめる。設定ファイルは `.agents/t3-worktree.toml`・`.agents/worktree-flow.toml` に置く（Claude 以外からも読めるように）。

### 手順 4 の成果（2026-12-18）

agent-skills の PR #23（https://github.com/ncukondo/agent-skills/pull/23、ブランチ `feat/t3-worktree-skills`、head 08c17a0、未マージ）。`skills/t3-worktree` と `skills/worktree-flow` を追加した。

- テスト: 偽の t3・t3ctl・gh・npm を使い、t3-worktree が 182 件、worktree-flow が 71 件、すべて成功した（依頼元のスレッドでも実行し直して確かめた）。本物の T3 では読み取りしかしていない。
- 設定ファイルは `.agents/*.toml` を先に読み、無ければ `.claude/*.toml` を読む。
- 準備は、待機の指示で起動 → 起動スクリプトが worktree で準備を実行 → 本来の指示を送る、の順。失敗したら指示を送らず、終了コード 3 で止める。ensure-setup の hook は、画面から作ったスレッドのための安全網。
- 作業指示から足したもの: spawn の `--ending pr|report|none`・`--setup`・`--dry-run`・`--role-file`、worktree-flow の `spawn-worker.sh`（max_workers を超えると終了コード 4）・`spawn-reviewer.sh`。タスクファイルの曖昧一致は、候補が 1 つのときだけ移す。
- 確かめていないこと: (1) 同じ名前のローカルブランチがあるときの `t3 thread start --worktree --branch` の動き（spawn が先に断るので実害は無い）。(2) setup が長いときの SessionStart hook の timeout の上限（600 秒を勧めている）。(3) t3ctl への要望 R2・R3・R4・R6・R9 は未対応。R3（archive）と R6（--fresh）は、t3ctl に入れば自動で使う。

### /implement を 1 周試した結果（2026-12-18、タスク 139 / PR #159）

- worker の起動・準備（npm ci）・PR 作成・reviewer の起動・merge-pr.sh の後片付け（すでにマージ済みの PR は後片付けだけ行う）は、どれも動いた。
- 問題: 先生が worker のスレッドで PR を見て、レビューと CI の前にマージした。T3 の画面では同じプロジェクトのスレッドがばらばらに並び、待つべき PR か見分けにくいため。対策案（先生の判断待ち）: ① worker の最後の報告に「レビュー前。マージは指揮役で判断」と書く、② GitHub で CI 成功をマージの条件にする、③ PR を報告し終えた worker のスレッドを指揮役が settle する。→ 先生が ③ を選んだ（ユーザーが答えるのは指揮役のスレッドだけ）。agent-skills の PR #25 でマージし、search-hub に入れ直した。
- reviewer は PR ができたらすぐ起動する（CI を待たない）。
- `check` の `npm run test:all` は、ビルドが無いと e2e で失敗する。`npm run build &&` を先頭に足した。
- ERIC の live API テスト 1 件は main でも失敗する（ERIC 側の仕様変更）。移行とは別の件で、タスク 140 にした。

### 指揮役を置くか（決定 2 の比較）

| | A. 指揮役を置く（今の `/implement` を T3 に移す） | B. 置かない（各スレッドが自分で進め、先生が画面で見る） | C. 小さな指揮役を置く（推奨） |
|---|---|---|---|
| 動き | メインのスレッドが worker を起動し、完了を待ち、reviewer の起動・報告・マージまで指揮する | `/implement` は起動するだけ。worker は PR を作ったら自分で CI を監視し、reviewer を起動する。マージの判断は先生がそのスレッドで出す | 指揮役は「依存順の判断・4 本の上限の順番待ち・main での後片付け（マージ・ROADMAP・タスクファイル）・まとめた報告」だけを持つ。完了の通知で起こされるときだけ動く。CI の監視とレビューの依頼は各スレッドが自分で行う |
| 依存のあるタスクの順番、4 本の上限 | 自動で守れる | 先生が手で順番を見る | 自動で守れる |
| main の checkout を触る処理（`merge-pr.sh` の checkout・pull・ROADMAP の更新） | 指揮役 1 か所なので衝突しない | 複数のスレッドが同時に main を触ると衝突しうる | 指揮役 1 か所に集めるので衝突しない |
| 先生への報告 | 1 か所にまとまる | 各スレッドに散らばる（T3 の画面で一覧は見える） | 1 か所にまとまる。細部は各スレッドで見られる |
| 指揮役の文脈の消費 | 監視のやり取りで増える。compact や作り直しが要る | 無い | 起こされたときだけなので小さい |
| 壊れやすさ | 指揮役が止まると全体が止まる。通知の取りこぼしに弱い | 各スレッドが独立していて強い | 各スレッドは独立して進む。指揮役が止まっても、作り直して `/status` で状態を拾い直せる |
| 作る手間 | 今の skill の書き換えで済む | roles に自分で連鎖する手順を書く必要がある | B の連鎖（CI の監視・レビューの依頼）＋ 小さな指揮役の skill |
| 1 件だけのとき | 大げさ | ちょうどよい | 指揮役なしでも `spawn-worker` だけで回せる |

**推奨は C。** 決め手は 2 つ。並列で回すときの順番・上限・main の後片付けは、1 か所に集めないと衝突する。一方で、監視そのものは T3（`watch_pull_request`、`t3ctl wait`）に任せられるので、指揮役が見張り続ける必要はもう無い。1 件だけのときは指揮役なしで回せるようにする。

### 共通 skill の設計（決定 3）

agent-skills には、herdr 版の共通 skill **`herdr-worktree`** がすでにある（spawn / launch / monitor / check / wait / send / kill / remove-worktree。yaml-form-cli が使っている）。ただし search-hub と reference-manager はこれを使わず、自分の `scripts/` に同じようなものを持っている。これを 2 層に整理する。

1. **`t3-worktree`**（下の層。どのリポジトリでも使える）: `herdr-worktree` と同じ形のスクリプトを T3 で実装する。
   - `spawn-agent.sh <branch> [--create|--pr <n>|--existing] [--role <r>] [--title] [-- <prompt>]`、`monitor-agents.sh`、`wait-agents.sh`、`send-to-agent.sh`、`kill-agent.sh`、`remove-worktree.sh`
   - 中身は `t3 thread start --worktree` と t3ctl（R1〜R9）。worktree の setup（`npm ci` など）は lockfile から判定する（`herdr-worktree` と同じ）。T3 のプロジェクトの setup script を使うかどうかも選べるようにする。
   - hook のスクリプト（worktree の置き場所の強制、手動起動の防止）も同梱する。settings.json への登録は各リポジトリで行う。
   - **worktree の準備はリポジトリごとに差し替えられるようにする**（bluewind からの要望 1）。設定（例: `.agents/t3-worktree.toml` の `setup`）で次の 3 つから選ぶ。
     - `auto`（既定）: lockfile から判定する（npm/pnpm/yarn）。
     - `"<コマンド>"`: そのコマンドを worktree で実行する。
     - `none`: 何もしない。（当初の `project`（T3 の setup script に任せる）は、agent が作る worktree では動かないためやめた。bluewind は `setup = "cargo xtask wt-init"` と書く）
     - lockfile が無く設定も無いときは、何もしないことを警告として出す（黙って何もしないことにしない）。
   - **マージはこの層の外に置く**（bluewind からの要望 2）。`t3-worktree` はマージをしない。worker の終わり方の既定は「PR を作り、`PR <URL>, head <SHA>, checks <状態>` を報告して止まる」とする。`remove-worktree.sh <branch>` はマージと関係なく単独で呼べるようにする（スレッドの interrupt・archive → `git worktree remove` → 必要なら `--delete-branch`）。マージは `worktree-flow` か、各リポジトリの手順で行う。
   - **フォルダ名からブランチ名を作らない。** T3 の worktree のフォルダ名は `<ブランチの / を - に>-<16 桁の 16 進>` なので、ブランチは `git branch --show-current`、パスは `git worktree list --porcelain` かスレッドの `worktreePath` から取る（bluewind の注意。試行 1 の結果とも一致する）。
   - `t3-worktree` だけを使うリポジトリ（bluewind）があるので、この層は `worktree-flow` に依存しないように作る。
2. **`worktree-flow`**（上の層。タスク → PR → レビュー → マージの流れ）: 今の implement / review / fix-reviews / merge-pr / code-with-task / review-pr / pr-comments / status と roles の共通部分、`check-task-completion.sh`、`merge-pr.sh` を入れる。リポジトリごとの差は **`.agents/worktree-flow.toml`** に書く。

   ```toml
   spec_entry   = "spec/README.md"        # reference-manager は "spec/_index.md"
   tasks_dir    = "spec/tasks"
   roadmap      = "spec/tasks/ROADMAP.md"
   roles_dir    = "spec/roles"            # 無ければ skill 同梱の既定の roles
   check        = ["npm run test:all", "npm run lint", "npm run typecheck"]
   merge_method = "squash"
   max_workers  = 4
   ```

- リポジトリに残すもの: そのリポジトリだけの skill（reference-manager の code-with-task-local・review-pr-local・readme-update・update-spec・cleanup-roadmap、両方の create-task・review-task・test）、`build-binary.sh`、`validate-vitest.sh`、`block-force-push.sh`（これも共通にできる）。
- 入れ方: `gh skill install ncukondo/agent-skills t3-worktree`・`worktree-flow`。直すときは agent-skills で直して main に入れ、各リポジトリで入れ直す（グローバルの CLAUDE.md の作法どおり）。
- `/implement` などの呼び名は今のまま使えるようにする（skill 名を合わせるか、薄い skill を残す）。
- t3ctl は agent-manager にあるので、`t3-worktree` は t3ctl に依存する。t3ctl が無い環境では、`t3` CLI だけで動く範囲（起動・送信・表示）に落ちる形にする。

### モデルの選び方（決定 10）

モデルの入れ替わりは早いので、**skill やタスクにモデル名を書かない**。書くのは「どう変えたいか」という相対的な意図だけにする。それを実際のモデルに直す対応表は、1 か所（agent-manager 側）にだけ置く。

**基本**: 起動元（指揮役、または spawn を呼んだスレッド）の provider・モデル・options をそのまま引き継ぐ（t3ctl の今の規則）。T3 のプロジェクトに既定モデルは設定しない。設定すると、t3ctl の規則で起動元より優先されてしまうため。

**意図の指定**（spawn の引数。タスクファイルの任意の項目でも書ける）:

| 意図 | 使う場面の例 | 変え方 |
|---|---|---|
| `same`（既定） | 普通の TDD 実装、普通のレビュー | 起動元のまま |
| `lighter` | 文書・typo の修正、タスクファイルや ROADMAP の移動、lint の機械的な修正、CI の再実行、状態のまとめ | まず effort を 1〜2 段下げる。完全に機械的な作業なら、同じ提供元の 1 段下のモデルにする |
| `stronger` | 設計の判断が要るタスク、仕様・ADR の決定、原因のわかりにくい不具合、セキュリティに関わる変更、大きな PR のレビュー、2 回続けて失敗したタスク | まず effort を上げる。足りなければ、同じ提供元の 1 段上のモデルにする |
| `other-provider` | 重要な PR や大きな PR の 2 本目のレビュー、行き詰まった不具合の別の見立て、設計の代案 | 別の提供元のモデルにする（今は Claude ⇔ Codex）。結果は指揮役が元の結果と並べて先生に報告する |

- **誰が決めるか**: 指揮役（または spawn を呼ぶ agent）が、タスクの内容を見て決める。タスクファイルに書いた意図があればそれを優先する（`spec/tasks/_template.md` に任意の項目 `Agent: same|lighter|stronger, second-opinion: yes/no` を足す）。
- **途中で上げる**: 同じタスクで worker が 2 回失敗したり、CI が続けて落ちたりしたら、指揮役は `stronger` で作り直すか、`other-provider` に見立てを頼む。
- **記録**: 使ったモデルと理由を、起動時の `MODEL:` 行と指揮役の報告に残す。費用と結果をあとで見比べられるようにするため。
- **対応表**: 意図を実際のモデルに直す表（provider ごとの並び順・effort の段階・別の提供元の候補）は、agent-manager の t3ctl に 1 つだけ置く。モデルが変わったら、その表だけを直せば全リポジトリに効く。表にないモデルが起動元のときや、表のモデルが消えていたときは、起動元のままにする。今使えるのは、Claude（Opus 5.5・Sonnet 5.5・Fable 5.2・Haiku 5.5）と Codex（GPT-6.1 Terra・GPT-6 Luna）。effort の名前は provider で違う（Claude は `effort`、Codex は `reasoningEffort`）ので、表で読み替える。

**別の提供元（Codex）を使うときの注意**:

- Codex は CLAUDE.md・`.claude/skills`・Claude Code の hooks を読まない見込み。そのままでは、役割も force push の禁止も効かない。→ 当面は、Codex の仕事を**読むだけの作業（レビューのコメント、見立て、代案）**に限る。指示の本文に、役割（`spec/roles/review.md` の要点）と「commit・push・PR の承認をしない」を必ず書く。結果は `gh pr review --comment` か報告に限る。
- 実装まで Codex に任せたくなったら、リポジトリに `AGENTS.md`（CLAUDE.md を指す短いもの）を置くことと、force push を防ぐ別の手段（ブランチ保護など）を検討する。試行 2 で、Codex のスレッドが worktree で何を読むかを確かめる。

### AGENTS.md に揃えるか（提案。先生の判断待ち）

調べた事実（2026-12-18）:

- Claude Code 2.1.351 は、プロジェクトに CLAUDE.md が無ければ AGENTS.md を読む（設定 `agents_md_mode` の既定 `claude-md-or-agents-md`）。CLAUDE.md の中に `@AGENTS.md` と書いて取り込むこともできる。
- Codex をはじめ、T3 で選べるほかの提供元（Cursor・OpenCode・Antigravity など）は AGENTS.md を読む。
- `gh skill install` は `--agent codex` に対応している。Codex などは `.agents/skills` を共有で使う。
- Claude Code の hooks（force push の禁止など）は、Codex には効かない。
- search-hub の main にはブランチ保護が無い（`gh api …/branches/main/protection` が 404）。git の hooks は husky（`.husky/`）で管理していて、pre-commit はあるが pre-push は無い。

提案（両リポジトリで同じにする）:

1. **共通の指示の正を AGENTS.md にする。** CLAUDE.md は `@AGENTS.md` の 1 行と、Claude だけに関わる注意（skills・hooks・settings）だけの薄いファイルにする。CLAUDE.md を消して AGENTS.md だけにもできるが、Claude 側の設定の既定に頼ることになるので、取り込む形を勧める。
2. **役割は、どの提供元でも読める形にする。** `CLAUDE.local.md` は Claude だけにしか効かない。代わりに gitignore した `.agent-role` に役割名を書き、AGENTS.md に「`.agent-role` があれば `spec/roles/<役割>.md` に従う」と書く。Claude は compact の後も AGENTS.md を読み直すので、役割は消えない。
3. **skills の実体は `.agents/skills` に置き、`.claude/skills` はそこへの symlink にする**（2026-12-18 にスクラッチの git リポジトリで確かめた）。
   - Claude Code（2.1.351）は `.agents/skills` だけでは skill を見つけない（`claude -p` で一覧が NONE）。`.claude/skills` が symlink なら見つける（`.agents/skills` の 2 つの skill が一覧に出た）。
   - `gh skill install --agent claude-code` は、symlink を通って `.agents/skills` に書き込む。Codex などはそこを読む。
   - `gh skill list` には、同じ skill が「claude-code」と「codex など」の 2 行で出る。`gh skill update` も 2 回書き込むが、同じファイルなので害は無い。
   - 気をつける点: Windows 側で clone すると（`core.symlinks=false`）、symlink がただのテキストファイルになる。今は WSL と devcontainer（Linux）だけなので問題ない。また、Claude だけのつもりの skill も Codex から見える（AGENTS.md に揃える方針なら、むしろ望ましい）。
   - **symlink は `gh` のラッパーで自動で張る**（先生の提案）。dotfiles の `for_home_dir/.zsh_aliases` の `gh()` で、`gh skill install` を `--agent`・`--dir` の指定なしで呼んだときに、次のようにする。
     - `.claude/skills` が無い: `.agents/skills` を作り、`.claude/skills -> ../.agents/skills` の symlink を張ってから入れる。
     - `.claude/skills` がすでに symlink: そのまま入れる。
     - `.claude/skills` が中身のある普通のディレクトリ（今の search-hub・reference-manager など）: **ユーザーに尋ね、承認されたら移す**（先生の提案）。
       - 端末から実行したとき（標準入力が TTY）: 何をするか（`.claude/skills` を `.agents/skills` に移して symlink を張ること、commit はしないこと）を示し、`y/N` で尋ねる。既定は No。
       - agent が Bash から実行したとき（TTY が無い）: その場では尋ねられないので、移さずに今のディレクトリへ入れる。そのうえで「ユーザーに移してよいか尋ね、承認されたら `--link-skills` を付けて実行し直す」という案内を標準エラーに出す。`--link-skills` はラッパーだけが読む引数で、gh には渡さない。
       - 断られたら、そのリポジトリでは `git config --local skills.link false` を記録し、次から尋ねない。
       - 移すときの安全策: `.claude/skills` に commit していない変更があれば移さない。`.agents/skills` がすでにあり、同じ名前の skill があれば移さない。git で追跡されていれば `git mv`、そうでなければ `mv`。移したあとは `git status` を見せ、commit は利用者に任せる。
     - 入れる先は今までどおり `--agent claude-code --scope project`（symlink を通って `.agents/skills` に入る）。git リポジトリの外では、`--dir .claude/skills` の代わりに `--dir .agents/skills` と symlink にする。
     - `gh skill update` は直さなくてよい。
   - search-hub と reference-manager は、移行の手順 5・6 で 1 回だけ移す（ラッパーの問いに答えるか `--link-skills`）。そのあと commit する（symlink は git にモード 120000 で入り、worktree にもそのまま入る）。
   - グローバルの CLAUDE.md の「Agent skills」の節も、この形に合わせて書き直す。ラッパーと CLAUDE.md は、どちらも dotfiles の編集なので、承認を得てから行う。
   - （進み具合）2026-12-18、dotfiles のスレッドがブランチ `gh-skill-agents-symlink` に実装して commit した（712da85、未 push）。偽の gh で 56 項目、本物の `gh skill install` でも symlink を通って `.agents/skills` に入ることを確かめた。先生の承認を得て dotfiles の main にマージ・push 済み（同日）。`~/.zsh_aliases` と `~/.claude/CLAUDE.md` に反映された（新しい zsh から有効）。search-hub・reference-manager の `.claude/skills` の移動は手順 5・6 で行う。
   - （訂正）先に「symlink は gh の更新と食い違うので勧めない」と書いたのは、確かめていない推測だった。試した結果、問題は無かった。
   - 試すときの事故: `gh skill update --all --force` はユーザーの全体の範囲も対象にするため、`~/.agents/skills/playwright` も入れ直した。中身は agent-skills の main と同じ版で、frontmatter の並び順が変わっただけ。今後、確かめるときは skill 名を指定する。
4. **危ない操作の防止は、提供元に依存しない層に移す。** main のブランチ保護（force push と削除の禁止。必要なら PR 必須）と、husky の pre-push で force push を止める。Claude の hook（block-force-push）は二重の守りとして残す。
5. これが揃えば、Codex にも実装を任せられる。それまでは「Codex は読むだけの作業」の制限を続ける。

試行 2 で、Codex のスレッドが AGENTS.md と `.agents/skills` を読むことを確かめてから、手順 5（search-hub の差し替え）に含める。

### このメモの扱い（決定 6）

- **移行が終わるまで**（手順 7 まで）は、このメモを移行の作業記録として更新し続ける。
- 移行が終わったら、ADR として**短くして残す**（決定 9）。残すのは「何をなぜ決めたか」（Context の要約・Decision・Consequences・決定事項）だけ。依存箇所の一覧・試行の手順・要望・リスクは消す。使い方の説明は共通 skill の SKILL.md が正になるので、ここには書かない。Status は Accepted にする。

### agent-manager（t3ctl）への要望

（2026-12-18 時点: R1〜R7 は t3ctl に入った（`spawn --worktree`・`spawn --existing-worktree`・`archive`/`unarchive`/`archive --remove-worktree`・`status --project/--branch`・worktree の信頼・`send --fresh`・`wait --exit-status`）。あわせて `settle`/`unsettle` も入った。R8 は、t3ctl が新しく登録するプロジェクトの名前をフォルダ名にすることで対応（既存のプロジェクトも改名済み）。R9 は別の設計メモで検討中。t3-worktree の skill は R2・R3・R6・R7 を自動で使う。）

- **R1** `spawn --worktree <base> --branch <name>`: `t3 thread start --worktree/--branch` を渡す。出力に `WORKTREE: <パス>` と `BRANCH:` を足す。
- **R2** `spawn --existing-worktree <path>`: 既存の worktree に 2 本目のスレッドを起動する（reviewer 用。CLI に無いので、ローカル API の `existing_worktree`）。
- **R3** `archive <target>`（と、要るなら `unarchive`）: CLI に無いのを補う。可能なら `--remove-worktree` で、スレッドの worktree を `git worktree remove` まで行う。
- **R4** `status --project <path>` と、`--json` に `branch`・`worktreePath`・`waitingForInput` を入れる。ブランチからスレッドを引けるようにする。
- **R5** worktree の信頼の判定: `trust` が worktree のパスを `git rev-parse --git-common-dir` で本体のリポジトリに読み替えて判定する（今のままだと `~/.t3/worktrees/…` は「信頼されていない」で止まる見込み）。合わせて、T3 の worktree で CLAUDE.md と skills が読まれることを、t3ctl の検証記録に足す。（2026-12-18: `~/.t3/worktrees` が信頼済みになったので、急ぎではなくなった）
- **R6** `send --fresh`（`freshContext`）: 文脈を消して続きをやらせる（kill + 再起動の代わり）。
- **R7** `wait` の終了理由を終了コードで分ける（completed / failed・interrupted / waiting（承認・質問待ち）/ 時間切れ）。指揮役のバックグラウンド待ちで使う。
- **R8** 同じパスに T3 プロジェクトが複数あるときの選び方を決める（今のプロジェクトは `search-hub-t3-migration` という名前）。

- **R9** モデルを意図で選ぶ: `spawn --tier same|lighter|stronger`・`--other-provider`。意図を実際のモデルと effort に直す対応表（provider ごとの並び順、effort の段階、別の提供元の候補、`effort` と `reasoningEffort` の読み替え）を t3ctl に 1 つだけ置く。表で決められないときは起動元のままにし、`MODEL:` 行に由来を出す。

### リスク

- ~~worktree で CLAUDE.md と skills が読まれないおそれ~~ → 試行 1 で読まれることを確かめ、解消した。T3 の版が変わったら確かめ直す。
  - 2026-12-18: 先生が `~/.t3/worktrees` を Claude Code で信頼済みにした（agent-manager が `t3ctl trust` で確認）。本体の信頼を借りなくても読まれる見込み。それまでの実績: 試行 1、手順 5 の worker、PR #159 の worker と reviewer（reviewer では force push を止める hook が実際に働いた）。次の試行（タスク 140 など）でも、CLAUDE.md・skills・hooks が読まれるかを確かめる。
- **t3ctl の status/interrupt は非公開のローカル API に頼っている**。`t3 update` で壊れうる。→ 監視は公開 CLI（`t3 thread show/list`）と MCP を主にし、t3ctl の検証（`bash test/t3ctl.sh`）を更新のたびに行う。
- **T3 のサーバーが止まると全 agent が止まる**（herdr も同じだが、T3 は systemd のサービス）。
- **worktree が残る**。スレッドを消しても worktree は残る。→ `merge-pr.sh` で必ず消す。`/status` に「スレッドの無い worktree」の一覧を足す。
- **同じ worktree で 2 本のスレッドが同時に動く**と衝突する（reviewer と fixer など）。→ 今と同じく「1 worktree につき動いているスレッドは 1 本」をスクリプトで確かめる。
- **通知は best effort**（`notifyOnCompletion` など）。→ `t3ctl wait` と `watch_pull_request` を併用し、`/status` で取りこぼしを拾える形にする。
- **CLI と MCP の 2 つの道**ができる。→ 手順書はスクリプトを正とし、MCP は CLI に無い操作（existing_worktree、archive）の補いだけに使う。要望が入ったら MCP の手順は消す。（2026-12-18: R2・R3 が入り、worktree-flow と t3-worktree の手順は `--attach`・`t3ctl archive`・`t3ctl settle` に置き換えた。MCP は t3ctl が古い環境の補いとしてだけ残る）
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

1. （済）T3 のプロジェクト名は、先生の指示で `t3 project rename` を使って `search-hub` に直した。
2. （済）プロジェクトの既定モデルは決めない。起動元を引き継ぎ、タスクに応じて変える（決定 10）。
3. AGENTS.md に揃えるか（「AGENTS.md に揃えるか」の節の提案 1〜5）。とくに main のブランチ保護を入れるか。
