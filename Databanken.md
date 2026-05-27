# Inleiding tot MongoDB
---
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
[Video Tutorial](https://youtu.be/0yMB1s6O4hA)
### Stappenplan:
1.
2.
3.
4.
5.

## Voorbeelden van docker commando's voor het beheren van een MongoDB container



## Bijkomendse installatie van een beheerssoftware met behulp van docker (+ het gebruik ervan)
[Video Tutorial](https://youtu.be/HWSIymGMC48)

### Stappenplan:
1.
2.
3.
4.
5.


# Beheer
## Uitleg van basisbeheersacties zoals het maken van back-ups
### Het is belangrijk om back-ups te maken van je data. Zo doe je dat:

## Gebruik van docker volumes voor persistente opslag
Een van de belangrijkste dingen bij Docker is: als je een container verwijdert,
 is normaal gezien alle data weg. Maar wij gebruiken "mongodb_data" waardoor de data bewaard blijft.
