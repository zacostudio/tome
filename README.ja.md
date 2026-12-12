<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="Tome アイコン" />
</p>

<h1 align="center">Tome</h1>

<p align="center">
  <strong>AI搭載の開発者向け統合ワークスペース</strong>
</p>

<p align="center">
  ノート作成、コード編集、ターミナル、Git、プロジェクト管理を一つのプライバシー重視のワークスペースに統合したローカルファーストのデスクトップアプリケーションです。
</p>

<p align="center">
  <a href="README.md">English</a> &middot;
  <a href="README.ko.md">한국어</a>
</p>

---

## スクリーンショット

<p align="center">
  <img src="assets/screenshot-notes.png" width="100%" alt="Tome のノートワークスペース" /><br />
  <em>ノート &mdash; プロジェクトノートと共有ノートを一つのリストで、ショートカット中心のスタート画面</em>
</p>

<p align="center">
  <img src="assets/screenshot-claude-code.png" width="100%" alt="Tome 内で実行中の Claude Code セッション" /><br />
  <em>Claude Code &mdash; エージェントセッションをワークスペース内で実行し、サイドバーで切り替え</em>
</p>

<p align="center">
  <img src="assets/screenshot-terminal.png" width="100%" alt="Claude Code と内蔵ターミナルを並べた画面" /><br />
  <em>分割レイアウト &mdash; Claude Code セッションと内蔵ターミナルを一つのウィンドウに並べて表示</em>
</p>

## 主な機能

### エディタ

- GFMテーブル、mermaidダイアグラム、シンタックスハイライト対応の**マークダウンエディタ**
- 100以上の言語のLSPサポート付き**コードエディタ**
- **分割ペイン編集** — 複数のファイルを横並びで表示・編集
- **下書きシステム** — 元のファイルを上書きせずに作業中の内容を自動保存

### ターミナル

- マルチペイン分割（水平/垂直）対応の**内蔵ターミナル**
- ペインごとのプロセス実行と出力キャプチャ
- 切り離し可能なポップアップターミナルウィンドウ

### Git統合

- ステージング/アンステージングセクション付きVS Codeスタイルのgitパネル
- ブランチ切り替え、スタッシュ管理、差分ビューア

### ノート＆ナレッジ管理

- 無制限のネストが可能な階層グループツリー
- グループ間のドラッグ＆ドロップ整理
- プロジェクトスコープと共有（グローバル）ノートストア
- すべてのコンテンツタイプに対する全文検索

### プロジェクト管理

- プロジェクトごとの分離を備えたマルチプロジェクトワークスペース
- Gitステータスインジケーター付きファイルブラウザ
- Redmine統合 — イシュー、タイムトラッキング、添付ファイル
- カレンダーとToDo管理

### AIアシスタント

- 組み込みAI統合（Claude、OpenAI）
- コンテキスト対応コンテンツ処理

### セキュリティとプライバシー

- **ローカルファースト** — すべてのデータがユーザーのマシンに保存
- **暗号化されたローカルデータベース**（SQLCipher、AES-256）
- テレメトリなし、クラウド同期不要

### その他の機能

- **メールクライアント**（IMAP/SMTP）
- **CLI** — 自動化とスクリプティング対応
- セッション永続化付き**マルチウィンドウワークスペース**
- デルタアップデート対応の**自動アップデーター**
- **多言語対応** — 英語、韓国語、日本語

## ユーザーマニュアル

機能ごとの使い方を画面つきで説明しています: **[ユーザーマニュアル](docs/manual/ja/README.md)**。[한국어](docs/manual/ko/README.md)、[English](docs/manual/en/README.md) もあります。

## 対応プラットフォーム

| プラットフォーム | フォーマット |
|-----------------|-------------|
| macOS | `.dmg` |
| Windows | `.msi` / `.exe` |
| Linux | `.AppImage` / `.deb` |

[リリース](https://github.com/zacostudio/tome/releases)ページからダウンロードしてください。

## ライセンス

Copyright (c) Zaco Studio. All rights reserved.
