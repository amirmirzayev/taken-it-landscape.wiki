# Inleiding tot Docker

## Wat is Docker?
Docker -- is een platform voor creatie, starten en beheren van applicaties in speciale geisolleerde plaatsen, dit noemt men containers. 

In een container kunnen we de applicatie inpakken samen met alle packages,settings en alle ander nodige files voor de applicatie te kunnen runnen. 

Door die verpakking kan de applicatie overal hetzelfde runnen op elke computer of een server.

## Waarom gebruiken mensen Docker? 
Omdat het deze voordelen heeft:
- Snelle unpackaging van apps
- De applicatie is overal hetzelfde aan het runnen op alle devices
- Handig voor opdrachten met meerdere mensen
- Elke applicatie is geisolleerd (vb. 1ste app gebruikt python 2 , en 2de app gebruikt python 3, zonder Docker gaan er problemen komen, omdat je op een systeem alleen 1 python versie kan hebben. Met Docker kan jij beide apps runnen met hun eigen containers)
- Voordeliger dan apparte VirtualMachine te hebben per applicatie. 
- Makkelijk om te updaten en de applicatie te schalen


## Historische context en huidige toepassingen
Docker was aangekondigd in 2013 , door bedrijf Docker . Technologie van containers was al een tijdtje beschikbaar op Linux , maar Docker heeft het veel eenvoudiger en toegankelijker voor alle developers. 

Docker wordt nu vaak gebruikt in:
- Web Development
- DevOps
- Cloud Engineering
- Creatie van Micro Servers
- CI/CD proccesen 
- Het wordt ook gebruik op platformen zoals: Microsoft Azure , Amazon Web Services 


# Installatie-instructies (adhv eigen screenshots)

## Stap-voor-stap handleiding voor de installatie van Docker(met video)
https://youtu.be/5m2V8yIb-Ck

## Stap-voor-stap handleiding voor de installatie van Docker(met screenshots)

### 1. Ga naar deze link: https://www.docker.com/products/docker-desktop/

### 2. Download de versie die bij uw os-systeem past. (voor mij is dat mac silicon) - Windows - macOS - Linux


<img width="744" height="500" alt="1" src="https://github.com/user-attachments/assets/5f1db8fb-ffdf-4400-a277-08fdce51dd10" />




### 3. Open de bestand
<img width="744" height="500" alt="2" src="https://github.com/user-attachments/assets/134757cf-623d-428f-a3a4-55db3a946fa1" />



### 4. Sleep de bestand naar applicaties
<img width="744" height="500" alt="3" src="https://github.com/user-attachments/assets/2b07aa6d-7e6d-4211-959a-bc0402322dc3" />


### 5. Wacht tot het Applicatie wordt geinstalleerd
<img width="744" height="500" alt="4" src="https://github.com/user-attachments/assets/8570166a-a9ef-4b88-abe6-115ba50e9987" />



### 6. Dan doe de launchpad open
<img width="744" height="500" alt="5" src="https://github.com/user-attachments/assets/7b354d0d-e893-427a-b222-9869e48858ea" />


### 7. Zoek naar Docker
<img width="744" height="500" alt="6" src="https://github.com/user-attachments/assets/0c9d0b4e-78ab-428a-8b1f-bb5187a477c7" />



### 8. Druk op Docker en druk op vertrouwen(open)
<img width="744" height="500" alt="7" src="https://github.com/user-attachments/assets/1213f179-ab2c-409a-8b44-425eea71e209" />


### En voila! Docker is installed.
<img width="744" height="500" alt="9" src="https://github.com/user-attachments/assets/21c13c6a-d264-49d6-89a7-c8c36fdda16c" />


# Basiscommando’s (adhv eigen terminal)

### 1. Versie van Docker nakekijken
docker --version

<img width="469" height="91" alt="Screenshot 2026-05-24 at 17 10 07" src="https://github.com/user-attachments/assets/75f1adfb-2d5f-4da2-a096-1056a5555442" />


### 2. Nakekijken welke containers active zijn

**docker ps**

<img width="469" height="91" alt="Screenshot 2026-05-24 at 17 16 59" src="https://github.com/user-attachments/assets/291dc694-9741-4a44-a5aa-d9ee5c95cf15" />


**docker ps -a**

"-a" laat zien alle containers zelfs die NIET actief zijn. 

<img width="537" height="70" alt="Screenshot 2026-05-24 at 17 19 06" src="https://github.com/user-attachments/assets/28f7b5ff-541f-4db5-91a5-1db3777a8543" />


### 3. Maak een afbeelding op basis van een afbeelding en voer deze vervolgens uit
docker run



# Dockerfile

## Wat is een Dockerfile?

Een Dockerfile -- is een gewoon tekstbestand met instructies om automatisch een Docker image te bouwen. Je schrijft stap voor stap op wat er in de image moet zitten, en Docker volgt deze stappen om de image aan te maken.
In plaats van elke keer handmatig een container in te stellen, schrijf je 1 keer een Dockerfile en kan je daarmee altijd dezelfde image opbouwen. Heel handig voor opdrachten met meerdere mensen, omdat iedereen exact dezelfde setup heeft.

## !!!!!Voorbeeld van een Dockerfile(Nog moet maken)!!!!!



# Docker Compose
## Wat is Docker Compose?
Docker Compose -- is een tool om meerdere containers tegelijk te beheren met 1 bestand. In plaats van elke container apart op te starten met lange docker run commando's, schrijf je alles in een YAML bestand (docker-compose.yml) en start jij alles op met 1 commando.
Dit wordt gebruikt voor projecten waar meerdere services samenwerken. Bijvoorbeeld een website die een database nodig heeft -- dat zijn al 2 containers die met elkaar moeten praten. Met Docker Compose regel je die hele setup in 1 keer.

## Waarom Docker Compose gebruiken?
- Alle containers staan in 1 bestand, makkelijk te overzien
- Met 1 commando (docker compose up) start je alles op
- De containers kunnen automatisch met elkaar communiceren
- Heel handig voor opdrachten met meerdere mense iedereen heeft dezelfde setup
- Makkelijk om je hele project te stoppen of opnieuw te bouwen



## !!!!!Voorbeeld van een DockerCompose(Nog moet maken)!!!!!

services:

  wordpress:
    image: wordpress
    restart: always
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: exampleuser
      WORDPRESS_DB_PASSWORD: examplepass
      WORDPRESS_DB_NAME: exampledb
    volumes:
      - wordpress:/var/www/html
      - ./uploads.ini:/usr/local/etc/php/conf.d/uploads.ini

  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_DATABASE: exampledb
      MYSQL_USER: exampleuser
      MYSQL_PASSWORD: examplepass
      MYSQL_RANDOM_ROOT_PASSWORD: '1'
    volumes:
      - db:/var/lib/mysql

volumes:
  wordpress:
  db:

