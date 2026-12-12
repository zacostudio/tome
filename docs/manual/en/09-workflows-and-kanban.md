# Workflows

This chapter describes workflows, which connect nodes with lines to run repetitive work automatically.

The examples use a made-up café, "Moonlight Roastery". You build a workflow that tidies up the morning bean stock memo with AI every day and keeps the result as a note.

## Opening workflows

Click the **Workflows** icon on the left rail to open the workflow sidebar.

The [command palette](02-screen-layout.md#quick-palettes) (`⌘⇧P`) also has two commands.

- **New workflow** — Creates a new workflow.
- **Open workflows** — Pick one from a list and open it.

## Workflow sidebar

The list at the top of the sidebar lets you choose between two sources.

- **Project** — Workflows of the project open now. If no project is open, "Open a project first." appears.
- **Templates** — Workflows you can use in any project.

Create a new one with **+ New workflow** at the bottom of the list, or **New workflow** when you right-click an empty spot. A window for the name appears first. Enter a name and click **Create**.

Right-click a workflow row to get these items.

- **Open workflow**
- **Duplicate**
- **Export to Templates** — Turns a project workflow into a template.
- **Use as project workflow** — Copies a template into the current project. Only on template rows.
- **Rename**, **Delete**

Hold `⌥` while clicking to open it in the other pane of a split view.

![The workflow sidebar showing one project workflow](../images/workflows/sidebar.png)

## Editor

Opening a workflow opens a canvas tab. You place nodes and connect them with lines to set the order.

### Tab bar and toolbar

- **Add node** — Opens the node list.
- **Run history** — Shows past runs.
- **Run workflow** — Starts a run. While running, it changes to **Stop run**.

The canvas toolbar has **Undo**, **Redo**, **Zoom out**, **Zoom in** and **Fit to view**.

### Adding nodes

Click **Add node** to open the node list. Type a name in **Find a node** to search. Click a node or drag it onto the canvas to add it.

| Category | Nodes |
| --- | --- |
| Triggers | Manual start, Schedule, Note saved, Capture saved, Redmine issue changed |
| Input | Ask for text |
| AI | AI request, Claude Code / Codex |
| Flow | Branch, Merge, For each item, Collect results |
| Output | Show message, Show notification |
| Notes | Create note, Append to note, Read note, Update note, Search notes |
| Files | Read file, Write file |
| Web | Fetch URL, Open URL, Web search |
| System | Read keychain, Shell command |

### Connecting and configuring

- Drag from a node's connection point to another node's connection point to connect them with a line.
- When a connection is not possible, the reason is shown: the value types differ, the line would loop back to where it started, or that input is already connected.
- Click a node to open **Node configuration** on the right. Set values in its **Inputs** and **Settings** parts.
- An input that is connected by a line shows "Comes from a wire."
- To delete a node, click **Delete node** in **Node configuration**, or select the node and press `Backspace`. Its lines are deleted too.
- With the pointer over the canvas, undo with `⌘Z`.

Example: Connect **Manual start** → **Read note** (the "Bean stock" note) → **AI request** ("Pick only the beans that are running low and make an order list") → **Create note**, in that order.

![The workflow editor with four connected nodes](../images/workflows/canvas.png)

## Running

Click **Run workflow** to start a run. Each node shows its status.

- Waiting, Running, Done, Failed, Skipped, Stopped, Interrupted, Missed

If the same workflow is already running, a new run is not started.

### Asking for values during a run

When a run reaches an **Ask for text** node, a window asks for a value. The window title is the question set in the node, or "Enter a value" if there is none.

- Enter a value and click **Send** to continue the run.
- Click **Stop run** or close the window to stop the run.

Example: Add a node that asks "Enter the name of the beans that arrived today". Each run then takes that day's beans and appends them to a note.

### Run history

**Run history** collects past runs.

- It shows how each run started: Run by hand, Schedule, Note saved, Capture saved or Redmine issue.
- Select a run to see the steps and results of each node.
- Only the first 64 KB of a result is kept. The rest is cut.

![Run history with one finished run](../images/workflows/run-history.png)

## Starting automatically

Of the trigger nodes, **Schedule**, **Note saved**, **Capture saved** and **Redmine issue changed** can start a workflow by themselves.

1. Put a trigger node at the start of the workflow.
2. Set the condition in the node configuration. For **Schedule**, write the time as cron. For **Redmine issue changed**, set **Check every (minutes)**.
3. Turn on the **On** switch.

While the switch is on, the workflow runs whenever the condition is met. Things that happened while Tome was closed are not run later.

Example: Set a **Schedule** trigger to 8 every morning, and the order list note is ready before you start work.

[Back to contents](README.md)
