[[Swedish version|Sök-API]]

The National Archives Search API is a REST API, giving external systems access to search functions like the [web search service](https://sok.riksarkivet.se/fritext) and provides public information as linked data ([RDF](https://www.w3.org/RDF/)). Presently the Search API is a beta version. Major development will be made during 2027 and breaking changes may occur. Last update of the API: May 2026.

Limitations in version 1.0.0.27:

* The search only covers three object types
  * Archive records
  * Authorities (persons and organizations)
  * Topographies (places and administrative division)
  * Register (transcribed and/or processed data extracted from archival records)
* The RDF representation is not complete
* There are no RDF resources for concepts etc. (the URIs are not dereferencable)

Only records administered by the Swedish National Archives are accessible in Search-API. Records provided to the National Archives Database by external archival institutions and data providers are not accessible.

# API specification

[OpenAPI definition](https://app.swaggerhub.com/apis/Riksarkivet-Sweden/Riksarkivet-search/0.0.7)

# API methods

## version

Method returning version number of the Search API.

http://data.riksarkivet.se/api/version
```
{
    "apiVersion": "0.9.0.1"
}
```

## status

Method returning operational status for the API. This currently just a placeholder.

http://data.riksarkivet.se/api/status
```
{
    "operationalStatus": "ok"
}
```
## records

[[Method for the actual search|Search-API records-english-version]].

# Linked data

The search result list contains basic data about the search hits. For complete information about specific records, there are links to an [RDF](https://www.w3.org/RDF/) representation of the records, serialized as [RDF/XML](https://www.w3.org/TR/rdf-syntax-grammar/) and [JSON-LD](https://www.w3.org/TR/json-ld11/).

[[Beskrivning av RDF-representation|RDF-representation]]