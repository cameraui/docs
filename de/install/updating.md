# Aktualisieren

camera.ui hat zwei Teile, die aktualisiert werden: den **Server** und die **App**, mit der du ihn installiert hast. Beides läuft über die Seite **Updates**, egal wie du installiert hast.

## Die Updates-Seite

**Updates** in der Navigation sammelt alles, was aktualisiert werden kann, in drei Abschnitten: **Server**, **Plugins** und **Worker**. Ein Klick auf eine Zeile öffnet ihre Seite: der Server **Einstellungen → System**, ein Plugin seine Plugin-Seite, ein Worker die Seite **Worker**. Das Notiz-Symbol in jeder Zeile zeigt die Release Notes, **Nach Updates suchen** unten rechts prüft erneut. Nur für Admins.

**Alle aktualisieren** installiert erst die Worker, dann die Plugins, den Server zuletzt, weil seine Installation ihn neu startet. Scheitert ein Worker, wird der Server übersprungen, denn ein Worker auf der alten Version kann sich nicht mit der neuen verbinden, und die für den Server gestoppten Plugins starten wieder. Ein fehlgeschlagener Eintrag kann einzeln wiederholt werden. Es läuft immer nur ein Durchgang, der Button wartet also, solange ein per Hand gestartetes Plugin- oder Worker-Update läuft.

Bevor der Server eine neue Version installiert, über **Alle aktualisieren** oder einzeln, prüft camera.ui die Worker. Ein Worker, der sich danach nicht mehr verbinden würde, weil er offline ist oder sich von hier nicht aktualisieren lässt, wird in einem Dialog genannt, und **Trotzdem aktualisieren** macht ohne ihn weiter.

<Shot src="/img/admin/updates.png" alt="Updates-Seite mit den Abschnitten Server und Plugins" />

Eine Zeile kann auch sagen, warum sie hier nicht aktualisiert werden kann. **Aktualisiert sich mit der Desktop-App** heißt, die App ist zu alt, um ihre Updates aus der Ferne zu installieren, aktualisiere sie also auf ihrer Maschine. **Ohne Launcher, direkt auf seiner Maschine aktualisieren** heißt, der Worker läuft ohne den camera.ui-Service, der neue Versionen installiert. **Einmal direkt auf seiner Maschine aktualisieren** heißt, der Worker läuft auf einem Release, das zu alt für Updates vom Master ist. **Erfordert Node.js …** heißt, die neue Version braucht ein neueres Node.js, als auf dieser Maschine läuft, siehe [Node.js aktualisieren](/de/install/linux#node-js-aktualisieren).

camera.ui sucht alle 10 Minuten nach neuen Versionen und meldet sich, wenn Server, ein Plugin oder ein Worker eine hat. Eine Version, die nach dem Release zurückgezogen wurde, bietet camera.ui weder als Update an noch in der Versionsauswahl.

## Den Server aktualisieren

Wie der Server aktualisiert wird, hängt von der Installationsart ab:

- **Docker oder Bare-Metal.** Die **Updates**-Seite installiert die neue Version und startet den Server neu. Ein neues Docker-Image aktualisiert den Server nicht (siehe [Das Docker-Image aktualisieren](#das-docker-image-aktualisieren)). Auf Bare-Metal aktualisierst du den Launcher von Hand, siehe [Launcher aktualisieren](/de/install/linux#launcher-aktualisieren).
- **Desktop-App.** App und Server gehören zusammen, die Zeile **Server** ist deshalb die App selbst. Siehe [Die Desktop-App aktualisieren](#die-desktop-app-aktualisieren).

Mit Docker oder Bare-Metal braucht ein Server-Update rund 2 GB frei auf der Platte mit den Daten von camera.ui, auch auf Workern. Mit weniger startet es nicht, und die Meldung nennt den freien Platz.

Die Benachrichtigung für eine Vorabversion trägt den Titel **Beta update**.

## Beta-Updates

Mit **Beta-Updates** unter **Einstellungen → [System](/de/admin/system)** bietet der Server Vorabversionen an, und **Verwalten** auf derselben Seite listet sie, um eine bestimmte zu installieren. Der Schalter erreicht alles, was diesem Server folgt: Die Desktop-App wechselt auf den Beta-Feed, ein Server auf einer Beta zieht seine Desktop-Worker auf die passende Beta nach, und in der mobilen App schaltet er zusätzlich die Beta-Over-the-Air-Updates der Oberfläche ein. Vorabversionen können weniger stabil sein. Bist du einmal auf einer Vorabversion, bietet der Server die nächste Beta weiter an, auch wenn du den Schalter wieder ausschaltest. Installiere unter **Verwalten** eine stabile Version, um die Beta-Schiene zu verlassen.

<Shot src="/img/install/system-update.png" alt="Beta-Updates und die Server-Version auf der System-Seite" />

## Beta-Versionen von Plugins

Plugins haben einen eigenen Schalter, die **Beta-Updates** des Servers erreichen sie nicht. **Beta-Versionen** im Zahnrad-Menü neben der Suche auf der [Plugins-Seite](/de/plugins/) nimmt Vorabversionen in die Versionsauswahl jedes Plugins auf und bietet sie als Updates an. Wieder aus, bleibt eine installierte Beta, bis du eine andere Version wählst. Siehe [Plugins](/de/plugins/).

## Die Desktop-App aktualisieren

Die [Desktop-App](/de/install/desktop) prüft beim Start und im laufenden Betrieb alle 10 Minuten auf Updates. Beim Start bietet sie ein gefundenes Update 30 Sekunden lang auf ihrem Startbildschirm an und startet danach mit der bisherigen Version. Ein gefundenes Update erscheint außerdem auf der **Updates**-Seite als Zeile **Server**: Installieren lädt es und startet die App neu, auch von einem anderen Gerät aus. Ohne Klick installiert die App kein Update.

Eine Ausnahme unter Linux: Nur die `.AppImage` aktualisiert sich selbst. Die `.deb` aktualisierst du, indem du die neue `.deb` von der [Download-Seite](https://cameraui.com) installierst.

Unter Windows schließt sich die App, während das Update installiert wird, und öffnet sich nach ein paar Minuten von selbst wieder. Warte darauf, statt sie von Hand zu starten.

## Das Docker-Image aktualisieren

Server und [Docker](/de/install/docker)-Image werden getrennt aktualisiert. Der Launcher installiert den Server beim ersten Start ins Volume und behält diese Version über jeden späteren Pull hinweg.

Das **Image** (Basis-OS, GPU-Bibliotheken, Launcher) aktualisierst du so:

```bash
docker compose pull
docker compose up -d
```

Um den **Server** zu aktualisieren, nutze die **Updates**-Seite oder führe `cameraui update-server -H /data` im Container aus und starte ihn danach neu. Das `-H /data` ist wichtig: ohne landet das Update außerhalb des Daten-Volumes und der Neustart bootet wieder die alte Version.

## Die Mobile-Apps aktualisieren

Die [Mobile-Apps](/de/install/mobile) aktualisieren sich über den App Store und Google Play (auf iOS während der Beta: TestFlight) und erhalten zusätzlich Over-the-Air-Updates der Oberfläche. Ein solches Update spielt die App ein, wenn du auf den Update-Hinweis tippst oder sie das nächste Mal in den Hintergrund geht. Manche Updates der Oberfläche brauchen eine neuere App-Version. Bis du sie aus dem Store installierst, behält die App ihre jetzige Oberfläche.
