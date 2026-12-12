# Files

This chapter describes Files, the file storage of your Tome account, and how to open it in the macOS Finder.

Files is where you keep files in the account you signed in with. Inside Tome, you can upload, download, organize and open them.

## Opening Files

Click **Files** on the left rail. The **Files** tab opens, and the sidebar shows the folder tree. If the tab is already open, Tome moves to it.

Click a folder in the sidebar to open it in the tab. Hold `⌥` while clicking to open it in the other pane.

To use Files, you have to [sign in](16-settings.md#signing-in). If you are not signed in, the tab shows "Sign in to use your files." and a **Sign in** button.

![The Files tab when signed out](../images/filebox/tab-signed-out.png)

The tab can also show these messages.

- If "Your session expired. Sign in again." appears, sign in again.
- If "Waiting for an administrator to approve your account." appears, wait for approval. Once approved, the screen opens by itself.
- If "Could not reach the server." appears, click **Retry**.
- If a bar says "This is the last list received.", the list you see was fetched before the connection dropped.

## The Files screen

The top shows your current location, starting from **My files**.

The toolbar has these buttons.

- **View as List**, **View as Icons**: Change the view.
- **Refresh**: Fetches the list again.
- **New folder**: Creates a folder inside the current folder.
- **Upload**: Pick files to upload.
- **Filter this folder**: Filters the list by name. Press `⌘F` to jump to this box.

When you select files, **Download N** and **Delete N** buttons appear.

The list shows **Name**, **Size**, **Modified** and **Kind**. The bottom shows how much space you use. If there is a storage limit, the limit is shown too.

If a folder is empty, "This folder is empty. Drop files here to upload them." appears. For folders with very many files, only the first part is shown.

## Uploading files

There are two ways to upload files.

- Click **Upload** and pick files.
- Drag files from Finder onto the list or onto a folder.

You cannot upload whole folders. Empty files and files that cannot be read are not uploaded either. Each file can be up to 5 GB. If there is not enough space, "Not enough storage space." appears.

## Opening files

- Double-click a folder to go into it.
- Double-click a file to download and then open it.

Files Tome can display open in a read-only tab. Video and audio files play in Tome's player tab. Other files open in the default app.

If a format cannot be played in Tome, a message says so. In that case, download the file and open it in another app. While the server is converting a file so it can be played, "The server is preparing this video for playback…" appears.

## Organizing files

Right-click a file or folder to get a menu.

- **Open**
- **Download**: A window asks which folder to download to.
- **Rename**
- **Move to…**: Pick the folder to move to and click **Move here**.
- **Delete**

With several items selected, **Download N** and **Delete N** appear. Right-click an empty spot to get **New folder** and **Upload**.

Tome always asks once before deleting. When you delete a folder that has files in it, Tome asks whether to delete all the files and folders inside. Click **Delete everything** to delete them. Deleted items cannot be restored.

### Dragging to move and download

- Drag a file onto another folder to move it there. This works with folders in the list and in the sidebar.
- Drag a file onto a Tome [file browser](05-files.md#file-browser) tab or onto a folder of your computer in the sidebar to download it to that folder.
- If you hold `⌘` when you drop, the file is deleted from its original place after it is moved.

In the sidebar folder tree, you can also select, drag, rename, create and delete folders.

## Transfer panel

When you upload or download files, the **Transfers** panel appears at the bottom.

- Files being uploaded show **Uploading** and how many are done.
- Files being downloaded show **Downloading**.
- Each row has a cancel button.
- Find downloaded files in Finder with **Reveal in Finder**.
- You can collapse or close the panel. If you close it while transfers remain, Tome asks whether to cancel the transfers in progress.

## Using Files in Finder (macOS)

On macOS, you can show your Files in the Finder sidebar. You can then drag files in and out right in Finder.

### Turning it on

1. Sign in first.
2. Open [Settings > Account](16-settings.md#account).
3. Turn on **Show Files in Finder**. It is off at first.
4. If you see "Turn on Tome under System Settings → Login Items & Extensions → File Providers to see it in Finder.", click **Open System Settings**.
5. Turn on Tome under **File Providers** in System Settings.
6. A **파일함** item appears in the Finder sidebar. This is the name Finder shows for your Tome Files.

Changes you make in Finder also appear in Tome's Files tab.

### Good to know

- Your Files appear in Finder only while Tome is running.
- It works on macOS 12 or later. Where it cannot be used, this item does not appear in Settings.
- When you sign out, your Files disappear from Finder.
- If the setting cannot be changed, "Couldn't apply the Files in Finder setting. Try again in a moment." appears.

[Back to contents](README.md)
