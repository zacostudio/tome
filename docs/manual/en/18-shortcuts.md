# Keyboard shortcuts

This chapter collects all of Tome's keyboard shortcuts.

`⌘` is the macOS notation. On Windows, read it as `Ctrl`. `⌃` is the Control key on macOS and is a different key from `⌘`. `⌥` is Option and `⇧` is Shift.

Only the six global shortcuts can be changed. The rest are fixed. Ring menu shortcuts are set separately for each ring.

You can also see the same list inside the app. Choose **Help > Shortcuts**, or click **View all shortcuts** on the start screen.

## Global shortcuts you can change

These shortcuts are registered with the OS, so they work even while you use other apps.

| What it does | macOS default | Windows default | Where to change it |
|---|---|---|---|
| **Terminal Popup** — Opens a new standalone terminal window. | `⌘⇧T` | `Ctrl+Shift+T` | [Settings > Terminal](16-settings.md#terminal) |
| **Region capture shortcut** — Captures an area of the screen you drag. | `⌘⇧2` | `Ctrl+Alt+2` | [Settings > Screen capture](16-settings.md#screen-capture) |
| **Quick Link Picker** — Opens the [quick link picker](04-memos-and-quick-windows.md#quick-link-picker) in the middle of the screen. | `⌘⌥⇧G` | `Ctrl+Alt+Shift+G` | [Settings > General](16-settings.md#shortcuts) |
| **Whiteboard window** — Opens a whiteboard window. | `⌘⌥⇧B` | `Ctrl+Alt+Shift+B` | [Settings > General](16-settings.md#shortcuts) |
| **Quick memo** — Opens the quick memo window. | `⌥⇧M` | `Alt+Shift+M` | [Settings > General](16-settings.md#shortcuts) |
| **Editor** — Opens one more editor window. | `⌘⇧'` | `Ctrl+Shift+'` | [Settings > General](16-settings.md#shortcuts) |

Things to note:

- Pressing `Esc` while the quick memo window is in front hides it. What you wrote is saved automatically.
- Each press opens one more editor window. Unsaved content is gone without asking when you close the window.
- `⌘⇧T` opens a standalone terminal window even when Tome is in front. If you change the global shortcut to another combination, `⌘⇧T` inside a terminal opens a new terminal tab.

How to change shortcuts is described in [Settings > General > Shortcuts](16-settings.md#shortcuts). Pressing `Esc` while recording a shortcut cancels and goes back to the original value.

## App and files

These shortcuts are shown in the menu bar. They work whichever Tome window is in front.

| Key | What it does | Notes |
|---|---|---|
| `⌘,` | Opens the settings window. | |
| `⌘Q` | Quits Tome. | If a tab that saves to a file (code editor, file note) has unsaved changes, Tome asks first. Other notes are saved without asking before quitting. |
| `⌘O` | Picks a folder and opens it as a project. | |
| `⌘N` | Creates a new note. | |
| `⌘⌥N` | Creates a new memo. | |
| `⌘⇧N` | Opens a new window. | Up to 8 windows can be open. |
| `⌘S` | Saves the current editor. | Nothing is saved when the help window, the terminal popup or a preview window is in front. |
| `⌘W` | Closes the current tab. | Asks if there are unsaved changes. |
| `⌘⇧W` | Closes the window. | The last visible window does not close. It hides in the tray. |
| `⌘H` / `⌘⌥H` | Hide Tome / hide other apps | macOS |
| `⌘M` | Minimizes the window. | macOS |

## Navigation and panels

| Key | What it does | Notes |
|---|---|---|
| `⌘P` | Finds files with the [quick palette](02-screen-layout.md#quick-palettes). | Finds files only. |
| `⌘⇧P` | Opens the [command palette](02-screen-layout.md#quick-palettes). | |
| `⌘B` | Collapses or expands the left sidebar. | |
| `⌘J` | Opens the bottom terminal panel. | If it is already open, focus moves to it. If focus is already there, it closes. |
| `⌘⇧J` | Applies the same rule to the right terminal panel. | If another panel is showing on the right, it switches to the terminal. |
| `⌘⌃J` | Turns the right Claude Code panel on and off. | |

In a detached tab window, `⌘N`, `⌘B`, `⌘P` and `⌘⇧P` do not work.

## Tabs and split view

These work when the last place you clicked was the tab area. After you click the bottom or right terminal panel, the same keys apply to that panel's tabs.

| Key | What it does | Notes |
|---|---|---|
| `⌘1` … `⌘8` | Go to tab 1 – 8. | If there is no tab at that position, nothing happens. |
| `⌘9` | Go to the last tab. | |
| `⌘⇧]` / `⌘⇧[` | Go to the next / previous tab. | At the end, it wraps around to the other end. |
| `⌘⌥\` | Turns the left/right split on and off. | If already split, closes the right side. |
| `⌘⌥←` | Moves focus to the left. | |
| `⌘⌥→` | Moves focus to the right. | Does nothing if the view is not split. |

How to move tabs to the other side is described in [Screen layout > Split view](02-screen-layout.md#split-view).

## Editor

These work when focus is in the editor of a code file, a note in Code mode or HTML source mode.

| Key | What it does |
|---|---|
| `⌘S` | Saves. |
| `⌘Z` / `⌘⇧Z` | Undo / redo |
| `⌘X` `⌘C` `⌘V` `⌘A` | Cut · copy · paste · select all |
| `⌘F` | Finds in the editor. |
| `⌘⌥F` | Opens find and replace. |
| `⌘/` | Toggles comments on the selected lines. |
| `⌥⇧F` | Formats the whole document. Same as **Format Document** in the command palette. |
| `⌘`+click | Opens a URL in the editor in your default browser. |

## Notes — Markdown editing

| Key | What it does | Notes |
|---|---|---|
| `Enter` | Continues a list item. Numbers and checkboxes continue too. | |
| `⇧Enter` | Starts a new line without continuing the list. | |
| `Tab` / `⇧Tab` | Indents / outdents a list item. | |
| `⌘F` | Opens the preview search bar. | Only in **Side by Side** and **Preview** modes. In **Editor** mode, the editor's find opens. |
| `⌘=` `⌘-` `⌘0` | Zooms the preview in, out, or back to 100%. | **Side by Side** and **Preview** modes. Not applied while focus is in the editor. |

In the search bar, `Enter` goes to the next result, `⇧Enter` to the previous result and `Esc` closes it.

## HTML notes

| Key | What it does | Notes |
|---|---|---|
| `⌘S` | Saves the HTML document. | When focus is in the source mode editor |
| `⌘=` `⌘-` `⌘0` | Zooms the preview in, out, or back to 100%. | Only in preview mode |

## PDF viewer

| Key | What it does | Notes |
|---|---|---|
| `⌘F` | Opens the find bar. | |
| `Enter` / `⇧Enter` | Next / previous result | In the find bar |
| `Esc` | Closes the find bar. | In the find bar |
| `⌘=` `⌘-` `⌘0` | Zoom in · zoom out · 100% | |

## Terminal — tabs and panes

These work when a terminal (bottom panel, right panel, standalone terminal window, SSH tab) is active.

| Key | What it does | Notes |
|---|---|---|
| `⌘T` | Opens a new terminal tab. | It inherits the working folder of the current tab. |
| `⌘⇧T` | Opens a standalone terminal window. | The global shortcut takes it first. If you change the global shortcut, it opens a new tab instead. |
| `⌘⇧W` | Closes the current terminal tab. | |
| `⌘1` … `⌘8` / `⌘9` | Go to the Nth / last terminal tab. | |
| `⌘⇧D` | Splits the pane left and right. | Does not work in the right panel's terminal. |
| `⌘⇧E` | Splits the pane top and bottom. | |
| `⌘⇧X` | Closes the current pane. | |
| `⌘⇧←` `⌘⇧→` `⌘⇧↑` `⌘⇧↓` | Moves focus to the pane in that direction. | |
| `⌘⇧=` | Makes the panes equal in size. | |

In a standalone terminal window, `⌘W` closes the terminal tab, and closes the window when no tabs are left.

## Terminal — line editing (macOS)

These work on macOS only, when the terminal has focus.

| Key | What it does |
|---|---|
| `⌘←` | Moves to the start of the line. |
| `⌘→` | Moves to the end of the line. |
| `⌘⌫` | Deletes to the start of the line. |
| `Home` / `End` | Moves to the start / end of the line. |
| `⇧Enter` | Starts a new line without running the command. Used in apps such as Claude Code. |
| `⌥←` / `⌥→` | Moves by word. |

## AI chat

| Key | What it does |
|---|---|
| `Enter` | Sends the message. |
| `⇧Enter` | Starts a new line. |

## Selecting in lists

| Key | What it does | Notes |
|---|---|---|
| `⌘`+click | Adds or removes one tree item at a time. | Sidebar trees |
| `⇧`+click | Selects a range. | Sidebar trees |
| `⌥` (when dropping) | Copies the file instead of moving it. | Project file tree |

## Palettes, pickers and dialogs

| Key | What it does | Notes |
|---|---|---|
| `↑` / `↓` | Moves up and down through results. | In palettes, it wraps around at the ends. |
| `Enter` | Runs the chosen item. | |
| `Esc` | Closes. | When dialogs are stacked, only the top one closes. |
| `⌘Enter` | Opens the other way, just this once. Swaps between a tab in the app and the external browser. | Quick link picker |
| `Tab` / `⇧Tab` | Moves focus inside a dialog. | |

## Input fields and lists in general

Rename fields, quick-add fields and inline edit fields follow the same rules on every screen.

| Key | What it does |
|---|---|
| `Enter` | Confirms what you typed. |
| `Esc` | Cancels the input and restores the original value. Closes popovers, and cancels a drag in progress. |
| `Enter` / `Space` | Opens the list row selected with the keyboard. |

## Other

| Key | What it does | Notes |
|---|---|---|
| `⌘Enter` | Confirms what you were writing. | Git commit, the AI run dialog, workflow node configuration |
| `⌘F` / `⌘W` | Open the find bar / close the window | Separate preview window |

In workflow node configuration, pressing `Esc` saves and closes.

[Back to contents](README.md)
