[[Swedish version|Exempel]]

# OAI-PMH

[Simple Python examples](/Riksarkivet/dataplattform/tree/main/docs/examples/oai-pmh) of how to read data from the OAI-PMH responses' EAD XML.

* [Fetch data and extract persistent id from reference code](/Riksarkivet/dataplattform/blob/main/docs/examples/oai-pmh/refcode_to_pid.py)
* [Read archive metadata into a Python dict](/Riksarkivet/dataplattform/blob/main/docs/examples/oai-pmh/read_archive.py)

# IIIF

## Reverse proxy

Using a reverse proxy for the IIIF service has several advantages. Primarily, logging and statistics become more relevant and correct, both for the National Archives and for the external service. We provide two simple examples of proxy configuration, for Apache HTTP server (httpd) and Nginx. Both examples include a [Docker](https://www.docker.com/) and [Docker Compose](https://docs.docker.com/compose/) setup to run the proxy service. Docker Compose is not strictly necessary here, as the exampels run one container at the time, but it is easy to run and easy to extend.

_Note that the examples provide minimal configuration, not a complete web server seup._

* [[IIIF reverse proxy (Apache HTTP Server)|Proxy-httpd-english-version]]
* [[IIIF reverse proxy (Nginx)|Proxy-nginx-english-version]]

## IIIF Presentation, Collection browser

The proxy examples include a [[basic web app|IIIF-Collection-browser-english-version]] to browse the IIIF Collection tree and display images, as an example of how to use the IIIF Presentation API.

## IIIF Presentation, image download

Simple example in Python to [download all images for an archival unit](/Riksarkivet/dataplattform/blob/main/docs/examples/iiif_download/download.py). Usage:

`$ python download.py {pid}`

where {pid} is the persistent id of the archival unit (archive, series, volume etc), e.g. sLN5hfyxweZJUG018W43t3 (for [Kronans fästningsfängelses arkiv, the series Liggare och register](https://sok.riksarkivet.se/arkiv/sLN5hfyxweZJUG018W43t3))
