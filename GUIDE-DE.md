# 🦊 Spielanleitung
[Zur Wiki-Startseite](https://github.com/felix-henry/runner-game/wiki) · [English](https://github.com/felix-henry/runner-game/wiki/Guide-ENG)

**Weiche den Hindernissen aus und erreiche 5.000 Punkte.** Eine Berührung beendet deinen Lauf.
## Steuerung
- **Springen:** Leertaste oder ↑. Auf Touch-Geräten tippen oder nach oben wischen.
- **Ducken:** ↓ gedrückt halten. Auf Touch-Geräten kurz nach unten wischen oder den Ducken-Button halten.
- **Doppelsprung:** Nur beim Dino. Noch in der Luft einen zweiten Sprung auslösen.
- **Pause:** Esc oder Pause-Button. Auch Anleitung, Fokusverlust und ein nicht mehr sichtbares Spielfeld pausieren den Lauf. Anschließend manuell fortsetzen.
- **Figur wechseln:** Vor dem Start, während einer Pause oder nach einem Lauf. Ein Wechsel beginnt eine neue Runde.
Kurz drücken für einen kleinen Sprung, länger halten für einen höheren. **Jeder Sprung braucht eine neue Eingabe.** Gedrückt halten löst keine weiteren Sprünge aus.
## Hindernisse
| Variante | Hindernis | Deine Reaktion |
| --- | --- | --- |
| Beide | Felsen | **Darüber springen.** |
| Fox | Igel | **Darüber springen.** |
| Fox | Vogel auf Kopfhöhe | **Am Boden bleiben und ducken.** |
| Dino | Landsaurier | **Darüber springen.** |
| Dino | Flugsaurier | **Ducken. Auch der Doppelsprung hilft nicht.** |
| Dino | Meteorit | **Abspringen und in der Luft den zweiten Sprung auslösen.** |

Meteoriten erscheinen **ab 250 Punkten**. Ab etwa **1,75x** verlangsamt sich ihre Begegnung kurz, damit du den Doppelsprung timen kannst. Für Flugsaurier gilt diese Hilfe nicht.
## Tempo & Endless
Das Tempo steigt gleichmäßig: **0 → 5.000 Punkte: 1x → 1,75x**, **5.000 → 7.500: 1,75x → 2x**, **7.500 → 10.000: 2x → 2,25x**. Danach bleibt es bei **2,25x**. Das gilt für beide Figuren auf Handy und Desktop; Bewegung und Sprünge werden gemeinsam schneller.
Bei **5.000 Punkten** übernimmt das Spiel ohne weitere Punkte: Fox verschwindet im Fuchsbau; beim Dino zerstört ein Meteorit die Landschaft. **Das ist das reguläre Spielende.**
Mit **„Endless starten“** geht es ab 5.000 Punkten weiter: Fox kommt in den Wald, Dino wird in der zerstörten Welt wiederbelebt. Das Tempo beginnt bei **1,5x** und geht über **sechs aktive Spielsekunden** in die aktuelle Tempokurve über. Pausen und Animationen verbrauchen diese Anlaufzeit nicht.
**„Nochmal“ und der Neustart-Button beginnen wieder bei null.** Beide Figuren haben getrennte Highscores, ausschließlich im Local Storage deines Browsers gespeichert: keine Highscore-Cookies und kein Versand an einen Server.