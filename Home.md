Welkom bij de Stadsjutters.github.io wiki.

## Activiteitenkaart en -formulier

De aanmeldingsprocedure voor Stadsjutters Breda is gebouwd met de volgende vereisten in het achterhoofd:

* Als **stadsjutter** wil ik op een formulier mijn locatie aangeven
* Als **bezoeker**  wil ik kunnen zien welke locaties zijn aangemeld
* Als **stadsjutter** wil ik niet mijn volledige woonadres invullen
* Als **beheerder** wil ik dat stadsjutters hun email-adres bevestigen zodat we geen willekeurige data op de site krijgen

Bijkomende overwegingen:

* Ik (@pelletencate) heb beperkt de tijd, dus hoe minder we op dit moment afhankelijk zijn van code, des te beter, zodoende kan een niet-ontwikkelaar het project aanpassen / verbeteren.
* Er is (op dit moment) weinig tot geen budget voor 3rd party integraties, dus gratis tools zijn beter dan betaalde tools.

## Gebruikte stack

![Stadsjutters](https://user-images.githubusercontent.com/2717093/104096126-ebd55500-529a-11eb-919e-f54391d3e35c.png)

### Database

* [Airtable](https://airtable.com/) voor het formulier en opslag van alle data.
  - Reden: ze hebben een royaal gratis plan, en je krijgt een heel toegankelijke REST API erbij. En je kan in het gratis plan integreren met Google om namens een GMail adres een email eruit te sturen.
  - Alternatief: Google Spreadsheet + Google Forms
    - Pros: gratis zonder limiet op aantal records, minder "vervelende" branding
    - Cons: de API is een stuk ingewikkelder. (Niet per se slechter, maar veel meer werk), en voor zover ik weet kan je niet een custom email automatisch wegsturen

### Automatisering

* [Airtable](https://airtable.com/) gebruikt integratie met GMail om via een Automation een email te versturen na het toevoegen van een record

* [GMail](https://mail.google.com) voor het versturen van de e-mails

* [Integromat](https://www.integromat.com) voor het autmatiseren van de geocoding en het bevestigen van emailadressen
  - Reden: hebben een prima gratis plan dat voorlopig voldoende aanmeldingen kan afhandelen. En een sexy visuele interface, en een eenvoudig te begrijpen set "functies" waarmee je enorm veel kan, maar die niet ingewikkelder is dan Excel.
  - Alternatief: Zapier
    - Pros: veel breder support, go-to oplossing voor de meeste gevallen
    - Cons: kan ons niet faciliteren op gratis plan, visueel ingewikkelder, minder aanpasbaar
  - Alternatief: IFTTT
    - Cons: weinig ervaring mee

* [Nominatim](https://www.nominatim.org) – de live API voor OpenStreetsMap, voor het geocoden van postcodes in Nederland.
  - Reden: Gratis.
  - Alternatief: Google Maps API. Kost geld.

### De kaart

* [Cloudflare](https://www.cloudflare.com) - op dit moment alleen voor workers. 
  - Ik heb daar een worker staan die van Airtable alle records ophaalt, de coördinaten eruit vist, en teruggeeft. Zodoende kan een bezoeker geen privacygevoelige informatie zien, én geen Airtable API key. (Airtable zelf zou dit kunnen doen op een betaald plan)

* [OpenStreetsMap](https://www.openstreetmap.org/) voor het kaartmateriaal

* [leaflet.js](https://leafletjs.com/) - voor het renderen en tekenen op een OpenStreetsMap kaart

## Tools voor contributors

* [Passbolt](https://passbolt.pelle.codes) - Om de kosten laag te houden, heb ik een self-hosted password manager geïnstalleerd op een van mijn servers, die toestaat alle benodigde login-data op te slaan en te delen met het hele team, zodoende hoeven we niet meerdere gebruikers aan te maken.