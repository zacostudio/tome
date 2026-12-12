# Projects and files

This chapter covers the project file tree, the file browser, the code editor, the file viewers and folder sync.

## Projects

A project is a working folder you added to Tome. The **Projects** area of the left sidebar shows that folder's file tree.

How to open, switch and close projects is described in [Getting started > Projects](01-getting-started.md#projects).

If there are no projects, the sidebar shows **No projects**. You can open one right away with the **Open folder** button.

![The project file tree with changed files in color](../images/files/project-tree.png)

### Working with the file tree

Click **Projects** on the left rail to see the file tree.

- Click a folder to expand or collapse it.
- Click a file to open it in a tab.
- Hold `⌥` while clicking a file to open it in the other pane.
- Double-click a row to rename it in place.

Right-click a folder to get these items.

- **New File...**, **New Folder...**
- **Open Claude Code Here**
- **Reveal in Finder**, **Copy Path**, **Copy Relative Path**
- **Rename**, **Move to Trash**

Right-click a file to get **Open**, **Reveal in Finder**, **Copy Path**, **Copy Relative Path**, **Rename** and **Move to Trash**. Right-click an empty spot in the tree to get **New File...**, **New Folder...**, **Reveal in Finder** and **Copy Path**.

While another PC is controlling this PC through the remote screen, a **Send to Controlling PC** item also appears.

### Selecting and deleting several items

Hold `⌘` or `⇧` while clicking to select several items. Use **Move to Trash (N)** in the context menu to move them all to the Trash at once.

Tome always asks before deleting. If a file is open in a tab, the tab is closed first. If an item cannot be moved to the Trash, Tome asks once more whether to **Delete Permanently**.

### Dragging to move

Drag and drop a file within the tree to move it. Dragging to another disk copies it. Holding `⌥` when you drop always copies.

If an item with the same name already exists, the **An item named “name” already exists** window appears.

- **Replace**: Moves the original item to the Trash and puts the new one in its place.
- **Keep Both**: Keeps both items.
- **Skip**: Skips only this item.
- **Stop**: Stops the remaining work.
- Turn on **Apply to all** to use the same choice for the rest.

Progress is shown in the transfer panel.

### Git status colors

If the project is a Git repository, the tree shows status in color.

- Changed files get different colors depending on their status.
- Folders that contain changed files are lightly highlighted.
- Files that Git ignores are dimmed.

Git operations are described in [Git](06-git.md).

### Searching inside a project

Type the text you want to find in the **Search in files** box above the file tree.

- You can turn **Match case** and **Regular expression** on and off.
- Counts such as **Files: 3 · Lines: 12** appear above the results.
- If there are too many results, **Showing the first N lines only. Narrow the search.** appears.
- **Clear search** clears the search.

![Results of a project search](../images/files/project-search.png)

## File browser

The file browser lets you browse any folder on your computer inside a tab. As in Finder, you can copy, move, rename and move items to the Trash.

### Opening it

1. Click **File browser** on the left rail.
2. The sidebar shows **Favorites** and **Locations**. **Locations** has **Desktop**, **Documents**, **Downloads** and **Applications**.
3. Click a folder to open it in a tab.

The tab name is the folder name. You can open several tabs, and each tab has its own back and forward history.

Drag favorites to reorder them. Right-click a folder and choose **Add to Favorites** or **Remove from Favorites**. Only folders can be added to favorites.

![The file browser in list view](../images/files/file-browser.png)

### Views

There are four views: **View as List**, **View as Icons**, **View in Columns** and **Gallery**. In list view, click the **Name**, **Size**, **Modified** and **Kind** columns to sort.

### Context menu

Right-click a file or folder to get these items.

- **Open**, **Open in New Tab**, **Open to the Side**, **Open With**
- **Show Package Contents**
- **Quick Look**, **Get Info**
- **Add to Favorites**
- **Rename**, **Duplicate**, **Move to Trash**
- **Reveal in Finder**, **Copy Path**
- **Share…**, **Compress**, **Expand**
- **Make Alias**, **Make Symbolic Link**, **Tags**

**Open With** shows the default app at the top. Choose apps that are not listed with **Other…**. In search results, **Show in Enclosing Folder** also appears.

Right-click an empty spot to get **New Folder**, **New File**, **Show Hidden Files**, **Reveal in Finder**, **Copy Path** and **Connect to Server…**.

### Keyboard

These keys work when the list has focus.

| Key | Action |
| --- | --- |
| Arrow keys | Move the selection |
| `Space` | Quick Look |
| `Enter` | Rename |
| `Delete`, `⌘⌫` | Move to Trash |
| `⌘A` | Select all |
| `⌘C` / `⌘X` / `⌘V` | Copy / cut / paste |
| `⌘⌥V` | Move here (paste and move) |
| `⌘D` | Duplicate |
| `⌘T` | New tab |
| `⌘I` | Info panel |
| `⌘F` | Search |
| `⌘[` / `⌘]` | Back / forward |
| `⌘↑` | Enclosing folder |
| `⌘↓` | Open |
| `⌘⇧N` | New folder |
| `⌘⇧.` | Show or hide hidden files |
| `⌘Z` / `⌘⇧Z` | Undo / redo a file operation |

Type letters to jump to the first name that starts with them.

### Search and smart folders

Type a name in the **Search** box above the tab.

- Choose the scope: **Including subfolders** or **This Mac**. On Windows, it is **This PC**.
- Filter by kind: all, folders, images, movies, audio, documents or other.
- Filter by date: all, today, last 7 days, last 30 days or last year.
- Click **Save as Smart Folder** to keep this search in the sidebar.

### Other features

- **Connect to Server…** accepts smb, afp, nfs and ftp server addresses. You can pick recent and favorite servers again.
- The info panel shows size, location, created date, modified date and permissions.
- For iCloud files you can use **Download Now** and **Remove Download**.

Tags, Quick Look, iCloud and sharing work only on macOS. On Windows, shortcuts are created instead of aliases.

## What happens when you open a file

The rules are the same whether you open a file from the project tree, `⌘P` or the file browser.

| File | Where it opens |
| --- | --- |
| `.md`, `.markdown`, `.mdx` | Markdown editor |
| Images | Image viewer |
| PDF, audio, video | Read-only viewer |
| Other text files | Code editor |
| Binary files, text files larger than 10 MiB | Your computer's default app |

When a file opens in the default app, the notice **Opening the file in an external app.** appears.

## Code editor

The code editor is a tab for editing text files. It shows syntax colors for each language.

The code editor only edits and saves text. It has no autocomplete, go to definition or error markers.

![The code editor and the buttons at the top right](../images/files/code-editor.png)

### Buttons at the top right of the tab

- **Run This File**: Shown only for files that can be run. Runs this file.
- **Debug This File**: Shown only for files that can be run. Not available on Windows. See [Script debugger](07-terminal-and-scripts.md#script-debugger) for details.
- **Word Wrap**: Wraps long lines at the window width. On at first.
- **Open in External Editor**: Opens this file in another editor.

### Saving

Save with `⌘S`. **File > Save** in the menu does the same. Files are not saved to disk automatically.

Unsaved edits survive quitting and reopening the app. When you reopen, the notice **Restored N unsaved edits from the last session.** appears.

If another program changes the file, the editor reads the new content again. If you had edits in progress, they are dropped and **The file changed on disk, so your unsaved edits were dropped and it was read again** is shown.

If saving fails, **Could not save the file. Your edits are still in the editor.** appears.

### Formatting on save

Formatting is applied when you save.

- If the project has a Biome configuration, Biome is used.
- If there is no Biome configuration but there is a Prettier configuration, Prettier is used.
- If there is neither, the editor's built-in formatting is used.

Biome and Prettier are used for TypeScript, JavaScript, JSON, YAML, TOML, CSS, SCSS, Less, HTML, Vue and Svelte files. Even if formatting fails, the file is saved. In that case, **Could not format on save. The file was saved unchanged.** appears.

To format by hand, choose **Format Document** in the command palette (`⌘⇧P`). The shortcut is `⌥⇧F`.

### Editor settings

Change the font, line numbers, tab size, indentation and minimap in [Settings > Editor](16-settings.md#editor). These settings are shared with the note editor.

You can also change them with **Toggle Word Wrap**, **Toggle Minimap** and **Toggle Line Numbers** in the command palette (`⌘⇧P`).

### Viewing side by side in two panes

Drag a tab, or choose **Move to Other Pane** or **Open in Other Pane Too** from the tab menu, to view two panes side by side. When the same file is open on both sides, edits show on both sides. Undo works separately in each pane.

## File viewers

### Images

png, jpg, gif, webp, bmp, svg, ico, heic and tiff files open in the image viewer.

- Zoom from 10% to 1000% with the mouse wheel. Zooming centers on the pointer.
- When zoomed in, drag to move around.
- Double-click or click **Fit** to fit the image to the window again.

### PDF

PDFs open read-only. The toolbar lets you do the following.

- Show or hide thumbnails
- Previous page, next page
- Find. Open it with `⌘F` and type in the search box. `Enter` goes to the next result, `Esc` closes it.
- Zoom out, zoom in. Click the zoom level to go back to 100%.
- Fit to width

The zoom goes from 25% to 400% in 10% steps. `⌘=` zooms in, `⌘-` zooms out and `⌘0` resets the size. The last page you viewed is remembered, and the PDF opens at that page next time.

### Audio and video

mp3, wav, flac, aac, m4a, ogg, opus, mp4, mov, m4v, webm, mkv and avi files play in a read-only tab. A play button and a progress bar are shown.

### HTML files

An `.html` file opened from the tree or the file browser opens as source in the code editor. The rendered page is not shown. For HTML notes, see [Notes > HTML notes](03-notes.md#html-notes).

### Markdown

`.md` files open in a Markdown editor tab. The view modes are the same as for Markdown notes. See [Notes > Markdown notes](03-notes.md#markdown-notes).

### Web link windows

Opening a [web link](04-memos-and-quick-windows.md#web-links) as **Internal** opens it in a separate window. The same happens when you open it from the [quick link picker](04-memos-and-quick-windows.md#quick-link-picker) (`⌘⌥⇧G`).

- Sites such as Google Docs and Microsoft 365 open too.
- Links that open a new window open in another web link window.
- The window title follows the page title.

On macOS, you can use **Features > Web Tab Design Mode** in the menu. Turn it on with a web link window in front, and the element under the mouse gets an outline. Click an element to save a picture and a description file of that part. The paths of the two files go into the Claude Code input box you used last. They are not sent. It turns off when you press `Esc`, choose the menu item again or the page changes.

## Folder sync

Folder sync sends the contents of one folder to another folder so they match. Use it to back up to an external disk or a NAS. From the second run on, only changed files are sent.

### Opening it

- Click **Folder Sync** in the file browser toolbar. If you selected one folder, that folder is sent. Otherwise the folder you are looking at is sent.
- In the file browser, right-click a folder and choose **Sync Folder…**.

If another folder is open in the other pane, it is offered first as the destination.

![The file browser with the source and destination folders in two panes](../images/files/folder-sync-panes.png)

### Choosing where to send

The window has these fields:

- **Send from**: the folder to send. Use **Change** to pick another folder.
- **Send to**: type a path, or use **Choose Folder**. The buttons below fill in the folder in the other pane or a recent place.
- **Will land in**: the folder the files actually go into. Check it before you send.

![The Folder Sync window](../images/files/folder-sync-setup.png)

### Options

Click **Options** to expand them. When nothing is changed, **Defaults** appears next to it.

- **Send the folder** / **Send its contents**: sending the folder creates a folder of the same name inside the destination. Sending its contents puts the contents directly in the destination.
- **Delete what exists only at the destination**: makes the destination match the source exactly. Files that are not in the source are deleted at the destination.
- **Treat times within 1 second as the same file**: stops a NAS or external disk from receiving everything again each time.
- **Also match permissions and owner**: a NAS may not accept them and report errors.
- **Names to exclude (comma-separated)**: names of files or folders not to send.

![Options expanded with deleting turned on](../images/files/folder-sync-options.png)

### Preview and sync

Click **Preview** to see a list of what will be sent and what will be deleted. Nothing is sent or deleted yet. Items to delete are marked **To delete** in red.

![A preview result](../images/files/folder-sync-preview.png)

If the list is right, click **Sync as Previewed**. To change something, click **Back to Settings**.

If **Delete what exists only at the destination** is on, you must preview first. The **Sync** button stays disabled until you do.

If the destination or the source folder changes after the preview, the sync stops without starting. This keeps it from deleting items the preview did not list. Nothing is changed. Go back to settings and preview again.

If deleting is off, you can click **Sync** right away.

### Progress and finish

While syncing, you see the progress, the number and size sent, and the time left. **Stop** stops it. Files already sent stay at the destination, and running again sends only the rest.

**Close and Continue** closes the window, and the sync keeps going. Click the status bar item to reopen the window.

![The finished sync window](../images/files/folder-sync-done.png)

When it ends, **Sync finished** appears. Failed items are marked in red in the list. Press **Confirm** to clear the status bar item.

![The folder sync item in the status bar](../images/files/folder-sync-status.png)

Only one folder sync can run at a time.

[Back to contents](README.md)
