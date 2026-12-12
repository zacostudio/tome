# Git

This chapter explains how to use the Git sidebar to review changes, commit, and work with branches and worktrees.

## Opening the Git sidebar

Click **Git** on the left rail. The number on the icon is the number of changed files.

The sidebar shows the current project's repository. Submodules and worktrees are shown too.

If the project folder is not a repository, the sidebar shows the repositories inside it. If there is no repository directly inside it either, **No git repositories directly in this folder** appears.

![The Git sidebar and the commit box](../images/git/sidebar.png)

## Sidebar layout

The top row is the repository row.

- Use the arrow to collapse or expand the repository.
- Use the branch name button to switch branches.
- **↑N Push** is the number of commits not pushed yet.
- **↓N Pull** is the number of commits not pulled yet.
- When nothing has changed, **No changes** appears.
- The **…** button (**More**) opens the Git menu.

Below it is the list of changed files. Then come the **SUBMODULE** rows and the worktree rows.

Worktree rows can carry these marks.

- **main**: The repository's original folder.
- **AI**: A worktree created by running an issue.
- **Locked**: A worktree locked in Git.
- **Folder missing**: A worktree whose folder is gone.

## Staging files and discarding changes

Each changed-file row has buttons.

- Use the checkbox to **Stage** or **Unstage** the file.
- **Discard Changes** discards the changes to that file. Tome asks first whether you really want to discard them.
- Click the row to open a diff tab.
- Hold `⌥` while clicking to open the diff in the other pane.

## Committing

1. Stage files.
2. Write a message in the **Commit message** box.
3. Click **Commit** or press `⌘Enter`.

The large button changes with the situation.

- When there are staged files, it is **Commit**.
- When nothing is staged but there are commits to push or pull, it is **Sync Changes** with the counts (↑a ↓b).
- When there is neither, it cannot be clicked.

While working, it shows **Committing…** or **Syncing…**.

## Git menu

Click **…** on the repository row to get these items.

- **Select All**: Stages all files.
- **Clear Selection**: Unstages all files.
- **View as Tree** / **View as List**: Changes how the file list looks.
- **History**: Opens the commit history tab.
- **Generate Commit Message**: Writes a commit message with AI.
- **Commit & Sync**: Syncs right after committing.
- **Pull**, **Push**, **Fetch**
- **Create Branch…**
- **New Worktree…**
- **Save Stash…**, **Pop Stash…**
- **Run with Multiple Agents…**: Only on the project's own repository row.

While another Git operation is running, the menu is dimmed and **Another Git operation is running. Try again when it finishes.** appears.

### Writing commit messages with AI

**Generate Commit Message** needs at least one staged file. If supported AI CLIs are installed on your computer, items for each tool also appear, such as **Generate Commit Message (CLI name)**. If the box already has text, Tome asks first whether to overwrite it.

## Branches

Click the branch name on the repository row to open the branch list.

- Pick a branch to check it out.
- Use **Create Branch…** to create a new branch.

## Continuing a stopped operation

If a rebase or merge stops partway, a notice bar appears in the sidebar.

- Rebase: **Continue** or **Abort rebase**
- Merge: **Abort merge**

Tome asks for confirmation before aborting. If a pull stops on conflicts, **Pull stopped on conflicts — N file(s)** appears.

## Diff tab

Click a changed file to open a diff tab.

- Choose between **Inline** and **Side by Side** views.
- Changed images are shown before and after. You can view them side by side, compare them with a slider, or overlay them.
- Binary files show **Binary file — no diff to show**.

![The diff tab in side-by-side view](../images/git/diff.png)

### Leaving notes on a diff and sending them to Claude Code

You can add notes to a text diff and send them all to Claude Code at once.

1. Move the mouse over the content on the right. A **+** appears next to the line number.
2. Click **+** and write a note. Save with `⌘Enter`, cancel with `Esc`.
3. Use **Edit** and **Delete** on saved notes.
4. Click **Send (N)** at the top right to send all notes to the Claude Code tab you used last.

Sent notes are marked **Sent**. Click **Resolve** to clear them. If a line with a note changes, **Line changed** appears. If there is no tab to send to, **Click a Claude Code tab once first** appears.

Notes are lost when you quit the app.

## Resolving conflicts

The diff tab of a conflicted file has three parts: **Current**, **Incoming** and **Result**.

1. For each conflict, choose **Current**, **Incoming** or **Both**.
2. Move between conflicts with **Previous conflict** and **Next conflict**.
3. To choose for the whole file at once, click **Use current file** or **Use incoming file**.
4. When **N conflicts left** at the top reaches 0, click **Mark as resolved**.

![The conflict resolution screen](../images/git/conflict.png)

## History

Choose **History** in the Git menu to open the commit history tab.

- Search by message, author or hash in the search box (**Search message · author · hash**).
- Pick the branch to view with **Choose a branch to view**.
- Choose a horizontal or vertical split layout.
- Select a commit to see its changed files and diff. Choose a unified or side-by-side diff. Side-by-side is available only when the view is wide enough.

Right-click a commit to get these items.

- **Copy short hash**, **Copy full hash**, **Copy commit message**
- **Go to parent commit**
- **Check out this commit**: Tells you first that this leaves you in a detached HEAD.
- **Create branch here**, **Create tag here**
- **Open Redmine #N**: Shown when Redmine is connected and the commit message has an issue number.
- **Revert this commit**

Right-click a file to get **Open file**, **Open file at this commit**, **History of this file**, **Copy path** and **Copy file name**.

![The history tab](../images/git/history.png)

## Worktrees

A worktree is a second checkout of the same repository in another folder. Use it to work on several branches of one repository at the same time.

### Creating a worktree

1. Choose **New Worktree…** in the Git menu.
2. Enter a **Name**. Only lowercase letters, digits, `.`, `_` and `-` are allowed, up to 40 characters. The first character must be a lowercase letter or a digit.
3. Choose a **Start from** point. Pick a branch from the list, or type a tag or commit hash. It starts as the current branch.
4. Enter a **New branch** name if needed. If you leave it empty, `wt/name` is created.
5. Click **Create**.

The new worktree is created in a separate folder inside the repository. While it is being set up, the row shows **Preparing**. If setup fails, **Install failed** appears.

### Worktree row menu

Right-click a worktree row to get these items.

- **Commit History**
- **Reveal in Finder**
- **Open in Terminal**
- **Remove…**: Deletes the worktree. Tome tells you if there are uncommitted files or unpushed commits. You can also choose **Delete Branch** at the same time.

## Run with multiple agents

This feature gives the same request to several Claude Code agents and lets you compare the results.

1. Choose **Run with Multiple Agents…** in the Git menu of the project's repository row.
2. Enter the request and the number of agents (2 to 4).
3. Each agent works in its own worktree. These worktrees are marked **AI**.
4. In the results comparison tab, click **Keep This Result** on the result you like.

How to use Claude Code is described in [AI](08-ai.md).

[Back to contents](README.md)
