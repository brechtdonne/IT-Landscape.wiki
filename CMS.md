# Content Management Systeem — Ghost

## Wat is Ghost?
Ghost is een open-source CMS (Content Management Systeem) dat speciaal gebouwd is voor het maken van websites en blogs. Het is modern, snel en makkelijk te gebruiken.

## Voordelen van Ghost
- Eenvoudige en cleane interface
- Snel op te zetten via Docker
- Professioneel resultaat zonder veel configuratie
- Ideaal voor portfolio's en CV pagina's

## Stap 1 — Ghost starten via Docker

Maak een map aan en maak hierin een `docker-compose.yml`:

```
version: '3.8'

services:
  ghost:
    image: ghost:latest
    container_name: ghost
    ports:
      - "2368:2368"
    environment:
      database__client: sqlite3
      database__connection__filename: /var/lib/ghost/content/data/ghost.db
      url: http://localhost:2368
    volumes:
      - ghost_data:/var/lib/ghost/content

volumes:
  ghost_data:
```

Start Ghost:

```
docker compose up -d
```

Controleer of Ghost draait:

```
docker ps
```

<img width="1156" height="68" alt="preview (1)" src="https://github.com/user-attachments/assets/9caf35f7-9262-4edb-bc35-eef7788c1668" />

## Stap 2 — Ghost openen
Navigeer naar `http://localhost:2368` in je browser.

<img width="1568" height="773" alt="preview (2)" src="https://github.com/user-attachments/assets/cb2e3229-94df-47a9-abc8-1ca76a9ee7b0" />

## Stap 3 — Admin paneel
Ga naar `http://localhost:2368/ghost` om het admin paneel te openen en maak een account aan.

<img width="1568" height="765" alt="preview (3)" src="https://github.com/user-attachments/assets/3f4d99a0-82cf-4309-945f-b9de0402aa1c" />

## Stap 4 — CV pagina aanmaken
1. Klik op **Pages** in de linkerzijbalk
2. Klik op **New page**
<img width="1568" height="766" alt="preview (4)" src="https://github.com/user-attachments/assets/428bff37-b593-4223-ba47-837eebf6ea57" />

3. Vul je CV inhoud in
<img width="1568" height="771" alt="preview (5)" src="https://github.com/user-attachments/assets/5e8f2a3e-6b42-4890-9962-076baedd5ff8" />

4. Klik op **Publish** om de pagina te publiceren


## Resultaat
De CV pagina is bereikbaar via `http://localhost:2368/brecht-donne-cv`
<img width="1568" height="771" alt="preview (5)" src="https://github.com/user-attachments/assets/3254644b-bf91-40a4-867c-cdffbd03c395" />
