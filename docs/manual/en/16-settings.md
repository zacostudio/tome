# Settings

This chapter describes every item in the settings window and its default value.

## Opening the settings window

Open the settings window in any of these ways.

- Press `⌘,`.
- Choose **Tome > Settings** from the menu.
- Click **Settings** at the bottom of the left rail. Click it again to close.

Some buttons open the settings window directly at a particular page.

- The account button on the left rail opens **Account**.
- The version number in the status bar opens **App Info**.
- The **Remote control settings** command in the [command palette](02-screen-layout.md#quick-palettes) (`⌘⇧P`) opens **Remote control**.

**General** opens first. Press `Esc` or click the `X` at the top right to close.

## Finding settings

Type what you are looking for in the **Search settings...** box at the top left. It searches item names and descriptions, in English as well as in the display language. For example, "font" finds the font settings.

- Click a result to go to the page that has that item.
- If nothing matches, **No matching settings** appears.
- Press `↑` `↓` in the search box to bring back earlier searches.

![Settings search results](../images/settings/search.png)

## List of pages

The list on the left is in this order.

**Account** · **General** · **Companion** · **Ring Menu** · **Theme** · **Editor** · **Terminal** · **Docker engine** · **Playground** · **Markdown** · **Screen capture** · **Dictation** · **Integration** · **Remote control** · **Issue Tracking** · **App Info**

**Dictation** is not available on Windows.

## Account

Signing in is optional. If you do not sign in, notes, memos and web links are stored only on this device. When you sign in, notes, memos and web links are synced.

![The Account page when signed out](../images/settings/account-signed-out.png)

### Signing in

1. Click **Continue with Apple** or **Continue with Google**.
2. Your browser opens, and the button changes to **Signing in via browser…**.
3. Finish signing in in the browser.

Once you are signed in, your profile picture appears on the account button of the left rail. If the button's name changes to **Account needs attention**, click it and check this page. If **Your session expired. Please sign in again.** appears, sign in again.

### Sync now

To sync right away, click **Sync now**.

- While it runs, **Syncing…** is shown.
- When it is done, the number of items sent and received and the last synced time are shown.
- If something goes wrong, **Sync error — details in Output** appears. You can see the details in **Output** on the right rail.

### Signing out

1. Click **Sign out**.
2. A confirmation window appears. It shows what is removed from this device and what stays.
3. Confirm to sign out.

When you sign in again, the removed items are fetched again.

## General

### Shortcuts

Change the four global shortcuts that work even while you use other apps.

| Item | What it does | Default (macOS) | Default (Windows) |
|---|---|---|---|
| **Quick Link Picker** | Quickly search and open your saved web links. | `⌘⌥⇧G` | `Ctrl+Alt+Shift+G` |
| **Whiteboard window** | Open a new whiteboard window from any app. | `⌘⌥⇧B` | `Ctrl+Alt+Shift+B` |
| **Quick memo** | Open the quick memo window from any app. | `⌥⇧M` | `Alt+Shift+M` |
| **Editor** | Open one more editor window from any app. | `⌘⇧'` | `Ctrl+Shift+'` |

This is how to change a shortcut. Shortcuts in every settings page work the same way.

1. Click **Change** next to the shortcut.
2. When **Press a key...** appears, press the new combination. Usually you have to hold at least one modifier key such as `⌘`, `⌥`, `⇧` or `⌃`.
3. To leave it unchanged, press `Esc` or click **Cancel**.

- **Clear** removes the shortcut. It exists only for items that can be cleared. After clearing, **None** is shown.
- **Reset** returns to the default. It appears only when the shortcut differs from the default.
- If the shortcut cannot be set, **Could not set that shortcut.** appears.

Shortcuts work by key position, whatever your keyboard layout.

![Shortcuts in Settings > General](../images/settings/general.png)

### Git

**Fetch Git repositories automatically** (default on) — Fetches the Git repositories of the projects open in windows about every 5 minutes. The push and pull numbers in the sidebar stay correct without fetching by hand. Failures are not reported, and it never asks for a password.

## Companion

A small character that moves around on top of the screen.

- **Show companion on screen** (default off) — Shows the companion on screen. Same setting as **Show or hide the companion** on the right rail.
- **Eyes follow the cursor** (default off) — The companion's eyes look at the mouse pointer.
- **Wander when you are idle** (default on) — After one minute without movement, the companion wanders around.
- **Choose a companion** — Choose **Yongyong** (a dinosaur, the default) or **Meki** (a robot). The change is immediate.

## Ring Menu

The ring menu is a round menu that appears around the mouse pointer when you press a shortcut. Opening this page widens the settings window and splits it into three columns. How to create rings and fill slots is described in [Ring menu](04-memos-and-quick-windows.md#ring-menu).

![Settings > Ring Menu](../images/settings/ring-menu.png)

## Theme

![Settings > Theme (light)](../images/settings/theme-light.png)

- **Theme** — Choose **Light**, **Dark** or **System**. The default is **System**, which follows the operating system's appearance.
- **Language** — Choose **System** (default), **Korean**, **English** or **Japanese**. It changes at once, without a restart.
- **Color Scheme** — Choose the color combination of the whole app. Each card shows its light and dark colors together. The default is **Indigo**. Other combinations include **Graphite**, **Forest**, **Sand**, **Rose**, **Dracula**, **Nord**, **Catppuccin**, **Tokyo Night** and **Solarized**.

![Settings > Theme (dark)](../images/settings/theme-dark.png)

The colors of the Markdown preview are set separately in [Markdown](#markdown).

## Editor

Sets the look of the note and code editors.

- **Font** — The default is **Default (Pretendard)**. You can also choose fonts installed on your computer.
- **Size** — From 12 to 20. The default is 14.

**Display**

- **Show line numbers** (default on)
- **Tab size** — Choose 2, 4 or 8. The default is 4.
- **Indent with spaces** (default off) — When off, tab characters are used for indentation.
- **Minimap** (default off)

## Terminal

- **Font** — The default is **Default (MesloLGS NF)**.
- **Font Size** — From 10 to 24. The default is 13.
- **Letter Spacing** — From -3 to 10. The default is 0.
- **Line Height** — From 1.0 to 2.0 in steps of 0.1. The default is 1.3.

**Display**

- **Scrollback Buffer** — How many lines of past output the terminal remembers. From 100 to 100000. The default is 1000.
- **Cursor Blink** (default on)
- **Cursor Style** — Choose **Block** (default), **Underline** or **Bar**.

- **Keep sessions with tmux** (default on) — Not available on Windows.
- **tmux configuration** — Turn on **Use this configuration**, edit the content and click **Save**. Click **Restore defaults** to go back to the original content. Not available on Windows.

**Shortcuts**

- **Terminal Popup** — Opens a terminal window from anywhere. The default is `⌘⇧T`.

For details on using the terminal, see [Terminal and scripts](07-terminal-and-scripts.md).

## Docker engine

Settings for the Docker engine built into Tome. Available only on macOS. On other operating systems, **The embedded engine is only supported on macOS.** appears.

**Embedded engine resources** — Set the resources for the engine and click **Apply**. If the engine is running, it restarts with the new values. Running containers are stopped after you confirm.

| Item | Range | Default |
|---|---|---|
| **CPU (cores)** | 1 – 16 | 2 |
| **Memory (GB)** | 1 – 64 | 4 |
| **Disk (GB)** | 10 – 500 | 60 |

- **Docker update** — Shows the current **Docker version**. **Update engine** replaces the engine with a new version. The engine must be running.
- **Shared folders** — Add folders for containers to use with **Add folder…** and click **Apply shared folders**. Only folders that are turned on are shared. Your home folder is always shared.
- **Data location** — Change where the engine data is kept with **Change…**. Click **Use default location** to go back to the original location. Moving can take a few minutes.

For details, see [Docker](12-docker.md).

## Playground

- **Output position** — Choose **Bottom** (default) or **Right**.
- **Package servers** — Enter the server address to fetch packages from for each language. If empty, each tool's default server is used. There are fields for JavaScript and TypeScript, Python, Ruby, Rust, Go, Lua, Perl, Dart, Java, R and Julia.

For details, see [Playground and dictation](14-playground-and-dictation.md).

## Markdown

**Preview Theme** — Chooses the look of the Markdown preview: **GitHub** (default), **GitHub Dimmed**, **Nord**, **Tokyo Night** or **One Dark**.

## Screen capture

- **Where to send captures** — Where captured images go. The default is **Ask each time**.
- **Region capture shortcut** — The default is `⌘⇧2` on macOS and `Ctrl+Alt+2` on Windows.
- **Screen Recording permission** — Shown on macOS only.

What each item means is described in [Screen capture > Settings](04-memos-and-quick-windows.md#settings).

## Dictation

Available on macOS only. How to use dictation is described in [Dictation](14-playground-and-dictation.md#dictation).

- **Recognition engine** — Choose **Apple** (default) or **Whisper**. If only one engine is available, this row is not shown.
- **Whisper model** — Choose **turbo q5 (574 MB)** (default) or **turbo (1.6 GB)**. It is downloaded the first time you use it, and the **Downloading dictation models** window shows the progress.
- **Recognition language** — The default is Korean. English and Japanese are also available. With Whisper you can also choose **Auto-detect**, and with Apple **System language**.
- **Input device** — The default is **System default**.
- **Microphone processing** — Choose **Raw**, **Auto level** (default) or **macOS voice processing**.

**Recognition** (shown when Whisper is chosen)

- **Speaker diarization** (default on) — Writes down speakers separately.
- **Noise gate strength** — Choose **Strict** (default) or **Relaxed**.

**Translate**

- **Translate** (default off)
- **Translate to** — Choose Korean, English or Japanese. The default is English.
- **Translation model** — Choose **M2M-100 (1.3 GB)** (default) or **MADLAD-400 (3.0 GB)**.

**Send to note** — Choose **Summary and transcript** (default) or **Summary only**.

**Downloaded models** — The list of downloaded models. Delete a model with **Delete**.

**Summary templates** — The forms used for summaries. **Meeting minutes (built-in)** is included. Add `.md` or `.html` files with **Register…** under **Register a template**, and set the **Default template**. A summary made with an HTML template becomes an HTML note when you send it to a note.

## Integration

Sets up connections with AI tools. This page has these groups.

- **Default AI CLI**, **AI System Prompt**
- **Claude Code** — how it runs, notifications, hibernating tabs, launch args, system prompt
- **Claude accounts** — Not available on Windows.
- **LLM backend** — Sets the model AI chat uses. **Review CLI** (default off) and **Review model** are here too.
- **Workflow AI node API keys**
- **AI agent tool permissions**
- **Allowed paths (outside project)**
- **Domains allowed on private addresses**

What each item means and its default are described in [AI > AI settings](08-ai.md#ai-settings). How to use workflows is described in [Workflows](09-workflows-and-kanban.md).

## Remote control

Settings for letting other devices control this PC, and for controlling other PCs. **Allow remote access** is off by default. What each item means and how to use it is described in [Remote screen and remote control](15-remote.md).

## Issue Tracking

Where you add Redmine servers and GitHub, Linear and Jira accounts. Settings such as issue text size and the AI run log are here too. For details, see [Redmine and issues](10-redmine-and-issues.md).

## App Info

- The installed version is shown.
- Click **Check for Updates** to look for a new version.
  - While checking, **Checking...** is shown.
  - If there is no new version, **You're up to date.** appears.
  - If there is a new version, an update button appears. Click it to start the download.
  - When the download is done, a **Restart** button appears. Click it to install the new version.
- **What's new in this version** — The release notes of the current version. If they could not be loaded, click **Retry**.

The update process is also described in [Getting started > Updates and release notes](01-getting-started.md#updates-and-release-notes).

[Back to contents](README.md)
