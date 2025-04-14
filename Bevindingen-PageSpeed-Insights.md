# PageSpeed Insights

## Mobile

<img width="1467" alt="image" src="https://github.com/user-attachments/assets/791a0b5d-63b0-4a67-ad9c-abe4041ff433" />

## Desktop

<img width="1469" alt="image" src="https://github.com/user-attachments/assets/6f3769cd-8296-408e-acd0-8363be7a35b1" />

### Conclusie verschil Lighthouse en PageSpeed

**Mobile**
- Score verschilt niet veel. Lighthouse: 53 & PageSpeed: 41
- Het grootste verschil tussen de metingen is de LCP-tijd. PageSpeed geeft aan dat het veel langer duurt om de belangrijkste inhoud weer te geven, wat de score verlaagt.
- De totale netwerkpayload is iets groter in PageSpeed, wat de prestaties kan verlagen.

**Desktop**
- Score verschilt ook niet veel. Lighthouse: 61 & PageSpeed: 53
- PageSpeed heeft een lagere score door lange taken op de primaire thread en onbenut JavaScript, wat de prestaties vertraagt.
- Lightspeed heeft een hogere score doordat het beter geoptimaliseerd is op het gebied van JavaScript-uitvoering en afbeeldingsoptimalisatie, ondanks een slechtere LCP en grotere netwerkpayload.
- PageSpeed presteert beter op LCP (snellere laadtijd van de grootste content) en heeft een kleinere netwerkpayload, wat de prestaties in die gebieden verbetert.

**Algemene conclusie:**
<br>
Lightspeed en PageSpeed geven vergelijkbare scores, maar de verschillen komen vooral door hoe ze meten. Lightspeed scoort vaak iets hoger doordat het beter omgaat met JavaScript- en afbeeldingsoptimalisatie. PageSpeed laat juist betere resultaten zien op het gebied van LCP en netwerkgrootte, maar krijgt een lagere score door lange taken op de hoofdthread en onbenutte code.