---
title: Instanzen
---

# Instanzen

<Shot src="/img/admin/instances.png" alt="Die Instanzen-Liste" />

Eine **Instanz** ist ein weiterer hier gespeicherter camera.ui-Server, sodass du zu ihm wechseln kannst, ohne dich neu anzumelden. Verwalte sie unter **Instanzen** (im Menü). Instanzen sind eigenständige, vollwertige Server; soll eine zweite Maschine stattdessen die Last *dieses* Servers mittragen, siehe [Worker](/de/admin/workers).

- **Eine Instanz hinzufügen** mit Namen, ihrer URL und einem Benutzernamen und Passwort dafür.
- **Im Browser** muss der andere Server die Adresse zulassen, unter der du camera.ui hier öffnest. Trag sie dort in der Karte **Reverse-Proxy** unter **Erlaubte Websites** ein, etwa `https://192.168.1.10:3443`, siehe [Andere Websites](/de/remote/reverse-proxy#andere-websites). Bis dahin zeigt die Karte der Instanz **Blockiert**. In der Handy-App ist das nicht nötig.
- **Ihr Zertifikat.** Fügst du einen Server mit dem eigenen Zertifikat von camera.ui hinzu, zeigt camera.ui seinen Fingerabdruck, bevor die Zugangsdaten rausgehen. Vergleich ihn mit **Fingerabdruck dieses Servers** auf dem anderen Server, dort unter **Instanzen** hinter dem Fingerabdruck-Knopf neben der Suche, und bestätige dann. Danach spricht dieser Server nur noch mit dem Server, der dieses Zertifikat hat. Steht auf der Karte **Dem Zertifikat wird nicht vertraut**, etwa nachdem der andere Server neu eingerichtet wurde, gib unter **Bearbeiten** die Zugangsdaten neu ein, wenn das dein Server ist. camera.ui zeigt dann den alten und den neuen Fingerabdruck.
- **Konten mit Zwei-Faktor-Authentifizierung.** Ein Konto mit 2FA braucht beim Hinzufügen oder beim Wechsel den 6-stelligen Code aus deiner Authenticator-App, siehe [Sicherheit](/de/admin/security#remote-instanzen).[^backupcodes] Bis dahin zeigt die Karte ein **2FA**-Tag und **Code eingeben** in ihrem Menü.
- Jede Instanz-Karte zeigt ihren Status: Version, Uptime, Kameras, ob sie online ist und aufnimmt, sowie Ressourcennutzung.

[^backupcodes]: Die Abfrage nimmt nur den 6-stelligen Code aus der App an, keinen Backup-Code.

Sobald du mehr als eine hast, erscheint ein **Instanz-Umschalter** in der oberen Leiste.

::: warning
Zu einer Instanz über einfaches HTTP zu wechseln überträgt deine Sitzung in der Adresse, daher warnt camera.ui dich zuerst. Nutze HTTPS, wo du kannst.
:::
