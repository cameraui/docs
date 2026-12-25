---
title: Instances
---

# Instances

<Shot src="/img/admin/instances.png" alt="The instances list" />

An **instance** is another camera.ui server saved here, so you can switch to it without logging in again. Manage them in **Instances** (in the menu). Instances are separate, full servers; to make a second machine share the load of *this* server instead, see [Workers](/admin/workers).

- **Add an instance** with a name, its URL, and a username and password for it.
- **In a browser** the other server has to allow the address you open camera.ui at here. Add it there under **Allowed websites** in the **Reverse proxy** card, `https://192.168.1.10:3443` for example, see [Other websites](/remote/reverse-proxy#other-websites). Until then the instance's card shows **Blocked**. The mobile app doesn't need this.
- **Its certificate.** When you add a server that uses camera.ui's own certificate, camera.ui shows its fingerprint before the login is sent. Compare it with **Fingerprint of this server** on the other server, behind the fingerprint button next to the search in **Instances**, then confirm. From then on this server talks only to the server that holds that certificate. If the card says **Certificate not trusted**, for example after the other server was set up again, enter the login again under **Edit** if it is your server. camera.ui then shows the old and the new fingerprint.
- **Two-factor accounts.** An account with 2FA needs the 6-digit code from your authenticator app when you add the instance or switch to it, see [Security](/admin/security#remote-instances).[^backupcodes] Until then the card shows a **2FA** tag and **Enter code** in its menu.
- Each instance card shows its status: version, uptime, cameras, whether it's online and recording, and resource use.

[^backupcodes]: The prompt takes the 6-digit code from the app only, not a backup code.

When you have more than one, an **instance switcher** appears in the top bar.

::: warning
Switching to an instance over plain HTTP passes your session in the address, so camera.ui warns you first. Use HTTPS where you can.
:::
