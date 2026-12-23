# Wasserschlacht

Der Klassiker vom Karoblock auf hoher See: Flotte verstecken, Planquadrate ansagen und gegnerische Schiffe auf Grund schicken – als einzelnes HTML-Dokument, ohne Server, ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/Wasserschlacht/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Flotte** | 1 Flottenversorger (5 Felder), 2 Fregatten (4), 3 Korvetten (3), 4 U-Boote (2) auf 10 × 10 Planquadraten |
| **Aufstellen** | Von Hand (Schiff wählen, drehen, setzen, zurücknehmen) oder zufällig; Schiffe berühren sich nicht, auch nicht über Eck |
| **Gefecht** | Taktische Radarkarte mit Entfernungsringen und Abtastlinie, Funkspruch mit Buchstabieralphabet, eigene Flotte auf der Nordsee |
| **Gegner** | Rechenmaschine in drei Stufen oder zu zweit an einem Gerät mit verdeckendem Wechselbildschirm oder per Link auf zwei Geräten |
| **Chef kommt!** | Roter Knopf: sofort eine Tabelle statt Seeschlacht, das Spiel steht still |

---

## Bedienung

Schiff in der Werft wählen, mit „Drehen“ (Taste R) waagerecht oder senkrecht stellen und aufs Wasser tippen; ein gesetztes Schiff antippen nimmt es zurück. „Zufällig aufstellen“ erledigt alles auf einmal. Im Gefecht ein Planquadrat auf der Radarkarte antippen: Ring heißt Wasser, Raute Treffer, gefüllte Rauten versenkt; Punkte markieren Felder neben versenkten Schiffen. Nach jedem Treffer darf man noch einmal. Tastatur: Pfeiltasten, Pos1/Ende, Enter oder Leertaste.

Mit „Per Link“ läuft eine Partie auf zwei Geräten: Nach dem eigenen Zug auf „Zug schicken“ tippen und den Link weitergeben; wer ihn öffnet, ist dran. Die ganze Partie steht hinter „#“ in der Adresse – dieser Teil wird nicht an einen Server übertragen, bleibt aber im Browserverlauf. Zuerst geht die Einladung hinaus, dann stellt das Gegenüber auf und eröffnet das Feuer; nach jedem Fehlschuss wechselt der Link. Er enthält beide Flotten, verschleiert, aber nicht verschlüsselt.

Das Spiel läuft ausschließlich im Browser; es wird nichts gespeichert und nichts übertragen.

---

## Annahmen & Grenzen

- Regeln: Feld 10 × 10, Schiffe waagerecht oder senkrecht, ohne Berührung (auch nicht diagonal). Treffer → noch ein Schuss. Versenkte Schiffe werden mit ihrer Art gemeldet. Gewonnen hat, wer zuerst alle gegnerischen Schiffe versenkt.
- Rechenmaschine: Leicht schießt nach einem Treffer nur jedes zweite Mal gezielt daneben, sonst ins Blaue; Mittel jagt und versenkt (Trefferlinie verlängern, sonst Schachbrettmuster); Schwer zählt für jedes Feld die noch möglichen Schiffslagen und schießt dorthin, wo die meisten liegen können. Keine Stufe kennt die gegnerische Aufstellung.
- Zufall nur über `crypto.getRandomValues` mit Verwerfungsverfahren; zufällige Aufstellung je Schiff gleichverteilt unter den noch gültigen Lagen (größtes zuerst, bei Sackgasse Neubeginn).
- Bewusst ohne Bestenliste, ohne Speicherung und ohne Verbindung zwischen den Geräten; der Spielstand zählt Siege, solange die Seite offen ist.
- Schiffe, Radarkarte und alle Grafiken sind selbst gezeichnet und keinem bestimmten Schiff nachgebildet.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Grafiken als Inline-SVG; vollständig offline lauffähig.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar); bei reduzierter Bewegung steht das Wasser still.
- `index.html` ist minifiziert.

---

## Schriften

Black Ops One – © 2022 The PinyonScript Project Authors (https://github.com/SorkinType/Black-Ops), SIL Open Font License 1.1.
Barlow Condensed – © 2017 The Barlow Project Authors, SIL Open Font License 1.1.
Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Privates, nicht kommerzielles Angebot. Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
