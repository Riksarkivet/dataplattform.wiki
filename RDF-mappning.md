Riksarkivet använder [RDF](https://www.w3.org/RDF/) som representation för enskilda poster, med serialisering i [RDF/XML](https://www.w3.org/TR/rdf-syntax-grammar/) och [JSON-LD](https://www.w3.org/TR/json-ld11/). Mappningen av data till RDF är ett pågående arbete som idag inte är komplett.

# URIer

RDF-resurserna har en http-URI på domänen **data.riksarkivet.se** som persistent identifierare. 

|Informationsslag|URI-mönster|Exempel|
|----------------|-----------|-------|
|Arkivenhet|http://data.riksarkivet.se/archive/{pid}|http://data.riksarkivet.se/archive/4mZWR0rz2Y3SmsduZ8aHI4|
|Auktoritet|http://data.riksarkivet.se/agent/{pid}|http://data.riksarkivet.se/agent/onOUA8hDrH646m3GjpvwY3|
|Topografi|http://data.riksarkivet.se/tora/{pid}|http://data.riksarkivet.se/tora/178003000|
|Termer|http://data.riksarkivet.se/concept/{egenskapstyp}/{egenskapsvärde}|http://data.riksarkivet.se/concept/Extent/Width|
|Termer, topografi|https://data.riksarkivet.se/tora/namingprinciple/modern|https://data.riksarkivet.se/tora/{egenskapstyp}/{egenskapsvärde}|
|Schema, klasser topografi|http://data.riksarkivet.se/tora/schema/{klass}|https://data.riksarkivet.se/tora/schema/HistoricalSettlementUnit|
|Schema, egenskapstyper topografi|http://data.riksarkivet.se/tora/schema/{egenskapstyp}|http://data.riksarkivet.se/tora/schema/modernParish|

# Content negotiation

# Schema

Riksarkivet har inte tagit fram en egen ontologi. Data mappas till klasser och egenskaper från olika befintliga scheman när det finns god överensstämmelse. Dataelement som saknar direkt motsvarighet i etablerade scheman mappas till klasser och egenskaper i namespace http://data.riksarkivet.se/schema/.