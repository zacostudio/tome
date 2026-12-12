# tome コマンド (CLI)

この章では、ターミナルから `tome` コマンドで Tome のノート、ファイル、カンバンボード、ワークフローなどを扱う方法を説明します。

`tome` コマンドは、人がターミナルで使うことも、AI エージェントが使うこともできます。この章の例に出てくる名前と id はすべて架空のものです。

## インストール

1. Tome を開きます。
2. メニューバーから **Tome** > **CLIコマンドをインストール** を選びます。
3. インストール完了の通知が表示されたら、ターミナルを開き直します。
4. ターミナルで `tome --version` を実行し、バージョンが表示されることを確認します。

削除するには **Tome** > **CLIコマンドをアンインストール** を選びます。このメニューは macOS のアプリメニューにあります。

アプリの中でも説明を読めます。**ヘルプ** メニューの **CLIガイド** と **CLIリファレンス** を選びます。

## 基本的な使い方

```sh
tome .                      # 現在のフォルダをプロジェクトとして開きます
tome ~/work/sample-site     # そのフォルダをプロジェクトとして開きます
tome --help                 # コマンドの一覧を表示します
tome notes create --help    # 1 つのコマンドの詳しい説明を表示します
tome --version              # バージョンを表示します
```

- `tome <フォルダ>` は、そのフォルダを起動中の Tome でプロジェクトとして開きます。そのプロジェクトをすでに開いているウィンドウがあれば、そのウィンドウが前面に出ます。
- フォルダ名がコマンド名と同じ場合は、`tome ./notes` のように前に `./` を付けます。
- すべてのコマンドに `-h`、`--help` があります。説明、例、注意点が表示されます。

### プロジェクトを選ぶ `-p`

ほとんどのコマンドは、現在のフォルダのプロジェクトを扱います。別のプロジェクトを扱うには `-p` か `--project` を使います。このオプションは必ずコマンド名の **前に** 書きます。

```sh
tome -p ~/work/sample-site notes list     # 動きます
tome notes list -p ~/work/sample-site     # エラーになります
```

### 出力形式

結果は JSON で出力されます。エラーも JSON で出力され、終了コードは 1 です。そのため `jq` などのツールにつなげて使いやすくなっています。

次のコマンドは JSON ではなく、プレーンテキストで出力されます。この結果は `jq` に渡しません。

- `notes read --raw`
- `notes section`
- `mindmap outline`
- `--json` を付けない `kanban board execute`
- `kanban board instructions get`、`kanban column instructions get`

### アプリの起動が必要なコマンド

ほとんどのコマンドは Tome が起動している必要があります。起動していないと "Tome is not running" エラーになります。

次のコマンドは Tome が起動していなくても使えます。

- `files`、`projects`、`init`、`search`、`review`、`command`
- `doc create --as md`
- `notes html-guide`、`notes sdoc-guide`
- `ai list`、`ai read`

## ノート — `tome notes`

プロジェクトのノートを読み、書き、編集します。ノートは id で扱います。id は `notes list` で取得します。

```sh
tome notes list
tome notes list --group 3f2a-sample-group
tome notes read 9c1e-sample-note
tome notes read 9c1e-sample-note --raw > meeting.md
tome notes create --title "議事録" --content "# 議題"
cat draft.md | tome notes create --title "下書き" --stdin
tome notes update 9c1e-sample-note --title "新しいタイトル"
tome notes delete 9c1e-sample-note
```

| コマンド | 内容 | 主なオプション |
| --- | --- | --- |
| `list` | ノートの一覧を表示します。 | `--group <グループ id>` |
| `read <id>` | ノートを 1 つ表示します。 | `--raw` 本文だけをプレーンテキストで |
| `create` | 新しいノートを作ります。 | `--title`(必須)、`--content`、`--stdin`、`--mode` |
| `update <id>` | タイトルまたは本文全体を置き換えます。 | `--title`、`--content`、`--stdin` |
| `delete <id>` | ノートを削除します。確認せずにすぐ削除します。 | |
| `assign-group <id>` | ノートをグループに入れる、またはグループから外します。 | `--group <グループ id>`、省略するとグループから外します |

- `--mode` は `markdown`(既定)、`code`、`html`、`mindmap`、`sdoc` のいずれかです。モードは作成時にだけ決められます。
- `code` モードで作ったノートはアカウントのサーバーにアップロードされず、このデバイスにだけ残ります。
- `--content` と `--stdin` を両方指定すると、`--stdin` が使われます。
- `update --content` は本文全体を置き換えます。一部だけを直すには `patch` を使います。

### 本文の一部だけを扱う

長いノートで、必要な部分だけを読んだり直したりするときに使います。マークダウンノートで使います。

```sh
tome notes meta 9c1e-sample-note
tome notes toc 9c1e-sample-note
tome notes section 9c1e-sample-note --heading "やること"
tome notes section 9c1e-sample-note --line-range 12:24
tome notes patch 9c1e-sample-note --heading "やること" --content "## やること
- [ ] 資料の整理"
tome notes patch 9c1e-sample-note --append --content "追加のメモ"
tome notes tasks 9c1e-sample-note
tome notes task-toggle 9c1e-sample-note --line 14 --status done
```

| コマンド | 内容 |
| --- | --- |
| `meta <id>` | サイズ、行数、見出しの数、タスクの数などの概要を表示します。 |
| `toc <id>` | 見出しの一覧と行番号を表示します。 |
| `section <id>` | 一部分だけを表示します。`--heading` か `--line-range` のどちらかを使います。 |
| `patch <id>` | 一部分だけを置き換えます。`--heading`、`--line-range`、`--append`、`--prepend` のいずれか 1 つと、`--content` か `--stdin` を使います。 |
| `tasks <id>` | チェックボックスの一覧を表示します。 |
| `task-toggle <id>` | チェックボックスを 1 つ切り替えます。`--line`(必須)、`--status open` または `done` |
| `answers <id>` | sdoc ノートの質問に付いた回答を表示します。 |
| `html-guide` | HTML ノートの書き方の案内を表示します。 |
| `sdoc-guide` | sdoc ノートの書き方の案内を表示します。 |

- `--heading` には `#` を付けず、見出しの文字だけを書きます。大文字と小文字まで正確に一致する必要があります。
- `--line-range` は `開始:終了` の形で書きます。行番号は 1 から数えます。
- `patch --heading` は見出しの行まで置き換えます。見出しを残すには、新しい内容に見出しの行をもう一度入れます。
- HTML ノートや sdoc ノートを作る前に、まず `html-guide`、`sdoc-guide` を読みます。

## マインドマップ — `tome mindmap`

マインドマップのノートを扱います。マインドマップは `notes` コマンドではなく、このコマンドで編集します。

```sh
tome mindmap create --title "旅行の計画"
tome mindmap create --stdin < plan-outline.md
tome mindmap outline 7b2d-sample-map
tome mindmap outline 7b2d-sample-map --format opml > plan.opml
tome mindmap nodes 7b2d-sample-map
tome mindmap add 7b2d-sample-map --parent "旅行の計画" --topic "宿"
tome mindmap rename 7b2d-sample-map --node "宿" --topic "宿の予約"
tome mindmap move 7b2d-sample-map --node n5 --parent n2
tome mindmap remove 7b2d-sample-map --node n5
tome mindmap task-toggle 7b2d-sample-map --node "宿の予約" --status done
```

| コマンド | 内容 | 主なオプション |
| --- | --- | --- |
| `outline <id>` | マインドマップをアウトラインのテキストで表示します。 | `--format markdown`(既定) または `opml` |
| `nodes <id>` | すべてのノードの id と内容を表示します。 | |
| `create` | 新しいマインドマップを作ります。 | `--title`、またはアウトラインのテキストを `--content`・`--stdin` で、`--format` |
| `replace <id>` | マインドマップ全体をアウトラインのテキストで置き換えます。 | `--content`、`--stdin`、`--format`、`--allow-shrink` |
| `add <id>` | ノードを 1 つ追加します。 | `--parent`、`--topic` (どちらも必須) |
| `rename <id>` | ノードの内容を変えます。 | `--node`、`--topic` (どちらも必須) |
| `move <id>` | ノードを別のノードの下に移動します。 | `--node`、`--parent` (どちらも必須) |
| `remove <id>` | ノードとその下をすべて削除します。 | `--node` (必須) |
| `tasks <id>` | タスクのノードと進み具合を表示します。 | |
| `task-toggle <id>` | ノードのチェックボックスを切り替えます。 | `--node`(必須)、`--status open`・`done`・`none` |
| `meta <id>` | ノードの数、深さ、タスクの数などの概要を表示します。 | |

- ノードは、ノード id かノードの内容そのもので指定できます。同じ内容のノードが 2 つある場合は id を使います。
- マインドマップのタイトルは、中央のノードの内容です。タイトルを変えるには、中央のノードを `rename` します。
- `replace` でノードの数が半分未満に減る場合は拒否されます。本当に置き換えるときは `--allow-shrink` を付けます。
- 中央のノードは移動も削除もできません。

## グループ — `tome groups`

ノートを入れるグループ(フォルダ)を扱います。

```sh
tome groups list
tome groups add --name "会議" --color "#3a86ff"
tome groups add --name "2026" --parent-id 3f2a-sample-group
tome groups update 3f2a-sample-group --name "定例会議"
tome groups update 8d4c-sample-group --clear-parent
tome groups delete 8d4c-sample-group
```

| コマンド | 内容 | 主なオプション |
| --- | --- | --- |
| `list` | グループの一覧と id を表示します。 | |
| `add` | グループを作ります。 | `--name`(必須)、`--color`、`--icon`、`--parent-id` |
| `update <id>` | グループを変更します。 | `--name`、`--color`、`--icon`、`--parent-id`、`--clear-parent` |
| `delete <id>` | グループを削除します。確認せずにすぐ削除します。 | |
| `reassert` | このデバイスのグループ構成とノートの場所を、最新の状態として改めて伝えます。 | `--status` |

- `--color` を省略すると既定の色が、`--icon` を省略するとフォルダの絵文字が使われます。
- `reassert` は、サーバー上のノートの整理が崩れていて、このデバイスの整理が正しいときに使います。ログインが必要です。

## ドキュメントを作る — `tome doc`

マークダウンファイルかノートを 1 つ作ります。

```sh
tome doc create --as md --path docs/guide.md --content "# 案内"
tome doc create --as md --path docs/guide.md --file draft.md --force
tome doc create --as note --title "議事録" --group-name "会議" --stdin < notes.md
```

- `--as` は `md` か `note` のどちらかです。必ず指定します。
- `--as md` はプロジェクトフォルダの中にファイルを作ります。`--path` はプロジェクトからの相対パスです。同じファイルがある場合は、`--force` を付けたときだけ上書きします。
- `--as note` はマークダウンノートを作ります。`--title` が必要です。グループは `--group-id` か `--group-name` で選びます。
- 本文は `--content`、`--stdin`、`--file` のうち、ちょうど 1 つで渡します。

## ファイル — `tome files`

Tome に登録されたプロジェクトの中のファイルを読み書きします。パスは必ず絶対パスで書きます。

```sh
tome files list ~/work/sample-site
tome files list ~/work/sample-site --type image
tome files read ~/work/sample-site/README.md
tome files write ~/work/sample-site/docs/new.md --content "# 新しいドキュメント"
tome files update ~/work/sample-site/docs/new.md --stdin < new.md
```

| コマンド | 内容 | 主なオプション |
| --- | --- | --- |
| `list <フォルダ>` | フォルダの中のファイルをすべて表示します。 | `--type image`・`video`・`audio`・`office`・`file` |
| `read <ファイル>` | テキストファイルを読みます。 | |
| `write <ファイル>` | 新しいファイルを作ります。すでにある場合は拒否されます。 | `--content`、`--stdin` |
| `update <ファイル>` | 既存のファイルを上書きします。 | `--content`、`--stdin` |

- 隠しファイルと `.gitignore` に含まれるファイルは一覧から除かれます。
- `write` は親フォルダを作りません。フォルダが先に存在している必要があります。

## プロジェクト — `tome projects`、`tome init`

Tome が把握しているプロジェクトの一覧を扱います。`files` と `search` は、この一覧にあるフォルダだけを扱います。

```sh
tome init                         # 現在のフォルダをプロジェクトとして登録します
tome init ~/work/sample-site
tome projects list
tome projects add /Users/me/work/sample-api
tome projects delete /Users/me/work/sample-api
```

- `init` と `projects add` は、同じ一覧にフォルダを登録します。アプリでフォルダを開いても登録されます。
- `init` はフォルダの中に何も作りません。
- `projects add` は絶対パスだけを受け付けます。
- `projects delete` は一覧から外すだけです。フォルダとノートは削除しません。引数には `projects list` の id かフォルダのパスを渡します。

## 検索 — `tome search`

登録されたプロジェクトから、ファイル名とプロジェクト名を探します。

```sh
tome search config
tome search "TODO" --content --scope files
tome search sample --scope projects --limit 5
```

- 大文字と小文字を区別せず、文字列が含まれているかどうかだけを見ます。
- `--scope` は `files` か `projects` です。省略すると両方を探します。
- `--content` を付けると、ファイルの内容まで探します。
- `--limit` は結果の数の上限です。既定は 20 です。
- ノートは探しません。

## ファイルを開く — `tome open`

ファイルを Tome の読み取り専用タブで開きます。

```sh
tome open README.md
tome open ~/Downloads/diagram.png
```

- 相対パスも使えます。登録されたプロジェクトの外にあるファイルも開けます。
- 同じファイルをもう一度開くと、すでに開いているタブに移動します。
- フォルダは開けません。
- macOS と Linux で使えます。

## カンバン — `tome kanban`

カンバンのボード、列、カードを扱います。`board`、`column`、`card` の 3 つのまとまりがあります。

### ボード

```sh
tome kanban board list
tome kanban board get b1-sample-board
tome kanban board create --title "リリース準備" --color "#3B82F6"
tome kanban board update b1-sample-board --title "0.3 リリース準備"
tome kanban board template --title "リリースボードの仕様"
tome kanban board setup --note 9c1e-sample-note
tome kanban board execute --title "リリース準備"
tome kanban board instructions set b1-sample-board --file board-rules.md
```

| コマンド | 内容 |
| --- | --- |
| `list` | ボードの一覧を表示します。 |
| `get <id>` | ボードと列、カードをまとめて表示します。列 id とカード id はここで取得します。 |
| `create` | 空のボードを作ります。`--title`(必須)、`--icon`、`--color` |
| `update <id>` | ボードのタイトル、アイコン、色を変更します。 |
| `delete <id>` | ボードと、その中の列とカードをすべて削除します。確認しません。 |
| `template` | ボード仕様の下書きが入ったノートを作ります。`--title`(必須)、`--board-title`、`--icon`、`--color`、`--group` |
| `setup` | 仕様からボードを作ります。`--note <ノート id>` か `--file <ファイル>` のどちらか |
| `execute` | ボードのルールとカードを、AI に渡す 1 つのテキストにまとめます。`--id` か `--title` のどちらか、`--json` |
| `instructions get <id>` | ボードの AI 指示を表示します。 |
| `instructions set <id>` | ボードの AI 指示を変更します。`--content`、`--stdin`、`--file` のいずれか |
| `instructions clear <id>` | ボードの AI 指示を空にします。 |

仕様からボードを作るときは、`template` で下書きを作り、ノートで編集してから `setup` を実行します。`setup` は実行するたびに新しいボードを作ります。

### 列

```sh
tome kanban column add --board b1-sample-board --title "レビュー"
tome kanban column update c3-sample-column --tone review
tome kanban column upsert --board b1-sample-board --title "完了" --tone done
tome kanban column reorder --board b1-sample-board --order "c1,c2,c3"
```

| コマンド | 内容 |
| --- | --- |
| `add` | ボードの右端に列を追加します。`--board`、`--title` (どちらも必須) |
| `update <id>` | 列のタイトルか tone を変更します。`--title`、`--tone` |
| `delete <id>` | 列と、その中のカードを削除します。確認しません。 |
| `reorder` | 列の順番を変えます。`--board`、`--order` (どちらも必須) |
| `upsert` | 同じタイトルの列があればその列を、なければ新しい列を返します。`--board`、`--title`、`--tone` |
| `instructions get`・`set`・`clear <id>` | 列の AI 指示を表示、変更、空にします。 |

tone は `default`、`backlog`、`progress`、`review`、`done` のいずれかです。`add` で作った列は常に `default` です。

### カード

```sh
tome kanban card add --column c1-sample-column --title "ドキュメント整理" --description "下書きのレビュー"
tome kanban card update k7-sample-card --labels "urgent:high,docs:design" --due-date 2026-12-31
tome kanban card move k7-sample-card --to-column c3-sample-column
tome kanban card set-link k7-sample-card --external-id "https://example.com/page"
tome kanban card find --board b1-sample-board --external-source url --external-id "https://example.com/page"
tome kanban card append-description k7-sample-card --block-id my:summary --content "要約"
tome kanban card ai-request add k7-sample-card --content "要約を書いてください"
```

| コマンド | 内容 |
| --- | --- |
| `add` | 列のいちばん下にカードを追加します。`--column`、`--title` (どちらも必須)、`--description`、`--stdin` |
| `update <id>` | カードのタイトル、説明、ラベル、期限を変更します。`--labels`、`--clear-labels`、`--due-date`、`--clear-due-date` |
| `delete <id>` | カードを削除します。確認しません。 |
| `move <id>` | カードを移動します。`--to-column`(必須)、`--before <カード id>` |
| `find` | 外部リンクでカードを探します。`--board`、`--external-source`、`--external-id` (すべて必須) |
| `set-link <id>` | カードに外部リンクを付けます。`--source`、`--external-id`、`--clear` |
| `append-description <id>` | 説明の中の名前付きブロックを追加、または置き換えます。`--block-id`(必須)、`--content`、`--stdin` |
| `ai-request list`・`add <カード id>` | カードの AI リクエストを表示、または追加します。 |
| `ai-request update-status`・`update-content`・`delete <リクエスト id>` | AI リクエストの状態か内容を変更、または削除します。 |

- ラベルは `名前:tone` をカンマでつないで書きます。tone は `high`、`med`、`low`、`design`、`bug`、`feature` のいずれかです。
- 期限は `YYYY-MM-DD` の形で書きます。
- AI リクエストの状態は `pending`、`in_progress`、`completed`、`cancelled` のいずれかです。
- `card add` の `-c` は `--column` です。`--content` ではありません。

## ワークフロー — `tome workflow`

ワークフローを作り、編集し、実行します。

```sh
tome workflow list
tome workflow get w1-sample-flow
tome workflow catalog
tome workflow create --name "朝の整理"
tome workflow node add --workflow w1-sample-flow --kind output.toast --x 100 --y 80
tome workflow edge add --workflow w1-sample-flow --source-node n-a --source-port out --target-node n-b --target-port in
tome workflow run w1-sample-flow
tome workflow runs list w1-sample-flow
tome workflow runs get r9-sample-run
tome workflow bundle export w1-sample-flow > morning.json
tome workflow bundle import --file morning.json
```

| コマンド | 内容 |
| --- | --- |
| `list` | ワークフローの一覧を表示します。 |
| `get <id>` | ワークフローのノードと接続をすべて表示します。 |
| `catalog` | 使えるノードの種類と、そのポートと設定を表示します。`--kind` で 1 つだけ表示できます。 |
| `create` | 空のワークフローを作ります。`--name`(必須)、`--description`、`--group` |
| `update <id>` | 名前、説明、グループを変更します。 |
| `delete <id>` | ワークフローを削除します。 |
| `duplicate <id>` | ワークフローを複製します。`--target-scope` |
| `run <id>` | ワークフローを実行します。終わるまで待たずに、実行 id を返します。 |
| `cancel <実行 id>` | 実行中のワークフローを止めます。 |
| `runs list <id>` | 実行履歴を表示します。`--limit` |
| `runs get <実行 id>` | 1 回の実行の詳しい結果を表示します。 |
| `node add` | ノードを追加します。`--workflow`、`--kind`、`--x`、`--y` (すべて必須)、`--config` |
| `node update <id>` | ノードの位置か設定を変更します。`--x`、`--y`、`--config` |
| `node delete <id>` | ノードを削除します。つながっている接続も一緒に削除されます。 |
| `edge add` | 2 つのノードのポートをつなぎます。`--workflow`、`--source-node`、`--source-port`、`--target-node`、`--target-port` |
| `edge delete <id>` | 接続を削除します。 |
| `setup` | ノートかファイルの仕様から、新しいワークフローを作ります。`--note` か `--file` |
| `bundle export <id>` | ワークフローを JSON で書き出します。 |
| `bundle import` | JSON から新しいワークフローを作ります。`--file` か `--stdin` |

- ほとんどのコマンドで `--scope project`(既定) か `--scope templates` を使えます。サイドバーにある 2 つのワークフロー一覧に対応します。
- `--kind` に使える値は、`tome workflow catalog` と `tome workflow node --help` に表示されます。
- 負の座標は `--x=-100` のように `=` でつなげて書きます。
- 一部のノードの種類は、アプリでしか追加・実行できません。そのようなノードを含むワークフローはアプリで扱います。
- 同じワークフローは一度に 1 つだけ実行されます。

## スクリーンショット — `tome capture`

画面を撮影して PNG で保存します。macOS でだけ使え、画面収録の許可が必要です。

```sh
tome capture check-permission
tome capture open-settings
tome capture region --output shot.png
tome capture window --clipboard
tome capture fullscreen
tome capture app Safari --output safari.png
```

| コマンド | 内容 |
| --- | --- |
| `region` | マウスでドラッグした四角形の範囲を撮影します。 |
| `window` | クリックしたウィンドウを撮影します。 |
| `fullscreen` | すべてのモニターを 1 枚に撮影します。 |
| `app <アプリ名>` | そのアプリのいちばん大きいウィンドウを撮影します。手の操作が要らないので、スクリプトで使えます。 |
| `check-permission` | 画面収録の許可があるかどうかを確認します。 |
| `open-settings` | システム設定の、画面収録の許可の画面を開きます。 |

- 撮影した画像は Tome のキャプチャ保管場所に保存され、そのパスが結果として出力されます。
- `--output <パス>` を付けると、そのパスにもコピーします。同じファイルがあれば上書きします。
- `--clipboard` を付けると、クリップボードにも入れます。
- `--output` と `--clipboard` は同時に使いません。
- `app` の名前は、メニューバーに表示される名前と大文字と小文字まで一致する必要があります。たとえば `Finder`、`Safari` です。
- `region` や `window` で `Esc` を押すとキャンセルされます。このときもエラーではなく、`"cancelled": true` という結果が出力されます。

## AI チャット — `tome ai`

右サイドバーの AI チャットをターミナルから使います。ターミナルから送った会話も、そのままサイドバーに表示されます。

```sh
tome ai list --limit 5
tome ai read --last --raw
tome ai ask "今日のやることを整理して"
tome ai ask --last "もう少し短く" --raw
cat long-question.md | tome ai ask -
tome ai approve s1-sample-session --allow
tome ai inbox --wait
tome ai reply q4-sample-request "作業を終えました"
```

| コマンド | 内容 | 主なオプション |
| --- | --- | --- |
| `list` | 保存された会話の一覧を表示します。 | `--limit` |
| `read [id]` | 会話を 1 つ表示します。 | `--last`、`--raw` |
| `ask <質問>` | 質問を送り、回答を待ちます。 | `--session`、`--last`、`--model`、`--timeout`、`--raw` |
| `approve <会話 id>` | 許可を待っているツールの実行に応答します。 | `--allow` または `--deny` |
| `inbox` | AI が Claude Code に任せた、まだ応答していない作業を表示します。 | `--wait`、`--timeout` |
| `reply <リクエスト id> <結果>` | 任された作業に結果を返します。 | `--timeout`、`--raw` |

- 質問や結果の位置に `-` を書くと、標準入力から読み込みます。
- `--timeout` の既定は 300 秒です。時間が過ぎても、会話はサイドバーで続きます。
- ターミナルから `--allow` で許可できるツールは、ノート、Web、Claude Code に任せる、の 3 つだけです。それ以外はアプリのサイドバーで許可します。
- まとめてすべてを許可する方法はありません。

## ターミナルの pane — `tome pane`

Tome のターミナルの中で pane を分割し、別の pane にコマンドを送ります。Tome のターミナルの中でだけ使えます。macOS と Linux で使えます。

```sh
tome pane list
tome pane split --direction horizontal
tome pane exec p2-sample-pane "npm test"
tome pane wait p2-sample-pane --timeout 600
tome pane output p2-sample-pane --lines 100
tome pane focus p2-sample-pane
tome pane equalize
tome pane close p2-sample-pane
```

| コマンド | 内容 |
| --- | --- |
| `list` | 現在のタブの pane の一覧と id を表示します。 |
| `split` | 現在の pane を分割します。`--direction vertical`(既定、横に) または `horizontal`(下に) |
| `exec <pane id> <コマンド>` | 別の pane にコマンドを入力します。終わるまで待ちません。 |
| `wait <pane id>` | その pane のコマンドが終わるまで待ち、終了コードを表示します。`--timeout`(既定 60 秒) |
| `output <pane id>` | その pane の最後の出力を表示します。`--lines`(既定 50 行) |
| `focus <pane id>` | キーボード入力をその pane に移します。 |
| `close <pane id>` | その pane を閉じます。確認しません。 |
| `equalize` | すべての pane のサイズを同じにそろえます。 |

`exec` のコマンドに空白が含まれる場合は、引用符で囲んで 1 つにまとめます。

## いま見ているタブ — `tome context`

Tome でいま前面にあるタブの内容を JSON で表示します。ノートやコードエディターなら、保存していない内容まで出力されます。macOS と Linux で使えます。

```sh
tome context
```

## Redmine の AI 実行一覧 — `tome tasks`

Redmine チケットの **AI で実行** が、いまどのフォルダで動いているかを表示します。複数の実行が同じフォルダで重ならないかを確認するときに使います。macOS と Linux で使えます。

```sh
tome tasks list
tome tasks list --json
```

終わった実行も一緒に表示されます。実行中のものが先に表示されます。

## Claude Code 関連のコマンド

### `tome command`

Claude Code のプロジェクト用 slash command ファイルを作ります。アプリが起動していなくても使えます。

```sh
tome command create --name review --content "変更されたコードをレビューしてください。"
tome command create --name release --file release-prompt.md --target ~/work/sample-site --force
```

- `--name review` で作ると、Claude Code で `/review` として使えます。
- `--target` はプロジェクトフォルダです。省略すると現在のフォルダです。
- 本文は `--content`、`--stdin`、`--file` のうち、ちょうど 1 つで渡します。
- 同じ名前がある場合は、`--force` を付けたときだけ上書きします。

### `tome memory`

Claude Code のプロジェクト memory を Tome のノートにアップロード、またはノートからダウンロードします。チームメンバーの間で memory を共有するときに使います。

```sh
tome memory push
tome memory pull --group "Claude Memory"
```

- `push` は memory ファイルを 1 つずつノートとしてアップロードします。既定のグループ名は `Claude Memory` です。
- `pull` はグループのノートを memory ファイルとして受け取ります。同じ名前のファイルがすでにある場合は上書きせず、`.merged.md` ファイルとして別に受け取ります。
- `--from` で、どのプロジェクトの memory を使うかを決めます。省略すると現在のフォルダです。

### `tome scenario`

AI エージェントが埋めるシナリオノートのひな形を作ります。

```sh
tome scenario generate --count 3 --scope app/checkout --topic checkout --prompt "注文の流れを検証"
```

- `--count` の数だけノートを作ります。既定は 1 つです。
- `--group` はグループ名です。既定は `Scenarios` です。
- `--scope` はプロジェクトからの相対フォルダパスです。glob パターンは使いません。

### `tome review`

コードレビューの前に、変更されたファイルのシンボルとその呼び出し箇所を集めます。そのあと LLM に送って意見をもらいます。アプリが起動していなくても使えます。

```sh
tome review server/main.rs --stage enumerate
tome review web/app.ts web/util.ts --root ~/work/sample-site
```

- 最初はオフになっています。[設定 > 連携](16-settings.md#連携) の **LLM バックエンド** で **レビュー CLI を使う** をオンにすると使えます。
- Rust と TypeScript・JavaScript のファイルを扱います。
- `--stage enumerate` は呼び出し箇所を集めるだけで、LLM には送りません。
- `--model` で使うモデルを選びます。省略すると、設定で選んだモデルを使います。
- `--detail` を付けると、集めた資料がすべて出力されます。

[目次に戻る](README.md)
