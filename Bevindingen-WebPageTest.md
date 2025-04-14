# WebPageTest

In de waterfall view is overzichtelijk weergegeven hoe en wanneer welke bron (HTML, JS, CSS etc..) wordt ingeladen op de website. Op deze manier heb ik kunnen analyseren waar mogelijke oorzaken liggen voor een langere laadtijd van de website. 

In het tabel hieronder heb ik de belangrijkste problemen eruit gehaald verklaard aan de hand van de waterfall chart (zie afbeelding onder het tabel).

### Prestatieproblemen volgens Waterfall-analyse

| **Probleem**                            | **Verklaring** |
|----------------------------------------|----------------|
| Lange laadtijd van banner-afbeeldingen | De banner-afbeeldingen op de homepage laden traag en vallen onder het LCP-element. Dit beïnvloedt de Largest Contentful Paint negatief, zoals bevestigd door Lighthouse en PageSpeed. |
| Veel externe scripts (3rd party)       | Externe scripts zoals Google Tag Manager en Google Analytics zorgen voor extra netwerkverkeer en belasten de browser, wat leidt tot langere laadtijden. |
| Late en zware JavaScript-bestanden     | Belangrijke JavaScript-bestanden zoals `main.js` worden pas rond de 18 seconden geladen, wat de Time to Interactive vertraagt en de gebruiker langer laat wachten op een werkende pagina. |

## Waterfall view
<img width="1144" alt="image" src="https://github.com/user-attachments/assets/b781930e-1d0d-4829-b6fc-b03db48b3b66" />