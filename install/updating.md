# Updating

camera.ui has two parts that update: the **server** and the **app** you installed it with. Both are handled on the **Updates** page, whichever way you installed.

## The Updates page

**Updates** in the navigation collects everything that can be updated, in three sections: **Server**, **Plugins** and **Workers**. A click on a row opens its page: the server opens **Settings → System**, a plugin its plugin page, a worker the **Workers** page. The note icon in each row shows the release notes, **Check for updates** at the bottom right looks again. Admins only.

**Update all** installs workers first, then plugins, and the server last, because installing the server restarts it. If a worker fails, the server is skipped, since a worker left on the old version cannot connect to the new one, and the plugins stopped for the server step start again. A failed item can be retried on its own. Only one run happens at a time, so the button waits while a plugin or worker update you started by hand is running.

Before the server installs a new version, from **Update all** or on its own, camera.ui checks the workers. A worker that would no longer connect afterwards, because it is offline or cannot be updated from here, is named in a dialog, and **Update anyway** goes ahead without it.

<Shot src="/img/admin/updates.png" alt="Updates page with the server and plugin sections" />

A row can also say why it cannot be updated from here. **Updates with the desktop app** means an app too old to install its own updates remotely, so update it on its machine. **No launcher, update it on its own machine** means a worker that runs without the camera.ui service, which is what installs new versions. **Update it once on its own machine** means a worker on a release too old to take updates from the master. **Requires Node.js …** means the new version needs a newer Node.js than this machine runs, see [Updating Node.js](/install/linux#updating-node-js).

camera.ui checks for new versions every 10 minutes and notifies you when the server, a plugin or a worker has one. A version that was withdrawn after its release is neither offered as an update nor listed in the version picker.

## Updating the server

How the server updates depends on the install method:

- **Docker or bare-metal.** The **Updates** page installs the new version and restarts the server. Pulling a new Docker image does not update the server (see [Updating the Docker image](#updating-the-docker-image)). On bare metal the launcher is updated by hand, see [Updating the launcher](/install/linux#updating-the-launcher).
- **Desktop app.** The app and the server move together, so the **Server** row is the app itself. See [Updating the desktop app](#updating-the-desktop-app).

With Docker or bare metal, a server update needs about 2 GB free on the disk with camera.ui's data, on workers too. With less it does not start, and the message says how much is free.

A pre-release notification is titled **Beta update**.

## Beta updates

With **Beta updates** on in **Settings → [System](/admin/system)**, the server offers pre-release versions, and **Manage** on that page lists them to install a specific one. The switch reaches everything that follows this server: the desktop app moves to the beta feed, a server on a beta pulls its desktop workers onto the matching beta, and on the mobile app it also turns on beta over-the-air updates of the interface. Pre-releases can be less stable. Once you are on a pre-release, the server keeps offering the next beta even if you turn the switch back off. Install a stable version from **Manage** to leave the beta track.

<Shot src="/img/install/system-update.png" alt="Beta updates and the server version on the System page" />

## Beta versions of plugins

Plugins have their own switch, and the server's **Beta updates** does not reach them. **Beta versions** in the gear menu next to the search on the [Plugins page](/plugins/) adds pre-releases to each plugin's version picker and offers them as updates. Turned off, an installed beta stays until you pick another version. See [Plugins](/plugins/).

## Updating the desktop app

The [desktop app](/install/desktop) checks for updates at startup and every 10 minutes while it runs. At startup it offers a found update on its start screen for 30 seconds, then starts on the current version. A found update also appears as the **Server** row on the **Updates** page: installing it downloads the update and relaunches the app, also from another device. The app never installs an update without a click.

One exception on Linux: only the `.AppImage` updates itself. The `.deb` is updated by installing the new `.deb` from the [download page](https://cameraui.com).

On Windows the app closes while the update installs and opens again by itself after a few minutes. Wait for that instead of starting it by hand.

## Updating the Docker image

The server and the [Docker](/install/docker) image update separately. The launcher installs the server into the volume on first start and keeps that version across every later pull.

To update the **image** (base OS, GPU libraries, launcher):

```bash
docker compose pull
docker compose up -d
```

To update the **server**, use the **Updates** page, or run `cameraui update-server -H /data` in the container and restart it. The `-H /data` matters: without it the update lands outside the data volume and the restart boots the old version again.

## Updating the mobile apps

The [mobile apps](/install/mobile) update through the App Store and Google Play (on iOS during the beta: TestFlight), and also receive over-the-air updates to the interface. The app installs such an update when you tap the update notice, or the next time it goes to the background. Some interface updates need a newer app version. Until you install it from the store, the app keeps its current interface.
