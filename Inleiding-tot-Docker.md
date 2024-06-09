## Wat is Docker? 

Docker is een open-source platform dat het mogelijk maakt om applicaties te verpakken en te distribueren in containers. Containers zijn lichte, draagbare en zelfvoorzienende omgevingen die alle benodigde componenten bevatten om een applicatie te laten draaien, zoals code, runtime, system tools, libraries en instellingen.

## Waarom zou je Docker gebruiken?

1) **Portabiliteit**: Containers kunnen eenvoudig worden overgezet tussen verschillende omgevingen, zoals van een ontwikkelomgeving naar een productieomgeving, zonder dat de applicatiecode gewijzigd hoeft te worden.

2) **Isolatie**: Iedere container draait in zijn eigen gevirtualiseerde omgeving, waardoor conflicten worden vermeden tussen containers.

3) **Efficiëntie**: Containers delen dezelfde OS-kernel, wat resulteert in lagere overhead en hogere prestaties vergeleken met traditionele virtual machines.

## Belangrijkste concepten ivm docker:

1) **Containers**: Geïsoleerde eenheden die een applicatie en al haar afhankelijkheden bevatten.

2) **Images**: Read-only sjablonen gebruikt om containers te creëren. Ze bevatten de applicatiecode en alle noodzakelijke dependencies.

3) **Dockerfile**: Een tekstbestand met instructies om een Docker-image te bouwen.

4) **Docker Hub**: Een publieke repository waar Docker-images kunnen worden gedeeld en gedownload.

## Installatie-instructies:

### Windows: 

1) Download Docker Desktop voor Windows van de officiële website (https://www.docker.com/products/docker-desktop/).

2) Voer het installatieprogramma uit en volg de instructies op het scherm.

3) Na de installatie, start Docker Desktop en meld je aan met je Docker ID.

### MacOS:

1) Download Docker Desktop voor macOS van de officiële website.

2) Open het gedownloade .dmg-bestand en sleep het Docker-icoon naar de map "Applications".

3) Start Docker vanuit de map "Applications" en meld je aan met je Docker ID.

### Hulpbronnen voor als er zich problemen zouden voordoen:

1) https://docs.docker.com/get-docker/

2) https://docs.docker.com/support/

3) https://forums.docker.com/

4) https://gist.github.com/bradtraversy/89fad226dc058a41b596d586022a9bd3

5) https://communityinviter.com/apps/dockercommunity/docker-community

## Basiscommando's

1) `docker run`: Start een nieuwe container van een specifieke image.

2) `docker build`: Bouwt een Docker-image vanaf een Dockerfile.

3) `docker ps`: Toont een lijst van draaiende containers.

4) `docker images`: Toont een lijst van alle Docker-images die lokaal beschikbaar zijn.

Voor meer commando's kan je hier terecht: https://www.geeksforgeeks.org/docker-instruction-commands/, https://www.mygreatlearning.com/blog/top-essential-docker-commands/

## Docker compose

**Wat is Docker compose?**: Docker Compose is een tool voor het definiëren en beheren van multi-container Docker applicaties. Met een enkel YAML-bestand (docker-compose.yml) kun je de configuratie en opstartprocedure van alle containers in je applicatie beschrijven.

## Dockerfile

**Wat is een Dockerfile?**: Een Dockerfile is een tekstbestand met een reeks instructies om een Docker-image te bouwen. Elke instructie in een Dockerfile voegt een laag toe aan de image, wat resulteert in een gelaagde structuur.


 





