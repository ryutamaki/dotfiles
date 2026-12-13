---
name: delegate
description: 別エージェントに pane で委譲する。HERDR_ENV=1 で役割分担できる作業(調査、洗い出し、実装、テスト修正、CI の見張り、web 調査、設計への反論)が来たら、最初のファイルを開く前に使う。
---

# delegate

herdr の環境(`HERDR_ENV=1`)があり、役割分担できる作業なら、抱え込まずに pane を起動して別エージェントに委譲する。pane の操作は `herdr` skill に従う。

## 委譲先は grok が既定

Claude の token は週単位で尽きる、いちばん細い資源である。手を動かす作業は **cursor-agent の grok** に出すのを既定とし、Claude の残量が多い週でも変えない。

| 作業 | 委譲先 |
|---|---|
| 実装、テスト修正、CI の見張りと失敗の修正 | grok（`grok-4.7-high`） |
| 調査、洗い出し、grep で済む調べもの | grok（`grok-4.7-medium-fast`） |
| 設計への反論、grok の答えへのセカンドオピニオン | codex か `grok-4.7-xhigh` |
| 境界の判断（セキュリティ・データ・Product 間の契約）、spec を書く、diff の review、人との会話 | Claude（自分） |

- 調べものも pane の grok に出す。Agent tool のサブエージェント（Explore など）は Claude の token を使うので、herdr があるときは使わない。
- grok に 2 回やらせて通らなかったものだけ、Claude に上げる。
- 選べるモデルは `cursor-agent --list-models` で確かめる。上の名前が消えていたら、同じ系統の新しいものを使う。

## grok の起動は start-grok で

grok は `~/dotfiles/bin/start-grok <名前> <pane> [モデル]` で起動する（モデルの既定は `grok-4.7-high`。`grok-` で始まらないモデルは断る）。pane は自分の tab の横に `herdr pane split --current --direction right --cwd "<作業ディレクトリ>" --no-focus` で作り、id を `.result.pane.pane_id` から取る。新しい tab（`herdr tab create`）には出さない。人から委譲先の動きが見えなくなる（2026-11-14 に指摘）。幅が 50 列を割るなら `--direction down` で割る。

- 委譲先にキーボードが無いので、確認を人に返さない権限で立てる必要があり、auto mode はその起動を止める。`~/.claude/settings.json` の許可リストはこのスクリプトだけを通すので、grok / cursor-agent を直接起動しない（止められて、人に打ってもらうことになる）。
- start-grok は `--permission-mode auto`（Claude と同じ auto mode）で立てる。grok 2.0.21（2026-12-13 に自動更新）から、`--force` の always-approve は「許可ルールが当たるかもしれない」コマンド（パイプ付きの `aws`、`git -C` など）を人の承認待ちで止めるようになった。
- スクリプトは、cursor-agent が書き戻す `~/.cursor/cli-config.json` を起動の前に控えて終わりに戻し、立てた直後の `agent_pane_busy` を再試行する。
- 起動したら `herdr agent prompt <pane> "<依頼>" --wait --until working` で渡す。
- herdr には `--kind grok` で登録する（start-grok がやる）。2026-11-30 の Grok Build 2.0 から `cursor-agent` は `grok` と同じバイナリで、`--kind cursor` だと herdr が画面を旧 Cursor として読み、作業中でも `done` を返す。完了の監視が壊れたら、まず `herdr integration status` の `grok:` が `current` かを見る。

## 週のペースを見る

`$TMPDIR/statusline-cache/quota-claude-7d.json` の `usage.used`（%）と `usage.resets_at`（epoch 秒）を読み、週の経過率 `1 - (resets_at - now) / 604800` と比べる。使用率が経過率を上回っていたら、セカンドオピニオンも Claude に頼まず、Claude は spec と review と人との会話だけに使う。ファイルが無いか古いときは、上回っているものとして扱う。

## CI は grok が見張る

push したら、CI の完了を自分で待たない。grok の pane に「`gh run watch` で待ち、落ちたらログを読んで直して push し、green になるまで繰り返す。2 回直して落ちたら、原因の見立てを書いて止まる」と渡し、自分は次の作業に移る。戻ってきたら diff を読む。

## 事故から決まっていること

- 依頼文には「delegate skill や別の pane に渡さず、自分で最後まで終わらせる」と書く。委譲先にもこの skill が見えるので、書かないと勝手に pane を増やし、同じ worktree で 2 体がぶつかる。
- 委譲先を操作するのは自分の tab の pane だけ。他のセッションの pane を閉じると、その作業が消える。
- 動いている cursor-agent に追加の依頼を送ったら、続けて `herdr pane send-keys <id> Enter` を送り、`agent_status` が `working` になったのを確かめる。入力欄に残ったまま止まることがある。
- 閉じる前に画面が止まっていることを確かめる。`idle` / `done` は作業中でも出る。
- 委譲先にキーボードはないので、承認プロンプトは固まる。grok は `--trust --permission-mode auto --approve-mcps`、codex は `-a never -s workspace-write`。
- pane は幅 50 列、高さ 10 行を下回らない。下回るとタスクが入力欄に残ったまま送信されない。
- cursor-agent は `--model` を `~/.cursor/cli-config.json` に書き戻す。起動の前後で `model` と `effort` を元に戻す（start-grok がやる）。
- マシンは十数の Agent で共有している。指示書には、並列数の上限（`vitest --maxWorkers=2` など）と、裏で起こしたものは `timeout` と `trap 'kill 0' EXIT` で自分で回収することを書く。負荷の再現も並列数で絞って行わせる。
- 結果を読んだ pane は閉じる。返ってきた答えは主張なので、diff を読み、検証してから報告する。「止めた」「片付けた」も主張で、pane を閉じても孤児は残る。閉じる前に `ps -axo pid,ppid,pcpu,etime,command | awk '$2==1' | grep -F <worktree 名>` が空なのを確かめる。2026-11-04 には委譲先の負荷試験のループ 14 本が孤児として残り、load 60 で Nabla Factory が固まった。
