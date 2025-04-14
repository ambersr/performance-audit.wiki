# WebPageTest

In de waterfall view wordt op een overzichtelijke manier weergegeven hoe en wanneer verschillende bronnen (zoals HTML, JS, CSS, etc.) worden ingeladen op de website. Door deze weergave heb ik de website van Broese kunnen analyseren en mogelijke oorzaken voor de langere laadtijd geïdentificeerd.

In de onderstaande tabel heb ik de belangrijkste problemen toegelicht op basis van de analyse uit de waterfall chart (zie afbeelding onder de tabel).

### Prestatieproblemen volgens Waterfall-analyse

| **Probleem**                            | **Verklaring** |
|----------------------------------------|----------------|
| Lange laadtijd van banner-afbeeldingen | De banner-afbeeldingen op de homepage laden traag en vallen onder het LCP-element. Dit beïnvloedt de Largest Contentful Paint negatief, zoals bevestigd door Lighthouse en PageSpeed. |
| Veel externe scripts (3rd party)       | Externe scripts zoals Google Tag Manager en Google Analytics zorgen voor extra netwerkverkeer en belasten de browser, wat leidt tot langere laadtijden. |
| Late en zware JavaScript-bestanden     | Belangrijke JavaScript-bestanden zoals `main.js` worden pas rond de 18 seconden geladen, wat de Time to Interactive vertraagt en de gebruiker langer laat wachten op een werkende pagina. |

### Conclusie
De Waterfall chart bevestigt de bevindingen uit zowel de Lighthouse-test als de PageSpeed-test. De problemen die tijdens deze tests inzichtelijk werden gebracht, komen duidelijk naar voren in de Waterfall chart.

## Waterfall view
<img width="1144" alt="image" src="https://github.com/user-attachments/assets/b781930e-1d0d-4829-b6fc-b03db48b3b66" />