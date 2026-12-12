# Getting started

This chapter covers installing Tome, launching it for the first time, and working with projects and windows.

## Installing

You download Tome from its releases page on GitHub.

1. Open [https://github.com/zacostudio/tome/releases](https://github.com/zacostudio/tome/releases).
2. Pick the latest version at the top.
3. Download the file for your operating system. On macOS it is a `.dmg` file. On Windows it is an `.exe` installer.
4. Open the downloaded file and install Tome.

On macOS, Tome runs on version 11 or later.

After the first install, you can get new versions from inside the app. See [Updates and release notes](#updates-and-release-notes) below.

## First launch

On the first launch, macOS may ask whether to allow network access. This is a macOS prompt. Choose **Allow**.

Tome has no setup wizard on first launch. You do not need to sign in either. If you do not sign in, your notes, memos and web links are stored on this device only. To sign in and sync, see [Settings > Account](16-settings.md#account).

### Start screen

When no tab is open, a start screen appears in the middle. It shows four common shortcuts.

- `⌘N` **New note**
- `⌘O` **Open project**
- `⌘⇧T` **Open terminal**
- `⌘,` **Settings**

Click **View all shortcuts** below them to open the help window at the keyboard shortcuts page.

![The start screen shown when no tab is open](../images/getting-started/welcome.png)

## Projects

A project in Tome is a folder you opened. When you open a folder, it is added to the project list. A window shows one project at a time. Features such as the file browser, Git and scripts work on the project open in that window.

### Opening a project

1. Choose **File > Open Project…** from the menu. The shortcut is `⌘O`.
2. Pick a folder in the folder dialog.
3. The folder opens as a project.

You can also add a folder with **Add project** in the **Projects** area of the sidebar.

### Recent projects

**File > Open Recent** lists the projects you opened recently. Pick one to open it. To empty the list, choose **Clear Recent Projects** at the bottom.

### Switching projects

Once at least one project is added, the title bar at the top of the window shows the current project's name. Click the name to open the **Projects** list.

- Click another project to switch this window to it.
- The project that is open now has a check mark.
- Click the `X` (**Remove project**) next to another project to take it off the list. The folder itself is not deleted.

![The project list in the title bar](../images/getting-started/project-picker.png)

Right-click another project in the list to get **Open in New Window**, **Reveal in Finder** and **Copy Path**.

Right-click the current project name in the title bar to get **Reveal in Finder**, **Copy Path** and **Close project**.

If you moved or deleted a project folder, a notice says that the project folder no longer exists.

### Closing a project

Choose **File > Close Project** to close the project open in this window. This menu item has no shortcut. The project stays in the list after you close it.

### Opening files from Finder

On macOS, you can double-click a Markdown file in Finder to open it in Tome.

To use Tome from the command line, choose **Tome > Install CLI Command** from the menu. See [CLI](17-cli.md) for details.

## New window

Choose **File > New Window** (`⌘⇧N`) to open another app window. A new window starts without a project. Pick a project in the sidebar or open a folder with `⌘O`.

- You can open up to 8 windows. When 8 are open, `⌘⇧N` does nothing.
- When two or more windows are open, the **Window** menu lists them. Each window is shown by its project name, and the current window has a `•` in front. Pick one from the list to bring it to the front.

## Closing windows and the tray

**File > Close Window** (`⌘⇧W`) closes the current window. The last visible window does not close. It hides in the tray (the menu bar icon) instead, and Tome keeps running.

Click the tray icon to open the **Quick Actions** window. See [Tray popover](04-memos-and-quick-windows.md#tray-popover) for details.

To quit Tome completely, choose **Tome > Quit Tome** (`⌘Q`) or **Quit** in the tray. If a tab that saves to a file has unsaved changes, Tome asks first.

## Updates and release notes

Shortly after launch, Tome quietly checks for a new version.

If there is one, the **New version available** window appears. It lists the changes in the new version.

1. Click **Update** to start the download. A progress bar shows. To put it off, click **Later**.
2. When the download is done, the window changes to **Update ready**.
3. Click **Restart** to install the new version.

On macOS, you do not have to restart now. The update is installed when you quit Tome. On Windows, you have to click **Restart** to install it.

To check yourself, click **Check for Updates** in [Settings > App Info](16-settings.md#app-info). Clicking the version number on the right of the status bar opens the same page.

On the first launch after an update, the **What's New** window appears once. It appears only once per version.

## Language

Change the display language in **Language** under [Settings > Theme](16-settings.md#theme). The default, **System**, follows the operating system language. You can also fix it to Korean, English or Japanese. The change applies at once, including the menus and the tray.

## Help window

Choosing an item from the **Help** menu opens a separate help window. The list on the left has six documents.

- **Welcome**
- **App Guide**
- **Markdown Guide**
- **CLI Guide**
- **Shortcuts**
- **CLI Reference**

The documents are shown in the app language. The current version appears at the bottom of the window. **Help > Tome Website** opens the Tome website in your browser.

![The help window](../images/getting-started/help-window.png)

Choose **Tome > About Tome** to open the **About Tome** window, which shows the version. Its **Help** button also opens the help window.

[Back to contents](README.md)
