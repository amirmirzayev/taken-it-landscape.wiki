# Inleiding tot Docker

## Wat is Docker?
Docker is een platform voor creatie, starten en beheren van applicaties in speciale geïsoleerde plaatsen, dit noemen we containers. 

In een container kunnen we de applicatie inpakken samen met alle packages, settings en alle andere nodige files voor de applicatie te kunnen runnen. 

Door die verpakking kan de applicatie overal hetzelfde runnen op elke computer of een server.

## Waarom gebruiken mensen Docker? 
Omdat het deze voordelen heeft:
- Snelle opstart van apps
- De applicatie is overal hetzelfde aan het runnen op alle devices
- Handig voor opdrachten met meerdere mensen
- Elke applicatie is geïsoleerd (vb. 1ste app gebruikt python 2, en 2de app gebruikt python 3, zonder Docker gaan er problemen komen, omdat je op een systeem alleen 1 python versie kan hebben. Met Docker kan jij beide apps runnen met hun eigen containers)
- Voordeliger dan een aparte Virtual Machine te hebben per applicatie
- Makkelijk om te updaten en de applicatie te schalen


## Historische context en huidige toepassingen
Docker was aangekondigd in 2013, door bedrijf Docker. Technologie van containers was al een tijdje beschikbaar op Linux, maar Docker heeft het veel eenvoudiger en toegankelijker gemaakt voor alle developers. 

Docker wordt nu vaak gebruikt in:
- Web Development
- DevOps
- Cloud Engineering
- Creatie van Micro Servers
- CI/CD processen 
- Het wordt ook gebruikt op platformen zoals: Microsoft Azure, Amazon Web Services 


# Installatie-instructies (adhv eigen screenshots)

[Video: Stap-voor-stap handleiding voor de installatie van Docker](https://youtu.be/5m2V8yIb-Ck)



## Stap-voor-stap handleiding voor de installatie van Docker(met screenshots)

### 1. Ga naar deze link: https://www.docker.com/products/docker-desktop/

### 2. Download de versie die bij uw besturingssysteem past. (voor mij is dat mac silicon) - Windows - macOS - Linux


<img width="744" height="500" alt="1" src="https://github.com/user-attachments/assets/5f1db8fb-ffdf-4400-a277-08fdce51dd10" />




### 3. Open het bestand
<img width="744" height="500" alt="2" src="https://github.com/user-attachments/assets/134757cf-623d-428f-a3a4-55db3a946fa1" />



### 4. Sleep het bestand naar applicaties
<img width="744" height="500" alt="3" src="https://github.com/user-attachments/assets/2b07aa6d-7e6d-4211-959a-bc0402322dc3" />


### 5. Wacht tot de applicatie wordt geïnstalleerd
<img width="744" height="500" alt="4" src="https://github.com/user-attachments/assets/8570166a-a9ef-4b88-abe6-115ba50e9987" />



### 6. Dan doe de launchpad open
<img width="744" height="500" alt="5" src="https://github.com/user-attachments/assets/7b354d0d-e893-427a-b222-9869e48858ea" />


### 7. Zoek naar Docker
<img width="744" height="500" alt="6" src="https://github.com/user-attachments/assets/0c9d0b4e-78ab-428a-8b1f-bb5187a477c7" />



### 8. Druk op Docker en druk op vertrouwen(open)
<img width="744" height="500" alt="7" src="https://github.com/user-attachments/assets/1213f179-ab2c-409a-8b44-425eea71e209" />


### En voila! Docker is geïnstalleerd.
<img width="744" height="500" alt="9" src="https://github.com/user-attachments/assets/21c13c6a-d264-49d6-89a7-c8c36fdda16c" />


# Basiscommando's (adhv eigen terminal)

### 1. Versie van Docker nakijken

**docker --version**

Laat zien welke versie van Docker er op jouw systeem is geïnstalleerd. Handig om te checken of Docker goed is geïnstalleerd.

<img width="469" height="91" alt="Screenshot 2026-05-24 at 17 10 07" src="https://github.com/user-attachments/assets/75f1adfb-2d5f-4da2-a096-1056a5555442" />


### 2. Actieve containers bekijken

**docker ps**

Laat een lijst zien van alle containers die op dit moment draaien. Je ziet per container: het ID, de image naam, wanneer die is aangemaakt, de status, welke poorten er open staan, en de naam van de container.

<img width="469" height="91" alt="Screenshot 2026-05-24 at 17 16 59" src="https://github.com/user-attachments/assets/291dc694-9741-4a44-a5aa-d9ee5c95cf15" />


**docker ps -a**

De optie "-a" laat alle containers zien, ook die gestopt zijn. Zonder "-a" zie je alleen de containers die op dit moment actief draaien.

<img width="537" height="70" alt="Screenshot 2026-05-24 at 17 19 06" src="https://github.com/user-attachments/assets/28f7b5ff-541f-4db5-91a5-1db3777a8543" />





### 3. Een container stoppen

**docker stop container-naam**

Stopt een draaiende container. Je kan de container-naam of het container-ID gebruiken (die je ziet met docker ps).

Voorbeeld:
"docker stop container-id"

<img width="1700" height="1117" alt="image" src="https://github.com/user-attachments/assets/aa49a956-f1ae-49ce-a6b9-9f82d48f4db6" />


### 4. Een container verwijderen

<img width="1700" height="1117" alt="image" src="https://github.com/user-attachments/assets/2e2483c1-a3c4-48f9-ac33-38d0e7a3f6ab" />


**docker rm container-id**

Verwijdert een container volledig. De container moet eerst gestopt zijn voordat je die kan verwijderen. Wil je een draaiende container forceren om te stoppen en te verwijderen? Dan gebruik je de optie "-f".

Voorbeeld:
"docker rm mijn-website"
"docker rm -f mijn-website" (forceert het verwijderen, ook als die nog draait)


### 5. Alle images bekijken

**docker images**

<img width="703" height="172" alt="image" src="https://github.com/user-attachments/assets/0b8d87e4-57dc-458f-9dbd-f0a47dc1c483" />



Laat een lijst zien van alle Docker images die op jouw systeem staan. Een image is als een blauwdruk, en een container is een draaiende kopie van die blauwdruk. Je ziet de naam, tag (versie), ID, wanneer die aangemaakt is, en de grootte.



### 6. Logs bekijken van een container

**docker logs containerID**

<img width="1412" height="573" alt="image" src="https://github.com/user-attachments/assets/9f8be6c4-3c31-4db2-84e0-42f997a7887a" />



Laat de logs (uitvoer) van een container zien. Heel handig als er iets fout gaat en je wilt weten wat er gebeurd is.

Opties:
- "-f" : volgt de logs live, nieuwe regels verschijnen automatisch
- "--tail 50" : laat alleen de laatste 50 regels zien

Voorbeeld:
"docker logs -f mijn-website"


# Dockerfile

## Wat is een Dockerfile?

Een Dockerfile is een gewoon tekstbestand met instructies om automatisch een Docker image te bouwen. Je schrijft stap voor stap op wat er in de image moet zitten, en Docker volgt deze stappen om de image aan te maken.
In plaats van elke keer handmatig een container in te stellen, schrijf je 1 keer een Dockerfile en kan je daarmee altijd dezelfde image opbouwen. Heel handig voor opdrachten met meerdere mensen, omdat iedereen exact dezelfde setup heeft.

## Voorbeeld van een Dockerfile
Dit is een dockerfile dat we hadden gekregen van bachelor voor onze front-end project. 

<img width="1728" height="1117" alt="Screenshot 2026-05-31 at 13 42 37" src="https://github.com/user-attachments/assets/d2dbf7f6-954f-42d1-91ce-0ed326ac01a2" />

### Deel 1:

Hier in zien we:<br>
**Code: FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS base**<br>
Uitleg: Start met een .NET 9 runtime image. Dit is de basis waar de app straks op draait. <br>
"AS base" geeft deze stap een naam zodat we er later naar kunnen terugkeren.<br>

**Code: WORKDIR /app**<br>
Uitleg: Zet de werkmap op "/app". Alle volgende commando's gebeuren vanuit deze map.<br>


**EXPOSE 8080**<br>
Uitleg: Laat zien dat de app poort 8080 gebruikt. Dit is informatief, de poort opent niet automatisch.<br>


### Deel 2: <br>
De app bouwen<br>
"FROM ... AS build" : gebruikt de .NET SDK om code te compileren<br>
"ARG BUILD_CONFIGURATION=Release" : bouwt in release mode<br>
"COPY BackEnd.csproj" : kopieert eerst alleen het projectbestand<br>
"RUN dotnet restore" : download packages<br>
"COPY . ." : kopieert de rest van de code<br>
"RUN dotnet build" : bouwt het project<br>



### Deel 3: Klaarzetten voor productie<br>
"FROM build AS publish" : gaat verder vanaf de build stap<br>
"RUN dotnet publish" : maakt een lichte versie van de app klaar om te draaien<br>


### Deel 4: Finale Container



# Docker Compose
## Wat is Docker Compose?
Docker Compose is een tool om meerdere containers tegelijk te beheren met 1 bestand. In plaats van elke container apart op te starten met lange docker run commando's, schrijf je alles in een YAML bestand (docker-compose.yml) en start jij alles op met 1 commando.
Dit wordt gebruikt voor projecten waar meerdere services samenwerken. Bijvoorbeeld een website die een database nodig heeft, dat zijn al 2 containers die met elkaar moeten praten. Met Docker Compose regel je die hele setup in 1 keer.

## Waarom Docker Compose gebruiken?
- Alle containers staan in 1 bestand, makkelijk te overzien
- Met 1 commando (docker compose up) start je alles op
- De containers kunnen automatisch met elkaar communiceren
- Heel handig voor opdrachten met meerdere mensen, iedereen heeft dezelfde setup
- Makkelijk om je hele project te stoppen of opnieuw te bouwen



## Voorbeeld van een DockerCompose
<img width="1728" height="1117" alt="Screenshot 2026-05-31 at 11 11 41" src="https://github.com/user-attachments/assets/65c970ce-ea2e-4f37-bd44-57563cd40c57" />

[docker-compose.yml](https://github.com/user-attachments/files/28434746/docker-compose.yml)
