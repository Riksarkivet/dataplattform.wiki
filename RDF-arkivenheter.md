[[English version|RDF-archive-records-english-version]]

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
|-- rdf:type|-- rico:Identifier|
|-- rico:hasIdentifierType|-- http://data.riksarkivet.se/concept/IdentifierType/ReferenceCode|
|-- rico:textualValue|-- Referenskod (litteral)|
|rico:hasOrHadIdentifier|URI till en separat underresurs http://data.riksarkivet.se/archive/{pid}#extraId :|
|-- rdf:type|-- rico:Identifier|
|-- rico:hasIdentifierType|-- http://data.riksarkivet.se/concept/IdentifierType/ExtraId|
|-- rico:textualValue|-- Extraid (litteral)|

Det är värt att notera att arkivenhetstyperna **Volym** och **Dossier-akt** gäller samlingar av dokument och därför konceptuellt skulle kunna representeras som **rico:RecordSet**. De enskilda handlingarna i en volym eller dossier är dock normalt inte registrerade separat. När en volym eller dossier är digitiserad är bildbatchen med bilder på de enskilda handlingarna knuten till volymen eller dossieren. Instantieringar av arkivenheten (se nedan), både fysisk och digital, är mer logiskt kopplade till ett rico:Record än ett rico:RecordSet.

# Arkivhierarki

|RDF-egenskap|Värde|
|------------|-----|
|schema:isPartOf|URI till överliggande arkivenhet (serie, arkiv)|
|rico:thingIsTargetOfWholePartRelation|URI till en separat underresurs http://data.riksarkivet.se/archive/{pid}#isPartOf :|
|-- rdf:type|-- rico:WholePartRelation|
|-- rico:wholePartRelationHasSource|-- URI till överliggande arkivenhet|
|-- rico:wholePartRelationHasTarget|-- URI till aktuell arkivenhet|
|För varje underliggande arkivenhet:<br>schema:hasPart|URI till underliggande arkivenhet|
|rico:thingIsSourceOfWholePartRelation|URI till en separat underresurs http://data.riksarkivet.se/archive/{pid}#hasParts :|
|-- rdf:type|-- rico:WholePartRelation|
|-- rico:wholePartRelationHasSource|-- URI till aktuell arkivenhet|
|-- För varje undeliggande arkivenhet:<br>-- rico:wholePartRelationHasTarget|-- URI till underliggande arkivenhet|

# Auktoritetsrelationer

|RDF-egenskap|Värde|
|------------|-----|
|För varje arkivbildare:<br>schema:creator|URI till auktoritetspost för arkivbildare<br>*eller*<br>arkivbildares namn (litteral)|
|För varje arkivbildare:<br>rico:recordResourceOrInstantiationIsSourceOfProvenanceRelation|URI till en separat underresurs http://data.riksarkivet.se/archive/{pid}#provenance_01...|
|-- rdf:type|-- rico:ProvenanceRelation|
|-- rico:provenanceRelationHasSource|-- URI till den aktuella arkivenheten|
|-- rico:provenanceRelationHasTarget|-- URI till auktoritetspost för arkivbildare|
|schema:holdingArchive|URI till auktoritetspost för arkivinstitution|
|rico:recordResourceOrInstantiationIsTargetOfRecordResourceHoldingRelation|URI till en separat underresurs http://data.riksarkivet.se/archive/{pid}#archivalInstitution :|
|-- rdf:type|-- rico:RecordResourceHoldingRelation|
|-- rico:recordResourceHoldingRelationHasTarget|-- URI till den aktuella arkivenheten|
|-- rico:recordResourceHoldingRelationHasSource|-- URI till auktoritetspost för arkivinstitution|

# Datering

|RDF-egenskap|Värde|
|------------|-----|
|För varje datering:<br>dct:coverage<br>rico:isAssociatedWithDate|URI till en separat underresurs http://data.riksarkivet.se#date_01...|
|-- rdf:type|-- dct:PeriodOfTime<br>-- rico:DateRange *eller* rico:SingleDate|
|-- schema:additionalType|-- http://data.riksarkivet.se/concept/DateType/{typ av datering}|
|-- schema:startDate|-- Startdatum (text)|
|-- schema:endDate|-- Slutdatum (text)|
|-- rico:textualValue|-- Startdatum *och/eller* slutdatum (text)|

Notera att datumvärdena normalt är årtal, men kan innehålla annan text också, t.ex. **1800-tal**. Records in Context-mappningen är ganska ofullständig, då det inte finns ett uppenbart sätt att representera Riksarkivets dateringsinformation.

# Instantieringar

Records in Context-modellen omfattar information om ett arkivobjekts olika instansieringar, t.ex.

* Originalhandlingen (analog)
* Mikrofilmbild av originalhandlingen (analog)
* Digitiserad (scannad) handling (digital)

|RDF-egenskap|Värde|
|------------|-----|
|Om arkivenheten har ett fysiskt original:<br>rico:hasInstantiation|URI till en separat underresurs http://data.riksarkivet.se#instantiation_physical :|
|-- rdf:type|-- rico:Instantiation|
|-- rico:instantiationOf|-- URI till aktuell arkivenhet|
|-- rico:hasRepresentationType|-- http://data.riksarkivet.se/concept/RicoRepresentationType/Analog|
|-- För arkivenheter av typen **Karta/ritning** och **Fotografi** kan det finnas beskrivande egenskaper för originalet||
|-- rico:hasCarrierType|-- http://data.riksarkivet.se/concept/Material/{typ av material}|
|-- rico:hasProductionTechniqueType|-- http://data.riksarkivet.se/concept/MapDrawingTechnique/{typ av framställningsteknik}
|-- Om arkivenheten har bredd:<br>-- rico:hasExtent|-- URI till en separat underresurs http://data.riksarkivet.se#extent_width :|
|---- rdf:type|---- ricoInstantiationExtent|
|---- rico:hasExtentType|---- http://data.riksarkivet.se/concept/Extent/Width|
|---- rico:quantity|---- Bredd (text)|
|-- Om arkivenheten har höjd:<br>-- rico:hasExtent|-- URI till en separat underresurs http://data.riksarkivet.se#extent_height :|
|---- rdf:type|---- ricoInstantiationExtent|
|---- rico:hasExtentType|---- http://data.riksarkivet.se/concept/Extent/Height|
|---- rico:quantity|---- Höjd (text)|
|-- Om arkivenheten har omslagsformat:<br>-- rico:hasExtent|-- URI till en separat underresurs http://data.riksarkivet.se#cover_format :|
|---- rdf:type|---- ricoInstantiationExtent|
|---- rico:hasExtentType|---- http://data.riksarkivet.se/concept/Extent/CoverFormat|
|---- rico:quantity|---- Omslagsformat (text)|
|Om arkivenheten har bild:<br>rico:hasInstantiation|URI till en separat underresurs http://data.riksarkivet.se#instantiation_01... :|
|-- rdf:type|-- rico:Instantiation|
|-- rico:instantiationOf|-- URI till aktuell arkivenhet|
|-- rico:hasRepresentationType|-- http://data.riksarkivet.se/concept/RicoRepresentationType/Image|
|schema:image|URI till IIIF-manifest|

## Exponering av URI till IIIF manifest i länkad data representation
URI till IIIF manifest exponeras när följande förutsättningar är uppfyllda:

* Arkivmaterialet som avses i länkad data representationen är digitiserat, dvs har ett bildmaterial kopplat till sig.
* Arkivmaterialet är fritt från restriktioner gällande personuppgifter och sekretess.
* Arkiv- och bildmaterialet är rättighetsmärkt med en öppen licens, t ex Public Domain Mark (PDM), CC-BY eller CC0.
* Arkivmaterialets datering är äldre än 110 år.

[Mer information om åtkomst till digitiserat arkivmaterial via IIIF](https://github.com/Riksarkivet/dataplattform/wiki/IIIF#r%C3%A4ttigheter).

# Övrigt

|RDF-egenskap|Värde|
|------------|-----|
|schema:name<br>rico:name|Namn/titel|
|skos:note<br>rico:descriptiveNote|Allmän anmärkning|