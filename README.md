# Lebensreise – Jump & Run zum 26. Geburtstag

Ein Browser-Spiel fürs Handy in einer einzigen Datei (`index.html`). Es gibt 8 Quests, eine pro Lebensabschnitt, plus 2 Minispiele (1 gegen 1).
Die Heldin wird von Quest zu Quest älter, und in jeder Quest ist eine andere zweite Figur dabei.
Man kann **allein** spielen und dann zwischen den Figuren wechseln (⇄) oder **zu zweit auf zwei Handys**.

| # | Quest | Zweite Figur | Spielprinzip |
|---|---|---|---|
| 1 | Sommer in Dänemark (Kindheit) | Lotti | 6 Eimer Sand tragen und eine Sandburg bauen, dann übers Meer: Krabben sind bewegliche Plattformen |
| 2 | Hockey in Hamburg | *Mitspielerin* (Platzhalter) | Ballspiel: dribbeln, flach schießen (am Boden) oder lupfen (im Sprung), 5 Tore gegen die Torhüterin |
| 3 | Chemie-LK in Buxtehude | Karina | Heldin ist im Labor eingesperrt. Karina bringt Brenner, Salz und Zitrone zur Durchreiche, dann wird am Kessel gebraut (Timing-Minispiel) |
| 4 | Party mit Laura | Laura | 8 Drinks für die Gruppe holen. Fliegenden Shots ausweichen, Gäste bieten Drinks an (Ja/Nein), Pegel 4 = Filmriss |
| 5 | TU Braunschweig | Lotti | Boss mit 2 Phasen: IngMa A (3 Treffer), danach Wutanfall und IngMa B mit Integral-Regen (3 Treffer) |
| 6 | Cafés in Hamburg | Lasse | Klassisches Jump & Run: Kuchen & Franzbrötchen, Möwen, Checkpoints |
| 7 | Erasmus in Helsinki | Justine | Zutaten zum Topf tragen (über Eis), Lohikeitto umrühren (Minispiel), dann in die Sauna |
| 8 | Der 26. Geburtstag | Lasse | 26 Kerzen sammeln, Freunde gratulieren unterwegs, an der Torte beide ✋ gedrückt halten = auspusten |

**Minispiele (optional):**
- 🎣 **Käscher-Duell:** In Dänemark fragt mitten im Level eine Krabbe. Rot gegen Blau, die Käscher pendeln automatisch, WERFEN fängt die Fische vor dem Käscher. Allein spielt der Computer Blau, außer jemand tippt den blauen Knopf.
- 🥅 **Elfmeterschießen:** Nach der Hockey-Quest fragt die Mitspielerin. Caro schießt per Wischen nach oben (Richtung und Höhe), die zweite Person hält mit ◀ ▶ ⤒. Allein hält der Computer.

Nach dem Durchspielen (bzw. für alle erreichten Quests) gibt es auf dem Titelbildschirm **„Quest oder Minispiel wählen“**. Im Spiel: ⏸ Pause (Quest wählen, Ton, Titel), 😊 Emotes.

Steuerung: ◀ ▶ laufen · SPRUNG (in der Luft nochmal = Doppelsprung, nur Heldin) · ✋ Aktion (aufheben/abgeben/schießen/brauen; leuchtet gelb, wenn etwas geht) · ⇄ Figur wechseln (nur allein)

## Noch anpassen
- `CONFIG.heroName` – der Name des Geburtstagskinds (aktuell „Caro“)
- `CONFIG.endMessage` – deine Nachricht auf dem Schlussbildschirm
- In `LEVELS`: der Name der Hockey-Mitspielerin (`partner: { name: … }`, in Quest 8 zusätzlich unter `friends`)
- Glückwunsch-Texte der Freunde in Quest 8 (`friends`)
- Aussehen in `LOOK` (Haarfarbe, Frisur, Kleidung je Quest), Texte in `intro` / `outro`

## Online stellen (GitHub Pages)
1. Neues **öffentliches** Repository auf github.com anlegen, `index.html` hochladen.
2. *Settings → Pages →* Branch `main`, Ordner `/ (root)` → *Save*.
3. Nach ca. 1 Minute läuft das Spiel unter `https://<name>.github.io/<repo>/`.
4. Tipp: In Safari *Teilen → Zum Home-Bildschirm* wählen. Dann läuft es im Vollbild wie eine App.

## Zu zweit spielen
1. Das Geburtstagskind tippt **„Zu zweit: Spiel erstellen“**. Dann erscheint ein 4-Buchstaben-Code.
2. Die zweite Person tippt **„Zu zweit: Beitreten“** und gibt den Code ein.
3. Das Geburtstagskind steuert immer die Heldin, die zweite Person die jeweilige Partnerfigur.

Technik: Die Handys verbinden sich direkt per WebRTC über PeerJS. Für die Vermittlung wird dessen kostenloser
öffentlicher Server genutzt, ein eigener Server ist nicht nötig.
- Im **selben WLAN** klappt es am zuverlässigsten. Über Mobilfunk kann es je nach Netz scheitern.
- Reißt die Verbindung ab (z. B. App kurz im Hintergrund), versucht das zweite Handy automatisch wieder beizutreten. Der Code bleibt gleich, und es geht an derselben Stelle weiter. Solange spielt das Geburtstagskind allein weiter (⇄).
- Der Spielstand liegt auf dem Gerät des Geburtstagskinds.

## Stabilere Verbindung über Mobilfunk (optional, ca. 10 Minuten)
Im selben WLAN braucht ihr das nicht. Über Mobilfunk scheitert die direkte Verbindung manchmal, dann hilft ein TURN-Server als Umleitung:
1. Kostenloses Konto bei **Metered Open Relay** anlegen (metered.ca/tools/openrelay, 20 GB/Monat gratis, dieses Spiel braucht nur wenige MB).
2. Im Dashboard eine App anlegen und die **„TURN Credentials“-URL mit API-Key** kopieren.
3. In `index.html` bei `CONFIG.turnCredentialsUrl: ''` einfügen und neu hochladen.

**Bereits eingerichtet:** In `CONFIG.iceServers` steht euer Metered-Zugang (Free Trial, 500 MB). Läuft er ab oder ist er aufgebraucht, verbinden sich die Handys einfach wie vorher ohne Umleitung. Zum Wechseln dort neue Zugangsdaten eintragen.
Hinweis: Der Key steht dann öffentlich im Repo. Für ein privates Geschenk ist das unkritisch, im schlimmsten Fall verbraucht jemand euer Gratis-Kontingent.

## Karten-Zeichen
`#` Boden · `=` Block · `~` Eis · `w` Wasser (gefährlich) · `L` LK-Tür (nur Heldin) · `c` Sammelobjekt · `v` Trinkwasser · `*` Bonus ·
`s` Tragbares Objekt · `S` Baustelle · `K` Kessel/Topf · `H` Durchreiche · `k` Krabben-Plattform · `n` Party-Gast · `o` Ball · `g` Torhüterin ·
`q` Minispiel-Krabbe · `f` Freund/in (gratuliert) ·
`e` Gegner · `P` Boss · `F` Checkpoint · `Z` Ziel · `@` / `&` Start · `1 2 3` Platte → Tor `A B C`

Jede Karte hat 14 Zeilen. Einfacher Sprung: ca. 2 Kacheln hoch und 3 weit. Doppelsprung (nur Heldin): ca. 4–5 Kacheln hoch.

## Testen am PC
`index.html` im Browser öffnen. Pfeiltasten/A-D, Leertaste = Sprung, F/Enter = Aktion, Shift/E = Figur wechseln.
