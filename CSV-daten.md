# Header
## UserStory
| ID | Priorität | Komplexitätspunkte |
| ----- | ----- | ----- |
| 3 | 4 | 5 |

als designer, kann ich filter und feeds als csv datein speichern, damit ich die daten leichter erzeugen und managen kann
## TLDR
- am anfang CSV datein einlesen
- daten in richtiges format convertieren
## Referenzen
| Spiel | Element | Beschreibung |
| ----- | ----- | ----- |
| | | |
## Variablen
| Name | Typ | Beschreibung | Standardwert |
| ----- | ----- | ----- | ---- |
| `CSV.FeedsPath` | FilePath | die directory und der Dateiname der Feeds | Feeds.csv |
| `CSV.FilterPath` | FilePath | die directory und der Dateiname der Filter | Filters.csv |
## Abhängigkeiten
- [Feed](https://github.com/Assertores/TheFilterBubble/wiki/Feed)
- [Filter](https://github.com/Assertores/TheFilterBubble/wiki/Filter-Suche)
## Art Anforderungen
NO
# Body

- die zellen der CSV datei sind mit ";" zu trennen
  - keine leerzeitel dafor oder danach
    - auser sie gehöhren mit zum zelleninhalt
- die Reihen der CSV datei sind mit "Zeilenumbruch" zu trennen

Beispiel:

| A1 | B1 | C1 |
| ----- | ----- | ----- |
| A2 | B2 | C2 |
| A3 | B3 | C3 |

```
A1;B1;C1
A2;B2;C2
A3;B3;C3
```

### FeedCSV ist folgender masen zu formatieren
| Feed1 string | FilterID1 | FilterID2 | ... |
| ----- | ----- | ----- | ----- |
| Feed2 string | FilterID1 | FilterID2 | ... |
| ... | ... | ... | ... | ... |

### FeedCSV ist folgender masen zu formatieren
| Filter1ID | Filter string | FilterAlternative string | ... |
| ----- | ----- | ----- | ----- |
| Filter2ID | Filter string | FilterAlternative string | ... |
| ... | ... | ... | ... | ... |
# Vortsetzungen
NO