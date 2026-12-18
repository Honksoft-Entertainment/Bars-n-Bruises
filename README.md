# Bars ’n’ Bruises

Ein Knast-Prügelspiel im schwarz-weißen Doodle-Stil, komplett in einer einzigen `index.html`.

Du sitzt im Knast, trainierst in deiner Zelle, prügelst dich im Innenhof um Respekt und Kippen und gibst die Kippen für selbstgebaute Waffen, Tattoos und Schmuggelware aus.

## Spielen

`index.html` im Browser öffnen. Es braucht keinen Build und keinen Server.

Über GitHub Pages lässt es sich auch direkt online spielen: Settings → Pages → Branch `main`, Ordner `/ (root)`.

## Was drin ist

- **Zelle:** sechs Übungen mit je eigenem Minispiel (Timing, Halten, Reaktion, Rhythmus, Hämmern, Links-Rechts). Dazu ein Spind für den Look, Rauchen am Gitterfenster in Ego-Perspektive und Schlafen mit zufälligen Nacht-Events.
- **Tagesablauf:** Die Uhr läuft mit, jede Aktion kostet Zeit (Training 45 Min, Kampf 30 Min, Kippenpause 10 Min …). Essen gibt's um 07:00, 12:00 und 18:00, Nachtruhe ist ab 21:00, und um 23:00 geht das Licht aus. Schlafen geht nur nachts, also lohnt sich tagsüber die Kippenpause.
- **Kantine:** nur zu den Essenszeiten offen. Essen fassen (+4 Energie), Brot einstecken, Obst klauen (mit Risiko).
- **Knastwein:** 2 Obst + 1 Zucker + 1 Brot im Spülkasten vom Klo ansetzen, nach 2 Tagen 2× Knast-Schnaps abfüllen. Vorsicht vor Razzien. Zucker und Obst verkaufen auch Zellen-Kumpels, die nachmittags manchmal vorbeischauen.
- **Handel:** Schmuggler, Zellen-Kumpels und Wärter Paul kaufen dir Sachen ab, Kumpels und Paul zahlen mehr für Knastwein. Selbst gebrauter Knastwein bringt Gewinn.
- **Aufträge:** Kumpels, Paul und der Schmuggler geben dir Jobs: etwas besorgen (auch Waffen) oder jemanden im Hof verprügeln. Bis zu 3 gleichzeitig, mit Frist.
- **Hof:** 18 Gegner, von Zahnstocher-Kalle bis Direktorin Haller (die Leiterin der Anstalt), rundenbasierte Boxkämpfe in Ego-Perspektive. Jede Runde wählt ihr beide geheim (Jab, Haken, Tritt, Waffe, Block, Ausweichen links oder rechts, Booster), dann wird aufgedeckt und nacheinander aufgelöst. Die Körpersprache des Gegners verrät, was er vorhat, bei starken Gegnern aber nicht zuverlässig. Richtig ausweichen gibt einen freien Konter, Tritt und Waffe brechen die Deckung, ein Jab kann schwere Schläge unterbrechen. Jeder Gegner hat seinen eigenen Stil. Online-Duelle laufen weiter live.
- **Schmuggler (Dusche):** selbstgebaute Waffen und Booster für den Kampf: Knast-Kaffee, Knast-Schnaps, Spice-Kippe, Koks und Steroide, jeweils mit eigener Animation in der Ego-Perspektive. Das Angebot wechselt täglich, und die starken Sachen sind selten.
- **Tattoo (Zelle 7):** Nadel-Niko sticht neun Motive an neun Körperstellen, mit Zoom und Stech-Animation.
- **Wärter Paul:** kommt manchmal morgens vorbei und verkauft Schmuggelware für einen Tag (Radio, Energydrink …) oder Klamotten für immer (Goldkette, Sonnenbrille …).
- **Werte:** Bizeps, Brust, Rücken, Beine, Bauch, Ausdauer.

## Steuerung

- **Training:** Leertaste oder die Pfeiltasten ← →.
- **Kampf:** A/D zum Ausweichen, S zum Blocken (online gedrückt halten), J Jab, K Haken, L Tritt, I Waffe, 1–5 Booster. Auf dem Handy gibt es Buttons.

## Online mit Freunden

Im Tab **Online** auf „Block eröffnen“ tippen. Freunde scannen den QR-Code oder öffnen den Link und landen im selben Hof, wo ihr euch gegenseitig herausfordern könnt. Ein Konto braucht man nicht.

Duelle laufen live in der Ego-Perspektive: Jeder steuert seinen eigenen Kämpfer. Der Gegner holt sichtbar aus, und ob ein Schlag sitzt, entscheidet der Browser des Getroffenen anhand seines eigenen Blocks oder Ausweichens. So zählt immer, was du auf deinem Bildschirm siehst.

Auf GitHub Pages verbinden sich die Browser direkt miteinander, über [PeerJS](https://peerjs.com/): Die Spieler finden sich über den kostenlosen PeerJS-Server, und wenn eine direkte Verbindung nicht klappt (zum Beispiel im Mobilfunk), springen die TURN-Server von PeerJS ein. Wer den Block eröffnet, ist der Gastgeber. Geht er raus, übernimmt automatisch ein anderer.

## Dateien

- `index.html`: das ganze Spiel
- `peerjs.min.js`: PeerJS 1.5.5 (MIT, siehe `peerjs-LICENSE.txt`) für den Online-Modus
- `qrcode.js`: qrcode-generator 1.4.4 (MIT) für den QR-Code

## Hinweise

- Außerhalb von Claude liegt der Spielstand nur im jeweiligen Browser (localStorage).
- In der Claude-Version laufen Online-Modus und Speichern über Claude-Artifacts statt über PeerJS.

## Branches

- `main`: das Hauptspiel, mit Rundenkampf gegen NPCs
- `echtzeit`: Stand vor dem Rundenkampf, mit Echtzeit-Kämpfen gegen NPCs
- `werkbank`: Variante mit Werkbank, also Waffen aus Teilen selbst bauen
- `rundenkampf`: Entwicklungs-Branch des Rundenkampfs (jetzt in `main`)
