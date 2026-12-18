# Tischtennis – das Handy ist die Kelle

Ein Tischtennisspiel, bei dem das Handy der Schläger ist. Der Ball ist unsichtbar und nur zu hören:
Das Klacken auf deiner Seite kommt von links, aus der Mitte oder von rechts. Kurz danach schlägst du
mit Vorhand oder Rückhand durch die Luft.

- **Schlag erkennen:** Beschleunigungssensor (Ruck des Schwungs, auch wie kräftig)
- **Vorhand oder Rückhand:** Gyroskop, abgeglichen mit deinen sechs Probeschlägen am Anfang
- **Richtung des Rückschlags:** früh im Zeitfenster getroffen = diagonal, spät = längs der Linie, dazwischen = Mitte
- **Tempo:** Ein kräftigerer Schwung lässt dem Gegner weniger Zeit. Zu hart geht ins Aus.
- **Zu zweit:** Jeder auf seinem Handy. Einer eröffnet einen Tisch und bekommt einen Code mit 4 Zeichen, der andere tritt mit dem Code bei.
- **Ohne Sensoren** (z. B. am Computer): Knöpfe „Vorhand“ und „Rückhand“ oder die Pfeiltasten links und rechts, mit Umschalttaste für einen harten Schlag.

## Online stellen mit GitHub Pages (kostenlos)

Die Bewegungssensoren funktionieren nur auf Seiten mit https-Adresse. GitHub Pages liefert das automatisch.

1. Auf github.com anmelden (oder ein kostenloses Konto anlegen).
2. Oben rechts auf **+** und dann **New repository** tippen. Als Namen zum Beispiel `tischtennis` eingeben,
   **Public** wählen und **Create repository** tippen.
3. Auf der neuen Seite **uploading an existing file** wählen und `index.html` hineinziehen.
   Dann **Commit changes** tippen.
4. Im Repository auf **Settings** gehen, links **Pages** wählen und unter „Branch“ `main` und `/ (root)` einstellen.
   Mit **Save** bestätigen.
5. Nach etwa einer Minute ist das Spiel erreichbar unter
   `https://DEIN-NAME.github.io/tischtennis/`

Diese Adresse auf beiden Handys öffnen. Am besten speichert man sie auch auf dem Home-Bildschirm.

## Gut zu wissen

- **iPhone:** Beim Start fragt Safari einmal, ob die Seite Bewegung und Ausrichtung nutzen darf. Hier **Erlauben** tippen.
- **Android:** In Chrome funktioniert es ohne Nachfrage. Beim Aufprall vibriert das Handy, das iPhone kann das im Browser nicht.
- **Festhalten:** Am besten eine Handschlaufe benutzen. Leichte Schwünge reichen, die Auslöse-Schwelle lässt sich einstellen.
- **Ton:** Mit Kopfhörern hört man links und rechts am deutlichsten. Die Stummschalttaste am iPhone muss aus sein.
- **Bildschirm:** Er bleibt während des Spiels an, soweit der Browser das zulässt.
- **Verbindung zu zweit:** Sie läuft direkt von Handy zu Handy (WebRTC). Den Kontakt stellt der kostenlose
  öffentliche PeerJS-Server her. Im selben WLAN klappt es am zuverlässigsten. Manche Mobilfunknetze blockieren
  direkte Verbindungen, dann hilft WLAN.
- **Spielregeln:** Ein Satz geht bis 11 Punkte mit 2 Punkten Vorsprung, gespielt wird auf 2 Gewinnsätze.
  Der Aufschlag wechselt alle 2 Punkte, ab 10:10 nach jedem Punkt.
