# Screen layout

This chapter describes each part of the Tome window, plus tabs, split view, menus and the quick palettes.

![The whole Tome window: left rail, sidebar, tab area, right rail and status bar](../images/layout/overview.png)

The Tome window has these parts.

- The title bar at the top
- The icon strip at the far left (the left rail) and the sidebar next to it
- The tab area in the middle
- The icon strip at the far right (the right rail) and the right panel next to it
- The status bar at the bottom

## Title bar

The title bar shows the current project name and `Tome Workspace`. Without a project, it shows only `Tome Workspace`.

Click the project name to open the project list. From there you can switch to another project or remove one from the list. See [Getting started > Switching projects](01-getting-started.md#switching-projects) for details.

Drag the title bar to move the window. Double-click it to enlarge the window.

Windows has no menu bar. Instead, click the **Menu** button at the left of the title bar to open the same menus.

## Left rail

Click an icon on the left rail to show that feature in the sidebar. If the sidebar was hidden, it opens too. You cannot change the order of the icons.

The upper icons, from top to bottom, are as follows.

| Icon | What it does | More |
|---|---|---|
| **AI** | Shows the list of Claude Code and Codex sessions. | [AI](08-ai.md) |
| **Projects** | Shows the list of added projects. | [Getting started](01-getting-started.md#projects) |
| **Notes** | Shows the list of notes. | [Notes](03-notes.md) |
| **Redmine** | Shows Redmine issues. | [Redmine and issues](10-redmine-and-issues.md) |
| **Issues** | Shows GitHub, Linear and Jira issues. | [Redmine and issues](10-redmine-and-issues.md) |
| **Git** | Shows the Git status of the current project. The icon shows the number of changed files. | [Git](06-git.md) |
| **Scripts** | Shows the project's package.json scripts. | [Terminal and scripts](07-terminal-and-scripts.md) |
| **SSH** | Shows the list of SSH connections. | [SSH and databases](11-ssh-and-database.md) |
| **Databases** | Shows the list of database connections. | [SSH and databases](11-ssh-and-database.md) |
| **Workflows** | Shows the list of workflows. | [Workflows](09-workflows-and-kanban.md) |
| **Docker** | Opens the Docker tab or brings it to the front. | [Docker](12-docker.md) |
| **Files** | Opens the Files tab or brings it to the front. | [Files](13-filebox.md) |
| **File browser** | Opens the file browser tab you used last. Hold `⌥` while clicking to open a new file browser tab. | [Projects and files](05-files.md#file-browser) |

The lower icons are, in order:

- **Screen capture** lets you choose **Region…**, **Window…** or **Full screen**. Choose where captured images go in [Settings > Screen capture](16-settings.md#screen-capture).
- **Hide sidebar** / **Show sidebar** collapses or expands the sidebar. It is the same as `⌘B`.
- The account button shows **Sign in** when you are signed out and **Account** when you are signed in. Clicking it opens [Settings > Account](16-settings.md#account).
- **Settings** opens and closes the settings window.

## Right rail

Click an icon on the right rail to open that feature in the right panel. Click the same icon again to close it.

The upper icons are, in order:

- **Activity** — Collects agent activity in one place. A dot appears when there is new activity.
- **Memos** — Opens [memos](04-memos-and-quick-windows.md).
- **Dictation** — Opens [dictation](14-playground-and-dictation.md). Not available on Windows.
- **Playground** — Opens the [Playground](14-playground-and-dictation.md).
- **Remote** — Opens [Remote screen and remote control](15-remote.md).
- **Web Links** — Shows your saved web links.
- **Terminal** — Opens the right terminal panel.
- **Claude Code** — Opens the right Claude Code panel. A green dot means a task has finished. An orange dot means it is waiting for input.
- **btop** — Appears only when btop is installed.

The lower icons are, in order:

- **AI Chat** — Opens the AI chat panel. See [AI](08-ai.md).
- **Show or hide the companion** — Turns the on-screen companion character on and off. It is the same setting as **Show companion on screen** in [Settings > Companion](16-settings.md#companion).
- **Debug** — Opens the Debug tab of the bottom panel. Not available on Windows.
- **Output** — Opens the Output tab of the bottom panel.

Press `⌘J` to open and close the terminal in the bottom panel.

## Collapsing and expanding the sidebar

Press `⌘B` or click **Hide sidebar** on the left rail to collapse the sidebar. Do it again to expand it. Clicking a left rail icon while the sidebar is collapsed also expands it.

## Tabs

Notes, files, terminals and other content open as tabs in the tab area in the middle.

- Each tab has an icon and a title. A dot appears when there are unsaved changes.
- Click a tab's `X` or press `⌘W` to close the tab. If there are unsaved changes, Tome asks first.
- Drag tabs to reorder them.
- When there are many tabs, use the arrows at both ends to scroll the tab strip.
- Click the list button to open **Show open tabs**. Pick a tab there to go to it.

### Tab navigation shortcuts

These shortcuts work when the last place you clicked was the tab area.

- `⌘1` … `⌘8` — Go to tab 1 through 8.
- `⌘9` — Go to the last tab.
- `⌘⇧]` / `⌘⇧[` — Go to the next / previous tab. At the end, it wraps around to the other end.

### Tab context menu

Right-click a tab to get these items, depending on the kind of tab.

- **Move to Other Pane** — Moves the tab to the other side of the split view.
- **Open in Other Pane Too** — Opens the same content on both sides. Only for Markdown notes, code, PDFs and images, and external files.
- **Move to New Window** — Moves the tab into its own window.

## Split view

You can split the tab area into a left and a right side.

- Press `⌘⌥\` to turn the split on. Press it again to close the right side.
- Use `⌘⌥←` / `⌘⌥→` to move between the left and right sides.
- Drag the divider in the middle to change the widths. Double-click the divider to go back to half and half.

There are three ways to move a tab to the other side.

1. Right-click the tab and choose **Move to Other Pane**.
2. Drag the tab onto the tab strip or the content of the other side.
3. Hold `⌥` while clicking an item in the sidebar.

If the view is not split, moving a tab splits it first. When dragging, drop the tab at the right edge of the content. Moving a terminal tab does not end its session.

![Split view with two tabs side by side](../images/layout/split-panes.png)

## Moving a tab into its own window

You can detach a single tab into a window of its own.

- Right-click the tab and choose **Move to New Window**.
- Or drag the tab far above or below the tab strip. You can also drag it outside the app window. The new window follows the pointer and is placed where you let go.

A detached window holds only one tab. Unsaved content comes along as is. Detached windows open again when you restart the app.

To send the tab back to the app window, right-click the tab and choose **Move Back to Window**. You can also drag the tab onto the app window.

A detached window has no right rail and no bottom panel. In it, `⌘N`, `⌘B`, `⌘P` and `⌘⇧P` do not work, and key presses go to the editor.

## Status bar

The status bar at the bottom of the window shows the current state.

The left side shows:

- The current project name
- Git information — the branch name, the number of changed files, `↑` commits to push and `↓` commits to pull. A `⚠` appears when there are merge conflicts.
- The path of the file open in the current tab

The right side shows these items.

- Remote connection status — Appears only while this PC is being controlled remotely. See [Remote screen and remote control](15-remote.md) for details.
- **Claude Code usage** — Appears only when Claude Code is installed. Hover over it or click it to see tokens, rate limits, the model and more. See [AI](08-ai.md) for details.
- **Docker** — A green dot and the version when Docker is running. A red dot and **Docker offline** when it is off. Click it to open a window for starting and stopping the engine. See [Docker](12-docker.md) for details.
- **Version** — The current Tome version. Click it to open [Settings > App Info](16-settings.md#app-info).
- **Keep awake** — Click to turn it on, and click again to turn it off. While it is on, the computer does not go to sleep. It is off by default. Right-click it while it is on to get **Turn display off…**. This turns off only the display and keeps the Mac awake.

![The status bar](../images/layout/status-bar.png)

## Menus

The macOS menu bar has these menus. On Windows, open the same menus with the **Menu** button in the title bar.

**Tome**

- **About Tome** — Shows the version.
- **Settings** `⌘,` — Opens the settings window.
- **Install CLI Command** / **Uninstall CLI Command** — See [CLI](17-cli.md).
- **Hide Tome**, **Hide Others**, **Show All**
- **Quit Tome** `⌘Q`

**File**

- **New Window** `⌘⇧N`
- **Open Project…** `⌘O`
- **Close Project**
- **Open Recent** — The last item is **Clear Recent Projects**.
- **Save** `⌘S`
- **Close Tab** `⌘W`
- **Close Window** `⌘⇧W`

**Features**

- **Add Note** `⌘N`
- **New Memo** `⌘⌥N`
- **Add Mind Map**, **Import Mind Map…**
- **Add sdoc Document**
- **Add Web Link**
- **New Whiteboard Tab**
- **Show Whiteboard**
- **Show Editor**

**Edit**

- **Undo**, **Redo**, **Cut**, **Copy**, **Paste**, **Select All**

**Window**

- **Minimize**, **Zoom**
- When two or more windows are open, the window list appears.

**Help**

- **Welcome**, **App Guide**, **Markdown Guide**, **Shortcuts**, **CLI Guide**, **CLI Reference** — Open the help window at that document.
- **Tome Website** — Opens the website in your browser.

## Quick palettes

The quick palette is a window for finding and opening files by name, or finding and running commands by name.

### Find files `⌘P`

1. Press `⌘P`.
2. Type part of a file name. Letters do not have to be next to each other to match.
3. The results show the file name and its path inside the project.
4. Choose with `↑` `↓` and press `Enter` to open it as a tab. Press `Esc` to close.

It searches only the files of the project open in the current window.

### Run commands `⌘⇧P`

Press `⌘⇧P` to open the same window with `>` already typed. This manual calls this state the command palette. Typing `>` in the window opened with `⌘P` also turns it into the command palette.

If you type nothing, the five most recently run commands come first. The other commands follow in alphabetical order. Type a name to narrow the list.

![The command palette](../images/layout/quick-palette-commands.png)

The commands are:

| Category | Command | Shortcut |
|---|---|---|
| Editor | **Save** | `⌘S` |
| Editor | **Format Document** | `⌥⇧F` |
| Editor | **Import PDF** | |
| View | **Toggle Word Wrap** | |
| View | **Toggle Minimap** | |
| View | **Toggle Line Numbers** | |
| Whiteboard | **New whiteboard** | |
| Claude | **Run with Multiple Agents…** | |
| Workflow | **New workflow** | |
| Workflow | **Open workflows** | |
| Remote Screen | **Open remote PCs** | |
| Remote Screen | **Remote control settings** | |
| Remote Screen | **Turn remote access to this PC on/off** | |
| Remote Screen | **Disconnect the remote session on this PC** | |

- **Import PDF** lets you pick one or more PDF files and registers them.
- **New workflow** asks for a name first.
- **Turn remote access to this PC on/off** and **Disconnect the remote session on this PC** appear only on PCs that can accept remote control.

The quick palette does not open in a detached tab window.

[Back to contents](README.md)
