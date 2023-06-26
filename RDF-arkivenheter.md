Resurser för arkivenheter har två RDF-representationer, en enkel, huvudsakligen baserad på [schema.org](https://schema.org/) och en mer komplex enligt arkivdatastandarden [Records in Context](https://www.ica.org/standards/RiC/RiC-O_v0-2.html). Det är värt att notera att Records in Context i nuläget inte är fastställd utan föreligger i version 0.2.

# Namespace

|Kortnamn|Namespace-URI|
|--------|-------------|
|rdf|http://www.w3.org/1999/02/22-rdf-syntax-ns#|
|schema|https://schema.org/|
|skos|http://www.w3.org/2004/02/skos/core#|
|dct|http://purl.org/dc/terms/|
|rico|http://purl.org/dc/terms/|

# Typdeklaration

|RDF-egenskap|Värde|
|------------|-----|
|rdf:type|schema:ArchiveComponent<br>*och*<br>rico:RecordSet (arkiv och serie) *eller* rico:Record (övriga arkivenhetstyper)|
