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
|transcribed_text|Free text search in the AI-transcribed text of the documents. Must be combined with parameter: only_digitised_materials=true|https://data.riksarkivet.se/api/records?transcribed_text="kaffe"&only_digitised_materials=true&limit=100|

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
|limit|Max number of hits in the result list, default value 100|https://data.riksarkivet.se/api/records?text=Nobel&limit=20|

## Filtering

|Parameter|Use|Example|
|---------|----|-------|
|year_min|Earliest year. (Searches both in the archival record's date and the related archive creator's date (provenance).|https://data.riksarkivet.se/api/records?text=Nobel&year_min=1900|
|year_max|Latest year. (Searches both in the archival record's date and the related archive creator's date (provenance).|https://data.riksarkivet.se/api/records?text=Nobel&year_max=1920|
|only_digitised_materials|Show only digitised material|https://data.riksarkivet.se/api/records?text=Nobel&only_digitised_materials=true|
|facet|Faceting of the search result, specify one of more filters using *facet name:value[;facet name:value]...*|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Record;Type:Volume|

### Available facets for filtering

#### General

|Facet name|Description|Values|Example|
|----------|-----------|------|-------|
|ObjectType|Object type, information category|<ul><li>RecordSet (archive record, collection)</li><li>Record (archive record, single)</li><li>Agent (authority)</li><li>Topography</li><li>Register (register, special databases)</li></ul>|https://data.riksarkivet.se/api/records?text=Vång&facet=ObjectType:Topography|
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

#### Register
Registers contains records made of transcribed archival materials, corresponding to the [special databases in the Swedish National Arhives' search service](https://sok.riksarkivet.se/en/specialsok/).
_Register becomes available in the Search API: 2026-05-21.
The number of different registers available in the Search API will increase continuously._

|Facet name|Description|Values|Example|
|----------|-----------|------|-------|
|Type|Type of register/special database|<ul><li>BirthRecord ([Birth records for Blekinge, Halland's, Jämtland's, Kristianstad's, Malmöhus' and Västernorrland's counties](https://sok.riksarkivet.se/fodelseregister))</li><li>MarriageRecord ([Marriage records for Blekinge, Gotland's, Jämtland's, Kristianstad's, Malmöhus' och Västernorrland's counties](https://sok.riksarkivet.se/vigselregister))</li><li>IndexOfTitleDeedsRecord ([Index of Title Deeds records, Gotland](https://sok.riksarkivet.se/lagfartsregister))</li></ul>|https://data.riksarkivet.se/api/records?text=Alskog&facet=ObjectType:Register;Type:IndexOfTitleDeedsRecord|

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

The filtering facets are found in an array under the **facets** element.

```
   ...
   "facets": [
      ...
   ],
   ...
```
Each facet is an object with these elements:

|Element|Description|
|-------|-----------|
|name|Facet name:<ul><li>ObjectType</li><li>Type</li><li>ArchivalInstitution</li><li>Provenance</li><li>Place</li></ul>|
|values|Array of facet values|

### Facet value

Object with these elements:

|Element|Description|
|-------|-----------|
|value|Value (text)|
|hits|Number of hits with this value in the facet field (heltal)|
|url|Search API URL to repeat the current search, filtered on the facet value at hand.<br>E.g. https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType%3ARecord%3BType%3AVolume&offset=0&max=100&sort=relevance<br>NB! URL-encoding|
|subFacets (not always present)|List of sub-facets, i.e. filtering specific to the superior facet value, sub-facets have the same structure as facet values|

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

## Result list

The actual result list is an array under the element **items**. 

### Result item

JSON object with these elements:

|Element|Description|
|-------|-----------|
|id|Persistent id (text), differenr format for different object types<br><br><ul><li>Archive record - Base 62-encoded UUID, e.g. **63zworBzgX0hO3dzp9XkbC**</li><li>Authorities - Base 62-encoded UUID, e.g. **iptBxAgXqn6ULG2G9x3yT1**</li><li>Topographies - database id, numeric, up to 9 figures, e.g. **569**</li></ul>|
|objectType|Object type<br><br><ul><li>RecordSet - archive record, collection</li><li>Record - archive record, single</li><li>Agent - authority</li><li>Topography - place</li><li>Register - register/special database record</li></ul>|
|type|Detailed type, within each object type (text)|
|caption|Name/title (text)|
|metadata|JSON object with metadata for the item, exact elements depends on object type|
|_links|JSON object with links to representations of the item<br><br><ul><li>self - the item's linked data URI</li><li>html - web page for the item</li><li>rdf/xml - RDF, serialized as RDF/XML</li><li>json-ld - RDF, serialized as JSON-LD</li><li>ead/ra - EAD-XML, National Archives EAD 2002 schema (archive records only)</li><li>ead/ape - EAD-XML, Archives Portal Europes EAD 2002 schema (archive records only)</li><li>image - URI to IIIF manifest (if available)</li></ul>|

#### Exposure of URI to IIIF manifest in result item

The result item exposes URI to IIIF manifest when the following conditions are met:

* The archival material represented by the result item is digitised, e.g. has image material linked to it.
* The archival material is free from restrictions regarding personal data and confidentiality.
* The image and archival material are rights-labeled with an open license, e.g., Public Domain Mark (PDM), CC-BY or CC0.
* The archival material is dated older than 70 years.

[More information about access to image material via IIIF](https://github.com/Riksarkivet/dataplattform/wiki/IIIF-english-version#rights).

### Metadata

#### Archive records

|Element|Description|
|-------|-----------|
|referenceCode|Reference code, human readable archive identity (text)|
|hierarchy|The archive record's hierarchy, fonds/sub-fonds/series/sub-series/..., array of JSON objects<br><br><ul><li>uri - linked data URI of the archive record</li><li>caption - name/title</li><li>date - dating</li></ul>|
|provenance|Provenance, array of JSON objects, structure same as for hierarchy|
|archivalInstitution|Archival instiution, holding archive, array of JSON objects, struktur same as for hierarchy|
|date|Dating (text), NB! the dates are not normalized, there can be other text than just year numbers, e.g. *"1951 - November 1. Stockholm - Södermanland 1."*|
|note|Note (text)|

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

#### Authorities

|Element|Beskrivning|
|-------|-----------|
|referenceCode|Reference code, human readable identity (text)|
|date|Dating (text), NB! the dates are not normalized, there can be other text than just year numbers|

#### Topographies

|Element|Description|
|-------|-----------|
|referenceCode|Reference code, human readable identity (text)|
|partOf|Closest superior topographies, array of JSON objects, structure same as for archive records hierarchy|
|date|Dating (text), NB! the dates are not normalized, there can be other text than just year numbers|

#### Register

##### BirthRecord

|Element|Description|
|-------|-----------|
|date|Date of birth or baptism of the child|
|childsName|Name of the child|
|fathersName|Name of the father|
|mothersName|Name of the mother|
|parish|Birth parish of the child|

##### MarriageRecord

|Element|Description|
|-------|-----------|
|groomsName|Name of the groom|
|bridesName|Name of the bride|
|parish|Parish where the marrage took place|
|date|Date of the marriage|

##### IndexOfTitleDeedsRecord

|Element|Description|
|-------|-----------|
|parish|Parish (socken)|
|propertyName|Property name (fastighetsnamn)|
|taxUnit|Tax unit number (mantal)|
|year|Year|
|districtCourtSessions|District court sessions (ting)|
|paragraph|Paragraf|

## Links

Links for the entire search result are collected in a JSON object under the element **_links**.

|Element|Description|
|-------|-----------|
|self|URL to the current search|
|next|URL to the next result page (new offset = offset + max)|
|previous|URL to the previous result page (new offset = offset - max)|

```
   _links": {
      "self": "https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Topography&offset=100&max=100",
      "next": "https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Topography&offset=200&max=100",
      "previous": "https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Topography&offset=0&max=100"
   }
```
