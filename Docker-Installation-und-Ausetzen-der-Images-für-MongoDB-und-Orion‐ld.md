## Docker Desktop Installation
- [Download](https://www.docker.com/products/docker-desktop/)
- Docker-Account machen

## Images downloaden
Nach der Installation von Docker in einem cmd-Fenster folgende Commands eingeben...
- `docker pull quay.io/fiware/orion-ld:1.2.0`
- `docker pull mongodb/mongodb-community-server:5.0.9-ubi8`

Ist der Download fertig sollten in Docker Desktop unter "Images"  beide aufgelistet sein
![Pasted image 20231108210459](https://github.com/fare98/INNOLAB-1/assets/96199305/f7546910-7c97-43ca-9818-3694fb4c07ae)


## Images als Container starten

Mit dem docker compose Tool können mehrere Container auf einmal gestartet werden mit einem command. Dazu brauchst es ein docker-compose File:

```yaml
version: "3.5"
services:
  # Orion is the context broker
  orion:
    image: quay.io/fiware/orion-ld:1.2.0
    hostname: orion
    container_name: quay.io-fiware-orion-ld
    depends_on:
      - mongo-db
    expose:
      - "1026"
    ports:
      - "1026:1026"
    command: -dbhost mongo-db -logLevel DEBUG
    healthcheck:
      test: curl --fail -s http://orion:1026/version || exit 1


  # Databases
  mongo-db:
    image: mongodb/mongodb-community-server:5.0.9-ubi8
    hostname: mongo-db
    container_name: mongodb4orion
    expose:
      - "27017"
    ports:
      - "27017:27017"
    command: --nojournal
    volumes:
      - C:\FHTW\orion-ld\volumes\mongodbvolume:/data
volumes:
  mongodbvolume:
    external: true
```
Unter `# Database` und `volumes:` muss ein existierender Pfad angegeben werden -> `\orion-ld\volumes\mongodbvolume` muss manuell auf dem PC erstellt werden.

Um dieses File auszuführen und dadurch die Images als Container zu starten muss zum Folder dieses Files navigiert werden und dann `docker-compose up -d` ausgeführt werden.

![Pasted image 20231108213009](https://github.com/fare98/INNOLAB-1/assets/96199305/99bc4902-c505-4678-84ad-f485ba5f1836)


Container Ansicht in Docker Desktop nach `docker-compose`:
![Pasted image 20231108213126](https://github.com/fare98/INNOLAB-1/assets/96199305/82d41156-6c94-49ed-b200-f1c30c7a7977)
