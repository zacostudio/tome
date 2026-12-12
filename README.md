<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="Tome icon" />
</p>

<h1 align="center">Tome</h1>

<p align="center">
  <strong>AI-powered integrated workspace for developers</strong>
</p>

<p align="center">
  A local-first desktop application that unifies note-taking, code editing, terminal, git, and project management into a single privacy-respecting workspace.
</p>

<p align="center">
  <a href="README.ko.md">한국어</a> &middot;
  <a href="README.ja.md">日本語</a>
</p>

---

## Screenshots

<p align="center">
  <img src="assets/screenshot-notes.png" width="100%" alt="Tome note workspace" /><br />
  <em>Notes &mdash; project and shared notes in one list, with a keyboard-driven start screen</em>
</p>

<p align="center">
  <img src="assets/screenshot-claude-code.png" width="100%" alt="Claude Code session inside Tome" /><br />
  <em>Claude Code &mdash; agent sessions run inside the workspace and are switched from the sidebar</em>
</p>

<p align="center">
  <img src="assets/screenshot-terminal.png" width="100%" alt="Claude Code and the built-in terminal side by side" /><br />
  <em>Split layout &mdash; a Claude Code session and the built-in terminal side by side in one window</em>
</p>

## Key Features

### Editor

- **Markdown editor** with live preview, GFM tables, mermaid diagrams, and syntax highlighting
- **Code editor** with LSP support for 100+ languages
- **Split pane editing** — view and edit multiple files side by side
- **Draft system** — auto-saves work in progress without overwriting the original

### Terminal

- **Built-in terminal** with multi-pane splits (horizontal/vertical)
- Per-pane process execution and output capture
- Detachable popup terminal window

### Git Integration

- VS Code-style git panel with staged/unstaged sections
- Branch switching, stash management, and diff viewer

### Note & Knowledge Management

- Hierarchical group trees with unlimited nesting
- Drag-and-drop organization across groups
- Project-scoped and shared (global) note stores
- Full-text search across all content types

### Project Management

- Multi-project workspace with per-project isolation
- File browser with git status indicators
- Redmine integration — issues, time tracking, attachments
- Calendar and todo management

### AI Assistance

- Built-in AI integration (Claude, OpenAI)
- Context-aware content processing

### Security & Privacy

- **Local-first** — all data stored on your machine
- **Encrypted local databases** (SQLCipher, AES-256)
- No telemetry, no cloud sync required

### Additional Features

- **Email client** (IMAP/SMTP)
- **CLI** for automation and scripting
- **Multi-window workspaces** with session persistence
- **Auto-updater** with delta updates
- **Internationalization** — English, Korean, Japanese

## User Manual

A step-by-step guide to every feature, with screenshots: **[User Manual](docs/manual/en/README.md)**. Also in [한국어](docs/manual/ko/README.md) and [日本語](docs/manual/ja/README.md).

## Supported Platforms

| Platform | Format |
|----------|--------|
| macOS | `.dmg` |
| Windows | `.msi` / `.exe` |
| Linux | `.AppImage` / `.deb` |

Download from the [Releases](https://github.com/zacostudio/tome/releases) page.

## License

Copyright (c) Zaco Studio. All rights reserved.
