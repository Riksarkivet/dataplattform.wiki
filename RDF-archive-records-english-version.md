[[Svensk version|RDF-arkivenheter]]

Archive record resources have two RDF representations, one simple, based primarily on [schema.org](https://schema.org/) and one more complex following the archive data standard [Records in Context](https://www.ica.org/standards/RiC/RiC-O_v0-2.html). Note that Records in Context is currently not finalized, the version is 0.2.

# Namespace

|Prefix|Namespace URI|
|------|-------------|
|rdf|http://www.w3.org/1999/02/22-rdf-syntax-ns#|
|schema|https://schema.org/|
|skos|http://www.w3.org/2004/02/skos/core#|
|dct|http://purl.org/dc/terms/|
|rico|http://purl.org/dc/terms/|
|ric-rst|https://www.ica.org/standards/RiC/vocabularies/recordSetTypes#|

# Type declaration and identifiers

|RDF property|Value|
|------------|-----|
|rdf:type|schema:ArchiveComponent<br>*and*<br>rico:RecordSet (fonds and series) *or* rico:Record (other archive record types)|
|schema:additionalType|http://data.riksarkivet.se/concept/ArchiveUnitType/{archive record type}|
|rico:hasRecordSetType|ric-rst:Fonds*or* ric-rst:Series|
|rico:hasContentOfType|http://data.riksarkivet.se/concept/ArchiveUnitType/{archive record type} (archive record types)|
|schema:identifier|Reference code (text)|
|rico:hasOrHadIdentifier|URI of a separate sub resource http://data.riksarkivet.se/archive/{pid}#referenceCode :|
|-- rdf:type|-- rico:Identifier|
|-- rico:hasIdentifierType|-- http://data.riksarkivet.se/concept/IdentifierType/ReferenceCode|
|-- rico:textualValue|-- Reference code (text)|
|rico:hasOrHadIdentifier|URI of a separate sub resource http://data.riksarkivet.se/archive/{pid}#extraId :|
|-- rdf:type|-- rico:Identifier|
|-- rico:hasIdentifierType|-- http://data.riksarkivet.se/concept/IdentifierType/ExtraId|
|-- rico:textualValue|-- Extra id (text)|

Note that the archive record types **Volume** and **Dossier** are used for collections of documents and thus could be represented as**rico:RecordSet**. However, the individual documents are normally not separately registered. When a volume or dossier is digitized, the batch of images of inidividual documents is connected to the volume or dossier. Instantiations of the archive record (see below), both physical and digital, are more logically connected to a rico:Record than to a rico:RecordSet.

# Archive hierarchy

|RDF property|Value|
|------------|-----|
|schema:isPartOf|URI of superior archive record (series, fonds)|
|rico:thingIsTargetOfWholePartRelation|URI of a separate sub resource http://data.riksarkivet.se/archive/{pid}#isPartOf :|
|-- rdf:type|-- rico:WholePartRelation|
|-- rico:wholePartRelationHasSource|-- URI of superior archive record|
|-- rico:wholePartRelationHasTarget|-- URI of current archive record|
|For each subordinate archive record:<br>schema:hasPart|URI of subordinate archive record|
|rico:thingIsSourceOfWholePartRelation|URI of a separate sub resource http://data.riksarkivet.se/archive/{pid}#hasParts :|
|-- rdf:type|-- rico:WholePartRelation|
|-- rico:wholePartRelationHasSource|-- URI of currebt archive record|
|-- For each subordinate archive record:<br>-- rico:wholePartRelationHasTarget|-- URI of subordinate archive record|

# Authority relations

|RDF property|Value|
|------------|-----|
|For each provenance:<br>schema:creator|URI of authority record for provenance<br>*or*<br>name (text)|
|For each provenance:<br>rico:recordResourceOrInstantiationIsSourceOfProvenanceRelation|URI of a separate sub resource http://data.riksarkivet.se/archive/{pid}#provenance_01...|
|-- rdf:type|-- rico:ProvenanceRelation|
|-- rico:provenanceRelationHasSource|-- URI of the current archive record|
|-- rico:provenanceRelationHasTarget|-- URI of authority record of provenance|
|schema:holdingArchive|URI of authority record for archival institution|
|rico:recordResourceOrInstantiationIsTargetOfRecordResourceHoldingRelation|URI of a separate sub resource http://data.riksarkivet.se/archive/{pid}#archivalInstitution :|
|-- rdf:type|-- rico:RecordResourceHoldingRelation|
|-- rico:recordResourceHoldingRelationHasTarget|-- URI of the current archive record|
|-- rico:recordResourceHoldingRelationHasSource|-- URI of authority record of the archival institution|

# Dating

|RDF property|Value|
|------------|-----|
|For each dating:<br>dct:coverage<br>rico:isAssociatedWithDate|URI of a separate sub resource http://data.riksarkivet.se#date_01...|
|-- rdf:type|-- dct:PeriodOfTime<br>-- rico:DateRange *or* rico:SingleDate|
|-- schema:additionalType|-- http://data.riksarkivet.se/concept/DateType/{type av date}|
|-- schema:startDate|-- Start date (text)|
|-- schema:endDate|-- End date (text)|
|-- rico:textualValue|-- Start date *and/or* end date (text)|

Note that the date values normally are year numbers, but there may also be other text, e.g. **1800-tal** (19th century). The Records in Context-mapping is rather incomplete as there is no obvious way to represent the dating information in the archive records.

# Instantiations

The Records in Context model contains information about an archive record's instantiations, e.g.

* The original document (analog)
* Microfilm image (analog)
* Digitized (scanned) document (digital)

|RDF property|Value|
|------------|-----|
|If the archive record has a physical original:<br>rico:hasInstantiation|URI of a separate sub resource http://data.riksarkivet.se#instantiation_physical :|
|-- rdf:type|-- rico:Instantiation|
|-- rico:instantiationOf|-- URI of the current archival record|
|-- rico:hasRepresentationType|-- http://data.riksarkivet.se/concept/RicoRepresentationType/Analog|
|-- For archive records with the types **Map/drawing** and **Photography** there may be descriptive properties for the original||
|-- rico:hasCarrierType|-- http://data.riksarkivet.se/concept/Material/{type of material}|
|-- rico:hasProductionTechniqueType|-- http://data.riksarkivet.se/concept/MapDrawingTechnique/{type of manufacturing technique}
|-- if the archive record has a width property:<br>-- rico:hasExtent|-- URI of a separate sub resource http://data.riksarkivet.se#extent_width :|
|---- rdf:type|---- ricoInstantiationExtent|
|---- rico:hasExtentType|---- http://data.riksarkivet.se/concept/Extent/Width|
|---- rico:quantity|---- Width (text)|
|-- If the archive record has a height property:<br>-- rico:hasExtent|-- URI of a separate sub resource http://data.riksarkivet.se#extent_height :|
|---- rdf:type|---- ricoInstantiationExtent|
|---- rico:hasExtentType|---- http://data.riksarkivet.se/concept/Extent/Height|
|---- rico:quantity|---- Height (text)|
|-- If the archive record has a cover format property:<br>-- rico:hasExtent|-- URI of a separate sub resource http://data.riksarkivet.se#cover_format :|
|---- rdf:type|---- ricoInstantiationExtent|
|---- rico:hasExtentType|---- http://data.riksarkivet.se/concept/Extent/CoverFormat|
|---- rico:quantity|---- Cover format (text)|
|If the archive record has images:<br>rico:hasInstantiation|URI of a separate sub resource http://data.riksarkivet.se#instantiation_01... :|
|-- rdf:type|-- rico:Instantiation|
|-- rico:instantiationOf|-- URI of the current archive record|
|-- rico:hasRepresentationType|-- http://data.riksarkivet.se/concept/RicoRepresentationType/Image|
|schema:image|URI of IIIF manifest|

## Exposure of URI to IIIF manifest in linked data representation
The linked data representation exposes URI to IIIF manifest when the following conditions are met:

* The archival material represented by the linked data representation is digitised, e.g. has image material linked to it.
* The archival material is free from restrictions regarding personal data and confidentiality.
* The image and archival material are rights-labeled with an open license, e.g., Public Domain Mark (PDM), CC-BY or CC0.
* The archival material is dated older than 110 years.

[More information about access to image material via IIIF](https://github.com/Riksarkivet/dataplattform/wiki/IIIF-english-version#rights).

# Other

|RDF property|Value|
|------------|-----|
|schema:name<br>rico:name|Name/title|
|skos:note<br>rico:descriptiveNote|General note|