# Lighthouse test

De website van Broese ga ik aan de hand van de Lighthouse Test testen op performance, laadtijd van de website. De bevindingen geef ik hieronder overzichtelijk weer.

## Mobile test

Resultaat: score: 53

### Diagnostics

**Geanalyseerde problemen:**

| Probleem                                             | Betekenis in eigen woorden                                   |
|------------------------------------------------------|--------------------------------------------------------------|
| Geef afbeeldingen het juiste formaat                | Afbeeldingen zijn te groot |
| LCP-element (grootste weergave met content) 6.940 ms  | Het grootste visuele element zorgt voor langere laadtijd |
| Eerste reactietijd van server verkorten             | De server reageert te traag |
| Verkort de JavaScript-uitvoeringstijd               | JavaScript wordt te lang uitgevoerd |
| Primaire threadbewerkingen minimaliseren            | Vermijd zware bewerkingen op de hoofdthread |
| Vermijd een overmatig grote DOM                    | Teveel elementen |
| Verwijder bronnen die de weergave blokkeren          | Bestanden blokkeren de initiële weergave |
| Beperk niet-gebruikte css                           | Er wordt CSS geladen die niet gebruikt wordt |
| Lever statische items met een efficiënt cachebeleid  | Gebruik effectieve browsercache voor bestanden |
| Zorg ervoor dat tekst zichtbaar blijft tijdens het laden van weblettertypen | Zorg dat tekst zichtbaar blijft terwijl lettertypen laden. |
| Voorkomen dat verouderde JavaScript wordt geleverd aan moderne browsers | Gebruik geen verouderde JavaScript-versies voor moderne browsers |
| Beperk niet-gebruikt JavaScript                     | Laad geen JavaScript dat niet wordt gebruikt |
| Vermijd enorme netwerkpayloads                      | De totale bestandsgrootte van netwerkverkeer is te groot |

**Geslaagde controles:**

| Probleem                                                       | Betekenis in eigen woorden                                               |
|----------------------------------------------------------------|------------------------------------------------------------------------|
| Laad afbeeldingen die niet in beeld zijn nog niet              | Laad afbeeldingen pas wanneer ze zichtbaar zijn, om laadtijd te versnellen. |
| Verklein de css                                                 | Maak de CSS kleiner door onnodige regels te verwijderen.                 |
| Verklein JavaScript                                             | Maak de JavaScript kleiner door ongebruikte code te verwijderen.         |
| Codeer afbeeldingen op een efficiënte manier                   | Comprimeer afbeeldingen om bestandsgrootte te verkleinen en sneller te laden. |
| Lever afbeeldingen in moderne indelingen                       | Gebruik nieuwe afbeeldingsformaten (zoals WebP) die kleiner zijn en sneller laden. |
| Zet tekstcompressie aan                                         | Comprimeer tekstbestanden zoals HTML, CSS en JavaScript voor sneller laden. |
| Maak vooraf verbinding met vereiste herkomsten                | Maak alvast verbinding met servers voor snelle data-uitwisseling.        |
| Vermijd meerdere pagina-omleidingen                            | Vermijd onnodige omleidingen tussen pagina's die extra laadtijd veroorzaken. |
| HTTP/2 gebruiken                                               | Gebruik HTTP/2 voor sneller laden door meerdere verzoeken tegelijk te verzenden. |
| Gebruik video-indelingen voor content met animaties            | Gebruik efficiënte videoformaten voor animaties, zoals WebM of MP4.     |
| Dubbele modules verwijderen uit JavaScript-bundels              | Verwijder dubbele modules in JavaScript om bestandsgrootte te verkleinen. |
| Afbeelding voor Grootste weergave met content (LCP) vooraf laden | Laad het grootste zichtbare element (LCP) van de pagina direct in voor snelle weergave. |
| Markeringen en metingen voor gebruikerstiming                  | Meet de laadtijden om te begrijpen hoe snel de pagina presteert voor gebruikers. |
| Resources van derden laden via lazy loading met façades        | Laad bronnen van derden alleen als ze nodig zijn om laadtijden te verbeteren. |
| Afbeelding voor Grootste weergave met content (LCP) is niet geladen met lazy loading | Zorg ervoor dat het grootste element op de pagina (LCP) niet wordt uitgesteld. |
| Gebruikt passieve listeners voor de verbetering van de scrollprestaties | Gebruik passieve event listeners om scrollprestaties te verbeteren. |
| Vermijdt document.write()                                       | Vermijd het gebruik van `document.write()` omdat het de laadtijd kan vertragen. |
| Niet-samengestelde animaties vermijden                         | Vermijd complexe animaties die de prestaties kunnen verminderen.        |
| Afbeeldingselementen hebben expliciete width en height         | Geef afbeeldingen duidelijke afmetingen om te voorkomen dat ze de lay-out verstoren. |
| Bevat een <meta name="viewport">-tag met width of initial-scale | Zorg voor een goede viewport-instelling voor mobiele apparaten.       |
| Pagina heeft herstel van Back-Forward Cache niet voorkomen     | Zorg ervoor dat pagina's snel worden hersteld bij navigeren met de "back" of "forward" knop. |

<img width="1470" alt="image" src="https://github.com/user-attachments/assets/595c706f-518a-4099-83d7-7468ebf2d6d2" />

## Desktop test

Resultaat: score: 65

<img width="1469" alt="image" src="https://github.com/user-attachments/assets/c862cf04-ac2d-463f-ba91-890bcff092ee" />
<img width="738" alt="image" src="https://github.com/user-attachments/assets/46c0f270-7cc1-44c0-8f3f-95de5bce71e6" />

## Conclusie

- De laadtijd van het grootste visuele element (LCP) is beduidend langer op mobiel.
- Op mobiel wordt de DOM met te veel elementen geladen wat de prestaties belemmert.
- Zowel op desktop als mobiel zijn de afbeeldingen te groot, met bestandsgroottes boven de 250 KB en zelfs 1.1 MB voor de banner (slider) afbeeldingen.



