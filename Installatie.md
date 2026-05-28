# Installatie
## MongoDB starten via Docker Compose
Maak een bestand aan genaamd docker-compose.yml met de volgende inhoud:

yamlversion: '3.8'

services:
  mongodb:
    image: mongo:latest
    container_name: mongodb
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: secret
    volumes:
      - mongodb_data:/data/db

  mongo-express:
    image: mongo-express:latest
    container_name: mongo-express
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: secret
      ME_CONFIG_MONGODB_URL: mongodb://admin:secret@mongodb:27017/
      ME_CONFIG_BASICAUTH_USERNAME: admin
      ME_CONFIG_BASICAUTH_PASSWORD: admin
    depends_on:
      - mongodb

volumes:
  mongodb_data:


Start de containers met:
bashdocker compose up -d
<img width="812" height="125" alt="image" src="https://github.com/user-attachments/assets/a2817d38-1ebd-42ab-aa81-553f36a92135" />

Controleer of de containers draaien:
bashdocker ps
<img width="1375" height="80" alt="image" src="https://github.com/user-attachments/assets/d82ae78d-bcff-4d58-8f43-26b5bb38f7bc" />


## Mongo Express — Beheerssoftware
Mongo Express is een web-based beheertool voor MongoDB, ook gestart via Docker. Navigeer naar http://localhost:8081 en log in met de credentials die je in de docker-compose.yml hebt ingesteld.
<img width="2560" height="1367" alt="image" src="https://github.com/user-attachments/assets/927fb446-5195-429b-9a23-cd07a3d4e5aa" />
