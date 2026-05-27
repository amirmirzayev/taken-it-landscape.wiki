# Inleiding tot MongoDB 

## Wat is MongoDB?
MongoDB is een NoSQL database die gegevens opslaat in JSON-achtige documenten (BSON-formaat), in plaats van in de traditionele tabellen en rijen zoals bij SQL databases. Dit maakt MongoDB heel flexibel: elk document in een collectie kan een andere structuur hebben, zonder dat je vooraf een vast schema hoeft te geven.



## Praktische toepassingen van MongoDB

MongoDB wordt in veel verschillende projecten gebruikt. Een paar voorbeelden:

- **Websites met veel content:** denk aan een blog of nieuwssite. Elk artikel kan andere velden hebben (de ene heeft een video, de andere niet), en dat is geen probleem met MongoDB omdat je geen vast schema nodig hebt.

- **Webshops:** in een webshop heeft elk product andere eigenschappen. Een t-shirt heeft een maat, maar een laptop heeft RAM en opslag. Met MongoDB kan elk product zijn eigen velden hebben zonder dat je de hele database moet aanpassen.
IoT en sensoren — apparaten zoals temperatuursensoren sturen constant data door. MongoDB kan heel snel grote hoeveelheden data opslaan, dus dat werkt goed hiervoor.

- **Games:** voor dingen zoals scoreboards of spelerprofielen is MongoDB handig omdat je snel data kan lezen en schrijven.

- **Apps met veel gebruikers:** apps zoals een messenger of gewone social media waar je snel veel berichten moet opslaan en ophalen.

# Installatie (met eigen screenshots!)

## Gedetailleerde instructies voor het starten van een MongoDB container met docker
[Video Tutorial](https://youtu.be/0yMB1s6O4hA) - (Cmd+klik om in nieuw tabblad te openen)
### Stappenplan:
1. Zorg dat Docker Desktop is geïnstalleerd en draait op je computer.
2. Maak een nieuwe map aan voor je project, bv. Mongo-Db, en open deze in je terminal.
3. Maak een bestand aan met de naam docker-compose.yml en plak de configuratie erin ([kopiër van hier](https://docs.google.com/document/d/1BuITGU5DpiQ4nEYHcLL8iGbHr-on3P6tO1A1HriFzQ0/edit?usp=sharing)) - (Cmd+klik om in nieuw tabblad te openen).
4. Open de terminal in die map en voer docker compose up -d uit. Docker downloadt nu de MongoDB image en start de container.
5. Controleer of alles draait met docker ps. Je zou de mongodb container moeten zien met status "Up".




## Voorbeelden van docker commando's voor het beheren van een MongoDB container



## Bijkomendse installatie van een beheerssoftware met behulp van docker (+ het gebruik ervan)
[Video Tutorial](https://youtu.be/HWSIymGMC48) - (Cmd+klik om in nieuw tabblad te openen)

### Stappenplan:
1. Mongo Express zit al in onze docker-compose.yml, dus die wordt automatisch mee opgestart samen met MongoDB.
2. Start alles op met docker compose up -d in je terminal.
3. Wacht een 15-tal seconden tot beide containers volledig zijn opgestart.
4. Open je browser en ga naar http://localhost:8081.
5. Log in met gebruikersnaam admin en wachtwoord admin123. Je ziet nu het overzicht van al je databases.


# Beheer
## Uitleg van basisbeheersacties zoals het maken van back-ups
### Het is belangrijk om back-ups te maken van je data. Zo doe je dat:

## Gebruik van docker volumes voor persistente opslag
Een van de belangrijkste dingen bij Docker is: als je een container verwijdert,
 is normaal gezien alle data weg. Maar wij gebruiken "mongodb_data" waardoor de data bewaard blijft.
