Hier beschrijf ik het bouwproces, ik documenteer conventies en custom properties die we gebruiken voor de site, en daarbij is de huisstijl ook toegelicht.
<br>
Om een gestructureerde css te verkrijgen maken we gebruik van conventies en custom properties, daarnaast kan je ook nesten waardoor je alles duidelijk bij elkaar kan houden.

### CSS nesten
Bij css nesten kan je ervoor zorgen dat je in een keer een heel deel van je css kan 'collapsen' hier een voorbeeld: 
``` CSS 
section.marketplace { 
    & h3 {
        font-family: var(--mainFont);
        font-weight: lighter;
    }


    & h3:focus-within {
        color: var(--tertiaireKleur);
    }
}
```
In dit stukje is te zien dat de h3 in de class 'marketplace' is genest. Dit maakt het overzichtelijker en je treedt minder in herhaling op. Anders zou je telkens weer 'section.marketplace' moeten opschrijven en nu hoeft dat niet. Ook zit de 'h3' in de 'section.marketplace' waardoor je met een klik op de knop de hele css van 'section.marketplace' dicht kan klappen.

### Conventies

Daarnaast maken we gebruik van conventies, om te voorkomen dat alle css er verschillend uit ziet, en zodat je duidelijke structuur hebt. Zo gebruiken we Engelse naamgeving en schrijven we class namen met kebab-case, dus dat er een streepje als spatie staat.

### Custom Properties

Ook maken we gebruik custom properties.
Zo hebben we een :root waar allerlei kleuren in staan;
``` CSS
:root {
    --primaireKleur: #ffffff;
    --secundaireKleur: #0a3250;
    --tertiaireKleur: #46aa64;
    --mainFont: "AvantGardeGothicMedium";
  }
```
Dit is handig omdat we nu op een punt bovenin het css bestand alle kleuren en basis properties hebben staan, zodat het duidelijk en overzichtelijk is en daarbij is het heel makkelijk om aanpassingen te maken, aangezien je nu maar op 1 plek iets hoeft aan te passen wat verder effect op je hele site heeft. Wat werken een stuk efficienter maakt.

Ook in het 'css nesten' voorbeeld zijn het gebruik van custom properties te zien.