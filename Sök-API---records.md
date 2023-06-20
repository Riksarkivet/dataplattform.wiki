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

|Parameter|Användning|Exempel|
|---------|----------|-------|
|year_min|Tidigaste årtal|https://data.riksarkivet.se/api/records?text=Nobel&year_min=1900|
|year_max|Senaste årtal|https://data.riksarkivet.se/api/records?text=Nobel&year_max=1920|
|facet|Facettering av sökresultat, ange ett eller flera filter med *facettnamn:värde[;facettnamn:värde]...*|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Record;Type:Volume|

### Tillgängliga facetter för filtrering

#### Generella

|Facettnamn|Beskrivning|Värden|Exempel|
|----------|-----------|------|-------|
|ObjectType|Objekttyp, informationsslag|<ul><li>RecordSet (arkivenhet, samling)</li><li>Record (arkivenhet, enskild)</li><li>Agent (auktoritet)</li><li>Topography (topografi)</li></ul>|https://data.riksarkivet.se/api/records?text=Vång&facet=ObjectType:Topography|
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

# Sökresultat

