Sök-API:ets huvudmetod, för sökning och filtrering.

```
https://data.riksarkivet.se/api/records?...
```

# Parametrar

**records**-metoden använder query-parametrar för sökvillkor, filtrering, paginering och sortering. Standardvärden på parametrar är markerade med **fetstil**.

## Sökvillkor

Villkorsparametrarna kan kombineras.

|Parameter|Användning|Exempel|
|---------|----------|-------|
|text|Generell fritextsökning|https://data.riksarkivet.se/api/records?text=Nobel|
|name|Fritextsökning på namn|https://data.riksarkivet.se/api/records?name=Nobel|
|place|Sökning på refererat platsnamn|https://data.riksarkivet.se/api/records?place=Stockholm|
|year_min|Tidigaste årtal|https://data.riksarkivet.se/api/records?text=Nobel&year_min=1900|
|year_max|Senaste årtal|https://data.riksarkivet.se/api/records?text=Nobel&year_max=1920|

## Sortering

|Parameter|Användning|Exempel|
|---------|----------|-------|
|**relevance**|Relevanssortering (standardvärde)|https://data.riksarkivet.se/api/records?text=Nobel&sort=relevance|
|alphaAsc|Alfabetisk A-Ö, i första hand på namn/titel|https://data.riksarkivet.se/api/records?text=Nobel&sort=alphaAsc|
|alphaDesc|Alfabetisk Ö-A, i första hand på namn/titel|https://data.riksarkivet.se/api/records?text=Nobel&sort=alphaDesc|
|timeAsc|Tidsordning, äldst först|https://data.riksarkivet.se/api/records?text=Nobel&sort=timeAsc|
|timeDesc|Tidsordning, nyast först|https://data.riksarkivet.se/api/records?text=Nobel&sort=timeDesc|

## Paginering

|Parameter|Användning|Exempel|
|---------|----------|-------|
|offset|Startposition i det totala sökresultatet, standardvärde 0|https://data.riksarkivet.se/api/records?text=Nobel&offset=100|
|max|Max antal träffar i svarslistan, standardvärde 100|https://data.riksarkivet.se/api/records?text=Nobel&max=20|


## Filtrering

# Sökresultat

