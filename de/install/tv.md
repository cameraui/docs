---
title: Apple TV
---

# Apple TV

Die Apple-TV-App bringt deine Kameras auf den großen Bildschirm: eine Live-Wand, deine Ereignisse mit Wiedergabe und deine Sensoren.[^license] Sie verbindet sich mit einem Server, der woanders läuft (der [Desktop-App](/de/install/desktop) oder einer [Server-Installation](/de/install/)).

<Shot src="/img/install/tv-app.png" alt="Die camera.ui Apple-TV-App" />

## Download

Derzeit in der **Beta**. Tritt über [TestFlight](https://testflight.apple.com/join/XWw3pmVN) bei: Apples TestFlight-App auf dem Apple TV installieren, dann die Einladung öffnen.[^appstore]

| Plattform | Voraussetzung |
|---|---|
| Apple TV | tvOS 17 oder neuer |

## Mit deinem Server verbinden

Die App verbindet sich direkt mit deinem Server, nicht über camera.ui Cloud.

Im selben Netzwerk listet die App deinen Server von selbst. Du kannst auch einen per Adresse hinzufügen:

- **Im lokalen Netzwerk.** Gib die lokale Adresse des Servers ein, zum Beispiel `https://192.168.1.20:3443`.
- **Von überall.** Gib deine eigene öffentliche Adresse ein, eingerichtet mit einer [eigenen Domain](/de/remote/custom-domain) und einem [Reverse-Proxy](/de/remote/reverse-proxy), zum Beispiel `https://kameras.example.com`.

Melde dich mit Benutzername und Passwort an, dazu einem Zwei-Faktor-Code, falls du einen nutzt, oder füge einen API-Token ein.[^token]

Die App prüft das Zertifikat des Servers. Ab der ersten Anmeldung akzeptiert sie nur das Zertifikat, das sie dabei gesehen hat, weitere von der eigenen Zertifizierungsstelle des Servers und öffentlich vertrauenswürdige. Bei jedem anderen Zertifikat zeigt der Status oben **Zertifikat geändert**: Wähle **Abmelden** unter **Einstellungen** und füge den Server neu hinzu, um das neue zu akzeptieren.

Nimmt der Server die Anmeldung nicht mehr an, etwa nach einer Passwortänderung, zeigt der Status oben **Abgemeldet**. Wähle **Abmelden** unter **Einstellungen** und füge den Server neu hinzu. Dasselbe gilt nach einer [Wiederherstellung aus einem Backup](/de/admin/backup#wiederherstellen) als Kopie und nach einem Umzug, bei dem sich die Adresse des Servers geändert hat.

Du kannst mehrere Server hinzufügen und unter **Einstellungen → Server wechseln** zwischen ihnen wechseln. Mit nur einem Server öffnet die App ihn direkt. Mit mehreren startet sie in der Serverauswahl, außer **Beim Start öffnen** steht in den Einstellungen eines Servers auf **Dieser Server**.

## Rund um die App

- **Startseite.** Oben die neueste Aktivität, dazu Kamera- und Speicher-Status und die heutige Ereigniszahl. Eine Benachrichtigung öffnet ihre Aufnahme. Die neueste Aktivität folgt dem [Filter der Letzten Ereignisse](/de/cameras/home) deines Kontos.
- **Camview.** Eine Live-Wand deiner Kameras. Raster oder gemischtes Layout, umsortierbare Kacheln, Vollbild pro Kamera. Eine Kachel leuchtet und zeigt Symbole, solange ihre Kamera etwas sieht, wie die [Camview im Web](/de/cameras/camview#was-eine-kamera-gerade-sieht). **Randlos** lässt die Ränder weg und füllt den Bildschirm, **Ganzes Bild** passt jede Kamera mit Balken in ihre Kachel ein, statt sie zu beschneiden. Beides bleibt pro Ansicht gespeichert.
- **Ereignisse.** Deine Ereignisse nach Tag gruppiert, mit Filtern für Personen, Gesichter, Fahrzeuge, Tiere, Türklingel, Sensoren, Geräusche und Bewegung. Ein Ereignis spielt ab diesem Moment ab. **Filter** grenzt die Liste auf Kameras oder Räume und auf Favoriten ein, unter Alle auf Ereignisse oder Episoden, unter Geräusche auf einzelne Geräusche und unter Fahrzeuge auf Typ und Farbe. Jedes Apple TV merkt sich seine eigene Auswahl.
- **Episoden.** [Episoden](/de/detection/episodes) erscheinen als Mosaik-Karten zwischen deinen Ereignissen und auf der Startseite. Öffnest du eine, spielt sie die ganze Story und wechselt von selbst zwischen den Kameras. Links und rechts springen zwischen den Kameras.
- **Gegensprechen.** Im Vollbild-Player spricht der Mikrofon-Button über die Kamera, sofern sie Gegensprechen unterstützt.
- **PTZ.** Eine Kamera, die schwenken, neigen oder zoomen kann, bekommt im Player einen Bewegen-Button. Halte eine Richtung, um weiter zu fahren, ein kurzer Druck rückt ein Stück. Home-Position und Presets erscheinen, wenn die Kamera sie hat. Nur für Admin-Konten. Siehe [PTZ & Autotrack](/de/sensors/ptz).
- **Privatsphäre-Modus.** Eine Kamera im [Privatsphäre-Modus](/de/cameras/privacy-mode) zeigt statt ihres Livebilds eine Privatsphäre-Abdeckung, ihre Aufnahmen spielen weiter. Im Player schalten Admin-Konten ihn mit dem Augen-Button ein und mit **Privatsphäre-Modus beenden** aus.
- **Top Shelf.** Liegt die App in der obersten Reihe des Apple-TV-Home-Screens, zeigt das Top Shelf deine neuesten Erkennungen. **Einstellungen → Top Shelf** wählt die Kameras, deren Ereignisse dort erscheinen, pro Apple TV.
- **Sprache.** Die App spricht Deutsch und Englisch und folgt der Sprache deines Apple TV. **Einstellungen → Sprache** legt eine für dieses Apple TV fest.

Die Wiedergabe folgt der [Wiedergabe-Quelle](/de/recording/timeline-playback#wiedergabequalität) jeder Kamera, Episoden eingeschlossen. Bei Auto spielt eine Lücke in der High-Aufnahme die nächste Qualität mit Material, genau wie im Webinterface.

### Sensoren

Die Sensoren-Seite legt jeden Sensor als Kachel an, nach Typ gruppiert, mit seinem aktuellen Zustand.[^sensors] Schalten können nur Admin-Konten, andere Konten sehen nur Zustände und Verlauf.

- **Klick zum Schalten.** Lichter, Schalter, Steckdosen, Ventilatoren, Luftreiniger, Luftbefeuchter und Gongs schalten beim Auswählen um, eine Szene startet, ein Saug- oder Mähroboter startet oder pausiert. Schlösser schließen bei einem Klick nur ab, Garagentore, Abdeckungen und Ventile schließen nur, eine laute Sirene geht aus, und ein Display löscht, was es zeigt. Aufschließen, Öffnen, Sirene einschalten und Deaktivieren gehen über das Panel.
- **Halten für das Panel.** Auswahltaste halten oder Play/Pause öffnet das Panel mit allem, was das Gerät steuern kann (Helligkeit und Farbe, Lautstärke, Modi und Zieltemperatur, Geschwindigkeit, Position, Quellen, Presets), und seinen letzten 24 Stunden. Sensoren ohne Klick-Aktion öffnen es beim Auswählen.
- **Live.** Sensoren und Zustände aktualisieren sich, sobald sie sich auf dem Server ändern.

## Updates

Während der Beta aktualisiert sich die App über TestFlight.

Ist der Server oder sein Aufnahme-Plugin älter als die App braucht, zeigt die App einen **Update nötig**-Screen, der nennt, was zu aktualisieren ist. Aktualisiere es auf dem Server und öffne die App erneut.

[^license]: Ein aktives camera.ui-Abo deckt Aufnahmen (NVR) und die darauf aufbauenden Funktionen ab, etwa Wiedergabe. Die Live-Ansicht ist kostenlos.
[^appstore]: Mit dem öffentlichen Release wechselt die App in den App Store.
[^token]: Erstelle einen [API-Token](/de/admin/security#api-tokens) in camera.ui unter Einstellungen, Account, API-Tokens.
[^sensors]: Das sind dieselben Sensoren wie auf der Web-Sensoren-Seite. Erkennungssensoren, die an eine einzelne Kamera gebunden sind, bleiben hier ausgeblendet.
