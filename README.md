# Lebensreise – Jump & Run zum 26. Geburtstag

Ein Browser-Spiel fürs Handy in einer einzigen Datei (`index.html`). Es gibt 7 Quests, eine pro Lebensabschnitt.
Die Heldin wird von Quest zu Quest älter, und in jeder Quest ist eine andere zweite Figur dabei.
Man kann **allein** spielen und dann zwischen den Figuren wechseln (⇄) oder **zu zweit auf zwei Handys**.

| # | Quest | Zweite Figur | Mechanik |
|---|---|---|---|
| 1 | Sommer in Dänemark (Kindheit) | Lotti | Muscheln sammeln, Krabben, Schalter-Tore |
| 2 | Hockey in Hamburg | *Mitspielerin* (Platzhalter) | Bälle sammeln, Gegnerinnen, hohe Platte nur per Doppelsprung |
| 3 | Chemie-LK in Buxtehude | Karina | Nur die Heldin darf ins Labor, Karina öffnet die Tür über das Dach |
| 4 | Party mit Laura | Laura | 8 Drinks sammeln, Pegel bei 4 = Filmriss, 💧 senkt den Pegel |
| 5 | TU Braunschweig | Lotti | Bosskampf gegen Prof. Langemann (3× auf den Kopf springen) |
| 6 | Cafés in Hamburg | Lasse | Kuchen & Franzbrötchen, Möwen, Checkpoints |
| 7 | Erasmus in Helsinki | *Giulia* (Platzhalter) | Zutaten für Lachssuppe, rutschiges Eis, Schneemänner, Sauna |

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
`#` Boden · `=` Block · `~` Eis · `L` LK-Tür (nur Heldin) · `c` Sammelobjekt · `v` Wasser · `*` Bonus ·
`e` Gegner · `P` Boss · `F` Checkpoint · `Z` Ziel · `@` / `&` Start · `1 2 3` Platte → Tor `A B C`

Jede Karte hat 14 Zeilen. Einfacher Sprung: ca. 2 Kacheln hoch und 3 weit. Doppelsprung (nur Heldin): ca. 4–5 Kacheln hoch.

## Testen am PC
`index.html` im Browser öffnen. Pfeiltasten/A-D, Leertaste = Sprung, Shift/E = Figur wechseln.
