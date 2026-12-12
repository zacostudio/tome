# Docker

This chapter explains how to work with containers, images, volumes, networks and Compose in the Docker tab, and how to set up the embedded engine.

## Opening the Docker tab

Click **Docker** on the left rail to open the Docker tab. Hold `⌥` while clicking to open it in the other pane.

Only one Docker tab opens. Choose a category in the sidebar to change what the tab shows. The categories are **Containers**, **Images**, **Volumes**, **Networks** and **Compose**.

## Engine status

When Docker is not connected, the status bar shows **Docker offline**. Click it to open the engine window. Opening the window checks the connection again.

The engine window shows the current state.

- **Running (Tome engine)** — Tome's embedded engine is running.
- **Running (external)** — Tome is using Docker from another program, such as Docker Desktop.
- **No Docker daemon is running.** — There is no Docker to connect to.

The engine window's buttons are **Start Tome engine**, **Stop engine** and **Open settings**.

![The engine window from the status bar](../images/docker/docker-engine-popover.png)

## Containers

Choose **Containers** to see the container list. The columns are **Name**, **Image**, **Ports** and **Status**.

- Type in the **Filter by name or image…** box to filter the list.
- Switch the scope between **Project** and **All**.
- The **Run** button opens a window for creating a new container. See [Running a new container](#running-a-new-container) below.

Each row has these buttons.

- **Start**, **Stop**, **Restart**
- **Shell (docker exec)** — Opens a shell inside the container. Available only after the container has started.
- **Logs** — Opens the log window.
- Delete — Asks for confirmation before deleting.

The context menu has **Copy container ID**, **Copy container name** and **Copy image**.

### Viewing logs

Click **Logs** to open a "Logs · container name" window.

- Choose how many lines to show in **tail**. You can also choose **All**.
- Click **Pause** to stop new log lines from being added to the view. Continue with **Resume**.
- Copy the whole log with **Copy all**.
- Empty the log currently shown with **Clear view**.
- If you scrolled up to read, click **↓ jump to latest** to go back to the bottom.

### Shell inside a container

Click **Shell (docker exec)** to open a "Shell · container name" window. This window is a shell for typing commands directly inside the container.

## Running a new container

Click the **Run** button on the container list to open the **Run new container** window. Choosing **Run container from this image** in the image list also opens it.

You fill in these fields.

- **Image** — Required.
- **Name** — Optional.
- **Command override** — Optional.
- **Ports** — One per line, in the form `host:container`. You can add a protocol at the end, such as `/udp`.
- **Env** — One per line, in the form `KEY=VALUE`.
- **Restart policy**
- **Auto-remove on exit (--rm)**
- **Tag with project label**

Lines with a wrong format are marked right away, for example with **Missing '='** or **Malformed**. When everything is filled in, click **Run**.

## Images

Choose **Images** to see the image list. The columns are **Repository : Tag**, **Image ID** and **Size**.

- Type an image name such as `nginx:latest` in the box at the top and click **Pull** to download the image.
- Filter the list with the filter box.

The context menu is as follows.

- **Run container from this image**
- **Copy Repository:Tag**, **Copy Image ID**
- **Pull again**
- **Delete** — If the image cannot be deleted, Tome asks whether to force it.

## Volumes

Choose **Volumes** to see the volume list. The **In use by** column shows whether a volume is in use.

- Create a volume with **New Volume**. **Name** is required, **Driver** can be left empty.
- Measure volume sizes with **Calculate sizes**. This can take a while.
- **Prune unused** deletes volumes that are not in use. The button shows how many will be deleted, and Tome asks for confirmation first.
- Bind mounts cannot be deleted.

## Networks

Choose **Networks** to see the network list. Create a network with **New Network**. Networks that Docker has by default cannot be deleted.

## Compose

**Compose** finds the project's compose file and brings services up and down.

It only looks for files directly in the project folder. It does not look in subfolders. It looks for these four file names.

- `compose.yaml`
- `compose.yml`
- `docker-compose.yaml`
- `docker-compose.yml`

The buttons are as follows.

- **Up** — Brings the services up.
- **Restart**
- **Down** — Brings the services down. Tome asks for confirmation first.
- **Re-scan** — Looks for the compose file again.

The service table shows **Service**, **Container** and **Status / Ports**. The **Last command output** area keeps the output of the last command you ran.

## Embedded engine (macOS)

On macOS, you can run containers with Tome's embedded engine, without Docker Desktop.

### Starting and stopping

1. Click the Docker item in the status bar to open the engine window.
2. Click **Start Tome engine**.
3. To stop it, click **Stop engine**.

You have to start the engine yourself. When you quit Tome, the engine stops too. While that happens, **Shutting down the Docker engine** is shown.

The embedded engine needs the `docker` command and the `docker compose` plugin on your computer. If they are missing, the **Docker CLI required** window appears. Installing Docker Desktop or Rancher Desktop also installs these commands.

### Engine settings

Set the CPU, memory, disk, data location and shared folders in [Settings > Docker engine](16-settings.md#docker-engine).

![The Docker engine page in Settings](../images/docker/docker-engine-settings.png)

## Limits

- The embedded engine is available only on macOS. On other operating systems, **The embedded engine is only supported on macOS.** appears.
- On Windows, connect to an external Docker such as Docker Desktop.

[Back to contents](README.md)
