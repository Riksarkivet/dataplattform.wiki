Resurser för arkivenheter har två RDF-representationer, en enkel, huvudsakligen baserad på [schema.org](https://schema.org/) och en mer komplex enligt arkivdatastandarden [Records in Context](https://www.ica.org/standards/RiC/RiC-O_v0-2.html). Det är värt att notera att Records in Context i nuläget inte är fastställd utan föreligger i version 0.2.

# Namespace

|Kortnamn|Namespace-URI|
|--------|-------------|
|rdf|http://www.w3.org/1999/02/22-rdf-syntax-ns#|
|schema|https://schema.org/|
|skos|http://www.w3.org/2004/02/skos/core#|
|dct|http://purl.org/dc/terms/|
|rico|http://purl.org/dc/terms/|
|ric-rst|https://www.ica.org/standards/RiC/vocabularies/recordSetTypes#|

# Typdeklaration och identifierare

|RDF-egenskap|Värde|
|------------|-----|
|rdf:type|schema:ArchiveComponent<br>*och*<br>rico:RecordSet (arkiv och serie) *eller* rico:Record (övriga arkivenhetstyper)|
|schema:additionalType|http://data.riksarkivet.se/concept/ArchiveUnitType/{arkivenhetstyp}|
|rico:hasRecordSetType|ric-rst:Fonds (Arkiv) *eller* ric-rst:Series (Serie)|
|rico:hasContentOfType|http://data.riksarkivet.se/concept/ArchiveUnitType/{arkivenhetstyp} (övriga arkivenhetstyper)|
|schema:identifier|Referenskod (litteral)|
|rico:hasOrHadIdentifier|URI till en separat underresurs http://data.riksarkivet.se/archive/{pid}#referenceCode :|
|&nbsp;&nbsp;&nbsp;rdf:type|&nbsp;&nbsp;&nbsp;rico:Identifier|
|&nbsp;&nbsp;&nbsp;rico:hasIdentifierType|&nbsp;&nbsp;&nbsp;http://data.riksarkivet.se/concept/IdentifierType/ReferenceCode|
|&nbsp;&nbsp;&nbsp;rico:textualValue|&nbsp;&nbsp;&nbsp;Referenskod (litteral)|
|rico:hasOrHadIdentifier|URI till en separat underresurs http://data.riksarkivet.se/archive/{pid}#extraId :|
|&nbsp;&nbsp;&nbsp;rdf:type|&nbsp;&nbsp;&nbsp;rico:Identifier|
|&nbsp;&nbsp;&nbsp;rico:hasIdentifierType|&nbsp;&nbsp;&nbsp;http://data.riksarkivet.se/concept/IdentifierType/ExtraId|
|&nbsp;&nbsp;&nbsp;rico:textualValue|&nbsp;&nbsp;&nbsp;Extraid (litteral)|

Det är värt att notera att arkivenhetstyperna **Volym** och **Dossier-akt** gäller samlingar av dokument och därför konceptuellt skulle kunna representeras som **rico:RecordSet**. De enskilda handlingarna i en volym eller dossier är dock normalt inte registrerade separat. När en volym eller dossier är digitiserad är bildbatchen med bilder på de enskilda handlingarna knuten till volymen eller dossieren. Instantieringar av arkivenheten (se nedan), både fysisk och digital, är mer logiskt kopplade till ett rico:Record än ett rico:RecordSet.

# Arkivhierarki

|RDF-egenskap|Värde|
|------------|-----|
|schema:isPartOf|URI till överliggande arkivenhet (serie, arkiv)|
|rico:thingIsTargetOfWholePartRelation|URI till en separat underresurs http://data.riksarkivet.se/archive/{pid}#isPartOf :|
|&nbsp;&nbsp;&nbsp;rdf:type|&nbsp;&nbsp;&nbsp;rico:WholePartRelation|
|&nbsp;&nbsp;&nbsp;rico:wholePartRelationHasSource|&nbsp;&nbsp;&nbsp;URI till överliggande arkivenhet|
|&nbsp;&nbsp;&nbsp;rico:wholePartRelationHasTarget|&nbsp;&nbsp;&nbsp;URI till aktuell arkivenhet|
|För varje underliggande arkivenhet:<br>schema:hasPart|URI till underliggande arkivenhet|
|rico:thingIsSourceOfWholePartRelation|URI till en separat underresurs http://data.riksarkivet.se/archive/{pid}#hasParts :|
|&nbsp;&nbsp;&nbsp;rdf:type|&nbsp;&nbsp;&nbsp;rico:WholePartRelation|
|&nbsp;&nbsp;&nbsp;rico:wholePartRelationHasSource|&nbsp;&nbsp;&nbsp;URI till aktuell arkivenhet|
|&nbsp;&nbsp;&nbsp;För varje undeliggande arkivenhet:<br>&nbsp;&nbsp;&nbsp;rico:wholePartRelationHasTarget|&nbsp;&nbsp;&nbsp;URI till underliggande arkivenhet|

# Auktoritetsrelationer

|RDF-egenskap|Värde|
|------------|-----|
|För varje arkivbildare:<br>schema:creator|URI till auktoritetspost för arkivbildare<br>*eller*<br>arkivbildares namn (litteral)|
|För varje arkivbildare:<br>rico:recordResourceOrInstantiationIsSourceOfProvenanceRelation|URI till en separat underresurs http://data.riksarkivet.se/archive/{pid}#provenance_01...|
|&nbsp;&nbsp;&nbsp;rdf:type|&nbsp;&nbsp;&nbsp;rico:ProvenanceRelation|
|&nbsp;&nbsp;&nbsp;rico:provenanceRelationHasSource|&nbsp;&nbsp;&nbsp;URI till den aktuella arkivenheten|
|&nbsp;&nbsp;&nbsp;rico:provenanceRelationHasTarget|&nbsp;&nbsp;&nbsp;URI till auktoritetspost för arkivbildare|
|schema:holdingArchive|URI till auktoritetspost för arkivinstitution|
|rico:recordResourceOrInstantiationIsTargetOfRecordResourceHoldingRelation|URI till en separat underresurs http://data.riksarkivet.se/archive/{pid}#archivalInstitution :|
|&nbsp;&nbsp;&nbsp;rdf:type|&nbsp;&nbsp;&nbsp;rico:RecordResourceHoldingRelation|
|&nbsp;&nbsp;&nbsp;rico:recordResourceHoldingRelationHasTarget|&nbsp;&nbsp;&nbsp;URI till den aktuella arkivenheten|
|&nbsp;&nbsp;&nbsp;rico:recordResourceHoldingRelationHasSource|&nbsp;&nbsp;&nbsp;URI till auktoritetspost för arkivinstitution|
