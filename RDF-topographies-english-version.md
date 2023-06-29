[[Svensk version|RDF-topografier]]

Topographies currently only have simple mappning. Records in Context mapping will be implemented in the future.

# Namespace

|Prefix|Namespace URI|
|------|-------------|
|rdf|http://www.w3.org/1999/02/22-rdf-syntax-ns#|
|dc|http://purl.org/dc/elements/1.1/|
|dcterms|http://purl.org/dc/terms/|
|schema|https://schema.org/|

# Settlement units

RDF resources for settlement units (older settlements, villages, farmsteads), which were registered in the [TORA](https://riksarkivet.se/tora) project, are stored and served externally in [EntryScape](https://tora.entryscape.net/tora/) but can be accessed with the same URI pattern as the other topographies http://data.riksarkivet.se/tora/{id}.

|RDF property|Value|
|------------|-----|
|rdf:type|https://data.riksarkivet.se/tora/schema/HistoricalSettlementUnit|
|dc:subject|text|
|dcterms:identifier|Id (text)|
|dcterms:creator|https://data.riksarkivet.se/tora/torapartner/{id} (source)|
|dcterms:conformsTo|https://data.riksarkivet.se/tora/namingprinciple/{id} (name form)|
|dcterms:coverage|https://data.riksarkivet.se/tora/coordinateaccuracy/{id} (coordinat precision)|
|skos:prefLabel|Name (text)|
|skos:altLabel|Alternative names (text)|
|https://data.riksarkivet.se/tora/schema/NamingComment|Naming comment (text)|
|http://www.w3.org/2003/01/geo/wgs84_pos#lat|Latitude (text)|
|http://www.w3.org/2003/01/geo/wgs84_pos#long|Longitude (text)|
|https://data.riksarkivet.se/tora/schema/sweref99_e|SWEREF-99 easting (text)|
|https://data.riksarkivet.se/tora/schema/sweref99_n|SWEREF-99 northing (text)|
|dcterms:isPartOf|https://data.riksarkivet.se/tora/earlymodernparish/{id}<br>https://data.riksarkivet.se/tora/modernparish/{id}|Parish and early modern parish which the settlement is localized in|
|https://data.riksarkivet.se/tora/schema/earlyModernDistrict|https://data.riksarkivet.se/tora/earlymoderndistrict/{id} (hundred)|
|https://data.riksarkivet.se/tora/schema/earlyModernParish|https://data.riksarkivet.se/tora/earlymodernparish/{id} (early modern parish)|
|https://data.riksarkivet.se/tora/schema/earlyModernProvince|https://data.riksarkivet.se/tora/earlymodernprovince/{id} (province)|
|https://data.riksarkivet.se/tora/schema/modernCounty|https://data.riksarkivet.se/tora/moderncounty/{id} (county)|
|https://data.riksarkivet.se/tora/schema/modernMunicipality|https://data.riksarkivet.se/tora/modernmunicipality/{id} (municipality)|
|https://data.riksarkivet.se/tora/schema/modernParish|https://data.riksarkivet.se/tora/modernparish/178003000|

**Note:** topography URIs with the pattern **https://data.riksarkivet.se/tora/{type}/{id}**, e.g. **https://data.riksarkivet.se/tora/earlymoderndistrict/466002300** are currently not dereferencable. These resources have URIs like **http://data.riksarkivet.se/tora/{id}**.

# Other topographies

|RDF property|Value|
|------------|-----|
|rdf:type|schema:Country *or* schema:AdministrativeArea|
|schema:additionalType|http://data.riksarkivet.se/concept/topographyType/{id} (topography type, county, municipality, parish etc.)|
|schema:name|Name (text)|
|schema:startDate|Start year (text)|
|schema:endDate|End year (text)|
|http://data.riksarkivet.se/tora/schema/earlyModernCounty|http://data.riksarkivet.se/tora/{id} (county)|
|http://data.riksarkivet.se/tora/schema/modernMunicipality|http://data.riksarkivet.se/tora/{id} (municipality)|
|http://data.riksarkivet.se/tora/schema/earlyModernProvince|http://data.riksarkivet.se/tora/{id} (province)|
|http://data.riksarkivet.se/tora/schema/hundred|http://data.riksarkivet.se/tora/{id} (hundred)|
|http://data.riksarkivet.se/tora/schema/bailiwick|http://data.riksarkivet.se/tora/{id} (bailiwick)|
|http://data.riksarkivet.se/tora/schema/militaryDivision|http://data.riksarkivet.se/tora/{id} (military division)|
|http://data.riksarkivet.se/tora/schema/diocese|http://data.riksarkivet.se/tora/{id} (diocese)|

**Note:** the references to superior administrative units are multi-valued, for example, a parish can have been part of fdifferent municipalities at different times. These time periods are currently not reflected in the RDF representation.