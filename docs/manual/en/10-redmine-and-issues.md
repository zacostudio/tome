# Redmine and issues

This chapter explains how to view and edit Redmine issues and GitHub, Linear and Jira issues inside Tome.

Tome has two places for issues. **Redmine** on the left rail is only for Redmine. **Issues** below it handles GitHub, Linear and Jira. Clicking either icon only changes the sidebar. A tab opens when you click an item in the list.

## Adding a Redmine server

To use Redmine, add a server first. You can add several servers, and one of them is the default server.

1. Open [Settings](16-settings.md#issue-tracking) and choose **Issue Tracking** in the list on the left.
2. Click **Add server** in the **Redmine** group. A new server card appears, already expanded.
3. Enter a name that is easy to recognize in **Name**, for example "Work" or "Personal".
4. Enter the URL of the Redmine server in **Server URL**.
5. Under **API Token**, click **Add token**, paste the value you copied from **My account > API access key** in Redmine, and click **Save token**.
6. Click **Redmine Sync**. Statuses, trackers, priorities, activities, custom fields and the user list are fetched from the server. When it is done, a notice shows how many were fetched.

![The empty Issue Tracking settings](../images/redmine/settings-empty.png)

The first server you add becomes the default server automatically. To make another server the default, click **Make default** on its card. The default server is marked **Default server**.

A saved token cannot be viewed again. To change it, click **Replace token** and paste the new value. A server card without a token is marked **No token**.

### Other items on the server card

- **Default project**: The id or identifier of the project whose user list is fetched during sync.
- **Body format**: Choose **Auto**, **Textile** or **Markdown**. If formatting marks show up as plain text in issue descriptions, pick the right format here.
- **Custom field IDs (advanced)**: Custom field numbers used in the filters of the [CLI](17-cli.md). Usually left empty.
- **Delete server**: Removes the server from the list.

### Settings that apply to all Redmine servers

- **Issue text size**: Choose **Small**, **Medium** or **Large** for the text in issue tabs. Check it right away with **Preview**.
- **Claude permission mode**: The permission mode used when **Run with AI** runs Claude Code. Choose **Follow the settings files**, **default**, **acceptEdits**, **plan**, **auto** or **bypassPermissions**. It is not used when running with Codex.
- **Log the AI run on the issue**: When on, a comment is left on the issue after **Run with AI** finishes. The comment is posted with your account, and its first line says it was written by AI.

## Viewing the issue list

Click **Redmine** on the left rail to show the issue list in the sidebar.

![The Redmine sidebar when there is no server](../images/redmine/sidebar-no-server.png)

If you have not added a server yet, the message "No Redmine server is configured." and an **Open settings** button appear. If you added a server but have not synced it, the message "This server has not been fetched yet." and a **Fetch now** button appear.

The top row of the sidebar has three things.

- Server picker: Switches between the servers you added.
- **Choose a project**: Picks the project to view. The list is split into **Favorites** and **All projects**. Move projects you use often to the top with **Add to favorites**.
- **Refresh issues**: Fetches the list from the server again.

### Searching and filtering

- Type in the **Find issues** box to filter the list. If you type a number, **By number** appears and takes you straight to that issue.
- Use the status chips to choose **Open**, **Closed** or **All**.
- Narrow the list with the **Assignee** and **Tracker** chips.
- In **Sort by**, pick the field to sort on and choose **Ascending** or **Descending**. There are 17 fields, including updated date, created date, number, priority, status, subject, assignee and due date.

### Saved filters

You can save conditions you use often as filters.

1. Click **New filter**.
2. Enter a **Filter name**.
3. Add conditions with **Add condition**. For each condition, choose a field, a comparison and a value.
4. The comparisons are **is**, **is not**, **contains**, **does not contain**, **from**, **until**, **between**, **any value** and **no value**.
5. Values can also be special values such as **Me**, **Open**, **Closed** and **All**.
6. Below, "N issues match right now." shows the number of results in advance.

Saved filters appear as chips. From a chip's menu, choose **Edit** or **Delete**.

### A row in the list

Each row shows the tracker, status, priority, category, assignee, number, due date and when it last changed.

- Click the status to change it in place.
- If there are sub-issues, expand them with **Expand sub-issues** and collapse them with **Collapse sub-issues**.
- When the list is long, click **Load more** at the bottom.

### Mouse and keys

- Click a row to open that issue in a tab.
- Hold `⌥` while clicking to open it in the other pane.
- Hold `⌘` or `⇧` while clicking to select several rows without opening the issues. Use this to copy the numbers or links of the selected issues at once.

### Context menu

- **Handle with Claude Code**: Opens a Claude Code session that takes on this issue. See [AI](08-ai.md).
- **Run with AI**: Runs this issue with the default AI CLI. Each installed AI CLI has its own **Run with AI (name)** item.
- **Copy issue number**, **Copy issue link**: Copy the issue number or link.

With several rows selected, only **Copy issue number** and **Copy issue link** appear.

## Creating a new issue

1. Choose a project in the sidebar first.
2. Click **New issue**.
3. Fill in the tracker, subject, description, status, priority, assignee, category, version, parent issue, start date, due date, estimated time, % done and custom fields.
4. If needed, turn on **Private** and choose **Watchers**.
5. To attach files, click **Add files** under **Attachments**.
6. Click **Create**. A notice shows the number of the new issue.

## Viewing and editing issues

Click an issue in the list to open an issue tab.

### The header

- The subject is at the top. Click it to edit it right there.
- **Reload** fetches the issue from the server again.
- **Browser** opens this issue in your web browser.
- **Save** sends your changes to the server.
- The created, updated and closed dates are shown too. Private issues are marked **Private**.

### Editing fields

In the field table you can edit **Tracker**, **Assignee**, **Status**, **Priority**, **Category**, **Version**, **Parent issue**, **Start date**, **Due date**, **% Done**, **Estimated** and custom fields. **Author** and **Spent time** are view only.

Your changes do not go to the server until you click **Save**.

- When saving is done, "Saved." appears.
- Fields the server did not accept go back to the server's values.
- Fields that someone else changed on the server in the meantime are marked **Changed on server**. These fields are not sent. Saving once more overwrites them with your values.

### Logging time

At the bottom of the field table is a row for logging time.

1. Enter the hours as a number in **Log time**.
2. Choose an **Activity**. If you leave it empty, **Default** is used.
3. Enter a **Time comment** if needed.
4. Click **Save**. A new time entry is created when the issue is saved.

After saving, this row is cleared. The time must be greater than 0. The total time logged so far is shown in **Spent time**.

### Relations

Related issues are shown in the **Parent**, **Children** and **Related** groups.

- Click **Add relation**, then enter the **Issue number** and choose the relation type.
- The relation types are **Related to**, **Duplicates**, **Duplicated by**, **Blocks**, **Blocked by**, **Precedes**, **Follows**, **Copied to** and **Copied from**.
- For **Precedes** and **Follows** you can enter a **Delay (days)**.
- Delete relations you no longer need with **Delete relation**.

### Watchers

If the server provides the watcher list, a **Watchers** group appears. Add people with **Add** and remove them with the minus button next to their names.

### Description

Click the **Description** part to edit it. `Enter` starts a new line. `Esc` goes back to how it was before editing. If the description is empty, "No description." appears.

### Attachments

The **Attachments** group shows the list and number of attached files.

- Click a file name to download it and open it in a read-only tab. Formats Tome cannot open are opened in the default app.
- Click the small **Save to disk** icon to download without opening.
- Click **Attach files** to pick files and upload them. You can pick several files at once.

### History and comments

The **History** group shows the comments and field changes so far. If there are none yet, "No history yet." appears.

Write comments in the comment box at the bottom.

1. Write in the **Write a comment** box.
2. To mention someone, type `@`. When the list of people appears, pick a name.
3. To hide it from others, turn on **Private**.
4. Click **Post**.

### Run with AI

Click **Run with AI** in the header of the issue tab to hand this issue to Claude Code or Codex. Progress appears in the **AI progress** panel.

- Choose the tool in **AI CLI used for the run**.
- The status is shown as **Running**, **Waiting for you**, **Finished**, **Failed** or **Stopped**.
- When the AI asks for permission, click **Allow** or **Deny**.
- Send more instructions with **Keep talking**, or stop it with **Stop**.

This feature needs a project open in the window. Claude Code or Codex must be installed.

If the issue cannot be loaded, "Could not load the issue." and a **Retry** button appear.

## GitHub, Linear and Jira issues

**Issues** is where you view GitHub issues and pull requests, and Linear and Jira issues, in Tome.

### Adding an account

1. Open **Issue Tracking** in [Settings](16-settings.md#issue-tracking).
2. Under **Add account** in the **Other tracker accounts** group, click **GitHub**, **Linear** or **Jira**.
3. Enter a name that is easy to recognize in **Name**, for example "Work GitHub".
4. Check the **API address**. The description below the field shows the address format for each service.
5. Enter the **Token** and save it.
6. Click **Test connection**. On success, "Connected." and the signed-in name appear.

Each service needs slightly different values.

- **GitHub**: Works with both github.com and GitHub Enterprise. Enter a personal access token. It needs read and write access to Issues and Pull requests, and read access to Checks.
- **Linear**: Enter a Personal API key created in Linear under Settings → Security & access.
- **Jira**: Enter the site address and choose a **Sign-in method**. **Cloud** uses an **Email** and an API token. **Data Center** uses a personal access token.

Addresses must start with `https://`. A saved Token cannot be viewed again. To remove an account, click **Delete account**.

![The Issues rail with no account](../images/redmine/tracker-no-account.png)

### Viewing the issue list

Click **Issues** on the left rail. If there is no account, "No account connected." and an **Open Issue Tracking settings** button appear.

1. Choose an account in the top row.
2. Choose where to look in **Pick a scope**. For GitHub, this is a repository. For Linear and Jira, it is a team or project.
3. The list appears. Click **Refresh** to fetch it again.

Ways to narrow the list:

- Type in the **Search title and body** box.
- On GitHub, switch between **Issues** and **PRs**.
- Turn on **Mine** to see only items that involve you.
- Use the state chips to choose **Open**, **Closed** or **All**.

**PR for the current branch**, above the list, shows the pull request of the current Git branch separately. It is always shown, whatever the filters. If there are many results, "There are more. Narrow the conditions." appears.

Click an item to open a detail tab. Hold `⌥` while clicking to open it in the other pane. The context menu has **Handle with Claude Code**, **Open in browser**, **Copy link** and **Copy branch name**. **Copy branch name** appears only for items that have a branch name.

### Detail tab

- The header shows **Refresh**, **Open in browser**, **State**, **Assignee**, **Labels** and **Branch**.
- Change the state with **Change state**. Only the states that item can move to are shown.
- The **Description** and **Comments** are shown. If there are very many comments, you have to see the rest in the browser.
- Write in the **Write a comment…** box and click **Comment** to leave a comment.

Pull requests show two more things.

- The **Checks** list: The result of each check is shown as **Passed**, **Failed**, **Running** or **Skipped**. If a check failed, click **Send failed checks to Claude Code** to hand it to Claude Code.
- The **Reviews** list: Shows approve, changes requested and dismissed.

You cannot create new issues in the Issues view. You cannot edit priority, assignee or custom fields either. Do these in the service itself with **Open in browser**.

[Back to contents](README.md)
