[[English version|Search-API]]

Riksarkivets sök-API är ett REST-API som ger externa system tillgång till sökning motsvarande [söktjänstens samsökning](https://sok.riksarkivet.se/fritext) och exponerar publika information som länkade data ([RDF](https://www.w3.org/RDF/)). Sök-APIet i sin nuvarande form är en beta-version. Under 2027 genomförs omfattande nyutveckling och brytande ändringar kan förekomma. APIet uppdaterades senast i maj 2026.

Begränsningar i version 1.0.0.27:

* Sökningen omfattar fyra objekttyper
  * Arkiv
  * Auktoriteter (personer och organisationer)
  * Topografier (platser och administrativ indelning)
  * Register (avskrivna och/eller bearbetade uppgifter hämtade ur arkivhandlingar)
* RDF-presentationen är inte fullständig
* RDF-resurser för begrepp mm saknas

Endast resurser som förvaltas av Riksarkivet finns tillgängliga i Sök-API. Resurser som levereras till Nationell arkivdatabas från externa arkivförvarande institutioner är inte tillgängliga.

# API-specifikation

[OpenAPI-definition](https://app.swaggerhub.com/apis/Riksarkivet-Sweden/Riksarkivet-search/0.0.7)

# API-metoder

## version

Metod som returnerar versionsnummer på sök-APIet.

http://data.riksarkivet.se/api/version
```
{
    "apiVersion": "1.0.0.8"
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