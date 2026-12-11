[[Swedish version|IIIF]]

The National Archives publish publiclly available digitized archival items using IIIF (International Image Interoperability Framework). IIIF is a collection of protocols for the management and publishing of digital media, primarily images, but also video and sound. The National Archives IIIF service supports 

* [IIIF Image 3.0](https://iiif.io/api/image/3.0/) and [IIIF Image 2.0](https://iiif.io/api/image/2.0/) for image management
* [IIIF Presentation 3.0](https://iiif.io/api/presentation/3.0/) for media presentation and browsing
* [IIIF Content Search 1.0](https://iiif.io/api/search/1.0/) for searching within IIIF resources

In the IIIF standards are also 

* [IIIF Authentication 1.0](https://iiif.io/api/auth/1.0/) for autentication of media resources
* [IIIF Change Discovery 1.0](https://iiif.io/api/discovery/1.0/) for publishing changes in IIIF resources
* [IIIF Content State](https://iiif.io/api/content-state/1.0/) for specifying presentation state for sharing or bookmarking.

There is currently no roadmap for implementing the latter in the National Archives IIIF service.

The National Archives service [Search the collections](https://sok.riksarkivet.se/) use IIIF Image and IIIF Presentation, e.g. [page spread from Bergshammars vapenbok](https://sok.riksarkivet.se/bildvisning/R0001216_00005#?c=&m=&s=&cv=4&xywh=-533%2C0%2C4333%2C2574). IIIF Image provides zooming and panning of images, IIIF Presentation provides browsing related media and presentation of metadata using in an embedded instance of [Universal Viewer](https://universalviewer.io/). The IIIF APIs make it possible to view the media in other viewing services, e.g. [Universal Viewer example](https://universalviewer.io/uv.html?manifest=https://lbiiif.riksarkivet.se/arkis!R0001216/manifest#?c=0&m=0&s=0&cv=0&xywh=-577%2C-137%2C4657%2C2739). 

## IIIF Image

The Image API has methods for processing source images. The National Archives IIIF Service implements [compliance level 1](https://iiif.io/api/image/3.0/compliance/), supporting the methods which are not *italicized*:

* Cropping (full, square, x/y/width/height, *percent x/y/width/height*) 
* Scaling (max, width, width, width & height, *width/height with upscaling*, *width/height with limit*)
* Rotation (0, "rotationBy90s", *arbitrary angle*, mirroring)
* Colour quality (original, *colour*, *greyscale*, *bitonal*)
* Image format (jpeg, *png*, *tif*, *gif*, *pdf*, *jp2*, *webp*)

The National Archives IIIF service also supports IIIF Image 2.0, e.g. for use in image viewers which do not support IIIF Image 3.0, like [Universal Viewer](https://universalviewer.io/).

### Request

All requests use HTTP GET.

### Response

The response to all IIIF Image calls have **content-type: image/jpeg**. Incorrect calls get status code:

* **400 BadRequest**, incorrect parameters
* **403 Forbidden**, the image has no rights statement
* **404 Not Found**, missing image
* **429 Too many requests**, the client has exceeded the *rate limit*, the headers X-RateLimit-xxx specify the limit and the time when the reuest may be repeated
* **501 Not Implemented**, not implemented method

### Proxy for IIIF Image

External services using a IIIF image viewer, like [Universal Viewer](https://universalviewer.io/) or [Mirador](https://projectmirador.org/), can take advantage of using a [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy) so that the image view will not call the National Archives IIIF Image API endpoint directly.

The National Archives log the users' IP address for statistics use, se the [terms of service](https://sok.riksarkivet.se/om-soktjansten?infosida=anvandningsvillkor-API). Since the IIIF Image API requests come from the user's web browser, the log will thus list the end user's IP address if the image viewer uses the National Archives API endpoint directly. With a reverse proxy the log will list the proxy server's IP address instead. This has several advantages:

* The external service does not need to notify the end users that their IP address will be logged for statistics
* The National Archives' statistics will be more accurate if all IIIF Image traffic from an external service is logged aggregated under the proxy server's IPadress
* The developer of the external service can set up their own statistics using the logging in the proxy server

A reverse proxy can be set up with eg. [Apache HTTP Server](https://httpd.apache.org/) or [Nginx](https://www.nginx.com/).

**Example:** [[reverse proxy using Apache HTTP Server|Proxy-httpd-english-version]]

**Example:** [[reverse proxy using Nginx|Proxy-Nginx-english-version]]

### Version 3.0

https://lbiiif.riksarkivet.se/{image id}/{region}/{size}/{rotation}/{colour model}.jpg
https://lbiiif.riksarkivet.se/v3/{image id}/{region}/{size}/{rotation}/{colour model}.jpg

For a complete description of the URI syntax see [version 3.0](https://iiif.io/api/image/3.0/#4-image-requests)

| Parameter    | Description|
| -------------| ------------- |
| region       | Desired crop of the image: "*full*" eller "*x-start,y-start,width,height*"  |
| size         | Desired image size in pixels: "*max*", "*width, height*", "*width,*" or "*,height*"  |
| rotation     | Desied rotation of the image: "*0*", "*!0*", "*90*", "*!90*", "*180*", "*!180*", "*270*" or "*!270*", where the number specifies the angle (in even 90 degrees intervals) and ! specifies mirroring |
| colour model | The service supports "*default*" only |

### Version 2.0

https://lbiiif.riksarkivet.se/v2/{bild-id}/{region}/{size}/{rotation}/{colour model}.jpg

För en fullständig beskrivning av URI-syntax se [version 2.0](https://iiif.io/api/image/2.0/#image-request-parameters).

| Parameter    | Beskrivning |
| -------------| ------------- |
| region       | Desired crop of the image: "*full*" or "*x-start,y-start,width,height*"  |
| size         | Desired image size in pixelse: "*full*", "*width, height*", "*width,*" or "*,height*"  |
| rotation     | Desired rotation of the image: "*0*", "*!0*", "*90*", "*!90*", "*180*", "*!180*", "*270*" or "*!270*", where the number specifies the angle (in even 90 degrees intervals) and ! specifies mirroring |
| colour model | The service supports "*default*" only |

### IIIF Image request examples

##### Image format (format)

Support for "jpg" only.

##### Colour model (quality)

Support for "default" only.

#### "Region" / Crop
		
Example, "full" (complete image): 
http://lbiiif.riksarkivet.se/arkis!R0001216_00005/full/max/0/default.jpg

Example, "square" (centered square): 
http://lbiiif.riksarkivet.se/arkis!R0001216_00005/square/max/0/default.jpg

Example, crop based on absolute pixel coordinates:
http://lbiiif.riksarkivet.se/arkis!R0001216_00005/300,300,100,100/max/0/default.jpg

#### "Size" / Scaling

Fixed width scaling: http://lbiiif.riksarkivet.se/arkis!R0001216_00005/full/300,/0/default.jpg

Fixed height scaling: http://lbiiif.riksarkivet.se/arkis!R0001216_00005/full/,500/0/default.jpg

Fixed width and height scaling (changes image aspect): http://lbiiif.riksarkivet.se/arkis!R0001216_00005/full/500,300/0/default.jpg

#### Rotation

No rotation (0): http://lbiiif.riksarkivet.se/arkis!R0001216_00005/full/max/0/default.jpg

Rotation 90 clockwise: https://lbiiif.riksarkivet.se/arkis!R0001216_00005/full/max/90/default.jpg

Rotation 90 clockwise and mirrored: https://lbiiif.riksarkivet.se/arkis!R0001216_00005/full/max/!90/default.jpg

## IIIF Presentation

The Presentation API serves *resources* which enables the presentation of images and audiovisual media (sound and video), with attached metadata in a client application (web site, app, etc.) There are two types of resources at the top level:

* Manifest, which contain references media files (image, sound, video) och metadata for these
* Collection, which contains references to subordinate Collections and Manifests, creating a hierarchical structure

### Request

All requests use HTTP GET.

The Presentation API uses a simple URL syntax.

#### Manifest

https://lbiiif.riksarkivet.se/{identifier}/manifest

#### Collection

The National Archives provide a Collection structure to enable external client to browse the manifests.

Top level collection: https://lbiiif.riksarkivet.se/collection/riksarkivet

The top level Collection contains references to the following parallell sortings/hierarchies:

* Topics: https://lbiiif.riksarkivet.se/collection/amnesomraden (corresponds to [search service topics](https://sok.riksarkivet.se/amnesomrade))
* Time: https://lbiiif.riksarkivet.se/collection/tid (divided into century/decade/year)

More sortings will be added, e.g. **Place**.

### Response

The response to all IIIF Presentation calls have **content-type: application/json**. Incorrect calls get status code:

* **400 BadRequest**, incorrect parameter (identifier)
* **403 Forbidden**, the manifest has no rights statement or is unavailable by API for other reasons
* **404 Not Found**, missing resource
* **429 Too many requests**, the client has exceeded the *rate limit*, the headers X-RateLimit-xxx specify the limit and the time when the reuest may be repeated

The responses are [JSON-LD documents](https://json-ld.org/), i.e. [RDF](https://www.w3.org/RDF/) models, serialized in JSON format, for example: https://iiif.io/api/presentation/3.0/#b-example-manifest-response. 
There are several open source viewing applications for IIIF manifests, e.g.

* [Universal Viewer](https://universalviewer.io/)
* [Mirador](https://projectmirador.org/)

#### Internal references

At the lowest level, primarily corresponding to archival records of the type **series**, a Collection contains references to Manifests, which correspond to archival record of the type **volume** or **map/drawing**. Internal references, to volumes in other series (**See:** in the search service), are included in the **items** list if they refer within the same archive. References to volumes in other archives are displayed in the search service but are not included in IIIF Collections because of technical limitations.

The content and structure of presentation resources are described in [the Presentation API specification](https://iiif.io/api/presentation/3.0/).

## IIIF Content Search
IIIF Content Search makes it possible to search within one AI-transcribed volume.

### Exemple requests:
https://lbiiif.riksarkivet.se/search/arkis!40008511?q=kaffe

https://lbiiif.riksarkivet.se/search/arkis!A0068583?q=juveler

## Autocomplete
Autocomplete service returns terms that can be used to perform a search using the Content search service, given minimum one character.

### Example request:
https://lbiiif.riksarkivet.se/search/arkis!30002046/autocomplete?q=Bro

## Download transcribed text
It is possible to download transcribed text as Alto XML. The request downloads all Alto XML-files for one archival volume as a Zip.

### Exemple request:
https://lbiiif.riksarkivet.se/download/volume/alto/A0038884

## CORS

The IIIF service does not automatically set the response header

    Access-Control-Allow-Origin: *

as this does not work with the National Archives search service. An API client which needs the CORS header can include the request header

    Origin: https://domain.tld

and get the response header 

    Access-Control-Allow-Origin: https://domain.tld

Using a reverse proxy for the IIIF service, a default response header can be configured:

    Access-Control-Allow-Origin: https://domain.tld

or

    Access-Control-Allow-Origin: *

for all proxied responses. See [[reverse proxy using Apache HTTP Server|Proxy-httpd]] and [[reverse proxy using Nginx|Proxy-Nginx]] for examples of configuration.

## Rights

### Full access 

The IIIF APIs provide full access to image materials where the following conditions are met:

* The archival material is free from restrictions regarding personal data and confidentiality.
* The image and archival material are rights-labeled with an open license, e.g., Public Domain Mark (PDM), CC-BY or CC0.
* The archival material is dated older than 110 years.

### Limited access 

The IIIF APIs allow limited access to image materials where the above requirements are met but where the archival material is dated younger than 110 years. To access this image material via IIIF, the user needs to be logged into the [National Archives Database](https://sok.riksarkivet.se/) in one browser tab and make requests to IIIF in another tab. 

All image materials that the user can see when logged in to the National Archives Database and that is labeled with an open license can be accessed via IIIF in this way.

## Find image id from archival record/pid

Archival records on all levels (fonds, series, volume, photo, map/drawing etc.) have a persistent identifier (pid) which can be used to construct a link to the archival record's presentation in the searh service. For example: **2Yz2ClKdn2VMeUXQcoZOO6** can be used for an URL https://sok.riksarkivet.se/arkiv/2Yz2ClKdn2VMeUXQcoZOO6 which links to the presentation of the volume SE/RA/2113/2113.2/1, [Diplomatica Muscovitica Cosacica] 1654-1721, the ukrainian constitution of Pylyp Orlyk. This volume is digitized, to find the URI of the IIIF Manifest, you can read the volume as a IIIF Collection with https://lbiiif.riksarkivet.se/collection/arkiv/2Yz2ClKdn2VMeUXQcoZOO6:

````
{
  "id": "https://lbiiif.riksarkivet.se/collection/arkiv/2Yz2ClKdn2VMeUXQcoZOO6",
  "type": "Collection",
  "label": {
    "sv": [
      "1 (1654-1721) - Handlingar rörande förhandlingar mellan Sverige oc..."
    ]
  },
  "summary": {
    "sv": [
      "Referenskod: SE/RA/2113/2113.2/1",
      "Arkivinstitution: ",
      "Datering: 1654-1721"
    ]
  },
  "items": [
    {
      "id": "https://lbiiif.riksarkivet.se/arkis!R0000480/manifest",
      "type": "Manifest",
      "label": {
        "sv": [
          "1 (1654-1721) - R0000480 - Handlingar rörande förhandlingar mellan Sverige oc..."
        ]
      }
    }
  ]
}
````

The URI of the IIIF Manifest is found under **"items"**.

[[Code example (Python)|Kodexempel-manifest-english-version]]