# Inleiding tot WordPress
## Welk CMS heb ik gekozen?
Ik heb gekozen voor **WordPress**

## Waarom WordPress?
- WordPress is de meest gebruikte CMS in de wereld dus er staat heel veel documentatie en tutorials online
- Makkelijk om mee te beginnen ook als je beginner bent
- Veel gratis themes en plugins
- De community is heel groot, als ik vastloop is er altijd wel iemand die hetzelfde probleem al heeft gehad
- Werkt goed met Docker
- Ik heb dat zelf ook al gebruikt in het verleden voor mijn eigen websites

## Wat is WordPress?
WordPress is een Content Management System (CMS) waarmee je websites kan bouwen en beheren zonder veel te moeten programmeren. Pagina's, blogposts, foto's en menu's kan jij beheren via een simpel dashboard in de browser.
In het begin was WordPress gemaakt voor blogs. Maar nu gebruiken mensen het voor: bedrijfswebsites, webshops (WooCommerce), portfolios, nieuwssites enz.

## Belangrijkste concepten van WordPress
- **Editor (Gutenberg)** dit is de standaard editor van WordPress. Werkt met "blocks", elke titel of paragraaf of afbeelding is een apart blokje die je kan verslepen.
- **Themes**  bepalen hoe jouw site eruit ziet. Er zijn er duizenden gratis, of je kan zelf eentje maken.
- **Plugins** extra functies die jij erbij kan zetten. Bijvoorbeeld contactformulieren, SEO tools, webshop functies enz.
- **Posts vs Pages**  Posts zijn voor blogartikels (met datum en categorie). Pages zijn voor vaste pagina's zoals "Over mij" of "Contact".
- **Achterliggende programmeertaal**  WordPress is geschreven in **PHP**, en gebruikt **MySQL** (of MariaDB) voor de database. Voor de frontend wordt HTML, CSS en JavaScript gebruikt.

## Populaire websites die WordPress gebruiken
- Vogue
- BBC America
- Mercedes-Benz (stuk van de website) 
- PlayStation (alleen de blog)
 
+40% van alle websites op het internet zitten op WordPress. 

# Opstart-instructies
[Opstart-instructie](https://youtu.be/4Me4yW8xE3c)
## Stap-voor-stap handleiding 
Stap 1: Projectmap aanmaken
Open uw bureaublad en maak een folder.

Stap 2: Open Visual Studio Code
Open de map die we gemaakt hebben. 

Stap 3: Docker Compose bestand aanmaken
Maak een bestand docker-compose.yml aan, en plak de volgende [inhoud](https://docs.google.com/document/d/1goR84elNBNFM9CErY-4K5K6Mf7R4JN6atQHf0kc5V30/edit?usp=sharing) en sla het bestand op. (Ctrl+S) of (Cmd+S op Mac)


Stap 4: Docker containers opstarten
Doe de terminal open (zoals in de video). En plak deze code in: "docker compose up -d".

Wacht even tot alles is opgestart. Je kan controleren of de containers draaien met:
"docker compose ps"

Stap 5: WordPress installeren via de browser

1. Open je browser en ga naar http://localhost:8080 <br>
2. Kies je taal <br>
3. Vul de gevraagde gegevens in:<br>
4. Gebruikersnaam: kies een gebruikersnaam<br>
5. Wachtwoord: kies een wachtwoord<br>
6. E-mailadres: jouw e-mail<br>
7. Klik op WordPress installeren<br>
8. Log in met je gekozen gebruikersnaam en wachtwoord<br>

Stap 6: Plugin "Starter Templates" installeren
1. Ga in het dashboard naar Plugins → Nieuwe plugin<br>
2. Zoek op "Starter Templates" (van Brainstorm Force)<br>
3. Klik op Nu installeren en daarna op Activeren (bij mij is die al geactiveerd)<br>

Stap 7: CV-template kiezen
1. Ga naar Weergave(Appearance) → Starter Templates 
1. Build With Templates
1. Kies Elementor als page builder 
1. Blader door de templates en kies een CV / Resume template
1. Kies een gepast template
1. Kies features die jij wilt, druk continue
1. Klik op Submit & Build My website — de plugin installeert automatisch Elementor en de benodigde onderdelen (Bij mij is het al geïnstalleerd, daarom krijg ik een error. Daarom ga ik op Skip & Start building drukken)
1. Druk op View Your Website

Stap 8: Aanpassingen maken
1. Druk op Edit with Elementor
1. Pas de inhoud aan:
1. Verander teksten (naam, ervaring, opleiding, etc.)
1. Vervang afbeeldingen
1. Pas kleuren en lettertypes aan
1. Klik op Publish om de wijzigingen op te slaan. 

Extra tip: bij de e-mail knop kan je mailto:uwemail@mail.com invullen. Als iemand erop klikt, opent zijn e-mail app automatisch met jouw e-mailadres al ingevuld.

Zelfde voor gsm: vul tel:+32xxxxxxxxx in bij de telefoon knop. Dan kan iemand met 1 klik naar jou bellen.


Stap 9: Resultaat bekijken
Ga naar http://localhost:8080 om je aangepaste website te bekijken.


## Stoppen en opnieuw starten

### Stoppen:
docker compose down
### Opnieuw starten:
docker compose up -d



# Screenshot van het eindresultaat.
<img width="1000" height="4278" alt="volledige pagina cv" src="https://github.com/user-attachments/assets/11941123-4d03-4f3a-a00d-8cbd51c7eccc" />