# Notes

This chapter explains how to create, organize and find notes, and how to edit each kind of note.

The examples use a made-up café project, "Moonlight Roastery". Follow along by creating notes such as a menu plan, bean notes and opening preparations.

## Opening the notes sidebar

Click the **Notes** icon on the left rail to open the notes sidebar.

At the top of the sidebar is a list for choosing one of three sections.

- **Notes** — Shows notes and groups. This section is selected at first.
- **Captures** — Shows saved screen captures by folder. Click one to open it in an image tab.
- **Boards** — Shows saved whiteboards, newest first. Use **+ New whiteboard** at the bottom to open a new board.

In **Captures** and **Boards**, you can right-click to create and rename folders. The file menu has **Open**, **Rename**, **Reveal in Finder**, **Copy name** and **Delete**. Deleted files go to the Trash.

![The notes sidebar showing groups and several kinds of notes](../images/notes/sidebar-tree.png)

## Creating notes

Click the **+** button (**Create new**) at the top of the sidebar to get this menu.

- **Add note** — A Markdown note
- **Formatted Note** — A note you write like in a word processor
- **Add mind map**
- **Import mind map…**
- **Add sdoc document**
- **Add web link** — See [Web links](04-memos-and-quick-windows.md#web-links).
- **Add folder link**
- **Add group**

Right-clicking an empty spot in the tree shows the same menu. The **Features** menu in the macOS menu bar also has **Add Note** (`⌘N`), **Add Mind Map**, **Import Mind Map…** and **Add sdoc Document**.

**Add note** and **Formatted Note** open a new tab with an empty title. The note appears in the sidebar when you save it for the first time (`⌘S`).

Example: Press `⌘N`, type `# Autumn season menu` on the first line, then press `⌘S`. An "Autumn season menu" note appears in the sidebar.

## Organizing with groups

A group is a folder that holds notes. You can also create subgroups inside a group.

- The tree lists groups first. Notes follow, most recently edited first.
- Click a group to expand it. Click a note to open it in a tab.
- Hold `⌥` while clicking a note to open it in the other pane of a split view.

Right-click a group to get **Add note**, **Formatted Note**, **Add mind map**, **Import mind map…**, **Add sdoc document**, **Add subgroup**, **Rename** and **Delete**.

When you create a note from the group menu, a name field appears inside the group first. Type a name and press `Enter` to create and open the note. Leaving the name empty cancels it.

Deleting a group does not delete the notes in it. The notes move to the uncategorized area.

Example: Create a "Moonlight Roastery" group, then create "Menu" and "Opening prep" subgroups under it.

### Renaming and selecting several items

- Double-click a group or note row to rename it. **Rename** in the context menu does the same. Press `Enter` to confirm and `Esc` to cancel.
- Mind maps and sdoc documents are not renamed separately. The title inside the document is the name.
- Hold `⌘` or `⇧` while clicking to select several items. With several items selected, the context menu has only **Add to Favorites** and **Delete**. Deleting several notes cannot be undone.

### Note context menu

Right-click a single note to get these items.

- **Open**, **Copy ID**
- Export items — These differ by note type. For Markdown and formatted notes, it is **Save as file**.
- **Make an sdoc copy** — Only for Markdown notes and HTML notes. The original note stays as it is.
- **Save as Markdown** — Only for formatted notes.
- **Rename**, **Add to Favorites**, **Delete**

Deleting a note cannot be undone.

## Drag and drop

- Drag a note or group onto another group to move it into that group.
- Drop it on an empty spot in the tree to move it to the top level (uncategorized).
- Drag a note out of the sidebar onto another note's editor to insert that note's text.
- You can drag images from **Captures** onto a note editor.

### Dragging files into the app

When you drag files from Finder onto the Tome window, they are handled according to their type.

| Dropped file | Result |
| --- | --- |
| `.pdf` | Registered as a PDF note. Dropped on a group row, it is registered in that group. PDFs that are already registered are skipped. |
| `.md` | Becomes a Markdown note. The file name becomes the title. |
| `.opml` | Imported as a mind map. |
| Onto an open note editor | Attached to that note. Images go in as images, other files as links. |
| Any other file | Opens in a file tab. Folders open in a file browser tab. |

You can also pick PDF files to register with **Import PDF** in the command palette (`⌘⇧P`).

## Finding notes

Type in the search box at the top of the Notes section (**Search note titles and text**).

- It searches note titles and text together. While you type, a result list replaces the tree.
- Each result row shows an icon, the title and part of the text. Click it to open the note.
- The context menu of a result row is the same as in the tree.
- Press `Esc` to clear the search. Use `↑` `↓` to bring back earlier searches.
- If no note matches, "No matching notes." appears.

Notes have no tags. Search looks only at titles and text.

## Note types

You can tell note types apart by their sidebar icons.

| Type | How to create it |
| --- | --- |
| Markdown note | **Add note**, `⌘N` |
| Formatted note | **Formatted Note** |
| Mind map | **Add mind map**, **Import mind map…** |
| sdoc document | **Add sdoc document** |
| PDF note | Drag and drop a PDF file, **Import PDF** |
| HTML note | Not in the app menus. See the HTML notes section below. |

## Markdown notes

The basic note, written in Markdown syntax.

### View modes

The tab bar has three view mode buttons.

- **Editor** — Shows only the source text.
- **Side by Side** — Shows the source on the left and the preview on the right. This is the default.
- **Preview** — Shows only the rendered result.

The mode you pick is kept for next time.

![A Markdown note open in Side by Side mode](../images/notes/markdown-split.png)

### Tab bar buttons

- **Narrow view** / **Wide view** — Changes the text width of the preview. Appears only while the preview is visible.
- **Popup Preview** — Opens the preview in a separate window. See "Preview window" below.
- **Run with AI** — Sends the note content to an AI CLI for processing. Visible only when an AI CLI is installed. Describe what you want in "How should the note content be processed?" and pick a tool in **Select CLI**. You can apply the result to the note.
- **Print** — Opens the preview window and brings up the print dialog. You can save as PDF from the print dialog.

### Writing

- Press `Enter` in a list and the next item marker is added automatically. When you change the indent with `Tab` and `⇧Tab`, numbers are renumbered.
- The first `# heading` becomes the note title. Once you rename the note yourself, the title no longer follows the heading.
- A note saved without a title is named "Untitled".
- Drag or paste a file into the editor to attach it. Images go in as pictures, other files as a link on one line.
- In the preview, click a task list checkbox to check or uncheck it.

### Links

- Write `note:` followed by a note title, such as `note:Autumn season menu`, to link to that note.
- A link of the form `#heading` jumps to that spot in the same note.
- `http` links open in your browser. Attachment links open in the default app.

### Saving

- Save with `⌘S`. **Save** in the **File** menu and **Save** in the command palette do the same.
- Unsaved text is kept aside. When you restart the app, your text comes back.
- If the same note was changed elsewhere while you were editing, your text is kept as a copy of the note.

### Zooming and finding in the preview

These work in Side by Side and Preview modes. The cursor must be outside the editor.

- `⌘=` zooms in, `⌘-` zooms out, `⌘0` resets the size.
- `⌘F` finds text in the preview.

### Related settings

- Choose the preview style in **Preview Theme** under [Settings > Markdown](16-settings.md#markdown).
- Change the font, line numbers, tab size and minimap in [Settings > Editor](16-settings.md#editor).
- The command palette has **Toggle Word Wrap**, **Toggle Minimap**, **Toggle Line Numbers** and **Format Document** (`⌥⇧F`).

## Formatted notes

A note you write like in a word processor, without Markdown syntax. Create one with **Formatted Note**.

The tab bar buttons are the same as for Markdown notes, except that there are no view mode buttons.

### Toolbar

- **Paragraph style** — Body, Heading 1 to 4
- **Bold**, **Italic**, **Underline**, **Strikethrough**, **Inline Code**
- **Bulleted List**, **Numbered List**, **Task List**, **Quote**, **Code Block**
- **Link**, **Table**, **Insert image**
- **Text color** — red, orange, green, blue, purple, gray
- **Highlight color** — yellow, green, blue, pink, purple
- **Align left**, **Align center**, **Align right**
- When the window is narrow, the remaining buttons go into **More**.

Use the **Table** menu to insert a table and to add or remove rows and columns.

Images must be PNG, JPEG, WebP or GIF and smaller than 8 MB.

![The formatted note toolbar and a table with colors](../images/notes/richtext-toolbar.png)

### Save as Markdown

**Save as Markdown** in the editor's context menu or the sidebar menu creates a new Markdown note from the content. Formatting that Markdown does not have, such as underline, text color, highlight color and alignment, is dropped. A notice tells you what was dropped.

If there is no title, the first line becomes the title.

## HTML notes

A note whose body is an HTML document. It is shown as a rendered page.

You cannot create an HTML note from the app menus. HTML notes are created in these cases.

- When an AI tool or the Tome CLI creates an HTML note
- When you create a dictation summary with an HTML template and send it to a note

One button in the tab bar switches between the preview and the source view. Edit in the source view and save with `⌘S`. A blue dot shows when there are unsaved changes.

- Zoom in and out with `⌘=` `⌘-` `⌘0`.
- Links starting with `note:` open other notes. External links open in your browser.
- **Save as file** in the sidebar menu saves it as a complete HTML file.

### Slides and slideshows

You can also use an HTML note as a slide presentation. Put this line in the document's `<head>`.

```html
<meta name="tome:view" content="slide">
```

- One `<section class="slide">` is one slide. Without sections, slides are split at the outermost `<hr>` elements.
- The default size is 1280×720. You can change it, for example with `<meta name="tome:slide-size" content="1920x1080">`.

The preview shows one slide at a time. The bar at the bottom has previous and next slide arrows, a page number such as "3 / 12", a progress bar and a **Full screen** button.

- `→`, `PageDown` and `Space` go to the next slide.
- `←` and `PageUp` go to the previous slide.
- `Home` and `End` go to the first and last slide.
- Clicking the left part of a slide also goes to the previous slide.
- The last slide you viewed is remembered for each note.

Click **Full screen** to open a separate slideshow window starting at the current slide. The keys are the same. Close it with `Esc` or `⌘W`. Slides you move to in the slideshow are reflected in the tab too.

Example: Turn a "Moonlight Roastery opening guide" note into a three-slide deck and show it at staff training.

![A slide note showing slide 2](../images/notes/slide-deck.png)

## sdoc documents

sdoc is a structured document format that holds tables, tasks, questions and diagrams. Create one with **Add sdoc document** and it opens with the title "New document". When you create it from a group menu, Tome asks for a name first, and that name becomes the first heading.

The tab bar buttons are as follows.

- Switch between **Preview** and source view
- In the preview — **Outline** (click a heading to jump to it), change the text width
- In the source view — **Align table columns** (lines up the column widths of tables)
- Always — **Popup Preview**, **Print**, **Export** (**Export as HTML…**, **Export as Markdown…**)

Some things can be done right in the preview.

- Check off tasks.
- Change the value of a status cell.
- Type an answer in a question cell and press `Enter`. The answer goes into the document source.
- Copy code with **Copy code** on a code block.

If the document has syntax problems, a "N problems in the document" notice appears at the top.

Example: Create an "Opening checklist" sdoc and add a table with equipment, owner and status columns.

![An sdoc document open in preview](../images/notes/sdoc-preview.png)

## Mind maps

A note for organizing ideas by branching them out.

### Creating

- **Add mind map** — "New mind map" opens and you can edit the central node right away. When you create it from a group menu, Tome asks for a name first, and that name becomes the central node.
- **Import mind map…** — Pick a Markdown or OPML file to turn it into a mind map.
- Dragging an `.opml` file into the app also imports it.

### Keyboard

Use these with a node selected.

| Key | What it does |
| --- | --- |
| `Tab` | Add a child node |
| `Enter` | Add a sibling node below |
| `⌥Enter` | Add a sibling node above |
| `⌘Enter`, `Space` | Edit the node text |
| `⌥.` | Collapse / expand |
| `⌘L` | Connect to another node |
| `Esc` | Leave connect mode or focus mode |

### Toolbar and menus

The toolbar has **Make a task**, **Add memo…**, **Insert image…**, **Connect to another node**, **Collapse** / **Unfold**, **Focus on this branch**, **Export**, **Show settings** (`⌘⇧I`) and **Show outline** (`⌘⇧O`).

Right-click a node to get items for adding, editing, moving and deleting nodes, memos, links and images, and **Branch color…**. Right-click a connection line to get **Edit label**, **Arrows on both ends**, **Arrow on one end** and **Delete connection**.

### Mind map settings

Click **Show settings** to open the **Mind map settings** window.

- **Map** — layout (both sides, left, right, down), branch lines (curved, straight, elbow), theme (default, vivid, mono)
- **Node** — shape, fill color, border color, text color, bold, italic, size, **Reset this node**

### Exporting and limits

The **Export** menu has **Export as Markdown…**, **Export as OPML…**, **Export as PNG image…** and **Print to PDF…**. **Print to PDF…** works only on macOS. A notice tells you about things the format cannot hold (images, connection lines and so on).

- A node can hold only one image.
- Drop an image file on the map to put it in the node where you dropped it.
- Links can only be `http`, `https` or `mailto`.

Example: Put "Autumn menu" in the center and branch out "Drinks", "Desserts" and "Beans".

![A mind map with three branches](../images/notes/mindmap.png)

## PDF notes

Registering a PDF file makes it a PDF note. Drag a PDF into the app, or use **Import PDF** in the command palette (`⌘⇧P`).

A PDF note opens in a PDF viewer tab. See [Projects and files > PDF](05-files.md#pdf) for how to use the viewer.

**Save as file** in the sidebar menu exports the PDF file.

## Whiteboard tabs

A board for drawing freely. Your boards are collected in the **Boards** section of the notes sidebar.

There are three ways to open a new board.

- **+ New whiteboard** in the **Boards** section of the notes sidebar
- **New whiteboard** in the command palette (`⌘⇧P`)
- **New Whiteboard Tab** in the **Features** menu

A board is saved when you first draw something. A board with nothing drawn is not kept. After that, it saves automatically every time you change it, and you can also save right away with `⌘S`.

The tab bar buttons are as follows.

- **Load capture** — Pick a saved screen capture and place it on the board.
- **Save as PNG** — Saves the board as a PNG in the captures folder.
- **Send to Claude** — Saves a PNG and puts its file path in the input box of the open Claude Code tab. If no Claude Code tab is open, it only saves the PNG.

You can also drag a board from the **Boards** section onto a note editor.

To draw right away while using another app, use the [whiteboard window](04-memos-and-quick-windows.md#whiteboard-window).

## Writing notes by voice

There is no dictation button inside the note editor. To create a note by speaking, use **Send to note** in **Dictation**. See [Dictation](14-playground-and-dictation.md) for how.

## Preview window

A separate window that shows a note in its rendered form. Use it to keep the result beside you while you edit.

Open it by clicking **Popup Preview** in the tab bar of a Markdown note, formatted note or sdoc document.

- The window shows the note title, **Created** and **Updated**.
- When you save the original note, the window content updates.
- When you delete the original note, the window closes.
- Clicking a task checkbox saves it to the note at once.
- Find with `⌘F` and close with `⌘W`.

The **Print** button also opens this window and brings up the print dialog.

[Back to contents](README.md)
