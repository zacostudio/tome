# Remote screen and remote control

This chapter explains how to see and control the screen of your other PC in a Tome tab, and how to let other devices control this PC.

Remote access works only between your own devices signed in with the same account. Besides viewing the screen and using the mouse and keyboard, you can send and receive files, share the clipboard and wake a sleeping PC.

> The PC that receives remote control (the one being controlled) must run macOS or Windows. On macOS, version 12.3 or later is needed to send the screen.

## First-time setup

Both devices must be signed in with the same account. Then prepare the PC to be controlled as follows.

1. Open **Remote control** in [Settings](16-settings.md#remote-control).
2. In the **Remote access to this PC** group, turn on **Allow remote access**. It is off at first.
3. Enter a name that is easy to recognize in **Name of this PC**. Your other devices show this PC in their remote list under this name.
4. In the **Devices that may control this PC** list, turn on the devices that may control this PC.
5. On macOS, check the **System permissions** group. Both **Screen Recording** and **Accessibility** must be **Granted**. If not, click **Open System Settings** and allow Tome.

![Remote control settings](../images/remote/settings.png)

Without **Screen Recording** permission, the screen cannot be sent. Without **Accessibility** permission, only the screen is shown, and mouse and keyboard input does not get through.

When a device signs in again, you have to turn it on again in **Devices that may control this PC**.

## Connecting to another PC

Click **Remote** on the right rail. A list of your PCs that allow this device appears.

- Each row shows a platform icon, the PC name and whether it is on. PCs that are on have a green dot.
- Click a PC that is on to open a remote screen tab for it.
- PCs that are off cannot be clicked. Hovering over one shows **offline**.
- Click **Refresh** to fetch the list again.

Right-click a PC that is on to get **Open in tab** and **Open in Popup Window**. **Open in Popup Window** opens the remote screen in a separate window.

If the list is empty, a message starting with "No PC allows this device yet." appears. In that case, allow this device in Tome on the PC you want to control.

### Waking a sleeping PC

Rows of PCs that are off have a **Wake** button. Click it to wake that PC. Clicking the row itself does not wake it.

To use wake, you have to set it up once beforehand.

1. On a device on the same network as the PC to wake, open **Settings** > **Remote control** > **Wake**.
2. Open the same section on the PC to wake.
3. Click **Show code** on both devices.
4. If the 6-digit **Confirmation code** is the same on both devices, click **Codes match** on both. If they differ, click **Different** and match them again with **Retry**.

A Mac can be woken only from sleep. A Mac that is shut down cannot be woken.

## Remote screen tab

### Controlling

- Click the screen and from then on your mouse and keyboard input goes to the remote PC. The screen shows "Click the screen to send input".
- While input is being sent, "Sending input (Ctrl+Alt+Esc to release)" is shown. Press `Ctrl+Alt+Esc` to release input.
- To also send system keys such as `⌘Tab` and Spotlight, give Tome **Accessibility** permission on the Mac you control from. When needed, the tab shows a hint and an **Open Accessibility** button.

### Toolbar

- **Quality**: Choose **Auto quality**, **High**, **Balanced** or **Low bandwidth**.
- **Remote PC resolution**: Choose the resolution of the remote PC.
- **Display**: If the remote PC has several monitors, choose the one to view.
- **Full screen**, **Exit full screen**: View the remote screen full screen.
- **Sound**, **Sound off**: Hear the remote PC's sound on this PC. If you turn it off, the next connection also starts with it off.
- **Hide screen**: Blacks out the monitor in front of the remote PC. You still see the screen as usual on this side. While it is hidden, it shows **Screen hidden**.
- **Files**: Opens the file transfer panel.
- **Apps**: Shows the remote PC's apps and opens them. Search by name with **Search apps**. Shown only when Tome on both PCs supports this feature.
- **Clipboard**, **Clipboard off**: Turn clipboard sharing on and off.
- **Disconnect**, **Reconnect**: Disconnect or connect again.
- **More**: Opens the rest of the menu.

### Sending and receiving files

- Click **Files** to open the **Send and receive files** panel.
- Click **Send…** and pick files to send them to the remote PC.
- You can also drag files onto the remote screen. "Drop to send to the remote PC's Downloads folder" appears.
- Files you send are saved in the remote PC's Downloads folder. Files you receive are saved in this PC's Downloads folder.
- In the panel, each row has **Cancel** and **Show in folder**.

With **Clipboard** on, text, pictures and files copied on one side can be pasted on the other. Large files are not sent automatically. In that case, use **Send…**.

While the remote PC is locked, file and clipboard sharing pause.

The controlled PC can send files too. Right-click a file in a file browser tab, the sidebar or the project tree and choose **Send to Controlling PC**.

### When the remote PC is locked or at the login window

When the remote PC locks or goes to the login window, the tab shows the reason. To receive those screens too, install the following on the controlled PC.

- macOS: In **Settings** > **Remote control**, click **Install** for **Login window access**. Available only on macOS 14 or later. You have to allow Tome under System Settings > General > Login Items.
- Windows: Install **Lock screen access**. Installing needs administrator approval (UAC) once.

Security screens such as the Windows UAC window cannot be seen or answered remotely. They must be answered in front of that PC. A Windows PC set to require `Ctrl+Alt+Del` on the lock screen cannot be unlocked remotely.

## Remote control settings

**Settings** > **Remote control** has these groups.

### Remote access to this PC

Shown only on macOS and Windows.

- **Allow remote access**: When on, your allowed devices can see and control this PC's screen.
- **Lock this PC when a session ends**: Locks this PC when a remote session ends. You need the password to use it again.
- If someone is connected now, that connection is shown and you can end it with **Disconnect**.
- **Name of this PC**: The name shown in the remote list on other devices.

### Devices that may control this PC

A list of the devices on the same account. Each shows its platform and when it was last connected.

- Only devices with their switch on can control this PC. Turning a switch off also ends an open connection at once.
- Click **Remove device** to sign that device out and remove it from the list.
- Devices added on the web are shown as waiting for approval. They can control this PC only after you click **Approve**. If you do not want that, click **Reject**.

### System permissions

Shown only on macOS. Shows the status of the **Screen Recording** and **Accessibility** permissions. If they are not granted, click **Open System Settings**.

### Controlling other PCs

Settings used when this PC controls another PC.

- **Lock the remote PC when a session ends**: Locks the remote PC you were controlling when the session ends.
- **Match the tab size**: The remote PC sends its screen at the size of the tab. Text is less blurry.
- **Receive still screens pixel-exact (tile mode)**: Parts of the screen that are not moving are received again at the original sharpness. Tome on the remote PC must support this feature too. Applies from the next connection.

### Wake

Where you match the codes of two devices so that a sleeping PC can be woken. See [Waking a sleeping PC](#waking-a-sleeping-pc) for how.

### Recent connections

Shows recent remote connections. **to this PC** are connections other devices made to this PC. **from this PC** are connections this PC made to other PCs. Delete the history with **Clear history**.

## The bottom row of the remote sidebar

On a PC that can accept remote control, the bottom of the **Remote** sidebar shows this PC's status: whether remote access is on and who is connected now. Click this row to open **Settings** > **Remote control**.

## Command palette

The **Remote Screen** category of the [command palette](02-screen-layout.md#quick-palettes) (`⌘⇧P`) also has remote commands.

[Back to contents](README.md)
