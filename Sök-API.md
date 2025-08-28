[[English version|Search-API]]

Riksarkivets sök-API är ett REST-API som ger externa system tillgång till sökning motsvarande [söktjänstens samsökning](https://sok.riksarkivet.se/fritext) och exponerar publika information som länkade data ([RDF](https://www.w3.org/RDF/)). För närvarande är sök-APIet att betrakta som en beta-version. APIet uppdaterades senast i augusti 2025.

Begränsningar i version 1.0.0.8:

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

Sökresultatlistan innehåller grundläggande data om sökträffarna. För fullständig information finns länkar till [RDF](https://www.w3.org/RDF/)-representation av posterna, serialiserad som [RDF/XML](https://www.w3.org/TR/rdf-syntax-grammar/) och [JSON-LD](https://www.w3.org/TR/json-ld11/).

[[Beskrivning av RDF-representation|RDF-representation]]