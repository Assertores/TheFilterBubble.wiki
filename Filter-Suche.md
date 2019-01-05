# Header
## UserStory
| ID | Priorität | Komplexitätspunkte |
| ----- | ----- | ----- |
| 1 | 2 | 3 |

als spieler, kann ich nach filterbegriffen suchen, damit ich meine filter langsam entfernen kann
## TLDR
- suchfeld und button
- eingabe und Filterliste vergleichen, Filter aus liste entfernen
## Referenzen
| Spiel | Element | Beschreibung |
| ----- | ----- | ----- |
| Her Story | Search bar | du kanst was eingeben und bekommst results |
## Variablen
| Name | Typ | Beschreibung | Standardwert |
| ----- | ----- | ----- | ---- |
| `Filter.Startanzahl` | int | wie fiele filter man herausfinden muss | 5 |
| `Filter.Liste` | Filter[] | die filter die es gibt, mit varianten in der schreibweise | |
## Abhängigkeiten
NO
## Art Anforderungen
- GUI background
# Body
- die liste aus filtern wird eingelesen
- eine `Filter.Startanzahl` an filters wird aus der `Filter.Liste` ausgewählt
- wenn der spieler etwas eingibt
  - prüfen wir die eingabe gegen die aktuelle filters
  - wenn es darin vorkommt
    - entfernen wir es von der liste und geben feedback
  - sonst
    - geben wir feedback
# Vortsetzungen
 -[CSV](https://github.com/Assertores/TheFilterBubble/wiki/CSV-daten)