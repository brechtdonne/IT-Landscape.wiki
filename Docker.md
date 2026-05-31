# Docker

## Wat is Docker?
Docker is een platform waarmee je applicaties kan verpakken in **containers**. Een container bevat alles wat een applicatie nodig heeft om te draaien: code, libraries, configuratie, ... Dit zorgt ervoor dat de applicatie overal op dezelfde manier werkt, ongeacht het besturingssysteem.

## Waarom Docker gebruiken?
- **Consistentie** — werkt overal hetzelfde, op elke machine
- **Isolatie** — elke applicatie draait in zijn eigen omgeving
- **Snelheid** — containers starten veel sneller dan virtuele machines
- **Schaalbaarheid** — makkelijk meerdere instanties opstarten en tegelijkertijd laten draaien 

## Historische context
Docker werd gelanceerd in 2013 en is sindsdien uitgegroeid tot de standaard voor het deployen van applicaties. Het wordt gebruikt door kleine startups tot grote bedrijven zoals Google, Netflix en Amazon.

## Installatie
Docker Desktop kan je downloaden via [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop).

<img width="1271" height="718" alt="preview (12)" src="https://github.com/user-attachments/assets/81eae088-ade9-4217-b04b-055780148819" />

## Basiscommando's

```
# Versie controleren
docker --version

# Een container starten
docker run ubuntu

# Alle draaiende containers tonen
docker ps

# Alle containers tonen (ook gestopte)
docker ps -a

# Een image downloaden
docker pull ubuntu

# Een container stoppen
docker stop containernaam

# Een container verwijderen
docker rm containernaam

# Alle images tonen
docker images

# Logs bekijken
docker logs containernaam

# Shell openen in een container
docker exec -it containernaam bash
```

<img width="1216" height="52" alt="preview" src="https://github.com/user-attachments/assets/ea93f8fa-acc3-4e5f-be51-62218d451847" />

## Dockerfile
Een Dockerfile is een tekstbestand met instructies om een Docker inhoud op te bouwen.

```
# Basisimage
FROM nginx:alpine

# Kopieer bestanden naar de container
COPY index.html /usr/share/nginx/html/index.html

# Poort waarop de applicatie draait
EXPOSE 80
```

### Uitleg per regel
- **FROM** — de basisinhoud waarop we bouwen
- **COPY** — kopieert bestanden van je computer naar de container
- **EXPOSE** — geeft aan op welke poort de applicatie draait

## Docker Compose
Docker Compose is een tool waarmee je meerdere containers tegelijk kan beheren via één bestand.

```
version: '3.8'

services:
  webserver:
    image: nginx:alpine
    ports:
      - "80:80"

  database:
    image: mongo:latest
    ports:
      - "27017:27017"
    volumes:
      - db_data:/data/db

volumes:
  db_data:
```

### Commando's

```
# Alle services starten
docker compose up -d

# Alle services stoppen
docker compose down

# Logs bekijken
docker compose logs
```

<img width="1568" height="140" alt="preview (1)" src="https://github.com/user-attachments/assets/5786c3da-aa5f-40f7-83f3-7f3a158952ad" />

