[Swedish version](Exempel)

# IIIF

## Reverse proxy

Using a reverse proxy for the IIIF service has several advantages. Primarily, logging and statistics become more relevant and correct, both for the National Archives and for the external service. We provide two simple examples of proxy configuration, for Apache HTTP server (httpd) and Nginx. Both examples include a [Docker](https://www.docker.com/) and [Docker Compose](https://docs.docker.com/compose/) setup to run the proxy service. Docker Compose is not strictly necessary here, as the exampels run one container at the time, but it is easy to run and easy to extend.

_Note that the examples provide minimal configuration, not a complete web server seup._

* [IIIF reverse proxy (Apache HTTP Server)](Proxy-httpd-english-version)
* [IIIF reverse proxy (Nginx)](Proxy-nginx-english-version)

## IIIF Presentation, Collection browser

The proxy examples include a [basic web app](IIIF-Collection-browser-english-version) to browse the IIIF Collection tree and display images, as an example of how to use the IIIF Presentation API.