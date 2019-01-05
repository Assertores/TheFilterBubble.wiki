# Header
## UserStory
| ID | Priorität | Komplexitätspunkte |
| ----- | ----- | ----- |
| 2 | 1 | 10 |

als spieler, kann ich nachrichtenfeeds reinkommen sehen, damit ich zurückschliesen kann welche filter aktiv sind
## TLDR
 - Feeds einlesen
 - Feeds gegen filter prüfen
 - Feeds anzeigen
## Referenzen
| Spiel | Element | Beschreibung |
| ----- | ----- | ----- |
| Android | push nachrichten | die kommen so von oben rein und schieben sich dan gegenseitig runter |
## Variablen
| Name | Typ | Beschreibung | Standardwert |
| ----- | ----- | ----- | ---- |
| `Feed.Duration` | Zeit | die zeit die vergeht zwischen zwei feeds | 5s |
| `Feed.StartDelay` | Zeit | von anfang des levels bis zum ersten feed | 0s |
| `Feed.Feeds` | Text[] | liste aller Feeds im spiel | Feeds.csv |
| `Feed.Icons` | Image[] | liste von Logos | |
## Abhängigkeiten
- [Filter Suche](https://github.com/Assertores/TheFilterBubble/wiki/Filter-Suche)
## Art Anforderungen
- Logos von fake Sozial medias
# Body
- die liste aus `Feed.Feeds` einlesen
- nach start bzw. restart des levels `Feed.StartDelay` warten
- einen Zufälligen Feed aus der `Feed.Feeds` liste auswählen
  - dieser darf keinen filter besitzten, der noch aktiv ist
- ein Zufälliges Logo aus `Feed.Icons` auswählen
- Feed anzeigen
- `Feed.Duration` warten
- neuen Feed auswählen (zu punkt 3 springen)
# Vortsetzungen
- [CSV](https://github.com/Assertores/TheFilterBubble/wiki/CSV-daten)