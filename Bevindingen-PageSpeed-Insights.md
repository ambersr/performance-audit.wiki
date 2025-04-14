# PageSpeed Insights

Ook met PageSpeed heb ik de website van Broese geanalyseerd op laattijd. Hieronder de resultaten op mobiel en desktop. In het tabel geef overzichtelijk de verschillen weer tussen de resultaten van een LightSpeed en Pagespeed test met uiteindelijk een conclusie.

## Mobile

<img width="1467" alt="image" src="https://github.com/user-attachments/assets/791a0b5d-63b0-4a67-ad9c-abe4041ff433" />

## Desktop

<img width="1469" alt="image" src="https://github.com/user-attachments/assets/6f3769cd-8296-408e-acd0-8363be7a35b1" />

### Conclusie verschil Lighthouse en PageSpeed

#### Mobile

| **Aspect** | **Lighthouse** | **PageSpeed** | **Opmerking** |
|------------|----------------|---------------|----------------|
| Score | 53 | 41 | Klein verschil, maar Lighthouse iets hoger |
| LCP | Beter | Slechter | PageSpeed geeft langere LCP-tijd aan |
| Netwerkpayload | Iets kleiner | Groter | Grotere payload verlaagt PageSpeed-score |

#### Desktop

| **Aspect** | **Lighthouse** | **PageSpeed** | **Opmerking** |
|------------|----------------|---------------|----------------|
| Score | 61 | 53 | Lighthouse scoort beter |
| JavaScript-uitvoering | Beter geoptimaliseerd | Langere taken en onbenutte JS | PageSpeed wordt hierdoor vertraagd |
| LCP | Slechter | Beter | PageSpeed laadt grootste content sneller |
| Netwerkpayload | Groter | Kleiner | PageSpeed is efficiënter qua datagrootte |

**Algemene conclusie:**
<br>
Lightspeed en PageSpeed geven vergelijkbare scores, maar de verschillen komen vooral door hoe ze meten. Lightspeed scoort vaak iets hoger doordat het beter omgaat met JavaScript- en afbeeldingsoptimalisatie. PageSpeed laat juist betere resultaten zien op het gebied van LCP en netwerkgrootte, maar krijgt een lagere score door lange taken op de hoofdthread en onbenutte code.