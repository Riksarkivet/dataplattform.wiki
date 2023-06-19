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
|ObjectType|Objekttyp, informationsslag|RecordSet (arkivenhet, samling)<br>Record (arkivenhet, enskild)<br>Agent (auktoritet)<br>Topography (topografi)|https://data.riksarkivet.se/api/records?text=Vång&facet=ObjectType:Topography|
|Place|Plats, lokalisering|Namn på plats, kan vara hierarkiskt uppbyggt t.ex. *Sverige/Stockholms län/Stockholms kommun*|https://data.riksarkivet.se/api/records?text=stockholm&facet=Place:Sverige/Blekinge%20län/Karlshamns%20kommun/Asarums%20församling|

Övriga facetter är specifika (eller har specifik värdeuppsättning) per objekttyp.

#### Arkivenheter, RecordSet

|Facettnamn|Beskrivning|Värden|Exempel|
|----------|-----------|------|-------|
|Type|Arkivenhetstyp|Fonds (Arkiv)<br>Series (Serie)|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:RecordSet;Type:Series|

#### Arkivenheter, Record

|Facettnamn|Beskrivning|Värden|Exempel|
|----------|-----------|------|-------|
|Type|Arkivenhetstyp|Volume (Volym)<br>Dossier (Dossier-akt)<br>Photography (Fotografi)<br>MapDrawing (Karta/ritning)<br>MotionPicture (Rörlig bild)<br>SoundRecording (Ljudupptagning)<br>DigitalImage (ADB-upptagning (bildfil))<br>DigitalFile (ADB-upptagning (fil))<br>DigitalMedium (Databörare för ADB)<br>DigitalImageCopy (Bildfileskopia)<br>Microfilm (Mikrofilm)<br>MicrofilmCopy (Mikrofilmskopia)<br>SearchUtility (Sökhjälpmedel)<br>Component (Komponent)|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Record;Type:MapDrawing|

#### Arkivenheter, RecordSet och Record

|Facettnamn|Beskrivning|Värden|Exempel|
|----------|-----------|------|-------|
|ArchivalInstitution|Arkivinstitution (förvarande arkiv)|Namn på arkivinstitution, t.ex. *Riksarkivet i Stockholm/Täby*, *Arkivenheten, Region Värmland*|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Record;ArchivalInstitution:Riksarkivet%20i%20Täby,%20Krigsarkivet|
|Provenance|Auktoritetstyp för arkivbildare (upphov)|GovernmentAuthority (Statlig myndighet)<br>MunicipalAuthority (Kommunal myndighet)<br>Company (Företag)<br>Association (Förening)<br>Village (By)<br>Homestead (Gård)<br>Person (Familj/släkt)<br>Other (Övriga)<br>Unspecified (Ej fastställd)|

#### Auktoriteter

|Facettnamn|Beskrivning|Värden|Exempel|
|----------|-----------|------|-------|
|Type|Auktoritetstyp|FormerGovernmentAuthority (Myndighet (upphörd))<br>GovernmentAuthority (Myndighet)<br>ArchivalInstitution (Arkivinstitution)<br>FormerGovernmentAuthorityUnitArkivinstitution (Enhet inom myndighet (upphörd))<br>GovernmentAuthorityUnit (Enhet inom myndighet)<br>Depot (Depå)<br>FormerOrganization (Organisation (upphörd))<br>Organization (Organisation)<br>FormerOrganizationUnit (Organisatorisk enhet (upphörd))<br>OrganizationUnit (Organisatorisk enhet)<br>Person (Person)<br>UnidentifiedPerson (Person (oident.))<br>Family (Familj)<br>SystemAuthority (Systemauktoritet)<br>Congress (Kongress)FormerPublicContractor (Organ med offentligt uppdrag (upphört))<br>PublicContractor (Organ med offentligt uppdrag)|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Agent;Type:Family|

#### Topografier

|Facettnamn|Beskrivning|Värden|Exempel|
|----------|-----------|------|-------|
|Type|Topografityp|Country (Land)<br>County (Län)<br>Bailiwick (Fögderi / stad)<br>Parish (Socken / församling)<br>Municipality (Kommun)<br>Diocese (Stift)<br>Decanate (Kontrakt)<br>Pastorship (Pastorat)<br>CourtOfAppeal (Hovrätt)<br>Jurisdiction (Domsaga / rådhusrätt)<br>Hundred (Härad / stad / skeppslag)<br>DistrictCourt (Tingsrätt)<br>MilitaryDivision (Militär indelning)<br>Province (Landskap)<br>AncientProvince (Folkland)<br>SettlementUnit (Bebyggelseenhet)<br>ParishPart (Sockendel / skate)|https://data.riksarkivet.se/api/records?text=stockholm&facet=ObjectType:Topography;Type:Parish|

# Sökresultat

