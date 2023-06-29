[[English version|RDF-topographies-english-version]]

Topografier har idag enbart enkel mappning. Mappning till Records in Context tillkommer i framtiden.

# Namespace

|Kortnamn|Namespace-URI|
|--------|-------------|
|rdf|http://www.w3.org/1999/02/22-rdf-syntax-ns#|
|dc|http://purl.org/dc/elements/1.1/|
|dcterms|http://purl.org/dc/terms/|
|schema|https://schema.org/|

# Bebyggelseenheter

RDF-resurser för bebyggelsenheter (äldre bebyggelse, byar, gårdar), som registrerats inom projektet [TORA](https://riksarkivet.se/tora), är lagrade och finns åtkomliga extern i [EntryScape](https://tora.entryscape.net/tora/) men kan nås med samma URI-mönster som övriga topografier http://data.riksarkivet.se/tora/{id}.

|RDF-egenskap|Värde|
|------------|-----|
|rdf:type|https://data.riksarkivet.se/tora/schema/HistoricalSettlementUnit|
|dc:subject|text|
|dcterms:identifier|Id (text)|
|dcterms:creator|https://data.riksarkivet.se/tora/torapartner/{id} (källa)|
|dcterms:conformsTo|https://data.riksarkivet.se/tora/namingprinciple/{id} (namnform)|
|dcterms:coverage|https://data.riksarkivet.se/tora/coordinateaccuracy/{id} (koordinatprecision)|
|skos:prefLabel|Namn (text)|
|skos:altLabel|Alternativa namn (text)|
|https://data.riksarkivet.se/tora/schema/NamingComment|Namnkommentar (text)|
|http://www.w3.org/2003/01/geo/wgs84_pos#lat|Latitud (text)|
|http://www.w3.org/2003/01/geo/wgs84_pos#long|Longitud (text)|
|https://data.riksarkivet.se/tora/schema/sweref99_e|SWEREF-99 easting (text)|
|https://data.riksarkivet.se/tora/schema/sweref99_n|SWEREF-99 northing (text)|
|dcterms:isPartOf|https://data.riksarkivet.se/tora/earlymodernparish/{id}<br>https://data.riksarkivet.se/tora/modernparish/{id}|Socken/församling och socken ca 1950 som bebyggelseenheten är lokaliserad i|
|https://data.riksarkivet.se/tora/schema/earlyModernDistrict|https://data.riksarkivet.se/tora/earlymoderndistrict/{id} (härad)|
|https://data.riksarkivet.se/tora/schema/earlyModernParish|https://data.riksarkivet.se/tora/earlymodernparish/{id} (socken ca 1950)|
|https://data.riksarkivet.se/tora/schema/earlyModernProvince|https://data.riksarkivet.se/tora/earlymodernprovince/{id} (landskap)|
|https://data.riksarkivet.se/tora/schema/modernCounty|https://data.riksarkivet.se/tora/moderncounty/{id} (län)|
|https://data.riksarkivet.se/tora/schema/modernMunicipality|https://data.riksarkivet.se/tora/modernmunicipality/{id} (kommun)|
|https://data.riksarkivet.se/tora/schema/modernParish|https://data.riksarkivet.se/tora/modernparish/178003000|

**Att notera:** topografi-URIer med mönstret **https://data.riksarkivet.se/tora/{typ}/{id}**, t.ex. **https://data.riksarkivet.se/tora/earlymoderndistrict/466002300** går för närvarande inte att dereferera. De resurser som avses har URIer enligt **http://data.riksarkivet.se/tora/{id}**.

# Övriga topografier

|RDF-egenskap|Värde|
|------------|-----|
|rdf:type|schema:Country *eller* schema:AdministrativeArea|
|schema:additionalType|http://data.riksarkivet.se/concept/topographyType/{id} (topografityp, län, kommun, socken/församling etc.)|
|schema:name|Namn (text)|
|schema:startDate|Startår (text)|
|schema:endDate|Slutår (text)|
|http://data.riksarkivet.se/tora/schema/earlyModernCounty|http://data.riksarkivet.se/tora/{id} (län)|
|http://data.riksarkivet.se/tora/schema/modernMunicipality|http://data.riksarkivet.se/tora/{id} (kommun)|
|http://data.riksarkivet.se/tora/schema/earlyModernProvince|http://data.riksarkivet.se/tora/{id} (landskap)|
|http://data.riksarkivet.se/tora/schema/hundred|http://data.riksarkivet.se/tora/{id} (härad)|
|http://data.riksarkivet.se/tora/schema/bailiwick|http://data.riksarkivet.se/tora/{id} (fögderi/stad)|
|http://data.riksarkivet.se/tora/schema/militaryDivision|http://data.riksarkivet.se/tora/{id} (militär indelning)|
|http://data.riksarkivet.se/tora/schema/diocese|http://data.riksarkivet.se/tora/{id} (stift)|

**Att notera:** kopplingarna till överliggande administrativa enheter kan ha flera värden, t.ex. kan en församling ha ingått i olika kommun vid olika tidsperioder. Dessa tidsperioder finns inte i RDF-representationen idag.