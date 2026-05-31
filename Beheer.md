# Beheer

## Nuttige Docker commando's

```
# Containers stoppen
docker compose stop

# Containers starten
docker compose start

# Containers stoppen en verwijderen
docker compose down

# Logs bekijken
docker logs mongodb

# Shell openen in de container
docker exec -it mongodb mongosh -u admin -p secret
```
<img width="1807" height="151" alt="image" src="https://github.com/user-attachments/assets/f1037ad7-9c8d-4258-8433-04e9be57805e" />

## Back-ups maken

```
# Back-up maken van de database
docker exec mongodb mongodump -u admin -p secret --out /data/backup

# Back-up kopiëren naar je lokale machine
docker cp mongodb:/data/backup ./backup
```

## Schaalbaarheid
Docker maakt het eenvoudig om meerdere instanties van MongoDB te draaien en zo horizontaal te schalen.

## Persistente opslag met Docker Volumes
Volumes worden gedefinieerd onderaan de `docker-compose.yml`:

```
volumes:
  mongodb_data:
```

Dit zorgt ervoor dat alle data bewaard blijft, zelfs na `docker compose down`.