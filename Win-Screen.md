# Header
## UserStory
| ID | Priorität | Komplexitätspunkte |
| ----- | ----- | ----- |
| 7 | 2 | 3 |

als spieler, kann ich einen win-screen sehen wenn ich alle filter gefunden habe, damit ich weis dass ich fertig bin
## TLDR
- wenn alle filter entfernut wurden
  - zeige win-screen an
## Referenzen
| Spiel | Element | Beschreibung |
| ----- | ----- | ----- |
| | | |
## Variablen
| Name | Typ | Beschreibung | Standardwert |
| ----- | ----- | ----- | ---- |
| `Win-Screen` | Reference | Die Reference zum WinScreen | |
## Abhängigkeiten
- [Filter](https://github.com/Assertores/TheFilterBubble/wiki/Filter-Suche)
## Art Anforderungen
- Schönes Fenster
- Button
# Body
- wurden alle Filter vom spieler gefunden
  - Wird der `Win-Screen` eingeblendet
- im winscreen gibt es zwei buttons
  - Restart
    - setzt alle variablen zurück
    - Restarted dass spiel
  - Quit
    - Beendet das Programm
# Vortsetzungen
- [Main menu]()