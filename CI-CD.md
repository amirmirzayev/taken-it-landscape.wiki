# CI/CD

## Wat is CI/CD?

CI/CD staat voor Continuous Integration en Continuous Delivery (of Continuous Deployment). Het is een manier van werken waarbij je software automatisch laat testen en uitrollen, zodat je niet meer alles handmatig moet doen.

### Continuous Integration (CI)
CI betekent dat iedereen die aan het project werkt zijn code regelmatig samenvoegt in 1 centrale plek (bijvoorbeeld GitHub). Elke keer als iemand nieuwe code pusht, worden er automatisch tests uitgevoerd om te checken of alles nog werkt. Zo merk je snel als er iets stuk is.

### Continuous Delivery (CD)
CD betekent dat na de tests jouw code automatisch klaargemaakt wordt om naar de gebruikers te sturen. Bij Continuous Delivery druk je nog zelf op een knop om het echt live te zetten. Bij Continuous Deployment gebeurt zelfs dat automatisch.

In het kort: jij schrijft code, je pusht naar GitHub, en de rest (testen, bouwen, uitrollen) gebeurt vanzelf.


## Waarom gebruiken mensen CI/CD?
Omdat het deze voordelen heeft:

- **Minder fouten in productie** : omdat alles automatisch wordt getest voordat het bij gebruikers terechtkomt
- **Sneller werken** : je hoeft niet meer manueel te testen en te deployen, dat doet de computer voor jou
- **Snellere feedback** : als je code een bug heeft, weet je het binnen enkele minuten in plaats van na een week
- **Iedereen werkt op dezelfde manier** : de tests en de uitrol gebeuren altijd hetzelfde, ook al werkt iemand anders eraan
- **Makkelijker samenwerken met meerdere mensen** : conflicten in de code worden snel ontdekt
- **Kleine updates in plaats van grote** : je kan elke dag iets uitbrengen, in plaats van 1 keer per maand een hele grote update
- **Tijd besparen** : minder repetitief werk zoals manueel builden of files uploaden
- **Veiliger** : als er iets fout gaat, kan je makkelijk terug naar een vorige versie


## Bekende CI/CD tools

- **GitHub Actions** : zit gratis bij GitHub, makkelijk om mee te beginnen
- **GitLab CI/CD** : zit gratis bij GitLab
- **Jenkins** : oude en bekende tool, veel mogelijkheden maar moeilijker om in te stellen
- **CircleCI**
- **Travis CI**
- **Azure DevOps** : van Microsoft


## Hoe werkt het in de praktijk?

Een typische CI/CD pipeline ziet er zo uit:

1. Je schrijft code op jouw computer
2. Je pusht de code naar GitHub (of GitLab)
3. De CI/CD tool merkt op dat er nieuwe code is, en start automatisch:
   - **Build** : de code wordt gebouwd (bijvoorbeeld een Docker image maken)
   - **Test** : automatische tests worden uitgevoerd
   - **Deploy** : als alles goed is, wordt de nieuwe versie online gezet
4. Als 1 stap faalt, krijg jij een melding en stopt de pipeline. Niets wordt uitgerold.


## Beschrijf (met eigen screenshots) hoe je deel 1 aangepakt hebt