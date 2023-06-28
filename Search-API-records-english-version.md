[[Svensk version|Sök-API---records]]

The main method of the Search API, for searching and filtering.

```
https://data.riksarkivet.se/api/records?...
```

# Parameters

The **records** method uses query parameters for search conditions, filtering, pagination and sorting. Parameter default values are highlighted in **bold**.

## Search condition

The condition parameters may be combined.

|Parameter|Use|Example|
|---------|---|-------|
|text|General free text search|https://data.riksarkivet.se/api/records?text=Nobel|
|name|Free text search on name|https://data.riksarkivet.se/api/records?name=Nobel|
|place|Free text search on referenced place name|https://data.riksarkivet.se/api/records?place=Stockholm|

## Sorting

|Parameter|Use|Example|
|---------|----------|-------|
|**relevance**|Relevance sort (default)|https://data.riksarkivet.se/api/records?text=Nobel&sort=relevance|
|alphaAsc|Alphabetic A-Ö, i första hand på namn/titel|https://data.riksarkivet.se/api/records?text=Nobel&sort=alphaAsc|
|alphaDesc|Alphabetic Ö-A, i första hand på namn/titel|https://data.riksarkivet.se/api/records?text=Nobel&sort=alphaDesc|
|timeAsc|Time order, oldest first|https://data.riksarkivet.se/api/records?text=Nobel&sort=timeAsc|
|timeDesc|Time order, newest first|https://data.riksarkivet.se/api/records?text=Nobel&sort=timeDesc|

## Pagination

|Parameter|Use|Example|
|---------|---|-------|
|offset|Start position in the total search result, default value 0|https://data.riksarkivet.se/api/records?text=Nobel&offset=100|
|max|Max number of hits in the result list, default value 100|https://data.riksarkivet.se/api/records?text=Nobel&max=20|

## Filtering

|Parameter|Use|Example|
|---------|----|-------|
|year_min|Earliest year|https://data.riksarkivet.se/api/records?text=Nobel&year_min=1900|
|year_max|Latest year|https://data.riksarkivet.se/api/records?text=Nobel&year_max=1920|
|facet|Faceting of the search result, specify one of more filters using *facet name:value[;facet name:value]...*|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Record;Type:Volume|

### Available facets for filtering

#### General

|Facet name|Description|Values|Example|
|----------|-----------|------|-------|
|ObjectType|Object type, information category|<ul><li>RecordSet (archive record, collection)</li><li>Record (arkiv record, single)</li><li>Agent (authority)</li><li>Topography</li></ul>|https://data.riksarkivet.se/api/records?text=Vång&facet=ObjectType:Topography|
|Place|Place, localization|Place name, can be hierarchical e.g. *Sverige/Stockholms län/Stockholms kommun*|https://data.riksarkivet.se/api/records?text=stockholm&facet=Place:Sverige/Blekinge%20län/Karlshamns%20kommun/Asarums%20församling|

The other facets are specific (or have specific value sets) for object types.

#### Archive records, RecordSet

|Facet name|Description|Values|Example|
|----------|-----------|------|-------|
|Type|Record type|<ul><li>Fonds</li><li>Series</li></ul>|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:RecordSet;Type:Series|

#### Archive records, Record

|Facet name|Description|Values|Example|
|----------|-----------|------|-------|
|Type|Record type|<ul><li>Volume</li><li>Dossier</li><li>Photography</li><li>MapDrawing</li><li>MotionPicture</li><li>SoundRecording</li><li>DigitalImage</li><li>DigitalFile</li><li>DigitalMedium</li><li>DigitalImageCopy</li><li>Microfilm</li><li>MicrofilmCopy</li><li>SearchUtility (Search aid)</li><li>Component</li></ul>|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Record;Type:MapDrawing|

#### Archive record, RecordSet and Record

|Facet name|Description|Values|Example|
|----------|-----------|------|-------|
|ArchivalInstitution|Archival institution (holding archive)|Name of archival institution, e.g. *Riksarkivet i Stockholm/Täby*, *Arkivenheten, Region Värmland*|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Record;ArchivalInstitution:Riksarkivet%20i%20Täby,%20Krigsarkivet|
|Provenance|Authority category for provenance|<ul><li>GovernmentAuthority</li><li>MunicipalAuthority</li><li>Company</li><li>Association</li><li>Village</li><li>Homestead</li><li>Person (Family)</li><li>Other</li><li>Unspecified</li></ul>|

#### Authorities

|Facet name|Description|Values|Example|
|----------|-----------|------|-------|
|Type|Authority type|<ul><li>FormerGovernmentAuthority</li><li>GovernmentAuthority</li><li>ArchivalInstitution</li><li>FormerGovernmentAuthorityUnit (Unit within former authority)</li><li>GovernmentAuthorityUnit (Unit within former authority)</li><li>Depot</li><li>FormerOrganization</li><li>Organization</li><li>FormerOrganizationUnit</li><li>OrganizationUnit<br>Person (Person)</li><li>UnidentifiedPerson</li><li>Family</li><li>SystemAuthority</li><li>Congress (Kongress)</li><li>FormerPublicContractor</li><li>PublicContractor</li></ul>|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Agent;Type:Family|

#### Topographies

|Facet name|Description|Values|Example|
|----------|-----------|------|-------|
|Type|Topography type|<ul><li>Country</li><li>County</li><li>Bailiwick</li><li>Parish</li><li>Municipality</li><li>Diocese</li><li>Decanate</li><li>Pastorship</li><li>CourtOfAppeal</li><li>Jurisdiction</li><li>Hundred</li><li>DistrictCourt</li><li>MilitaryDivision</li><li>Province</li><li>AncientProvince (Folkland, old swedish division)</li><li>SettlementUnit<br>ParishPart</li></ul>|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Topography;Type:Parish|

# Search result

The search result is a JSON object with four sections.

## Header

The Header sektionen is four elements directly in the root level of the result object:

|Element|Description|
|-------|-----------|
|totalHits|Total number of hits in the search|
|hits|Number of hits on this page of the search|
|offset|Pagination position, specified as the number of result items, not page number, e.g. **hits=100**, **offset=200** means that the page result lists item 201-300 in the total result|

```
{
   "totalHits": 1912668,
   "hits": 100,
   "offset": 0,
   ...
```

## Facets

Facetter för filtrering av sökresultatet finns i en array under elementet **facets**.

```
   ...
   "facets": [
      ...
   ],
   ...
```
Varje facett är ett objekt med följande element:

|Element|Beskrivning|
|-------|-----------|
|name|Facettnamn:<ul><li>ObjectType</li><li>Type</li><li>ArchivalInstitution</li><li>Provenance</li><li>Place</li></ul>|
|values|En array med facettvärden|

### Facettvärde

JSON-objekt med följande element:

|Element|Beskrivning|
|-------|-----------|
|value|Värde (text)|
|hits|Antal träffar som har det värdet i facettfältet (heltal)|
|url|URL till sök-API för att göra samma sökning, med filtrering på aktuellt facettvärde<br>T.ex. https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType%3ARecord%3BType%3AVolume&offset=0&max=100&sort=relevance<br>OBS! URL-encoding|
|subFacets (finns inte alltid)|Lista med underfacetter, dvs filtrering specifik för det överordnade facettvärdet, underfacetter har samma struktur som facettvärden, se nedan|

```
   "facets": [
      ...,
      {
         "name": "Provenance",
         "values": [
            {
               "value": "GovernmentAuthority",
               "hits": 1474491,
               "url": "https://data.riksarkivet.se/api/records?text=stockholm&facet=Provenance%3AGovernmentAuthority&offset=0&max=100&sort=relevance"
            },
            {
               "value": "Other",
               "hits": 127972,
               "url": "https://data.riksarkivet.se/api/records?text=stockholm&facet=Provenance%3AOther&offset=0&max=100&sort=relevance"
            },
            ...
         ]
       },
       ...
   ]
```

## Resultatlista

Själva resultatlistan finns som en array under elementet **items**. 

### Resultatpost

JSON-objekt med följande element:

|Element|Beskrivning|
|-------|-----------|
|id|Postens persistenta id (text), ser lite olika ut för olika objekttyper<br><br><ul><li>Arkivenheter - Base 62-enkodad UUID, t.ex. **63zworBzgX0hO3dzp9XkbC**</li><li>Auktoriteter - Base 62-enkodad UUID, t.ex. **iptBxAgXqn6ULG2G9x3yT1**</li><li>Topografier - databas-id, numeriskt, upp till 9 siffror, t.ex. **569**</li></ul>|
|objectType|Objekttyp<br><br><ul><li>RecordSet - arkivenhet, samling</li><li>Record - arkivenhet, enskild</li><li>Agent - auktoritet</li><li>Topography - plats</li></ul>|
|type|Detaljerad typ, inom respektive objekttyp (text)|
|caption|Namn/titel (text)|
|metadata|JSON-objekt med metadata om posten, exakt uppsättning element skiljer mellan objekttyperna|
|_links|JSON-objekt med länkar till olika representationer av posten<br><br><ul><li>self - postens länkade data-URI</li><li>html - webbsida för posten</li><li>rdf/xml - RDF, serialiserad som RDF/XML</li><li>json-ld - RDF, serialiserad som JSON-LD</li><li>ead/ra - EAD-XML, Riksarkivets EAD 2002-schema (endast arkivenheter)</li><li>ead/ape - EAD-XML, Archives Portal Europes schema (endast arkivenheter)</li><li>image - URI till IIIF-manifest (om det finns tillgängligt)</li></ul>|

### Metadata

#### Arkivenheter

|Element|Beskrivning|
|-------|-----------|
|referenceCode|Referenskod, människoläsbar arkividentitet (text)|
|hierarchy|Arkivenhetens hierarki, arkiv/underarkiv/serie/underserie/..., array med JSON-objekt<br><br><ul><li>uri - arkivenhetens länkade data-URI</li><li>caption - arkivenhetens namn/titel</li><li>date - datering</li></ul>|
|provenance|Arkivbildare, ursprung, array med JSON-objekt, samma struktur som hierarchy|
|archivalInstitution|Arkivinstiution, förvarande arkiv, array med JSON-objekt, samma struktur som hierarchy|
|date|Datering (text), OBS! dateringen är inte normaliserad utan kan innehålla mer text än bara årtal, t.ex. *"1951 - November 1. Stockholm - Södermanland 1."*|
|note|Anmärkning (text)|

```
   ...
   "metadata": {
      "referenceCode": "SE/RA/1209/01/1/30/5578",
      "hierarchy": [
         {
            "caption": "Finansdepartementet/Budgetdepartementet",
            "uri": "http://data.riksarkivet.se/archive/dYINeBUQrH6d0002H087k3"
         },
         {
            "caption": "Finansdepartementet. Huvudarkivet",
            "uri": "http://data.riksarkivet.se/archive/doINeBUQrH6d0002H087k3"
         },
         {
            "caption": "Huvudarkiv",
            "uri": "http://data.riksarkivet.se/archive/2SRdhLyUkI1PY4mZNXY1D0"
         },
         {
            "caption": "EIa Konseljakter",
            "uri": "http://data.riksarkivet.se/archive/1ziJGUpj9YBLoOBQauZhP7"
         }
      ],
      "provenance": [
         {
            "caption": "Finansdepartementet",
            "uri": "http://data.riksarkivet.se/agent/VlaTA8hDrH646m3GjpvwY3"
            "date": "1840 - "
         }
      ],
      "archivalInstitution": [
         {
            "caption": "Riksarkivet i Stockholm/Täby",
            "uri": "http://data.riksarkivet.se/agent/nyzaW7QeDCHdbK0a2Umzd9"
         }
      ],
      "date": "1951 - November 1. Stockholm - Södermanland 1."
   },
   ...
```

#### Auktoriteter

|Element|Beskrivning|
|-------|-----------|
|referenceCode|Referenskod, människoläsbar identitet (text)|
|date|Datering (text), OBS! dateringen är inte normaliserad utan kan innehålla mer text än bara årtal|

#### Topografier

|Element|Beskrivning|
|-------|-----------|
|referenceCode|Referenskod, människoläsbar identitet (text)|
|partOf|Närmast överordnade topografier, array med JSON-objekt, samma struktur som hierarchy för arkivenheter|
|date|Datering (text), OBS! dateringen är inte normaliserad utan kan innehålla mer text än bara årtal|

## Länkar

Länkar för sökresultatet som helhet finns i ett JSON-objekt under elementet **_links**.

|Element|Beskrivning|
|-------|-----------|
|self|URL till den aktuella sökningen|
|next|URL till nästa sida i pagineringen (ny offset = offset + max)|
|previous|URL till föregående sida i pagineringen (ny offset = offset - max)|

```
   _links": {
      "self": "https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Topography&offset=100&max=100",
      "next": "https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Topography&offset=200&max=100",
      "previous": "https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Topography&offset=0&max=100"
   }
```
