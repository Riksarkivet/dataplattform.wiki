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
|dc:subject|"lm" (text)|
|dcterms:identifier|Id (text)|
|dcterms:creator|https://data.riksarkivet.se/tora/torapartner/dms

|RDF-egenskap|Värde|
|------------|-----|
|rdf:type|schema:Country *eller* schema:AdministrativeArea *eller* https://data.riksarkivet.se/tora/schema/HistoricalSettlementUnit|
|schema:identifier|Referenskod (text)|
|schema:name|Namn (text)|
|schema:startDate|Startår/födelseår (text)|
|schema:endDate|Slutår/dödsår (text)|
