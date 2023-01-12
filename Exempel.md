[[English version|Examples-english-version]]

# OAI-PMH

[Enkla exempel i Python](/Riksarkivet/dataplattform/tree/main/docs/examples/oai-pmh) på hur man kan läsa ut data från OAI-PMH-svarens EAD-XML.

* [Hämta data och läsa ut persistent id från referenskod](/Riksarkivet/dataplattform/blob/main/docs/examples/oai-pmh/refcode_to_pid.py)
* [Läsa in arkivmetadata till en Python dict](/Riksarkivet/dataplattform/blob/main/docs/examples/oai-pmh/read_archive.py)

# IIIF

## Reverse proxy

Det finns flera fördelar med att använda en reverse proxy för IIIF-tjänsten. Framförallt blir loggning och statistik mer rättvisande för både Riksarkivets del och den externa tjänsten. Därför finns här två enkla exempel på proxy-konfiguration, för Apache HTTP Server (httpd) och Nginx. Båda exemplen innehåller en [Docker](https://www.docker.com/) och [Docker Compose](https://docs.docker.com/compose/)-setup för att köra proxy-tjänsten. Docker Compose är inte strikt nödvändig då exemplen exekverar en container i taget, men det är enkelt att köra och enkelt att utöka.

_Observera exemplen innehåller minimala konfigurationer, inte en komplett webbserver-setup._

* [[IIIF reverse proxy (Apache HTTP Server)|Proxy-httpd]]
* [[IIIF reverse proxy (Nginx)|Proxy-nginx]]

## IIIF Presentation, Collection browser

Med proxy-exemplen följer en [[enkel webapp|IIIF-Collection-browser]] för att bläddra i IIIF Collection-trädet och visa bilder för att visa hur man kan använda IIIF Presentation-APIet.

## IIIF Presentation, bildnedladdning

Enkelt exempel i Python för att [ladda ned alla bilder för en arkivenhet](/Riksarkivet/dataplattform/blob/main/docs/examples/iiif_download/download.py). Användning:

`$ python download.py {pid}`

där {pid} är persistent id för arkivenheten (arkiv, serie, volym etc), t.ex. sLN5hfyxweZJUG018W43t3 (för [Kronans fästningsfängelses arkiv, serien Liggare och register](https://sok.riksarkivet.se/arkiv/sLN5hfyxweZJUG018W43t3))
