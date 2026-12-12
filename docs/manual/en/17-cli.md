# The tome command (CLI)

This chapter explains how to work with Tome's notes, files, kanban boards, workflows and more from a terminal with the `tome` command.

People can use the `tome` command in a terminal, and so can AI agents. All names and ids in this chapter's examples are made up.

## Installing

1. Open Tome.
2. Choose **Tome** > **Install CLI Command** in the menu bar.
3. When a notice says the installation is finished, reopen your terminal.
4. Run `tome --version` in the terminal and check that a version is printed.

To remove it, choose **Tome** > **Uninstall CLI Command**. This item is in the macOS app menu.

You can also read the documentation inside the app. Choose **CLI Guide** or **CLI Reference** from the **Help** menu.

## Basic usage

```sh
tome .                      # open the current folder as a project
tome ~/work/sample-site     # open that folder as a project
tome --help                 # list the commands
tome notes create --help    # show the details of one command
tome --version              # show the version
```

- `tome <folder>` opens that folder as a project in the running Tome. If a window already has that project open, that window comes to the front.
- If a folder name is the same as a command name, add `./` in front, as in `tome ./notes`.
- Every command has `-h` and `--help`. They show a description, examples and things to watch out for.

### Choosing a project with `-p`

Most commands work on the project of the current folder. To work on another project, use `-p` or `--project`. This option must come **before** the command name.

```sh
tome -p ~/work/sample-site notes list     # works
tome notes list -p ~/work/sample-site     # error
```

### Output format

Results are printed as JSON. Errors are JSON too, with exit code 1. This makes it easy to pipe results into tools such as `jq`.

These commands print plain text, not JSON. Do not pipe their output into `jq`.

- `notes read --raw`
- `notes section`
- `mindmap outline`
- `kanban board execute` without `--json`
- `kanban board instructions get`, `kanban column instructions get`

### Commands that need the app running

Most commands need Tome to be running. If it is not, you get a "Tome is not running" error.

These commands work even when Tome is not running.

- `files`, `projects`, `init`, `search`, `review`, `command`
- `doc create --as md`
- `notes html-guide`, `notes sdoc-guide`
- `ai list`, `ai read`

## Notes — `tome notes`

Read, write and edit the project's notes. Notes are addressed by id. Get ids with `notes list`.

```sh
tome notes list
tome notes list --group 3f2a-sample-group
tome notes read 9c1e-sample-note
tome notes read 9c1e-sample-note --raw > meeting.md
tome notes create --title "Meeting notes" --content "# Agenda"
cat draft.md | tome notes create --title "Draft" --stdin
tome notes update 9c1e-sample-note --title "New title"
tome notes delete 9c1e-sample-note
```

| Command | What it does | Main options |
| --- | --- | --- |
| `list` | Lists notes. | `--group <group id>` |
| `read <id>` | Shows one note. | `--raw` prints only the body as plain text |
| `create` | Creates a new note. | `--title` (required), `--content`, `--stdin`, `--mode` |
| `update <id>` | Replaces the title or the whole body. | `--title`, `--content`, `--stdin` |
| `delete <id>` | Deletes a note right away, without asking. | |
| `assign-group <id>` | Puts a note into a group or takes it out. | `--group <group id>`; leave it out to remove the note from its group |

- `--mode` is one of `markdown` (default), `code`, `html`, `mindmap` and `sdoc`. The mode can be set only when creating.
- Notes created in `code` mode are not uploaded to the account server. They stay on this device only.
- If you give both `--content` and `--stdin`, `--stdin` is used.
- `update --content` replaces the whole body. To change only part of it, use `patch`.

### Working with part of a note

Use these to read and edit only the parts you need in a long note. They work on Markdown notes.

```sh
tome notes meta 9c1e-sample-note
tome notes toc 9c1e-sample-note
tome notes section 9c1e-sample-note --heading "To do"
tome notes section 9c1e-sample-note --line-range 12:24
tome notes patch 9c1e-sample-note --heading "To do" --content "## To do
- [ ] Organize materials"
tome notes patch 9c1e-sample-note --append --content "Extra memo"
tome notes tasks 9c1e-sample-note
tome notes task-toggle 9c1e-sample-note --line 14 --status done
```

| Command | What it does |
| --- | --- |
| `meta <id>` | Shows a summary such as size, line count, heading count and task count. |
| `toc <id>` | Shows the headings and their line numbers. |
| `section <id>` | Shows one part only. Use either `--heading` or `--line-range`. |
| `patch <id>` | Replaces one part only. Use one of `--heading`, `--line-range`, `--append` or `--prepend`, plus `--content` or `--stdin`. |
| `tasks <id>` | Lists the checkboxes. |
| `task-toggle <id>` | Changes one checkbox. `--line` (required), `--status open` or `done` |
| `answers <id>` | Shows the answers given to questions in an sdoc note. |
| `html-guide` | Shows the guide for writing HTML notes. |
| `sdoc-guide` | Shows the guide for writing sdoc notes. |

- In `--heading`, write only the heading text, without `#`. It must match exactly, including case.
- Write `--line-range` as `start:end`. Line numbers start at 1.
- `patch --heading` also replaces the heading line. Include the heading line again in the new content to keep the heading.
- Before creating an HTML or sdoc note, read `html-guide` or `sdoc-guide` first.

## Mind maps — `tome mindmap`

Works with mind map notes. Mind maps are edited with this command, not with `notes`.

```sh
tome mindmap create --title "Trip plan"
tome mindmap create --stdin < plan-outline.md
tome mindmap outline 7b2d-sample-map
tome mindmap outline 7b2d-sample-map --format opml > plan.opml
tome mindmap nodes 7b2d-sample-map
tome mindmap add 7b2d-sample-map --parent "Trip plan" --topic "Lodging"
tome mindmap rename 7b2d-sample-map --node "Lodging" --topic "Book lodging"
tome mindmap move 7b2d-sample-map --node n5 --parent n2
tome mindmap remove 7b2d-sample-map --node n5
tome mindmap task-toggle 7b2d-sample-map --node "Book lodging" --status done
```

| Command | What it does | Main options |
| --- | --- | --- |
| `outline <id>` | Shows the mind map as outline text. | `--format markdown` (default) or `opml` |
| `nodes <id>` | Shows the id and text of every node. | |
| `create` | Creates a new mind map. | `--title`, or outline text with `--content`/`--stdin`, `--format` |
| `replace <id>` | Replaces the whole mind map with outline text. | `--content`, `--stdin`, `--format`, `--allow-shrink` |
| `add <id>` | Adds one node. | `--parent`, `--topic` (both required) |
| `rename <id>` | Changes a node's text. | `--node`, `--topic` (both required) |
| `move <id>` | Moves a node under another node. | `--node`, `--parent` (both required) |
| `remove <id>` | Deletes a node and everything under it. | `--node` (required) |
| `tasks <id>` | Shows task nodes and their progress. | |
| `task-toggle <id>` | Changes a node's checkbox. | `--node` (required), `--status open`/`done`/`none` |
| `meta <id>` | Shows a summary such as node count, depth and task count. | |

- You can point to a node by its id or by its exact text. If two nodes have the same text, use the id.
- A mind map's title is the text of its central node. To change the title, `rename` the central node.
- `replace` is refused if it would cut the number of nodes below half. If you really mean it, add `--allow-shrink`.
- The central node cannot be moved or deleted.

## Groups — `tome groups`

Works with the groups (folders) that hold notes.

```sh
tome groups list
tome groups add --name "Meetings" --color "#3a86ff"
tome groups add --name "2026" --parent-id 3f2a-sample-group
tome groups update 3f2a-sample-group --name "Weekly meetings"
tome groups update 8d4c-sample-group --clear-parent
tome groups delete 8d4c-sample-group
```

| Command | What it does | Main options |
| --- | --- | --- |
| `list` | Lists groups and their ids. | |
| `add` | Creates a group. | `--name` (required), `--color`, `--icon`, `--parent-id` |
| `update <id>` | Changes a group. | `--name`, `--color`, `--icon`, `--parent-id`, `--clear-parent` |
| `delete <id>` | Deletes a group right away, without asking. | |
| `reassert` | Announces this device's group structure and note locations again as the latest. | `--status` |

- Without `--color`, the default color is used. Without `--icon`, a folder emoji is used.
- Use `reassert` when the organization of notes on the server got mixed up and this device's organization is the correct one. You must be signed in.

## Creating documents — `tome doc`

Creates one Markdown file or note.

```sh
tome doc create --as md --path docs/guide.md --content "# Guide"
tome doc create --as md --path docs/guide.md --file draft.md --force
tome doc create --as note --title "Meeting notes" --group-name "Meetings" --stdin < notes.md
```

- `--as` is either `md` or `note`. It is required.
- `--as md` creates a file inside the project folder. `--path` is relative to the project. If the file already exists, add `--force` to overwrite it.
- `--as note` creates a Markdown note. It needs `--title`. Choose a group with `--group-id` or `--group-name`.
- Give the body with exactly one of `--content`, `--stdin` or `--file`.

## Files — `tome files`

Reads and writes files inside projects registered in Tome. Paths must be absolute.

```sh
tome files list ~/work/sample-site
tome files list ~/work/sample-site --type image
tome files read ~/work/sample-site/README.md
tome files write ~/work/sample-site/docs/new.md --content "# New document"
tome files update ~/work/sample-site/docs/new.md --stdin < new.md
```

| Command | What it does | Main options |
| --- | --- | --- |
| `list <folder>` | Lists all files in the folder. | `--type image`/`video`/`audio`/`office`/`file` |
| `read <file>` | Reads a text file. | |
| `write <file>` | Creates a new file. Refused if it already exists. | `--content`, `--stdin` |
| `update <file>` | Overwrites an existing file. | `--content`, `--stdin` |

- Hidden files and files listed in `.gitignore` are left out of the list.
- `write` does not create parent folders. The folder must already exist.

## Projects — `tome projects`, `tome init`

Works with the list of projects Tome knows. `files` and `search` only work on folders in this list.

```sh
tome init                         # register the current folder as a project
tome init ~/work/sample-site
tome projects list
tome projects add /Users/me/work/sample-api
tome projects delete /Users/me/work/sample-api
```

- `init` and `projects add` register the folder in the same list. Opening a folder in the app registers it too.
- `init` creates nothing inside the folder.
- `projects add` accepts only absolute paths.
- `projects delete` only removes the folder from the list. It does not delete the folder or notes. Pass an id from `projects list` or a folder path.

## Searching — `tome search`

Searches file names and project names in registered projects.

```sh
tome search config
tome search "TODO" --content --scope files
tome search sample --scope projects --limit 5
```

- It ignores case and only checks whether the text is contained.
- `--scope` is `files` or `projects`. If left out, both are searched.
- Add `--content` to search file contents too.
- `--limit` is the maximum number of results. The default is 20.
- Notes are not searched.

## Opening files — `tome open`

Opens a file in a read-only Tome tab.

```sh
tome open README.md
tome open ~/Downloads/diagram.png
```

- Relative paths work. Files outside registered projects work too.
- Opening the same file again goes to the tab that is already open.
- Folders cannot be opened.
- Works on macOS and Linux.

## Kanban — `tome kanban`

Works with kanban boards, columns and cards. There are three groups: `board`, `column` and `card`.

### Boards

```sh
tome kanban board list
tome kanban board get b1-sample-board
tome kanban board create --title "Release prep" --color "#3B82F6"
tome kanban board update b1-sample-board --title "0.3 release prep"
tome kanban board template --title "Release board spec"
tome kanban board setup --note 9c1e-sample-note
tome kanban board execute --title "Release prep"
tome kanban board instructions set b1-sample-board --file board-rules.md
```

| Command | What it does |
| --- | --- |
| `list` | Lists boards. |
| `get <id>` | Shows a board with its columns and cards at once. Get column ids and card ids here. |
| `create` | Creates an empty board. `--title` (required), `--icon`, `--color` |
| `update <id>` | Changes the board's title, icon and color. |
| `delete <id>` | Deletes the board with all its columns and cards. Does not ask. |
| `template` | Creates a note holding a draft board spec. `--title` (required), `--board-title`, `--icon`, `--color`, `--group` |
| `setup` | Creates a board from a spec. One of `--note <note id>` or `--file <file>` |
| `execute` | Turns the board's rules and cards into one text to give to an AI. One of `--id` or `--title`, `--json` |
| `instructions get <id>` | Shows the board's AI instructions. |
| `instructions set <id>` | Changes the board's AI instructions. One of `--content`, `--stdin` or `--file` |
| `instructions clear <id>` | Empties the board's AI instructions. |

To create a board from a spec, make a draft with `template`, edit it in the note, then run `setup`. Each `setup` run creates a new board.

### Columns

```sh
tome kanban column add --board b1-sample-board --title "Review"
tome kanban column update c3-sample-column --tone review
tome kanban column upsert --board b1-sample-board --title "Done" --tone done
tome kanban column reorder --board b1-sample-board --order "c1,c2,c3"
```

| Command | What it does |
| --- | --- |
| `add` | Adds a column at the right end of the board. `--board`, `--title` (both required) |
| `update <id>` | Changes the column's title or tone. `--title`, `--tone` |
| `delete <id>` | Deletes the column and its cards. Does not ask. |
| `reorder` | Changes the column order. `--board`, `--order` (both required) |
| `upsert` | Returns the column with the same title if there is one, or a new column if not. `--board`, `--title`, `--tone` |
| `instructions get`/`set`/`clear <id>` | Shows, changes and empties the column's AI instructions. |

The tone is one of `default`, `backlog`, `progress`, `review` and `done`. Columns created with `add` are always `default`.

### Cards

```sh
tome kanban card add --column c1-sample-column --title "Tidy up docs" --description "Review the draft"
tome kanban card update k7-sample-card --labels "urgent:high,docs:design" --due-date 2026-12-31
tome kanban card move k7-sample-card --to-column c3-sample-column
tome kanban card set-link k7-sample-card --external-id "https://example.com/page"
tome kanban card find --board b1-sample-board --external-source url --external-id "https://example.com/page"
tome kanban card append-description k7-sample-card --block-id my:summary --content "Summary"
tome kanban card ai-request add k7-sample-card --content "Please write a summary"
```

| Command | What it does |
| --- | --- |
| `add` | Adds a card at the bottom of a column. `--column`, `--title` (both required), `--description`, `--stdin` |
| `update <id>` | Changes the card's title, description, labels and due date. `--labels`, `--clear-labels`, `--due-date`, `--clear-due-date` |
| `delete <id>` | Deletes the card. Does not ask. |
| `move <id>` | Moves the card. `--to-column` (required), `--before <card id>` |
| `find` | Finds a card by its external link. `--board`, `--external-source`, `--external-id` (all required) |
| `set-link <id>` | Attaches an external link to the card. `--source`, `--external-id`, `--clear` |
| `append-description <id>` | Adds or replaces a named section in the description. `--block-id` (required), `--content`, `--stdin` |
| `ai-request list`/`add <card id>` | Shows or adds the card's AI requests. |
| `ai-request update-status`/`update-content`/`delete <request id>` | Changes the status or content of an AI request, or deletes it. |

- Write labels as `name:tone`, separated by commas. The tone is one of `high`, `med`, `low`, `design`, `bug` and `feature`.
- Write due dates as `YYYY-MM-DD`.
- The AI request status is one of `pending`, `in_progress`, `completed` and `cancelled`.
- In `card add`, `-c` means `--column`, not `--content`.

## Workflows — `tome workflow`

Creates, edits and runs workflows.

```sh
tome workflow list
tome workflow get w1-sample-flow
tome workflow catalog
tome workflow create --name "Morning tidy-up"
tome workflow node add --workflow w1-sample-flow --kind output.toast --x 100 --y 80
tome workflow edge add --workflow w1-sample-flow --source-node n-a --source-port out --target-node n-b --target-port in
tome workflow run w1-sample-flow
tome workflow runs list w1-sample-flow
tome workflow runs get r9-sample-run
tome workflow bundle export w1-sample-flow > morning.json
tome workflow bundle import --file morning.json
```

| Command | What it does |
| --- | --- |
| `list` | Lists workflows. |
| `get <id>` | Shows all nodes and connections of a workflow. |
| `catalog` | Shows the available node kinds with their ports and settings. Use `--kind` to see just one. |
| `create` | Creates an empty workflow. `--name` (required), `--description`, `--group` |
| `update <id>` | Changes the name, description and group. |
| `delete <id>` | Deletes a workflow. |
| `duplicate <id>` | Copies a workflow. `--target-scope` |
| `run <id>` | Runs a workflow. Returns a run id without waiting for it to finish. |
| `cancel <run id>` | Stops a running workflow. |
| `runs list <id>` | Shows the run history. `--limit` |
| `runs get <run id>` | Shows the detailed result of one run. |
| `node add` | Adds a node. `--workflow`, `--kind`, `--x`, `--y` (all required), `--config` |
| `node update <id>` | Changes a node's position or settings. `--x`, `--y`, `--config` |
| `node delete <id>` | Deletes a node. Its connections are deleted too. |
| `edge add` | Connects the ports of two nodes. `--workflow`, `--source-node`, `--source-port`, `--target-node`, `--target-port` |
| `edge delete <id>` | Deletes a connection. |
| `setup` | Creates a new workflow from a spec in a note or file. `--note` or `--file` |
| `bundle export <id>` | Exports a workflow as JSON. |
| `bundle import` | Creates a new workflow from JSON. `--file` or `--stdin` |

- Most commands accept `--scope project` (default) or `--scope templates`. These match the two workflow lists in the sidebar.
- The values you can use for `--kind` are listed by `tome workflow catalog` and `tome workflow node --help`.
- Write negative coordinates with `=`, as in `--x=-100`.
- Some node kinds can only be added and run in the app. Handle workflows that contain such nodes in the app.
- Only one run of the same workflow happens at a time.

## Screen capture — `tome capture`

Captures the screen and saves it as PNG. Works on macOS only and needs Screen Recording permission.

```sh
tome capture check-permission
tome capture open-settings
tome capture region --output shot.png
tome capture window --clipboard
tome capture fullscreen
tome capture app Safari --output safari.png
```

| Command | What it does |
| --- | --- |
| `region` | Captures a rectangle you drag with the mouse. |
| `window` | Captures the window you click. |
| `fullscreen` | Captures all monitors in one image. |
| `app <app name>` | Captures the largest window of that app. It needs no mouse input, so you can use it in scripts. |
| `check-permission` | Checks whether Screen Recording permission is granted. |
| `open-settings` | Opens the Screen Recording permission page of System Settings. |

- The image is saved in Tome's capture storage, and its path is printed as the result.
- Add `--output <path>` to also copy it to that path. An existing file is overwritten.
- Add `--clipboard` to also put it on the clipboard.
- Do not use `--output` and `--clipboard` together.
- The name for `app` must match the name shown in the menu bar, including case, for example `Finder` or `Safari`.
- Pressing `Esc` during `region` or `window` cancels. This is not an error. The result is `"cancelled": true`.

## AI chat — `tome ai`

Uses the AI chat of the right sidebar from the terminal. Conversations sent from the terminal also show up in the sidebar.

```sh
tome ai list --limit 5
tome ai read --last --raw
tome ai ask "Sort out my tasks for today"
tome ai ask --last "A bit shorter" --raw
cat long-question.md | tome ai ask -
tome ai approve s1-sample-session --allow
tome ai inbox --wait
tome ai reply q4-sample-request "The work is done"
```

| Command | What it does | Main options |
| --- | --- | --- |
| `list` | Lists saved conversations. | `--limit` |
| `read [id]` | Shows one conversation. | `--last`, `--raw` |
| `ask <question>` | Sends a question and waits for the answer. | `--session`, `--last`, `--model`, `--timeout`, `--raw` |
| `approve <conversation id>` | Answers a tool run that is waiting for permission. | `--allow` or `--deny` |
| `inbox` | Shows tasks the AI handed to Claude Code that have not been answered yet. | `--wait`, `--timeout` |
| `reply <request id> <result>` | Returns a result for a handed-over task. | `--timeout`, `--raw` |

- Write `-` in place of the question or result to read it from standard input.
- The default `--timeout` is 300 seconds. When it runs out, the conversation continues in the sidebar.
- The only tools you can allow from the terminal with `--allow` are notes, web and handing tasks to Claude Code. Allow the rest in the app sidebar.
- There is no way to allow everything at once.

## Terminal panes — `tome pane`

Splits panes inside a Tome terminal and sends commands to other panes. Works only inside a Tome terminal, on macOS and Linux.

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

| Command | What it does |
| --- | --- |
| `list` | Lists the panes of the current tab and their ids. |
| `split` | Splits the current pane. `--direction vertical` (default, side by side) or `horizontal` (below) |
| `exec <pane id> <command>` | Types a command into another pane. Does not wait for it to finish. |
| `wait <pane id>` | Waits until the command in that pane finishes and shows the exit code. `--timeout` (default 60 seconds) |
| `output <pane id>` | Shows the last output of that pane. `--lines` (default 50 lines) |
| `focus <pane id>` | Moves keyboard input to that pane. |
| `close <pane id>` | Closes that pane. Does not ask. |
| `equalize` | Makes all panes the same size. |

If the command for `exec` contains spaces, wrap it in quotes as one argument.

## The tab you are viewing — `tome context`

Shows the content of the tab currently in front in Tome as JSON. For a note or code editor, unsaved content is included. Works on macOS and Linux.

```sh
tome context
```

## Redmine AI runs — `tome tasks`

Shows which folder each Redmine issue's **Run with AI** is running in now. Use it to check that several runs do not overlap in the same folder. Works on macOS and Linux.

```sh
tome tasks list
tome tasks list --json
```

Finished runs are listed too. Running ones come first.

## Claude Code commands

### `tome command`

Creates a Claude Code project slash command file. Works even when the app is not running.

```sh
tome command create --name review --content "Please review the changed code."
tome command create --name release --file release-prompt.md --target ~/work/sample-site --force
```

- Created with `--name review`, it is used as `/review` in Claude Code.
- `--target` is the project folder. If left out, the current folder is used.
- Give the body with exactly one of `--content`, `--stdin` or `--file`.
- If a command with the same name exists, add `--force` to overwrite it.

### `tome memory`

Uploads Claude Code's project memory to Tome notes and downloads it back. Use it to share memory among team members.

```sh
tome memory push
tome memory pull --group "Claude Memory"
```

- `push` uploads each memory file as a note. The default group name is `Claude Memory`.
- `pull` downloads the group's notes as memory files. If a file with the same name already exists, it is not overwritten. The download is saved separately as a `.merged.md` file.
- Choose which project's memory to use with `--from`. If left out, the current folder is used.

### `tome scenario`

Creates scenario note templates for an AI agent to fill in.

```sh
tome scenario generate --count 3 --scope app/checkout --topic checkout --prompt "Verify the order flow"
```

- Creates `--count` notes. The default is 1.
- `--group` is the group name. The default is `Scenarios`.
- `--scope` is a folder path relative to the project. Glob patterns are not used.

### `tome review`

Before a code review, collects the symbols of the changed files and where they are called. It then sends them to an LLM for feedback. Works even when the app is not running.

```sh
tome review server/main.rs --stage enumerate
tome review web/app.ts web/util.ts --root ~/work/sample-site
```

- It is off at first. Turn on **Review CLI** under **LLM backend** in [Settings > Integration](16-settings.md#integration) to use it.
- It handles Rust and TypeScript/JavaScript files.
- `--stage enumerate` only collects the call sites and does not send them to an LLM.
- Choose the model with `--model`. If left out, the model chosen in Settings is used.
- Add `--detail` to print all the collected material.

[Back to contents](README.md)
