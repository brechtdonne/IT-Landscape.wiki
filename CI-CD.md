# CI/CD
## Wat is CI/CD?
CI/CD staat voor Continuous Integration en Continuous Deployment. Het is een methode om automatisch code te testen en te deployen wanneer er wijzigingen worden aangebracht in een repository.
- Continuous Integration (CI) — code wordt automatisch gebouwd en getest bij elke push
- Continuous Deployment (CD) — de gebouwde applicatie wordt automatisch gepubliceerd

## Voordelen van CI/CD
- Minder manueel werk
- Snellere deployment
- Minder fouten door automatisering
- Altijd een up-to-date versie beschikbaar


## Installatie
### Stap 1 — Applicatie aanmaken
Maak een eenvoudige index.html aan:
Hello from Docker!

### Stap 2 — Dockerfile aanmaken
dockerfile:
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html

### Stap 3 — GitHub Actions workflow aanmaken
Maak de map .github/workflows/ aan en maak hierin een bestand docker-publish.yml:
yaml

name: Docker Image CI

on:
  push:
    branches: [ "main" ]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: ./cicd
          push: true
          tags: ghcr.io/brechtdonne/docker-mongodb:latest


### Stap 4 — Workflow permissions instellen
Ga naar je repository → Settings → Actions → General → Workflow permissions → selecteer Read and write permissions → klik Save.
<img width="2547" height="1283" alt="image" src="https://github.com/user-attachments/assets/d2533b91-0af8-4c0d-873e-b5daec1e0979" />

### Stap 5 — Push naar GitHub in visual studio code
bash
git add .
git commit -m "Add CI/CD pipeline"
git push

### Resultaat
Na het pushen wordt de GitHub Action automatisch gestart en wordt het Docker image gepubliceerd op GitHub Packages.
<img width="2545" height="1276" alt="image" src="https://github.com/user-attachments/assets/babf35a1-8056-4f6f-b5b1-ddcd86906a77" />
<img width="2558" height="1263" alt="image" src="https://github.com/user-attachments/assets/d356fae4-4fc0-4009-b9f9-332bdd608c22" />