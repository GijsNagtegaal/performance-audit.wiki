Ik heb een Lighthouse performance test gedaan om een oppervlakkig inzicht te krijgen van de performance 

# De site die ik heb gekozen

Ik heb gekozen voor [Campline](https://www.campline.nl/), mijn eigen webshop. Deze is gemaakt met Shopify en hier is dus veel in te verbeteren, ik ben erg nieuwsgierig naar wat er precies niet goed en misschien juist wel goed is.

# Mobiele test

<img width="881" height="691" alt="Screenshot 2026-04-13 at 16 01 53" src="https://github.com/user-attachments/assets/712802ee-7cbf-48c3-a402-17f6b7643415" />

## Problemen uit de test

### Improve image delivery

De afbeeldingen zijn te groot en geen webp, de test geeft aan dat de afbeeldingen 50% kleiner kunnen

<img width="698" height="524" alt="Screenshot 2026-04-13 at 16 03 18" src="https://github.com/user-attachments/assets/59c53bc9-6711-4c7e-aba1-390dcdd8a7b3" />


### Forced reflow

Na de css word met javascript de dom aangepast, daardoor moet de hele site opnieuw gepaint worden, in dit geval kost dat 32ms in totaal

<img width="704" height="768" alt="Screenshot 2026-04-13 at 16 04 24" src="https://github.com/user-attachments/assets/1179b73a-8bf7-4cae-bb18-5f0cb6b4e937" />

### Network dependency tree

Er worden teveel preconnects gemaakt, dat heeft geen zin omdat je dan niet de belangrijkste niet meer als eerste doet

<img width="709" height="695" alt="Screenshot 2026-04-13 at 16 05 06" src="https://github.com/user-attachments/assets/81decfa2-0408-4480-b376-0be589a960c9" />

Verder is er een hoop gezeur over teveel javascript, verouderde javascript en te grote payloads.

## Goede dingen uit de test

### Layout shift culprits

Campline.nl heeft 0 layout shifts, dat is een van de belangrijkste dingen dus dat is mooi

### Document request latency

De eerste request naar de verser is goed, dat is aan de kant van Shopify dus die hebben goede en snelle servers

### Optimize DOM size

De dom van de pagina is niet te groot, dit wil je vermijden omdat alles berekend en gepaint moet worden

## Grote verschillen met desktop

## Goede dingen

### Betere performance

<img width="882" height="689" alt="Screenshot 2026-04-13 at 16 19 54" src="https://github.com/user-attachments/assets/299e3b43-13bf-4ecd-85d2-eb5cc7fb4ba3" />

### Javascript execution time is sneller dan op mobiel

### De css is geminified 


