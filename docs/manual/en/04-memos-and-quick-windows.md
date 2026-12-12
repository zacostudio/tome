# Memos and quick windows

This chapter covers memos, the quick memo, the editor window, the whiteboard window, web links and the quick link picker, the ring menu, screen capture and the tray popover.

Quick windows are small windows you can bring up with a single shortcut, even while using another app. The examples use a made-up café, "Moonlight Roastery": jotting down a memo while taking an order, or opening a supplier's site right away.

## Shortcuts that work anywhere

These shortcuts work even when Tome is in the background or you are using another app.

| Window | macOS default | Windows default |
| --- | --- | --- |
| Quick link picker | `⌘⌥⇧G` | `Ctrl+Alt+Shift+G` |
| Whiteboard window | `⌘⌥⇧B` | `Ctrl+Alt+Shift+B` |
| Quick memo | `⌥⇧M` | `Alt+Shift+M` |
| Editor | `⌘⇧'` | `Ctrl+Shift+'` |

You can change them in [Settings > General > Shortcuts](16-settings.md#shortcuts).

## Memos

Memos let you pin short text in small windows. You can keep them on one side of the screen like sticky notes.

### Memo sidebar

Click **Memos** on the right rail to open the memo sidebar.

- The **+** (**New memo**) at the top opens a new memo window.
- Find memos with the **Search memos** box.
- The top row is always **Quick memo**. Click it to open the quick memo window.
- Your memos are listed below it. A memo without a title shows as "Empty memo". Pinned memos are marked **Pinned**.
- Click a memo row to open that memo's window. If it is already open, it comes to the front.

Right-click a memo row to get these items.

- **Pin** / **Unpin**
- Change color — yellow, blue, green, pink, purple, gray
- **Move to Note** — Moves the memo into a Markdown note. The memo is then deleted and the note opens.
- **Delete** — Cannot be undone.

### Memo windows

Press `⌘⌥N` inside Tome to open a new memo window. **New Memo** in the **Features** menu does the same. On Windows, it is `Ctrl+Alt+N`.

- Each memo is one window. You can open up to 8 at a time.
- The window is painted in the memo's color and has no toolbar.
- Type `# `, `- ` or `[ ] ` as in Markdown to get a heading, a list or a task.
- You can use headings 1 to 3, bold, italic, inline code, code blocks, numbered lists and links.
- Text is saved automatically.
- Press `Esc` or `⌘W` to save and close.
- A new memo with nothing written is not kept when you close it.
- Right-click the window and turn on **Always on Top** to keep it above other windows. This is remembered per memo.
- The window opens on the monitor where the mouse is. When you open several, they are offset so they do not overlap.

Example: Create a yellow memo "Beans arrived today: Ethiopia 3 kg" and a pink memo "Check fridge temperature", then pin them.

![A memo window with a short note](../images/quick-windows/memo-window.png)

## Quick memo

The quick memo is a single memo you can write in at any moment. Unlike regular memos, of which you can have many, the quick memo is always the same one.

- Press `⌥⇧M` in any app to open it. On Windows, it is `Alt+Shift+M`.
- You can also open it with the **Quick memo** row at the top of the memo sidebar.
- What you write is saved automatically.
- The window does not hide when you click another app.
- Press `Esc` or `⌘W` to save and hide it.
- The window size is remembered.

Example: When a group order comes in by phone, press `⌥⇧M` and write it down right away.

## Editor window

The editor window is a scratch window for pasting text, editing it and copying it out again. It does not save automatically. When you close the window, the text is gone without asking.

- Press `⌘⇧'` in any app to open it. On Windows, it is `Ctrl+Shift+'`.
- You can also open it with **Show Editor** in the **Features** menu.
- Each press opens a new window.

The toolbar has the same formatting buttons as formatted notes. You can also pick a text color and a highlight color. You cannot insert images. `Tab` inserts a tab character.

### Copying

- `⌘C` copies plain text only. Formatting is left out.
- **Copy with Formatting** on the toolbar copies the formatting too. If nothing is selected, it copies everything.

### Saving to a file

To keep the text, click **Save to File** (`⌘S`). The first time, it asks where to save. You can save as `.md`, `.html` or `.txt`. After saving, the window title changes to the file name.

Example: Paste a quote email from a supplier, keep only the items, tidy them into a table, and move it into a document with **Copy with Formatting**.

![The editor window with a table and colored text](../images/quick-windows/scratch-editor.png)

## Whiteboard window

The whiteboard window lets you draw right away while using another app. Your boards are saved in the **Boards** section of the notes sidebar. For whiteboard tabs inside the Tome window, see [Notes > Whiteboard tabs](03-notes.md#whiteboard-tabs).

- Press `⌘⌥⇧B` in any app to open it.
- You can also open it with **Show Whiteboard** in the **Features** menu.
- Each press opens a new window with a new board. You can have several open at once.
- Opening the window does not take focus away from the app you were using.

Turn on the pin button at the top of the window (**Keep on top**) to keep it above other windows. It is off at first.

The bottom of the window shows where drawings are sent. If a Claude Code tab is open, it shows "Sends to · tab name". If not, it shows "No Claude Code open — sending only saves".

There are four buttons at the bottom.

- **Load capture** — Pick a saved screen capture and place it on the board.
- **Save as PNG** — Saves the board as a PNG in the captures folder.
- **Open in tab** — Moves the board into a tab in the Tome window.
- **Send to Claude** — Saves a PNG and puts its path in the input box of the Claude Code tab.

Save right away with `⌘S`.

Example: Sketch the seating layout of the shop and keep it with **Save as PNG**.

![A newly opened whiteboard window](../images/quick-windows/whiteboard-window.png)

## Web links

Web links are a list of web addresses you open often. They appear in the right sidebar, grouped by domain. When you sign in, web links sync with the server.

### Opening the panel

Click **Web Links** on the right rail. The **Web Links** panel opens in the sidebar.

- Type in the **Search web links** box to filter the list. Clear the search with **Clear search**.
- If nothing matches, "No matching web links" appears.

### Adding a web link

1. Click the **+** (**Add web link**) at the top of the panel.
2. Enter the URL. It must start with `http` or `https`.
3. Enter a **Title (optional)**. If you leave it empty, it is filled with the web page's title.
4. Enter a **Description (optional)** if needed.
5. Choose a **Group**. If you choose none, it is **No group**.
6. In **Browser**, choose where to open this link: **Follow global setting**, **Internal** or **External**.
7. Save.

If the URL is already saved, "This URL is already saved." appears.

### Opening a web link

Click a link to open it according to its browser setting.

- **Internal** opens it in a Tome web window. The web window is a separate new window, and its title shows the link title.
- **External** opens it in your computer's default web browser.
- **Follow global setting** follows Tome's default setting.

### Context menu

- **Open in External Browser**: Opens it in the default web browser, whatever the setting.
- **Edit**: Edit the URL, title, description and **Tags**. Separate tags with commas. Changing the URL also refreshes the image and icon.
- **Change Group**: Changes the link's group.
- **Browser Mode**: Choose **Follow Global Setting**, **Internal Browser** or **External Browser**.
- Add to or remove from favorites.
- **Delete**: Asks once before deleting.

You can also add web links from the **+** menu of the notes sidebar, with **Add Web Link** in the **Features** menu, or with the quick link picker below.

### Quick link picker

The quick link picker is a window for finding and opening your saved web links right away. It appears in the middle of the screen. It also opens over full-screen apps, and it does not bring Tome to the front.

1. Press `⌘⌥⇧G` in any app.
2. Type in the **Search web links** box. It searches titles, addresses and descriptions.
3. Choose with `↑` `↓` and press `Enter`.

Links you open often and recently come to the top. The number of matches shows at the bottom right.

Use the button to the right of the search box to choose how links open.

- **Internal** — Opens in a Tome web window. This is the default.
- **External** — Opens in your default browser.

Your choice is remembered. If you set a browser for a particular link, that setting comes first.

| Key | What it does |
| --- | --- |
| `↑` `↓` | Choose a link |
| `Enter` | Open it the chosen way |
| `⌘Enter` | Open it the other way, just this once |
| `Esc` | Close |

#### Adding a link from the picker

1. Choose the **Add web link** row at the bottom of the list and press `Enter`.
2. Type or paste an address in the search box.
3. You do not have to enter a title. If you leave it empty, the page title is fetched.
4. Press `Enter` to add it. Press `Esc` to go back to the list.

Example: Save your "Bean supplier order page". When you need to order, press `⌘⌥⇧G`, type "bean" and open it right away.

![The quick link picker showing five made-up café links](../images/quick-windows/quick-picker.png)

## Ring menu

The ring menu is a round menu that appears around the mouse pointer when you press a shortcut. Each slot holds one action. Use it to run things you do often, from any app.

### Creating a ring

1. Go to [Settings](16-settings.md) > **Ring Menu**.
2. Click **New ring** below the **Rings** list on the left.
3. Set the **Name** and **Shortcut** in the middle column.
4. Edit the action of each slot in the right column.

A new ring starts with **Terminal popup**, **Quick memo**, **Quick picker**, **Whiteboard** and **New memo**. When the list is empty, it says **No rings yet. Create one and fill it with the actions you use most.**

![The Ring Menu page in Settings](../images/quick-windows/ring-menu-settings.png)

### Ring settings

- **Name** — Up to 24 characters.
- **Shortcut** — Press it and the ring appears. The list shows each ring's shortcut, or **No shortcut** if there is none.
- **Quick shortcut** — Only F1 to F20 can be used. Hold it, point in a direction and release to run that slot at once.
- **Slots** — Choose from 4 to 8 slots. Reducing the number deletes the last slots, so Tome asks first.
- **Try it** — Shows the ring as a preview.
- **Delete ring** — Deletes the ring. You cannot delete a ring that a slot of another ring opens.

### Editing a slot

Choose a slot and a slot editor such as **Slot 1** appears on the right.

- **Name** — The name shown in the slot.
- **Icon** — Click **Change** and search for an icon. Type search words in English. Slots that open an app or an address use that app's icon or the site's icon.
- **Action** — The kind of thing the slot does.
- **Clear slot** — Empties the slot.

Drag slots in the slot list to change their order.

A slot with a missing required value is not saved. A message tells you what is missing.

### Action types

| Action | What it does |
| --- | --- |
| **Tome feature** | Opens one of: terminal popup, quick memo, quick picker, whiteboard, new memo, editor, capture region, new note, settings. Editor, new note and settings need an open Tome window. |
| **Run a workflow** | Runs a workflow from a project or a template. |
| **Open app, file or URL** | Opens an app, a file or folder, or a web address. Web addresses must start with http or https. |
| **Shell command** | Runs a command. The output goes to the output panel. |
| **Send keystrokes** | Sends up to 8 key combinations in order. |
| **Open a sub-ring** | Opens another ring. You can go up to 3 levels deep. You can also create one right away with **Create a new sub-ring**. |

**Shell command** has these values.

- **Working folder** — The default is your home folder.
- **Time limit (seconds)** — The default is 120 seconds. You can enter up to 3600 seconds.
- **Confirm before running** — When on, a confirmation card appears before running. On by default.

On macOS, **Send keystrokes** needs Accessibility permission. The permission status shows in the slot editor, and **Open System Settings** takes you straight there.

> Shell commands and keystrokes run as is on this Mac with your user permissions. Do not put passwords or tokens in commands.

### Using a ring

1. Press the shortcut you set.
2. The ring appears around the pointer.
3. Click a slot or press a number key `1`–`8`.

You can also choose with the keyboard.

| Key | Action |
| --- | --- |
| `1`–`8` | Run the slot with that number |
| Arrow keys + `Enter` or `Space` | Run the chosen slot |
| `Backspace` | Go back from a sub-ring to the ring above |
| `Esc` | Close |

A shell command slot with **Confirm before running** on shows a confirmation card first. **Cancel** is selected first, so click **Run** to run it.

## Screen capture

Screen capture takes a picture of part of the screen, one window or the whole screen. The picture goes to a note, the project captures folder or the clipboard.

### How to capture

- Click the **Screen capture** button at the bottom of the left rail. Choose **Region…**, **Window…** or **Full screen** from the menu.
- Press the region capture shortcut anywhere. The default is `⌘⇧2` on macOS and `Ctrl+Alt+2` on Windows.
- Click a **Capture region** slot in the ring menu.

The shortcut and the ring menu only capture regions. Choose window and full-screen captures from the rail menu.

Press `Esc` while capturing to cancel.

### Choosing where captures go

By default, Tome asks where to send each capture. In the **Where should this screenshot go?** window, pick one and click **Capture**.

- **Auto (recommended)** — If you are viewing a note tab, it goes into that note. Otherwise it is copied to the clipboard.
- **Insert into current note**
- **Save to project captures folder**
- **Copy to clipboard**

Destinations you cannot use right now are dimmed, with the reason. For example, without a note tab it says **Unavailable — no active note tab.**

Check **Remember my choice** and Tome stops asking. You can change it again in Settings.

If Tome is in the background because you are using another app, it does not ask. The capture is saved to the project captures folder.

After sending, the result appears briefly, for example **Screenshot copied to clipboard**. Pictures saved to the captures folder can be seen in the **Captures** section of the sidebar.

### Settings

Change these in [Settings](16-settings.md) > **Screen capture**.

![The Screen capture page in Settings](../images/quick-windows/settings-capture.png)

- **Region capture shortcut** — Starts a region capture from anywhere. A shortcut already used by another feature or by the OS is refused with an error.
- **Where to send captures** — Where captured pictures go. Choose **Ask each time** (default), **Auto (context-aware)**, **Insert into current note**, **Project captures folder** or **Clipboard**.
- **Screen Recording permission** — Shown on macOS only. Click **Open System Settings** to go to the permission screen.

### macOS Screen Recording permission

On macOS, Tome needs Screen Recording permission to capture. Without it, the **Screen Recording permission required** window appears. Click **Open System Settings** and allow Tome.

## Tray popover

Tome keeps an icon in the tray (the macOS menu bar). Even after you close the last window, Tome keeps running here.

Left-click the icon to open the **Quick Actions** popover.

- **Open** — Brings the Tome window back.
- **Add** — Choose **Add note**, **Add web link** or **Add folder link**.
- Open items right away from the **Frequent Items** and **Favorites** lists.
- **Close** — Closes the popover.

Right-click the icon to get **Open Tome** and **Quit**. **Quit** shuts Tome down completely. On macOS, **Start Docker Engine** or **Stop Docker Engine** may also appear, depending on the situation.

[Back to contents](README.md)
