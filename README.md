# Die Spielkiste

Ein kleines Online-Koop-Abenteuer für genau zwei Spieler im Browser.

Nachts wachen zwei Spielzeugfiguren in einer Spielkiste auf. Jedes Fach der Kiste ist eine eigene Themenwelt, und wer dort den goldenen Schlüssel findet, schließt das nächste Fach auf. Spielbar ist **Welt 1: die Pirateninsel** (etwa 15–20 Minuten) mit Strand, Schiffsfahrt, Schatzinsel und dem Kampf gegen die Riesenkrake. Ihr goldener Schlüssel öffnet **Welt 2: die Ritterburg** mit Zugbrücke, Burghof, Uhrwerk-Turm und dem Kampf gegen den Spielzeugdrachen. Der Schlüssel der Ritterburg schließt das Fach „Zoo“ auf; diese Welt kommt bald.

**▶ Jetzt spielen: https://suicidealone.github.io/deluxe_Spiel/**

## Zu zweit spielen

1. Eine Person öffnet den Link und klickt auf **„Raum erstellen“**.
2. Sie schickt der zweiten Person den **Einladungslink** oder den 5-stelligen Raumcode, zum Beispiel über Discord.
3. Die zweite Person öffnet den Einladungslink. Oder sie öffnet die Seite, klickt auf **„Raum beitreten“** und gibt den Code ein.
4. Beide bauen ihre Figur und drücken **„Bereit!“**. Dann öffnet sich die Spielkiste: Pirateninsel anklicken, und los geht's.

Der Spielstand (Checkpoints, Münzen, Hüte, Schlüssel) wird im Browser der Person gespeichert, die den Raum erstellt hat. Zum Weiterspielen erstellt am besten wieder dieselbe Person am selben PC den Raum.

## Steuerung

| Taste | Aktion |
| --- | --- |
| W A S D oder Pfeiltasten | Laufen |
| E | Aktion, zum Beispiel High-Five; zum Wiederbeleben 2 Sekunden halten |
| Q | Markierung setzen |
| 1 – 4 | Emotes |
| M | Musik an/aus |
| Esc | Menü |

Auf dem Schiff gibt es zwei Rollen: Am **Steuer** regeln W/S das Tempo und A/D die Richtung. An der **Kanone** zielt man mit der Maus und schießt per Klick, E lädt nach. Auf der Schatzinsel öffnet nur der **Kartenleser** mit K die Schatzkarte, und nur der **Gräber** hat die Schaufel (E halten).

In der Ritterburg senkt sich die Zugbrücke nur, wenn beide gleichzeitig an je einer Seilwinde E halten. Im Burghof sieht der **Späher** oben von der Mauer alle Wachen und lenkt sie per Klick mit Steinchen ab. Der **Schleicher** unten im dunklen Hof sieht nur seine Umgebung und versteckt sich in Heuhaufen.

Im Uhrwerk-Turm dreht der **Kurbler** mit A/D die große Kurbel. Beide Stege drehen sich mit, der rechte doppelt so weit und andersherum. Der **Läufer** fährt auf den Stegen mit und holt drei goldene Zahnräder. Auf der Turmspitze dreht der **Schild** den Schild mit der Maus gegen das Feuer des Drachen; dahinter ist es sicher. Die **Armbrust** zielt mit der Maus und schießt per Klick, E lädt nach. Treffer zählen nur, solange der Drache keucht und seine Brust leuchtet.

Zum Ausprobieren ohne Schlüssel hängt die Person, die den Raum erstellt, `?test` an die Adresse (zum Beispiel https://suicidealone.github.io/deluxe_Spiel/?test). Dann ist die Ritterburg offen. Einen Schlüssel gibt es im Testmodus nur, wenn die Pirateninsel schon geschafft ist.

## Technik

- Eine einzige `index.html` ohne Build-Schritt: Vanilla-JavaScript, alles mit Canvas gezeichnet, Töne und Musik per Web Audio.
- Die beiden Browser verbinden sich direkt per WebRTC über [PeerJS](https://peerjs.com/), es gibt keinen eigenen Server. Der Browser, der den Raum erstellt, rechnet das Spiel; der zweite schickt nur seine Eingaben.
- Lokal testen: im Projektordner `python -m http.server 8765` starten und http://localhost:8765 in zwei Browserfenstern öffnen.
