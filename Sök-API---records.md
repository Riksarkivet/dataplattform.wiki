[[English version|Search-API records-english-version]]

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
|transcribed_text|Fritextsökning i arkivhandlingars AI-transkriberade text. OBS måste kombineras med parameter: only_digitised_materials=true|https://data.riksarkivet.se/api/records?transcribed_text="kaffe"&only_digitised_materials=true&limit=100|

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
|limit|Max antal träffar i svarslistan, standardvärde 100|https://data.riksarkivet.se/api/records?text=Nobel&limit=20|


## Filtrering

|Parameter|Användning|Exempel|
|---------|----------|-------|
|year_min|Tidigaste årtal. (Söker i både arkivpostens datering samt relaterad arkivbildares (provenance) datering.)|https://data.riksarkivet.se/api/records?text=Nobel&year_min=1900|
|year_max|Senaste årtal. (Söker i både arkivpostens datering samt relaterad arkivbildares (provenance) datering.)|https://data.riksarkivet.se/api/records?text=Nobel&year_max=1920|
|only_digitised_materials|Endast digitaliserat material|https://data.riksarkivet.se/api/records?text=Nobel&only_digitised_materials=true|
|facet|Facettering av sökresultat, ange ett eller flera filter med *facettnamn:värde[;facettnamn:värde]...*|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Record;Type:Volume|

### Tillgängliga facetter för filtrering

#### Generella

|Facettnamn|Beskrivning|Värden|Exempel|
|----------|-----------|------|-------|
|ObjectType|Objekttyp, informationsslag|<ul><li>RecordSet (arkivenhet, samling)</li><li>Record (arkivenhet, enskild)</li><li>Agent (auktoritet)</li><li>Topography (topografi)</li><li>Register (register, specialdatabas)</ul>|https://data.riksarkivet.se/api/records?text=Vång&facet=ObjectType:Topography|
|Place|Plats, lokalisering|Namn på plats, kan vara hierarkiskt uppbyggt t.ex. *Sverige/Stockholms län/Stockholms kommun*|https://data.riksarkivet.se/api/records?text=stockholm&facet=Place:Sverige/Blekinge%20län/Karlshamns%20kommun/Asarums%20församling|

Övriga facetter är specifika (eller har specifik värdeuppsättning) per objekttyp.

#### Arkivenheter, RecordSet

|Facettnamn|Beskrivning|Värden|Exempel|
|----------|-----------|------|-------|
|Type|Arkivenhetstyp|<ul><li>Fonds (Arkiv)</li><li>Series (Serie)</li></ul>|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:RecordSet;Type:Series|

#### Arkivenheter, Record

|Facettnamn|Beskrivning|Värden|Exempel|
|----------|-----------|------|-------|
|Type|Arkivenhetstyp|<ul><li>Volume (Volym)</li><li>Dossier (Dossier-akt)</li><li>Photography (Fotografi)</li><li>MapDrawing (Karta/ritning)</li><li>MotionPicture (Rörlig bild)</li><li>SoundRecording (Ljudupptagning)</li><li>DigitalImage (ADB-upptagning (bildfil))</li><li>DigitalFile (ADB-upptagning (fil))</li><li>DigitalMedium (Databärare för ADB)</li><li>DigitalImageCopy (Bildfileskopia)</li><li>Microfilm (Mikrofilm)</li><li>MicrofilmCopy (Mikrofilmskopia)</li><li>SearchUtility (Sökhjälpmedel)</li><li>Component (Komponent)</li></ul>|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Record;Type:MapDrawing|

#### Arkivenheter, RecordSet och Record

|Facettnamn|Beskrivning|Värden|Exempel|
|----------|-----------|------|-------|
|ArchivalInstitution|Arkivinstitution (förvarande arkiv)|Namn på arkivinstitution, t.ex. *Riksarkivet i Stockholm/Täby*, *Arkivenheten, Region Värmland*|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Record;ArchivalInstitution:Riksarkivet%20i%20Täby,%20Krigsarkivet|
|Provenance|Auktoritetskategori för arkivbildare (upphov)|<ul><li>GovernmentAuthority (Statlig myndighet)</li><li>MunicipalAuthority (Kommunal myndighet)</li><li>Company (Företag)</li><li>Association (Förening)</li><li>Village (By)</li><li>Homestead (Gård)</li><li>Person (Familj/släkt)</li><li>Other (Övriga)</li><li>Unspecified (Ej fastställd)</li></ul>|

#### Auktoriteter

|Facettnamn|Beskrivning|Värden|Exempel|
|----------|-----------|------|-------|
|Type|Auktoritetstyp|<ul><li>FormerGovernmentAuthority (Myndighet (upphörd))</li><li>GovernmentAuthority (Myndighet)</li><li>ArchivalInstitution (Arkivinstitution)</li><li>FormerGovernmentAuthorityUnitArkivinstitution (Enhet inom myndighet (upphörd))</li><li>GovernmentAuthorityUnit (Enhet inom myndighet)</li><li>Depot (Depå)</li><li>FormerOrganization (Organisation (upphörd))</li><li>Organization (Organisation)</li><li>FormerOrganizationUnit (Organisatorisk enhet (upphörd))</li><li>OrganizationUnit (Organisatorisk enhet)<br>Person (Person)</li><li>UnidentifiedPerson (Person (oident.))</li><li>Family (Familj)</li><li>SystemAuthority (Systemauktoritet)</li><li>Congress (Kongress)</li><li>FormerPublicContractor (Organ med offentligt uppdrag (upphört))</li><li>PublicContractor (Organ med offentligt uppdrag)</li></ul>|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Agent;Type:Family|

#### Topografier

|Facettnamn|Beskrivning|Värden|Exempel|
|----------|-----------|------|-------|
|Type|Topografityp|<ul><li>Country (Land)</li><li>County (Län)</li><li>Bailiwick (Fögderi / stad)</li><li>Parish (Socken / församling)</li><li>Municipality (Kommun)</li><li>Diocese (Stift)</li><li>Decanate (Kontrakt)</li><li>Pastorship (Pastorat)</li><li>CourtOfAppeal (Hovrätt)</li><li>Jurisdiction (Domsaga / rådhusrätt)</li><li>Hundred (Härad / stad / skeppslag)</li><li>DistrictCourt (Tingsrätt)</li><li>MilitaryDivision (Militär indelning)</li><li>Province (Landskap)</li><li>AncientProvince (Folkland)</li><li>SettlementUnit (Bebyggelseenhet)<br>ParishPart (Sockendel / skate)</li></ul>|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Topography;Type:Parish|

#### Register

_Register blir tillgängliga i Sök API: 2026-05-21._

|Facettnamn|Beskrivning|Värden|Exempel|
|----------|-----------|------|-------|
|Type|Registertyp|<ul><li>BirthRecord ([Födelseregister för Blekinge, Hallands, Jämtlands, Kristianstads, Malmöhus och Västernorrlands län](https://sok.riksarkivet.se/fodelseregister))</li><li>MarriageRecord ([Vigselregister för Blekinge, Gotlands, Jämtlands, Kristianstads, Malmöhus och Västernorrlands län](https://sok.riksarkivet.se/vigselregister))</li><li>IndexOfTitleDeedsRecord ([Lagfartsregister, Gotland](https://sok.riksarkivet.se/lagfartsregister))</li></ul>|https://data.riksarkivet.se/api/records?text=Alskog&facet=ObjectType:Register;Type:IndexOfTitleDeedsRecord|

# Sökresultat

Sökresultatet är ett JSON-objekt med fyra beståndsdelar.

## Header

Header-sektionen består av fyra element direkt i toppen av resultatobjektet:

|Element|Beskrivning|
|-------|-----------|
|totalHits|Totalt antal träffar i sökningen|
|hits|Antal träffar på den här pagineringssidan av sökningen|
|offset|Position i pagineringen av sökningen, som antal resultatposter, inte sidnummer, så innebär t.ex. **hits=100**, **offset=200** att sökresultatet listar post 201-300 i det totala resultatet|

```
{
   "totalHits": 1912668,
   "hits": 100,
   "offset": 0,
   ...
```

## Facetter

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
|objectType|Objekttyp<br><br><ul><li>RecordSet - arkivenhet, samling</li><li>Record - arkivenhet, enskild</li><li>Agent - auktoritet</li><li>Topography - plats</li><li>Register - registerpost, post från specialdatabas</ul>|
|type|Detaljerad typ, inom respektive objekttyp (text)|
|caption|Namn/titel (text)|
|metadata|JSON-objekt med metadata om posten, exakt uppsättning element skiljer mellan objekttyperna|
|_links|JSON-objekt med länkar till olika representationer av posten<br><br><ul><li>self - postens länkade data-URI</li><li>html - webbsida för posten</li><li>rdf/xml - RDF, serialiserad som RDF/XML</li><li>json-ld - RDF, serialiserad som JSON-LD</li><li>ead/ra - EAD-XML, Riksarkivets EAD 2002-schema (endast arkivenheter)</li><li>ead/ape - EAD-XML, Archives Portal Europes schema (endast arkivenheter)</li><li>image - URI till IIIF-manifest (om det finns tillgängligt)</li></ul>|

#### Exponering av URI till IIIF manifest i resultatpost

Resultatposten exponerar URI till IIIF manifest när följande förutsättningar är uppfyllda:

* Arkivmaterialet som resulatposten representerar är digitiserat, dvs har ett bildmaterial kopplat till sig.
* Arkivmaterialet är fritt från restriktioner gällande personuppgifter och sekretess.
* Arkiv- och bildmaterialet är rättighetsmärkt med en öppen licens, t ex Public Domain Mark (PDM), CC-BY eller CC0.
* Arkivmaterialets datering är äldre än 70 år.

[Mer information om åtkomst till digitiserat arkivmaterial via IIIF](https://github.com/Riksarkivet/dataplattform/wiki/IIIF#r%C3%A4ttigheter).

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

#### Register

##### BirthRecord

|Element|Beskrivning|
|-------|-----------|
|date|Födelse- eller dopdatum|
|childsName|Barnets namn|
|fathersName|Faderns namn|
|mothersName|Moderns namn|
|parish|Födelseförsamling|
|caption|Barnets namn|
|id|Beständig identifierare för posten|


##### MarriageRecord

|Element|Beskrivning|
|-------|-----------|
|groomsName|Brudgummens namn|
|bridesName|Brudens namn|
|parish|Församling där vigseln ägde rum|
|date|Datum då vigseln ägde rum|
|id|Beständig identifierare för posten|
|caption|Brudgummens efternamn, förnamn - brudens efternamn, förnamn|

##### IndexOfTitleDeedsRecord

|Element|Beskrivning|
|-------|-----------|
|parish|Socken|
|propertyName|Fastighetsnamn|
|taxUnit|Mantal|
|year|Årtal|
|districtCourtSessions|Ting|
|paragraph|Paragraf|
|id|Beständig identifierare för posten|
|caption|Socken - Fastighetsnamn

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
