# Header
## UserStory
| ID | Priorität | Komplexitätspunkte |
| ----- | ----- | ----- |
| 4 | 3 | 3 |

als spieler, kann ich sehen ob ich einen filter gefunden habe oder nicht, damit ich abschätzen kann wie weit ich bin und ob ichs richtig gemacht habe
## TLDR
- Seperater feed
- zeigt an ob der spieler richtig oder falsch gesucht hat
## Referenzen
| Spiel | Element | Beschreibung |
| ----- | ----- | ----- |
| | | |
## Variablen
| Name | Typ | Beschreibung | Standardwert |
| ----- | ----- | ----- | ---- |
| `Feedback.Corect` | Prefap | das fenster, dass angezeigt werden soll, wenn der spieler korekt lag | |
| `Feedback.False` | Prefab | das fenster, dass angezeigt werden soll, wenn der spieler falsch lag | |
## Abhängigkeiten
- [Filter Suche](https://github.com/Assertores/TheFilterBubble/wiki/Filter-Suche)
## Art Anforderungen

# Body
- wenn filtersuche positives feedback fordert
  - `Feedback.Corect` anzeigen
  - schreibe folgendes in das textfeld "you found the Filter |input| and it has been removed"
- wenn filtersuche negatives feedback fordert
  - `Feedback.False` anzeigen
  - schreibe folgendes in das textfeld "|input| was no Filter"
# Vortsetzungen
NO