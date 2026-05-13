# MinecraftWeatherWorld

Ein Projekt das das echte Wetter in Minecraft überträgt. Man kann mit Buttons verschiedene Länder auswählen und das Wetter im Spiel ändert sich dann automatisch je nachdem wie das Wetter gerade wirklich in diesem Land ist.

---

## Was das Projekt macht

Das Projekt besteht aus mehreren Teilen die alle zusammenarbeiten:

**Wetter und Minecraft**
Das System holt sich das aktuelle Wetter von einem bestimmten Land über eine API (OpenWeatherMap). Wenn es in dem Land wirklich regnet, dann regnet es auch in Minecraft. Wenn Gewitter ist, ist es auch im Spiel Gewitter. Man kann mit den DigiLab-Buttons das Land wechseln, also zum Beispiel von Luxemburg auf Japan umschalten.

**Node-RED Dashboard**
Das Dashboard ist die Hauptseite wo man alles sieht und steuern kann. Es gibt eine Anzeige für die Temperatur (als Gauge), man kann auch Text auf das LCD-Display schreiben was man will, und man kann von da aus auch das Land wechseln genau wie mit den physischen Buttons. Das Zombie-Spiel kann man auch von hier aus starten und stoppen, und man sieht wie viele Zombies schon getötet wurden.

**LCD-Display**
Das Display zeigt normalerweise das aktuelle Wetter und die Uhrzeit an. Man kann aber auch über das Dashboard selbst was draufschreiben.

**Discord**
Der Discord-Bot schickt regelmäßige Nachrichten mit der aktuellen Temperatur, dem Land, wie viele Spieler online sind und wie spät es ist. Wenn das Zombie-Spiel startet oder endet kommt auch eine Nachricht.

**E-Mails**
E-Mails werden nur bei wichtigen Sachen geschickt, zum Beispiel wenn das Zombie-Spiel gestartet wird oder wenn es endet. Nicht für alles, nur für die wichtigen Ereignisse.

**Zombie-Spiel**
Das Spiel ist ein kleines Minigame in Minecraft. Das Ziel ist so viele Zombies wie möglich zu töten. Es gibt einen Zielscore den man erreichen muss. Wenn man ihn erreicht bekommt man eine Siegesnachricht direkt im Spiel und auch auf Discord.

---

## Technologien die ich benutze

- **Node-RED** — damit verbinde ich alles miteinander, das läuft auf einem Raspberry Pi
- **OpenWeatherMap API** — liefert das echte Wetter für jedes Land
- **Minecraft RCON** — damit kann Node-RED Befehle an den Minecraft Server schicken
- **LCD Display (I2C)** — zeigt Wetter und Uhrzeit an
- **DigiLab Buttons (GPIO)** — physische Buttons um das Land zu wechseln
- **Discord Webhook** — schickt Nachrichten in einen Discord Channel
- **node-red-node-email** — für E-Mail Benachrichtigungen

---

## Arbeitsphasen

**Phase 1 — Wetter und Minecraft verbinden**
Zuerst muss die Verbindung zwischen der Wetter-API und dem Minecraft Server funktionieren. Das ist der wichtigste Teil des Projekts. Ich muss die API Antwort auslesen und dann den richtigen Befehl an Minecraft schicken (also /weather rain oder /weather clear usw.). Dazu kommt noch die Button-Logik damit man das Land wechseln kann.

Wichtigste Schritte:
- API Key holen und testen
- Länderliste anlegen
- Buttons an GPIO anschließen und in Node-RED einbinden
- Wettercode auf Minecraft Befehl umrechnen
- RCON Verbindung zum Server aufbauen
- Debouncing für die Buttons damit kein Mehrfach-Trigger passiert

**Phase 2 — Dashboard und LCD**
Das Dashboard bauen mit allen Widgets. Die Gauge für die Temperatur, die Buttons für die Länder, das Textfeld für das LCD und den Bereich für das Zombie-Spiel.

Wichtigste Schritte:
- node-red-dashboard installieren und Layout erstellen
- Temperatur-Gauge einrichten
- LCD anschließen und konfigurieren
- Alle Buttons und Anzeigen für das Zombie-Spiel einbauen

**Phase 3 — Discord und E-Mail**
Die Benachrichtigungen einrichten. Discord kriegt regelmäßige Updates, E-Mail nur bei wichtigen Sachen.

Wichtigste Schritte:
- Discord Webhook erstellen
- Nachrichten schön formatieren mit den richtigen Infos
- E-Mail Node konfigurieren
- Aufpassen dass nicht zu viele Nachrichten auf einmal kommen

**Phase 4 — Zombie Spiel**
Das Spiel in Minecraft über ein Scoreboard und RCON umsetzen. Der Counter muss live im Dashboard angezeigt werden und wenn der Zielscore erreicht ist soll eine Siegesnachricht kommen.

Wichtigste Schritte:
- Scoreboard in Minecraft anlegen
- RCON Abfrage für den Kill-Count
- Live Update im Dashboard
- Sieges-Logik mit Nachricht im Spiel und auf Discord

**Phase 5 — Alles zusammen testen**
Alle Teile zusammen laufen lassen und schauen ob es Probleme gibt. Fehler abfangen wenn zum Beispiel die API nicht antwortet.

---

## Warum das Projekt besonders ist

Das Interessante an diesem Projekt ist dass es die echte Welt mit Minecraft verbindet. Normalerweise hat Minecraft nichts mit der Realität zu tun aber hier ändert sich das Wetter im Spiel wirklich je nachdem wie das Wetter draußen ist. Und durch die Buttons kann man sogar auswählen von welchem Land man das Wetter haben will.

Ein anderer interessanter Punkt ist dass viele verschiedene Technologien zusammenarbeiten müssen. Der Raspberry Pi, die API, der Minecraft Server, das LCD Display, Discord und E-Mail müssen alle gleichzeitig funktionieren und miteinander kommunizieren. Das macht das Projekt technisch anspruchsvoll.

Das Zombie-Spiel macht das Ganze auch interaktiver weil man nicht nur zuschaut sondern auch wirklich spielen kann, und das Ergebnis wird dann wieder im Dashboard und auf Discord angezeigt.

T & D