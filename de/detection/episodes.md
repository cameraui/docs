---
title: Episoden
---

# Episoden

Wenn mehrere Kameras dieselbe Aktivität etwa zur gleichen Zeit sehen, kann camera.ui diese Sichtungen zu einer **Episode** bündeln: ein einziger Titel und eine kurze Story, die dem Geschehen der Reihe nach über die Kameras folgt. Eine Person, die von der Einfahrt zur Haustür geht, wird zu einer Episode statt zu drei getrennten Ereignissen.

Die Story kommt aus den [KI-Beschreibungen](/de/detection/genai-descriptions). Ohne sie bekommt eine Episode stattdessen einen Titel mit den Orten und den erkannten Namen und entsteht nur, wenn etwas die Sichtungen ohne Bilder verbindet: ein Gesicht oder Kennzeichen, das beide Kameras erkannt haben, oder ein Weg auf dem [Grundriss](/de/cameras/floor-plan) oder ein schon gesehener Weg zwischen den Kameras, der mit höchstens kurzem Halt in die Zeit dazwischen passt.

## Einschalten

Öffne unter **Einstellungen → [Aufnahmen](/de/recording/)** den Tab **Episodes** und aktiviere **Enabled**. Jede Kamera macht mit, außer ihr eigener Schalter **Episodes** in den Kameraeinstellungen ist aus; eine Episode entsteht, sobald mindestens zwei verschiedene Kameras zusammenhängende Aktivität gesehen haben. Mit einem gezeichneten [Grundriss](/de/cameras/floor-plan) prüft camera.ui zusätzlich, ob die Sichtungen räumlich zusammenpassen: Unzusammenhängendes, das zeitgleich in verschiedenen Ecken des Grundstücks passiert, wird zu getrennten Episoden statt zu einer vermischten Story, und der Titel nennt die beteiligten Orte. Der Weg und die Zeit dazwischen entscheiden dann, welche Sichtungen zusammengehören, und die KI lässt nur eine Sichtung weg, die klar jemand anderen zeigt. Ohne Grundriss lernt camera.ui die Wege zwischen den Kameras selbst, aus Gesichtern und Kennzeichen, die beide erkannt haben, und aus den Episoden, die es erzählt hat, und nutzt die der letzten 30 Tage genauso.

- **Join Window.** Ein neues Ereignis schließt sich der offenen Episode an, wenn es so lange nach der letzten Aktivität startet. Standard 90 Sekunden.
- **Quiet Time.** Die Episode schließt und bekommt ihre Story, sobald es so lange ruhig war. Standard 60 Sekunden.
- **Wrap Up After.** Sobald eine Episode diese Länge erreicht, nimmt sie keine neue Aktivität mehr auf und schließt beim nächsten natürlichen Bruch: Was noch läuft, wird zuerst zu Ende geführt, spätere Aktivität startet die nächste Episode. Standard 10 Minuten.
- **Custom Instructions.** Freitext-Vorgaben, die dem eingebauten Prompt für die Story hinzugefügt werden, etwa worauf zu achten ist oder wie formuliert werden soll.
- **Video in Push.** Ob ein Episoden-Push den Episoden-Clip abspielt, der wie der [Episoden-Player](#der-episoden-player) zwischen Kameras wechselt. **Off** hängt ihn nie an, **Always** immer, und **Camera setting** hängt ihn an, wenn mindestens eine Kamera der Episode [Video in der Benachrichtigung](/de/notifications/#worüber-jede-kamera-dich-alarmiert) aktiviert hat. Standard **Camera setting**.

## Wo Episoden erscheinen

- **Startseite.** Episoden erscheinen in der Reihe **Ereignisse** als Mosaik-Karte, die zeigt, wie viele Kameras beteiligt waren.
- **Aufnahmen.** Dieselbe Mosaik-Karte erscheint in der Liste. Eine Aufnahme, die zu einer Episode gehört, zeigt einen **Episode öffnen**-Button, der dorthin springt. Episoden-Karten folgen den Filtern für Kamera, Zeitraum, **Nur mit Aufnahme** und **Nur Favoriten**; jeder andere Filter (Labels, Trigger, Attribute, Fahrzeuge, Suche) blendet sie aus.
- **Apple TV.** Episoden gibt es auch in der Apple-TV-App.
- **Push.** Eine Episode wird gepusht, sobald ihre Geschichte fertig ist, auch von Kameras, bei denen **Benachrichtigungen senden** aus ist. Ist der Schalter bei allen Kameras aus, bekommst du Pushes nur noch für Aktivität über mehrere Kameras. [Alarmzonen](/de/cameras/zones-and-masks#alarmzonen) und ihre Gesichter- und Kennzeichenfilter zählen trotzdem: Eine Episode, deren Sichtungen alle außerhalb liegen, bleibt ohne Push in den Aufnahmen.

Eine Episode bleibt, solange eine ihrer Aufnahmen bleibt. Eine Aufnahme, die geht, von Hand oder durch die Aufbewahrung ihrer Kamera, verlässt die Episode, und das Mosaik zieht mit.

<Shot src="/img/detection/episode-card.png" alt="Eine Episoden-Mosaik-Karte in der Aufnahmen-Ansicht" />

## Der Episoden-Player

Eine Episode läuft als eine Sequenz, wechselt mit der Story zwischen den Kameras und zeigt Name und Zeit der aktuellen Kamera. Der Streifen unter dem Video hat einen Block pro Kamera-Abschnitt. Zoomen und Verschieben funktionieren wie in der [Live-Ansicht](/de/cameras/live-view).

Auf dem Handy hat die Story eine eigene Seite unter dem Streifen, darunter stehen die Kamera-Abschnitte. Ein Tipp auf einen springt dorthin. Wische zur Seite oder tippe auf die Punkte unten, um zu [Objekt suchen](/de/detection/find-object) zu wechseln.

Deckt eine zweite Kamera denselben Raum im [Grundriss](/de/cameras/floor-plan) ab, läuft im Schnitt die, die das Geschehen am nächsten hatte, und die Steuerleiste bietet mit **Zweiter Winkel** die andere Sicht auf diesen Abschnitt an.

## Warum eine Episode so aussieht

Admins öffnen mit dem Verlaufs-Symbol auf der Karte einer Episode und im Player, was in sie eingeflossen ist: jedes Ereignis, das als Kandidat infrage kam, und ob es dabei blieb oder herausfiel, bei den herausgefallenen mit Grund, von „hat sich nie bewegt" bis „gehört zu einer anderen Episode". Darunter stehen die Verbindungen zwischen den verbliebenen Ereignissen, beide KI-Durchgänge mit den Bildern und Vorgaben, die das Modell bekommen hat, und seiner Antwort, sowie der entstandene Schnitt, inklusive eines Abschnitts, der herausfiel, weil ihn eine andere Kamera besser gesehen hat. **Bundle herunterladen** packt das zusammen mit dem Clip für einen Fehlerbericht.

<Shot src="/img/detection/episode-player.png" alt="Der Episoden-Player mit dem Kamera-Streifen unter dem Video" />
