# Terminal and scripts

This chapter covers the terminal, the terminal popup, package scripts, btop, the output panel and the script debugger.

## Terminal

You can use a shell right inside Tome. On macOS, zsh opens. On Windows, Tome looks for PowerShell 7 first. If it is not there, it opens Windows PowerShell, and if that is not there either, cmd.

### Bottom panel terminal

Open the bottom panel with `⌘J`. Pressing the same key again does what fits the situation.

- If the panel is closed, it opens on the terminal tab.
- If you are viewing another panel tab, it switches to the terminal tab.
- If the terminal tab is visible but does not have focus, it moves focus there.
- If the terminal has focus, it closes the panel.

The bottom panel has **Terminal**, **Output** and **Debug** tabs.

The terminal tab strip has three buttons.

- **New Terminal** (+): Opens another terminal tab.
- **Open in New Window**: Opens the terminal in a separate window.
- **Close panel**: Closes the bottom panel.

Double-click a tab name to rename it. When there are many tabs, use the **Scroll tabs left** and **Scroll tabs right** buttons.

### Right sidebar terminal

Click **Terminal** on the right rail or press `⌘⇧J`. It opens and closes the same way as `⌘J`.

### Terminal shortcuts

These keys work when the terminal has focus.

| Key | Action |
| --- | --- |
| `⌘T` | New tab |
| `⌘⇧W` | Close tab |
| `⌘⇧D` | Split left and right |
| `⌘⇧E` | Split top and bottom |
| `⌘⇧X` | Close the split pane |
| `⌘⇧` + arrow keys | Move between split panes |
| `⌘⇧=` | Make split panes equal in size |
| `⌘1` – `⌘9` | Go to the tab with that number. `⌘9` is the last tab |

### Dropping files

Drag a file onto the terminal to type its path. The path is wrapped in quotes.

### Pasting several lines (Windows)

On Windows, pasting text that contains line breaks opens the **Paste multiple lines** window. It warns that each line gets an Enter, so commands may run right away. Click **Paste** to paste.

### Opening a terminal from elsewhere

If a folder menu has **Open in Terminal**, a terminal opens in that folder. The same menu also has **Open in VS Code** and **Open in Finder**.

### Terminal settings

Terminal settings such as the font, font size and cursor style are in [Settings > Terminal](16-settings.md#terminal).

## Terminal popup

The terminal popup is a terminal window you can open right away, whatever app you are using.

- The default shortcut is `⌘⇧T`. On Windows, it is `Ctrl+Shift+T`.
- Change the shortcut in the **Terminal Popup** item of [Settings > Terminal](16-settings.md#terminal).

The popup window also has tabs and splits. The shortcuts are the same as the terminal shortcuts above. The window starts with a default title, and you can change it. When you open it again, it starts in the folder you used last.

## Package scripts

See the scripts in your project's `package.json` as a list and run them.

### Opening it

Click **Scripts** on the left rail.

![The scripts sidebar list](../images/terminal/scripts-sidebar.png)

### The list

- At the top are the project name and a **Rescan** button.
- Each package folder has a heading. The heading is the package name or the folder path.
- The mark next to the heading is the runner: bun, pnpm, yarn or npm. It is chosen from the lock file. Without a lock file, bun is used.
- Each script has a run button and a debug button. While it runs, a stop button is shown.

Tome looks for `package.json` from the project folder down to three levels of subfolders. `node_modules`, `.git` and `target` folders are skipped.

When the list is empty, one of these messages appears.

- Without a project: **Open a project first.**
- Without scripts: **No package.json with scripts.**

### Running

Click a script row to run it in a new terminal tab. When it ends, the exit code is printed in the tab, and the tab stays open as a shell.

Right-click a row to get **Run**, **Debug** and **Debug (stop at start)**. While it runs, only **Stop** appears.

On Windows, scripts run in PowerShell. The debug items are not available on Windows.

## btop

btop is a system monitor that shows CPU, memory and processes. Tome shows btop inside the right sidebar.

- Click **btop** on the right rail.
- This icon appears only when btop is installed on your computer.
- Closing the sidebar or switching to another panel also ends btop.
- Quitting btop with `q` closes the sidebar.

## Output panel

The output panel collects the text that commands such as git push and pull print, as is. Messages such as sync failures also pile up here.

- Click the **Output** tab of the bottom panel.
- The **Output** button at the bottom of the right rail does the same. Like `⌘J`, it opens, switches and closes.
- Clicking **Details** in a notification also opens the output panel.

The panel shows up to the last 5,000 lines. Anything earlier is replaced with **Earlier lines are not shown here. The full text is in the log file.** Clear the view with **Clear output**. The font follows the terminal settings.

## Script debugger

Step through a script, stopping line by line to inspect it. Not available on Windows.

### Starting

- Click the debug button in the **Scripts** sidebar.
- Choose **Debug** or **Debug (stop at start)** from a script row's context menu.
- Click **Debug This File** in a code editor tab. It appears only for files that can be run.

`.tsx` and `.jsx` files do not stop at breakpoints, even when run with **Debug This File**.

### Breakpoints

Click the margin next to a line number in the code editor to set a breakpoint. Right-click the margin and choose **Add conditional breakpoint…** to enter a condition, for example `i > 3`. Save with `Enter` and cancel with `Esc`.

Some lines cannot take a breakpoint.

- A new line that is not saved yet shows **This line is not saved yet. Save the file to set a breakpoint here.**
- If the file changes while debugging, **The file changed while debugging. Run it again for the program to stop on this line.** appears.
- Files inside `node_modules` cannot take breakpoints.

### Debug panel

The **Debug** tab of the bottom panel shows the progress. When execution stops, the panel opens by itself.

- Status: **Running**, **Paused**, **Waiting for a node process…**
- Buttons: **Continue**, **Pause**, **Step over**, **Step into**, **Step out**, **Stop**
- **Call stack**: The list of functions called so far.
- **Variables**: The variables of the selected frame. When there are many, see more with **Show N more**.
- **Console**: Text printed by the script. Clear it with **Clear console**. Type an expression in the box below to evaluate it in the paused frame.

When no script is being debugged, **No script is being debugged. Press the bug button in the Scripts section to start.** appears.

[Back to contents](README.md)
