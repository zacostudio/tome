# SSH and databases

This chapter covers connecting to SSH servers, the SFTP file browser, the transfer panel, tunnels and the database client.

## SSH server list

This is where you connect to and manage SSH servers. Click **SSH** on the left rail to show the server list in the sidebar.

The list shows the hosts in `~/.ssh/config`. If there are none, **No hosts found in ~/.ssh/config.** appears.

You can put servers into groups. Click a group heading to collapse or expand it, and the collapsed state is remembered. If you give a server a description, it appears when you hover over it.

![The SSH server list with groups](../images/ssh-db/ssh-host-list.png)

- Click a server to open an SSH tab for it. If one is already open, Tome moves to that tab.
- Hold `⌥` while clicking to open it in the other pane.
- To open another connection to the same server, choose **Open in New Tab** from the context menu.

### Server menu

Right-click a server to get this menu.

- **Connect**
- **Open in New Tab**
- **File Browser** — Opens the SFTP file browser.
- **Tunneling** — **Add Tunnel…**, **Manage Tunnels…**
- **Save credentials** or **Change credentials**
- **Copy password**, **Clear saved credentials** — Shown only when a password is saved.
- **Edit…**
- **Delete…** — Shown only for simple host entries.
- **Refresh**

Right-click an empty spot in the list to get **Edit SSH config** and **Refresh**.

### Adding and editing servers

Click the **Add server** button to open the **Add SSH server** window. When editing, the **Edit SSH server** window opens.

You fill in these fields.

- **Alias**, **Description**, **Group**
- **Address**, **User**, **Port**
- **Key file** — You can pick it with **Browse**.

Expand **Advanced** for more fields.

- **Jump server**
- **Keep-alive interval (s)**, **Connect timeout (s)**
- **Host key check** — Choose **Ask (default)**, **Accept new keys**, **Always check** or **Off**.
- **Use only this key**, **Add key to agent**, **Forward agent**, **Compression**

**Preview** at the bottom of the window shows exactly what will go into `~/.ssh/config`. When you change a field, the preview changes at once.

![The Add SSH server window and its preview](../images/ssh-db/ssh-host-dialog.png)

Deleting a server asks for confirmation first. The server's tunnels and saved credentials are deleted too.

### Saving a username and password

For servers you sign in to with a password, you can save the username and password. Choose **Save credentials** from the server menu.

- If **Username** is empty, the user from the server settings is used.
- When changing them, leaving **Password** empty deletes the saved password.

Servers with saved credentials are marked **Credentials saved**.

## SSH tab

An SSH tab is a terminal connected to a server. The toolbar above the tab has two buttons.

- **File Browser** — Opens the SFTP file browser for this server.
- **Paste password** — Puts the saved password into the password prompt that is showing. If no password is being asked for, it does nothing.

When the connection drops, **Disconnected.** appears with a **Reconnect** button.

On macOS, you can drag files and folders onto an SSH tab from Finder, the project tree or a file browser tab. Dropped files are uploaded to the server folder the shell is in now. If they cannot be uploaded, Tome tells you why, for example when you became another user with sudo or another program is running in the foreground.

## SFTP file browser

A tab for viewing a server's files as a list and uploading or downloading them. Click **File Browser** in the server menu or in an SSH tab to open it. The tab is named in the form "alias files".

The list has **Name**, **Size** and **Modified** columns. The toolbar has **Refresh**, **New folder**, **Upload folder** and **Upload files**.

- Right-click a file to get **Open**, **Download**, **Rename** and **Delete**. Deleting asks for confirmation.
- Select several files with `⌘`-click or `⇧`-click. The menu then changes to items such as "Download 3" and "Delete 3".
- Drag files onto the list to upload them. An empty folder shows **This folder is empty. Drop files here to upload them.**
- Text and image files up to 10 MB open right inside the app. Larger files show a hint to download and open them.

## Transfer panel

The **Transfers** panel floats above the screen and shows the progress of file transfers. Both SFTP uploads and downloads and copies and moves on your own computer appear here.

- Each row shows a status: **Waiting**, progress such as "Uploading 3/10", **Done** or **Cancelled**.
- Cancel one row at a time with **Cancel transfer**.
- Open the location of a downloaded file with **Reveal in Finder**.
- You can collapse, expand or close the panel. If you close it while transfers are in progress, Tome asks whether to cancel them. To let them continue, click **Keep going**.

## Tunnels

A tunnel forwards a port through an SSH connection. Open it from **Tunneling** in the server menu.

### Adding a tunnel

Choose **Add Tunnel…** to open the input window.

- **Name**
- **Type** — Choose Local (-L), Remote (-R) or Dynamic (-D, SOCKS).
- **Local port**, **Server port**
- **Target host**, **Target port**
- **Connect when the app starts** — When on, the tunnel connects as soon as Tome opens.

### Managing tunnels

Choose **Manage Tunnels…** to see the tunnels of that server. Turn each tunnel on and off with the switch on its row.

- A row's status shows as **Connecting**, **Reconnecting** or **Stopped**.
- The server row in the sidebar is also marked **Tunnel on**, **Tunnel connecting** or **Tunnel stopped**.
- If the port is already in use or authentication fails, Tome tells you why.

## Before using SSH

- `ssh` must be on your computer.
- For a server you connect to for the first time, connect once in a terminal and accept its host key. Otherwise, the SFTP file browser may show a host key error.
- SSH tabs and SFTP tabs are not restored when you restart the app.

## Database client

You can connect to a database to view tables, run SQL and edit rows. Supported types are PostgreSQL, MySQL and MariaDB, SQLite files, and Redis and Valkey.

Click **Databases** on the left rail to show the connection list in the sidebar. If there are no saved connections, **No saved connections.** appears.

### Adding a connection

Click the **Add connection** button to open the connection window.

- **Type**, **Name**
- **Host**, **Port**, **Database**
- **User**, **Password**
- **Connect through an SSH host** — Connects through a server in the SSH server list.
- **Use TLS**

The fields change with the type.

- For SQLite, pick the file with **Choose…** in the **File** field. It does not create a file that does not exist.
- For Redis, enter the **DB number**.

Click **Test connection** to try connecting right away. On success, "Connected" and the server version appear.

When you edit a connection with a saved password, the password field shows **Saved — leave empty to keep**. To delete the saved password, click **Remove the saved password**.

![The database connection window](../images/ssh-db/db-connection-dialog.png)

### Connection menu

Right-click a connection to get this menu.

- **Connect**, **Disconnect**
- **New query**
- **Browse keys** — Only for Redis connections.
- **Edit…**
- **Delete…** — Deletes the saved connection and password, and closes that connection's tabs. It does not touch the data in the database.
- **Refresh**

Right-click a table to get **Open table**, **Open in other pane** and **Copy name**.

### Table tab

Opening a table shows the first 500 rows in primary key order. Page through them with **Previous page**, **Next page** and the first and last page buttons.

![A SQLite sample table](../images/ssh-db/db-table-tab.png)

- Click a column heading to sort. Hold `⇧` and click another column heading to add a sort key.
- From the column menu you can hide the column, fit its width, copy its name and filter by value. You can also show only NULLs or leave out a specific value.
- When you select several cells, their sum, average, minimum, maximum and count are shown.
- Search within the visible results with **Find in results…**.
- Open one row vertically with **Record view**. View long values in the **Value panel**.
- In a foreign key cell, move to the referenced row with **Go to referenced row**.

### Editing rows

You can edit cells right in the table tab.

1. Edit cells. Change a value with **Edit**, or choose **Set to NULL** or **Set to DEFAULT**.
2. If needed, add, duplicate or delete rows.
3. To undo an edit, click **Revert change**.
4. Click **Submit**. The statements to run are shown first, for example "3 statements to apply — check them, then submit".
5. When you confirm, all the statements run in a single transaction.

Tables without a primary key and query results are read-only.

### Query tab

Choose **New query** from the connection menu to open the SQL editor.

- Run with **Run** or `⌘Enter`. If you select part of the text, only that part runs.
- Stop a running query with **Cancel**.
- Results show the row range and the time taken (ms). For statements that change data, the number of changed rows is shown.
- Save results as CSV or JSON with **Export**. Statements that can change data are not exported, because they would have to run again.
- There is a limit on the number of rows exported. If it is exceeded, Tome tells you that only the first part was exported.

### Redis tab

Choose **Browse keys** on a Redis connection to open a Redis tab.

- Enter a pattern in **Key pattern** and click **Search**. If there are many results, continue with **Load more**.
- You can view string, hash, list, set and zset values, and edit or delete them in place.
- The TTL is shown. Change it with **Set TTL** and **Remove TTL**.
- You can type Redis commands directly in the **Console**.

Database tabs are not restored when you restart the app.

[Back to contents](README.md)
