# Getting started

From a running server to your first camera. If the server isn't installed yet, start with [Installation](/install/).

## 1. Open camera.ui

camera.ui runs over **HTTPS**. How you open it depends on how you installed it:

- **Desktop app.** It opens automatically when you launch it (in Server mode it starts the server for you).
- **Server** (Docker, Proxmox, bare-metal). Open `https://<server-ip>:3443` in your browser, or `https://localhost:3443` on the same machine.

::: warning First-visit certificate warning
camera.ui uses a **self-signed certificate**, so the browser warns on the first visit. Continue with **Advanced → Proceed**. To get rid of the warning, install the certificate from **Settings → System → Certificate**.
:::

<Shot src="/img/getting-started/cert-warning.png" alt="Browser certificate warning" />

## 2. Sign in

The first time, sign in with the default account:

- **Username:** `admin`
- **Password:** `admin`

You'll replace these in the next step. The default password works only from your own network (a VPN such as Tailscale counts), so do this step from a device at home.

## 3. First-run setup

The first sign-in opens a setup wizard:

**Welcome → Appearance → Account → Plugins → Finish**

### Welcome

- **New Installation.** Set up a fresh server.
- **Restore from Backup.** Upload a backup archive from another camera.ui install. camera.ui shows what it holds and restores it after you confirm, see [Restoring](/admin/backup#restoring).
- **From Another Server.** Enter the move code of the old server and fetch its backup directly, see [Moving to another server](/admin/backup#moving-to-another-server).

### Appearance

**Theme** (light, dark, or follow the system) and **language**.

### Account

Your own username, password and optional avatar. This account replaces the default `admin` / `admin`.

::: tip Choose a strong password
This is an administrator account. Use a strong, unique password, especially if you plan to reach camera.ui from outside your network.
:::

### Plugins

- **Which cameras do you have?** Pick the brands, each has its own plugin. **Other brand (ONVIF)** installs the ONVIF plugin, which works with most IP cameras. A brand that is not listed can still work, see [Connection protocols](/cameras/protocols).
- **What should camera.ui detect?** Motion, objects and faces are already on, sounds are optional. For objects camera.ui picks the AI plugin that fits your hardware.
- **What do you want to connect?** [HomeKit](/plugins/homekit) shows your cameras in Apple's Home app. **Home Assistant** [brings its cameras and sensors over](/home-assistant/import). To see camera.ui in Home Assistant, use the [integration](/home-assistant/integration).
- **More plugins.** **Choose plugins** opens the plugin store. Whatever you select there is installed along with the rest.

The plugins install in the background after the last step, **Plugins** in the sidebar shows how far they are. **Skip** installs none of them, you can add plugins there at any time.

### Finish

**Enjoy!** saves and signs you out. Sign back in with the **username and password you just set**.

## 4. Add your first camera

After signing in you land on the **Home** screen. Select **Get started**, or open **Cameras**.

The **Cameras** page scans your network and lists the cameras it finds under **Discovered**. Select one, enter its username and password, and it's added. If your camera isn't found, use **Add camera** to enter its stream details by hand.

<Shot src="/img/getting-started/cameras-page.png" alt="Cameras page with discovered cameras" />

For the full walkthrough, see **[Adding a camera](/cameras/add-camera)**.

## Getting around

The sidebar on the left is grouped by purpose. Your daily pages sit at the top. A **Manage** group holds cameras, sensors, faces, automations, plugins and instances. A **System** group keeps the diagnostic pages and starts collapsed. On a phone the same groups show up in the menu.

The **pencil** at the top of the sidebar starts edit mode: drag pages to another spot or group, hide settings pages with the **eye**, and confirm with the **check**. **Reset to defaults** brings back the original layout. The layout is saved to your account and follows you to every browser and device.

<Shot src="/img/getting-started/sidebar-edit.png" alt="The sidebar in edit mode, with groups and drag handles" />

In **Settings → Appearance** you can also add the settings pages to the sidebar as their own group, and choose which groups can collapse.

On a phone, the bar at the bottom shows Home, Cameras, Camview, Recordings and the menu. Under **Settings → Appearance → Navigation** you pick other pages for the first four buttons. The menu stays on the right and lists every page.

Lists, grids and tables work the same on every page. Hold an entry on a phone or tablet, or right-click it on a computer, to open its menu. The dots of an entry open it too, on a phone from the bottom of the screen. Holding a recording or episode card also plays a larger preview above the menu, an assistant conversation shows its last answer there and a notification its picture and full text. A sensor or camera in a table shows its tile or a snapshot with the menu, on a computer with the right-click too, and below it what the row holds. Every other table shows just those values, handy when the table is wider than the screen. A click on a column title sorts the table, and a camera or plugin name in a table opens its page. **Select** in that menu, a Ctrl-click (⌘-click on a Mac) or the dots at the bottom right start a selection. A bar at the bottom then shows the count and what you can do with the selected entries, the other buttons step aside until it closes. Esc ends it, Ctrl+A (⌘A) selects all and Delete deletes. While you edit a page in place, such as Home, Camview, the floor plan or an automation, the check (**Done**) saves and the cross on the left of the bar (**Discard**) drops your changes.

## Next steps

- **[Live view](/cameras/live-view)** — watch your cameras live
- **[Recording (NVR)](/recording/)** — turn on 24/7 or event recording
- **[Detection & AI](/detection/)** — add motion and object detection
- **[Remote access](/remote/)** and the **[mobile apps](/install/mobile)** — reach your cameras from anywhere
