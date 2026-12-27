---
title: Gesichtserkennung
---

# Gesichtserkennung

Gesichtserkennung erkennt Gesichter an deinen Kameras, identifiziert Personen, die du angelegt hast, und gruppiert die noch unbekannten.[^license] Sie baut auf der [Objekterkennung](/de/detection/ai-backends) auf, und die Kamera braucht im Reiter **Plugins** an zwei Stellen ein KI-Backend: **Gesicht** findet die Gesichter, **Gesichtserkennung** macht aus jedem etwas, das camera.ui vergleichen kann. Ohne das zweite werden Gesichter gefunden, aber nie benannt. Wenn die Kamera Objekte selbst erkennt, aber nicht meldet, wo sie sind (viele Reolink-Modelle), aktiviere [Objekt-Assistenz](/de/detection/ai-backends#objekt-assistenz), damit Gesichter einen passenden Ausschnitt bekommen.

<Shot src="/img/detection/faces-view.png" alt="Gesichter-Ansicht mit bekannten und unbekannten Gesichtern" />

## Ein bekanntes Gesicht anlegen

In der **Gesichter**-Ansicht (Bereiche **Bekannte Gesichter** und **Unbekannte Gesichter**) nimmt **Gesicht hinzufügen** einen **Namen** und ein klares Foto der Person; **Registrieren** lehnt ein Foto ohne Gesicht ab. Ab dann wird die Person in neuen Ereignissen erkannt, ihr Name erscheint als Attribut an den Erkennungen.

<Shot src="/img/detection/faces-enroll.png" alt="Gesicht-anlegen-Dialog" />

## Gute Ergebnisse bekommen

- **Position der Kamera.** Häng eine Kamera für Gesichter etwa auf Kopfhöhe oder mit flachem Winkel auf. Schaut sie steil nach unten, sieht sie Stirn und Haare, verschiedene Personen sehen sich dann ähnlich, und die Erkennung verwechselt sie.
- **Bilder pro Person.** Mindestens 10 Bilder sind empfohlen, aus verschiedenen Situationen (Tageslicht, Nacht, mit Mütze). Jeder weitere Blick bis zum Maximum hilft. Mit weniger wird die Person oft nicht erkannt, ihre Karte und ihr Dialog weisen darauf hin.
- **Unklare Gesichter bekommen keinen Namen.** Ein Gesicht von der Seite, von oben oder verwischt wird weder benannt noch unter Unbekannte Gesichter gesammelt. Erkannt wird die Person im nächsten Bild, das sie klar zeigt.
- **Kleine Gesichter.** Ein Gesicht, das im Kamerabild kleiner als etwa 40 Pixel ist, ist zum Erkennen zu klein.
- **Ein Bild reicht nicht.** Eine Person, der die Kamera folgt, bekommt einen Namen, sobald drei Bilder ihres Gesichts übereinstimmen, und camera.ui schaut erneut hin, sobald das Gesicht größer oder deutlicher zu sehen ist, ein guter Blick spät in einem langen Besuch zählt also noch. Widersprechen sich die Bilder, bleibt die Person ohne Namen, statt den Namen eines anderen zu bekommen. Ein Bild, das zwei hinterlegten Personen etwa gleich nahe kommt, zählt für keine von beiden. Bei einer Kamera, deren eigene KI Personen meldet, werden Gesichter nur bei ihren Meldungen gelesen, und ein Bild benennt sie.
- **Ein unsicherer Name wartet auf ein neues Bild.** Nachdem sich zwei Personen gekreuzt haben, wenn sich jemand wieder in Bewegung setzt oder zurückkommt, nachdem die Kamera ihn aus den Augen verloren hat, und wenn ein Bild zu jemand anderem passt, bleibt der Name verborgen, bis ein neues Bild des Gesichts ihn bestätigt. Passt auch dieses Bild zu jemand anderem, bekommt das Ereignis ein zweites Gesicht für diese Person, und das erste behält seinen Namen.
- **Zwei Gesichter, eine Person.** Stehen zwei Personen so dicht, dass die Kamera sie als eine Person sieht, bekommt jedes Gesicht nur den Namen, zu dem sein eigenes Bild passt. Dasselbe gilt für ein Gesicht außerhalb jeder erkannten Person.

## Die Bilder einer Person

Eine Person unter **Bekannte Gesichter** öffnet sich mit ihren Trainingsbildern. Eine Markierung an einem Bild sagt, was es mit der Erkennung macht, ein Tipp darauf zeigt den Grund:

- **Kein klares Gesicht.** Abgewandt, von oben oder verwischt. So ein Bild verschlechtert die Erkennung, entfern es.
- **Die Erkennung kann es nicht zuordnen.** Für die Erkennung ähnelt das Bild den übrigen Bildern der Person nicht mehr als dem eines Fremden, meist ein starkes Profil oder ein Blick von oben. Es bleibt bei der Person, wird zum Erkennen aber nicht genutzt. Zeigt es jemand anderen, entfern es.
- **Gesicht nur teilweise sichtbar.** Behalte es nur, solange bessere Bilder dieser Ansicht fehlen.
- **Auch bei … hinterlegt.** Dasselbe Bild ist auch bei einer anderen Person hinterlegt. Behalte es nur bei der richtigen.
- **Doppelt vorhanden.** Eins der beiden reicht.

Schon die Karte der Person zeigt, wie viele Bilder eine Markierung tragen. Rot heißt, mindestens eins ist unklar oder auch bei jemand anderem hinterlegt.

Unbekannte Gesichter tragen die Markierung ebenfalls, wenn sie schon bei jemandem hinterlegt oder nur teilweise sichtbar sind, ignorierte Gesichter, wenn sie nur teilweise sichtbar sind. Eine Gruppe und die Liste **Ungruppiert** zeigen, wie viele ihrer Gesichter eine tragen, und beim Zuweisen warnt camera.ui davor. Unklare Gesichter landen gar nicht erst unter Unbekannte Gesichter.

## Unbekannte Gesichter

Gesichter, die zu keiner angelegten Person passen, sammeln sich unter **Unbekannte Gesichter**, automatisch gruppiert, sodass Aufnahmen derselben Person zusammenliegen.

- **Weise eine Gruppe** einer Person zu, um alle darin auf einmal anzulegen, oder weise ein einzelnes Gesicht zu.
- **Verwirf** Gruppen oder Gesichter, die dich nicht interessieren, oder leere alle ungruppierten Gesichter.

Jedes Gesicht, jede Gruppe und jede Personen-Karte hat diese Aktionen auch in ihrem Menü.

## Eine Erkennung korrigieren

Nennt ein Ereignis die falsche Person, öffne dieses Gesichtsbild auf seiner Aufnahme-Karte, wähl im Punkte-Menü **Person korrigieren** und vergib den richtigen Namen, oder **Als unbekannt markieren**. Nur dieses Gesicht ändert sich: Andere Gesichter der Aufnahme behalten ihren Namen, auch wenn sie denselben tragen. Der Ausschnitt wandert zu dieser Person, damit die Erkennung es beim nächsten Mal richtig macht, außer er zeigt kein klares Gesicht: Dann ändert sich nur der Name. Der Dialog sagt das vorher und warnt, wenn der Ausschnitt nur teilweise sichtbar oder schon bei jemand anderem hinterlegt ist. Nur für Admins.

## Eine Person löschen

**Person löschen**, im Fenster der Person oder im Menü ihrer Karte, entfernt ihre Bilder und nimmt ihren Namen aus allem, was bis dahin aufgenommen wurde. Ihre Gesichter in Ereignissen werden unbekannt und keine Gesichtssuche findet sie mehr, Beschreibungen und Episoden sagen "Person" statt des Namens. Das läuft im Hintergrund und geht nach einem Neustart weiter. Ereignisse und Aufnahmen bleiben. Wer später unter demselben Namen angelegt wird, fängt sauber an.

## Ein Gesicht ignorieren

Ignorierst du ein Gesicht, das du nie wieder sehen willst (ein vorbeigehender Fremder, der Postbote), sammelt camera.ui es nicht mehr.

- **Ein Gesicht oder eine ganze Gruppe ignorieren.** Unbekannte Gesichter haben einen Ignorieren-Button, eine Gruppe hat **Gruppe ignorieren** in ihrem Menü; im Auswahlmodus ignorierst du mehrere auf einmal.
- **Neue Sichtungen werden verworfen.** Ist jemand ignoriert, tauchen spätere Aufnahmen nicht wieder als unbekannte Gesichter auf.
- **Ignorierte Gesichter liegen in einer eigenen Liste.** Sie sammeln sich unter **Ignorierte Gesichter** am Ende des Bereichs Unbekannte Gesichter.
- **Wiederherstellen zum Rückgängigmachen.** **Wiederherstellen** legt ein ignoriertes Gesicht zurück zu den unbekannten Gesichtern. Neue Sichtungen der Person kommen wieder, sobald kein anderes Bild von ihr mehr ignoriert ist.
- **Verwerfen zum Löschen.** **Verwerfen** löscht ein ignoriertes Gesicht direkt, ohne es vorher wiederherzustellen. Neue Sichtungen der Person kommen danach wieder wie nach dem Wiederherstellen.

## Einstellungen

Unter **Einstellungen → [Aufnahmen](/de/recording/)** hat die Gesichtserkennung:

- **Max Training Images.** Wie viele Fotos pro Person behalten werden (5 bis 40, Standard 20). Am Limit weicht das Bild, das einem anderen derselben Person am ähnlichsten ist.
- **Max Unknown People.** Wie viele unbekannte Gruppen behalten werden (10 bis 500). Ist das Limit erreicht, fällt die Gruppe raus, die am längsten nicht mehr gesehen wurde. Erhöhe den Wert bei stark frequentierten Außenkameras.

Pro Kamera gibt es unter [Einstellungen → Erkennung](/de/cameras/settings) zwei Gesichts-Einstellungen:

- **Gesichts-Konfidenz.** Gesichter, bei denen die KI unsicherer ist als dieser Wert, werden für Ereignisse und Automationen ignoriert (0 bis 1, Standard 0,5).
- **Gesichter erkennen.** Wie sicher der Abgleich mit deinen hinterlegten Personen sein muss, bevor jemand benannt wird: **Streng**, **Ausgewogen** (Standard) oder **Locker**. Streng heißt weniger falsche Namen, Locker erkennt Personen öfter.

## Das Erkennungsmodell wechseln

Das Modell ist eine Einstellung des KI-Backends (**Face Embedding Model**) und gilt für alle seine Kameras. Nach einem Wechsel bettet camera.ui die hinterlegten Bilder von selbst neu ein. **Gesichter neu einbetten**, unten links in der Faces-Ansicht und nur für Admins, startet das von Hand. Bis es durch ist, erkennt camera.ui nicht alles. Bilder, in denen das neue Modell kein klares Gesicht findet, werden entfernt, der Dialog nennt die betroffenen Personen.

Zum Ausprobieren eines Modells öffne die Seite des KI-Backends und dort den Reiter **Gesichts-Zuordnung**: Bild ablegen, und er zeigt, für wen camera.ui die Person hält und wie sicher es ist.

## Erneut scannen

Nachdem du jemanden neu angelegt hast, wähle **Bestehende Ereignisse erneut scannen**, den Pfeil-Button oben rechts, am Computer unten rechts, um vergangene Aufnahmen erneut zu prüfen und mit dem neu bekannten Gesicht zu markieren.

## Nächste Schritte

**[Gesichtserkennung in Home Assistant](https://cameraui.com/de/guides/home-assistant-face-recognition)** — Ratgeber auf cameraui.com: Automationen nach Namen, die richtige Kamera und warum nicht fürs Türschloss.

[^license]: Gesichtserkennung (der Abgleich mit deinen angelegten Personen) baut auf Aufnahmen auf und erfordert ein aktives camera.ui-Abo. Die reine Gesichts-Detection (dass ein Gesicht da ist) gehört zur kostenlosen Erkennung.
