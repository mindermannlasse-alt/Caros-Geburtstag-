# Lebensreise – Jump & Run zum 26. Geburtstag

Ein Browser-Spiel fürs Handy in einer einzigen Datei (`index.html`). Es gibt 7 Quests, eine pro Lebensabschnitt.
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
| 7 | Erasmus in Helsinki | *Giulia* (Platzhalter) | Zutaten zum Topf tragen (über Eis), Lohikeitto umrühren (Minispiel), dann in die Sauna |

Steuerung: ◀ ▶ laufen · SPRUNG (in der Luft nochmal = Doppelsprung, nur Heldin) · ✋ Aktion (aufheben/abgeben/schießen/brauen; leuchtet gelb, wenn etwas geht) · ⇄ Figur wechseln (nur allein)

## Noch anpassen
- `CONFIG.heroName` – der Name des Geburtstagskinds (aktuell „Anna“)
- `CONFIG.endMessage` – deine Nachricht auf dem Schlussbildschirm
- In `LEVELS`: die Namen der Hockey-Mitspielerin und der Italienerin (`partner: { name: … }`)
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
- Wird die App auf einem Handy in den Hintergrund geschickt, reißt die Verbindung ab. Das Geburtstagskind spielt dann allein weiter (⇄), die zweite Person tritt neu bei.
- Der Spielstand liegt auf dem Gerät des Geburtstagskinds.

## Karten-Zeichen
`#` Boden · `=` Block · `~` Eis · `w` Wasser (gefährlich) · `L` LK-Tür (nur Heldin) · `c` Sammelobjekt · `v` Trinkwasser · `*` Bonus ·
`s` Tragbares Objekt · `S` Baustelle · `K` Kessel/Topf · `H` Durchreiche · `k` Krabben-Plattform · `n` Party-Gast · `o` Ball · `g` Torhüterin ·
`e` Gegner · `P` Boss · `F` Checkpoint · `Z` Ziel · `@` / `&` Start · `1 2 3` Platte → Tor `A B C`

Jede Karte hat 14 Zeilen. Einfacher Sprung: ca. 2 Kacheln hoch und 3 weit. Doppelsprung (nur Heldin): ca. 4–5 Kacheln hoch.

## Testen am PC
`index.html` im Browser öffnen. Pfeiltasten/A-D, Leertaste = Sprung, F/Enter = Aktion, Shift/E = Figur wechseln.
