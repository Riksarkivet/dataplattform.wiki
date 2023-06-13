[[English version|Search API english version]]

Riksarkivets sök-API är ett REST-API som ger externa system tillgång till sökning motsvarande [söktjänstens samsökning](https://sok.riksarkivet.se/fritext) och exponerar publika information som länkade data ([RDF](https://www.w3.org/RDF/)). För närvarande (sommaren 2023) är sök-APIet att betrakta som en beta-version.

Begränsningar i version 0.9:

* Sökningen omfattar bara tre objekttyper
  * Arkiv
  * Auktoriteter (personer och organisationer)
  * Topografier (platser och administrativ indelning)
* RDF-presentationen är inte fullständig
* RDF-resurser för begrepp mm saknas

# API-specifikation

[OpenAPI-definition](https://app.swaggerhub.com/apis/Riksarkivet-Sweden/Riksarkivet-search/0.0.7)

# API-metoder

## version

Metod som returnerar versionsnummer på sök-APIet.

http://data.riksarkivet.se/api/version
```
{
    "apiVersion": "0.9.0.1"
}
```
## status

Metod som returnerar driftstatus för APIet. För närvarande är det bara en platshållare.

http://data.riksarkivet.se/api/status
```
{
    "operationalStatus": "ok"
}
```
## records

[[Metod för själva sökningen|Sök-API---records]].

# Länkade data

