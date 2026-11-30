# claude-sync

複数のPC（Mac・Windows）でClaude Code CLIの設定を共有するためのリポジトリ。<br>
`~/.claude` にクローンすることで、全プロジェクトに共通設定が自動適用される。

> [!NOTE]
> このリポジトリを使うと、[voice-reply プラグイン](https://github.com/mg1986jp/voice-reply) で Claude の返事が声で読み上げられる。
> - 初めて使うとき：プラグインは最初に起動したときに裏で入るため、すぐには読み上げない。シェルで `claude plugin list` を実行し、`voice-reply@mg1986jp` が enabled になったのを確かめてから、Claude Code を起動し直す
> - 速さを変えるとき：`settings.json` の `env` の `VOICE_REPLY_AIVIS_SPEED`（AivisSpeech の声）と `VOICE_REPLY_OS_SPEED`（Mac と Windows の声）で変える。どちらも倍率（`0.5`〜`2.0`）で書く。Claude Code を起動し直すと、その速さで読む。詳しくは [voice-reply の README](https://github.com/mg1986jp/voice-reply)
>   - 版：`VOICE_REPLY_OS_SPEED` は voice-reply 0.4.0 から読む。それより前の版では読まれず、OS の声の速さは変わらない。`claude plugin list` で 0.4.0 より前なら、`claude plugin update voice-reply@mg1986jp` で 0.4.0 以降にしてから、Claude Code を起動し直す
>   - ほかの場所でも設定しているとき：シェルの設定ファイルなどで同じ名前を設定しているときは、`settings.json` の値を変えるか消す（消すと、ほかの場所の値で読む）
> - 名乗る名前を決めるとき：`settings.json` の `env` の `AI_NAME` は、その PC の Claude の名前（例：マイ、ウイ）。voice-reply は、これがあれば読み上げの頭で「はい、（名前）です。」と名乗る。空なら何も付けない。Claude Code を起動し直すと、その名前で名乗る。詳しくは [voice-reply の README](https://github.com/mg1986jp/voice-reply#読み上げの頭で名乗る名前)
>   - 書く場所：名前は各 PC の `settings.json` に書く。その変更は commit も push もしない（commit すると、ほかの PC も同じ名前になるため）。`git status` に差分が出ても、そのままにしておく
>   - OS の環境変数には書かない：`settings.json` の `env` の値は、OS の環境変数より優先される。そのため、OS 側に `AI_NAME` を書いても、`settings.json` の値（空も含む）で上書きされて使われない。名前は `settings.json` にだけ書く
>   - 書き方：OS の声でも崩れないよう、カタカナかひらがなで書く。20文字までで、それより長いと使われない
>   - 版：`AI_NAME` は voice-reply 0.5.0 から読む。それより前の版では読まれず、名乗らない。`claude plugin list` で 0.5.0 より前なら、`claude plugin update voice-reply@mg1986jp` で 0.5.0 以降にしてから、Claude Code を起動し直す
>   - AI に commit させるとき：AI に `~/.claude` で commit や pull をさせるときは、「ファイルを名前で指定して `git add` し、`settings.json` のその PC だけの値（`AI_NAME`、その PC だけで変えた速さ）は commit に入れない」と伝える。`git add -A` や `git commit -a` でまとめて足すと、名前が commit されて push され、ほかの PC も同じ名前で名乗るようになる。`settings.json` にみんなで使う変更もあるときは、ファイルを名前で指定しても名前が一緒に入るので、`AI_NAME` とその PC だけで変えた速さを一度 main の値に戻してから `git add` して commit し、そのあと書き直す。commit の前に `git diff --cached -- settings.json` で、その PC だけの値が入っていないことを確かめる
>   - pull が止まったとき：名前を書いた差分を残したまま、GitHub 側で `settings.json` が変わると、`git pull` で「Your local changes to the following files would be overwritten by merge」と出て、何も取り込まれない（速さをその PC だけで変えているときも同じ）。`git stash push -- settings.json` → `git pull` → `git stash pop` の順に実行する（`settings.json` だけをよける。pop で戻した変更は、ステージされていない状態で戻る）。`git pull` 自体がコンフリクトで止まったら、`git status` で対象を見て、そのコンフリクトを先に解いて pull を終えてから `git stash pop` する。pop で `settings.json` に `<<<<<<<` などの印が出たら、印を消して `git restore --staged settings.json` を実行し、`git stash drop` で残った stash を消す。印の間は、上（`Updated upstream`）が GitHub 側、下（`Stashed changes`）が手元の行なので、名前とその PC だけで変えた速さ、まだ commit していない作業中の変更は手元の値を、それ以外は GitHub 側の値を残す。印が残ったままだと JSON として読めず、Claude Code が `settings.json` を読まなくなる。`git restore --staged` をしないと、次の `git pull` が「Pulling is not possible because you have unmerged files」で止まる（git が案内する `git add` は使わない。名前が次の commit に入ってしまうため）
> - 止めるとき：`/voice-reply:toggle off`（再開は `/voice-reply:toggle on`）
> - 使わないとき：`settings.json` の `enabledPlugins` から `voice-reply@mg1986jp` を、`extraKnownMarketplaces` から `mg1986jp` を消す

## 主な機能

| 機能 | 説明 |
|------|------|
| 設定の共有 | 別のPC（Mac・Windows）でも同じClaude Code環境をすぐに構築できる |
| 権限制御 | 危険なコマンド（`rm -rf /`、`git push --force` 等）を自動ブロック |
| ブラウザ操作 | MCP Puppeteerにより、Claudeがブラウザを操作可能 |
| AI指示の統一 | コミットメッセージ形式や開発方針をCLAUDE.mdで一元管理 |

## セットアップ

### 前提条件

| 種別 | ツール | 確認コマンド | インストール |
|------|--------|-------------|-------------|
| 必須 | Claude Code CLI | `claude --version` | https://code.claude.com/docs/ja/setup |
| オプション | Node.js / npm | `npm --version` | https://nodejs.org/ |

※ Node.js / npm はブラウザ操作機能（MCP Puppeteer）を使う場合に必要。

### 手順

```bash
# 1. 既存設定のバックアップ（~/.claude が存在する場合のみ）
if [ -d ~/.claude ]; then
  mv ~/.claude ~/.claude_$(date +"%Y%m%d%H%M%S")
fi

# 2. クローン
git clone git@github.com:mg1986jp/claude-sync.git ~/.claude
cd ~/.claude

# 3. セットアップスクリプト実行
bash init.sh
```

`init.sh` の実行内容:
- **claude-code-ui のインストール** — Claude Codeの操作UIツール（npm必須）
- **MCP Puppeteer の設定** — ブラウザ操作機能の有効化（Claude Code CLI + npm 必須）

前提条件を満たさない機能はスキップされる。<br>
該当ツールをインストール後に `bash init.sh` を再実行すれば有効化される。

### 動作確認

Claude Code を起動して以下を確認する。

```bash
claude
```

| 確認項目 | 期待結果 |
|---------|---------|
| 設定の読み込み | statusLine の `settings:` 行に `~/.claude/settings.json` が表示される（→「[設定の適用範囲](#設定の適用範囲)」参照） |
| 権限制御 | `rm -rf /tmp/test` のような危険なコマンドがブロックされる |
| MCP Puppeteer（オプション） | `/mcp` を実行して `puppeteer ✔ connected` と表示される |

## ファイル構成

| ファイル | 役割 |
|---------|------|
| `settings.json` | 権限設定、statusLine設定、環境変数（全プロジェクトで有効） |
| `CLAUDE.md` | Claudeへの指示（開発方針、Git規約、コミュニケーションスタイル等） |
| `init.sh` | claude-code-ui と MCP Puppeteer のセットアップスクリプト |
| `scripts/status-line.sh` | statusLine 表示用スクリプト |
| `.gitignore` | 個人データ（セッション履歴等）を除外 |

## 設定の適用範囲

`~/.claude` にクローンした本リポジトリが Global 設定（`~/.claude/settings.json`）として機能する。<br>
全プロジェクトに自動適用されるため、プロジェクト毎に設定ファイルを作る必要がない。

Claude Code は以下の優先順位で設定を読み込み、後勝ちでディープマージする:

```text
優先度（低） ~/.claude/settings.json           — Global設定（このリポジトリ）
           .claude/settings.json             — Project設定（チーム共有）
優先度（高） .claude/settings.local.json       — Local設定（個人用、gitignore推奨）
```

statusLine の `settings:` 行で、現在適用されている設定ファイルを確認できる:

| 構成 | statusLine 表示 |
|---|---|
| Global設定のみ | `settings: ~/.claude/settings.json` |
| Global + Project設定 | `settings: ~/.claude/settings.json < {workspace}/.claude/settings.json` |
| Global + Local設定 | `settings: ~/.claude/settings.json < {workspace}/.claude/settings.local.json` |
| Global + Project + Local設定 | `settings: ~/.claude/settings.json < {workspace}/.claude/settings.json < {workspace}/.claude/settings.local.json` |

特定のプロジェクトだけ設定を変えたい場合のみ、Project設定やLocal設定を追加すればよい。

## カスタマイズ

### 確認プロンプトの無効化

`~/.claude/settings.json` の `permissions.allow` から `AskUserQuestion` を削除すると、Claudeが確認なしで作業を進める。<br>
予期しない変更が発生する可能性があるため、信頼できるタスクのみで使用すること。

### ブロックコマンドの変更

ブロック対象は `~/.claude/settings.json` の `permissions.deny` に定義されている。<br>
追加・削除する場合は `permissions.deny` を直接編集する。

## トラブルシューティング

### `/mcp` で `puppeteer` が表示されない

1. Claude Code CLI と npm が両方インストールされているか確認
2. `bash init.sh` を再実行
3. 新しいセッションを起動（`claude -r` ではなく `claude`）

### Global設定（本リポジトリの設定）が反映されない

statusLine の `settings:` 行で、`~/.claude/settings.json` が表示されているか確認する。<br>
プロジェクト内に `.claude/settings.json` や `.claude/settings.local.json` がある場合、そちらが優先されて Global 設定が上書きされる。<br>
プロジェクト固有の設定を削除するか、Global 設定の内容をプロジェクト設定にコピーして対応する。

