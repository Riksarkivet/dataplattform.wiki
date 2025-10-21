[[English version|RDF-representation-english-version]]

Riksarkivet använder [RDF](https://www.w3.org/RDF/) som representation för enskilda poster, med serialisering i [RDF/XML](https://www.w3.org/TR/rdf-syntax-grammar/) och [JSON-LD](https://www.w3.org/TR/json-ld11/). Mappningen av data till RDF är ett pågående arbete som idag inte är komplett. 

Sedan tidigare finns länkade data för topografier, specifikt äldre bebyggelseenheter (byar, gårdar), framtagna i [projektet TORA](https://riksarkivet.se/tora). TORA-resurserna finns lagrade externt i [EntryScape](https://tora.entryscape.net/tora/), som också har en webbtillämpning för sökning och presentation. RDF-representationen i EntryScape skiljer sig marginellt från övriga, t.ex. använder URIerna **https** i stället för **http**.

Endast resurser som förvaltas av Riksarkivet finns tillgängliga som länkade data-representationer. Resurser som levereras till Nationell arkivdatabas från externa arkivförvarande institutioner är inte tillgängliga.

# URIer

RDF-resurserna har en http-URI på domänen **data.riksarkivet.se** som persistent identifierare. 

|Informationsslag|URI-mönster|Exempel|
|----------------|-----------|-------|
|Arkivenhet|http://data.riksarkivet.se/archive/{pid}|http://data.riksarkivet.se/archive/4mZWR0rz2Y3SmsduZ8aHI4|
|Auktoritet|http://data.riksarkivet.se/agent/{pid}|http://data.riksarkivet.se/agent/onOUA8hDrH646m3GjpvwY3|
|Topografi|http://data.riksarkivet.se/tora/{pid}|http://data.riksarkivet.se/tora/178003000|
|Termer|http://data.riksarkivet.se/concept/{egenskapstyp}/{egenskapsvärde}|http://data.riksarkivet.se/concept/Extent/Width|
|Termer, topografi|https://data.riksarkivet.se/tora/{egenskapstyp}/{egenskapsvärde}|https://data.riksarkivet.se/tora/namingprinciple/modern|
|Schema, klasser topografi|http://data.riksarkivet.se/tora/schema/{klass}|https://data.riksarkivet.se/tora/schema/HistoricalSettlementUnit|
|Schema, egenskapstyper topografi|http://data.riksarkivet.se/tora/schema/{egenskapstyp}|http://data.riksarkivet.se/tora/schema/modernParish|

# Content negotiation

Hanteringen av URIer och HTTP-anrop utgår från [rekommendationen Cool URIs](https://www.w3.org/TR/cooluris/). URIerna http://data.riksarkivet.se/... ger en redirect beroende på Accept-header i GET-anropet:

|Accept|Redirect till|Resultat|Exempel|
|------|-------------|--------|-------|
|**text/html** (default, används också när Accept-header saknas)|https://sok.riksarkivet.se/{objekttyp}/{pid}|Webbsida, presentation i söktjänsten|GET http://data.riksarkivet.se/archive/497YFecRrH6d0G02H087k3 -> https://sok.riksarkivet.se/arkiv/497YFecRrH6d0G02H087k3|
|application/rdf+xml|https://data.riksarkivet.se/{objekttyp}/{pid}.rdfxml|RDF-representation, serialiserad som RDF/XML|GET http://data.riksarkivet.se/archive/497YFecRrH6d0G02H087k3 Accept: application/rdf+xml -> https://data.riksarkivet.se/archive/497YFecRrH6d0G02H087k3.rdfxml|
|application/ld+json|https://data.riksarkivet.se/{objekttyp}/{pid}.jsonld|RDF-representation, serialiserad som JSON-LD|GET http://data.riksarkivet.se/archive/497YFecRrH6d0G02H087k3 Accept: application/ld+json -> https://data.riksarkivet.se/archive/497YFecRrH6d0G02H087k3.jsonld|

# Schema

Riksarkivet har inte tagit fram en egen ontologi. Data mappas till klasser och egenskaper från olika befintliga scheman när det finns god överensstämmelse. Dataelement som saknar direkt motsvarighet i etablerade scheman mappas till klasser och egenskaper i namespace http://data.riksarkivet.se/schema/ och http://data.riksarkivet.se/tora/.

# Mappning

[[RDF-mappning för arkivenheter|RDF arkivenheter]]

[[RDF-mappning för auktoriteter|RDF auktoriteter]]

[[RDF-mappning för topografier|RDF topografier]]
