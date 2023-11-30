Hier beschrijf ik het bouwproces, ik documenteer conventies en custom properties die we gebruiken voor de site, en daarbij is de huisstijl ook toegelicht.
<br>
Om een gestructureerde css te verkrijgen maken we gebruik van conventies en custom properties, daarnaast kan je ook nesten waardoor je alles duidelijk bij elkaar kan houden.

### CSS nesten
Bij css nesten kan je ervoor zorgen dat je in een keer een heel deel van je css kan 'collapsen' hier een voorbeeld: 
``` CSS 
.marketplace { 
  & {
    display: flex;
    justify-content: center;
    align-items: center;
  }

  & h3 {
    font-family: var(--main-font);
    font-weight: lighter;
  }
}
```
In dit stukje is te zien dat de h3 in de class 'marketplace' is genest. Dit maakt het overzichtelijker en je treedt minder in herhaling op. Anders zou je telkens weer '.marketplace' moeten opschrijven en nu hoeft dat niet. Ook zit de 'h3' in de '.marketplace' waardoor je met een klik op de knop de hele css van '.marketplace' dicht kan klappen.

Nog een voorbeeld:

```CSS 
 nav {
    & h1 {
      margin-right: auto;
    }
  
    & ul {
      display: flex;
      justify-content: space-between;
      align-items: center;
      list-style: none;
    }
```

Deze nav heeft css van regel 147 tot en met regel 184. Dat is best veel en best veel scrollwerk om naar het volgende stukje css te gaan. Doordat ik deze nav heb genest kan ik het volledig sluiten, en ga ik van regel 147 gelijk naar regel 185, naar mijn volgende stukje css. Wat het een stuk overzichtelijker en sneller maakt wanneer ik of mijn teamgenoten met iets anders aan de slag gaan.

### Conventies

Daarnaast maken we gebruik van conventies, om te voorkomen dat alle css er verschillend uit ziet, en zodat je duidelijke structuur hebt. Zo gebruiken we Engelse naamgeving en schrijven we class namen met kebab-case, dus dat er een streepje als spatie staat.

``` HTML
        <div class="hamburger-menu">
``` 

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

Om te zorgen dat we goed weten waar andere mee bezig zijn en waar je dus niet aan moet of hoeft te komen communiceren we dit via whatsapp maar zetten we dit ook als opmerkingen in het bestand waarin we werken;
```CSS
/*
dit moet nog gebeuren voor footer:
- typgografie
- kleuren 
- eventueel aanpassingen gebasseerd op feedback/suggesties 
- streepje onder h4 nog aanpassen
*/
```

ook gebruiken we zulke opmerkingen om aan te geven waar een stuk css begint en eindigt

### Responsive website

Voorheen zijn we telkens begonnen met het bouwen van een website op een desktop scherm, om het daarna te verkleinen naar een telefoon scherm. Deze keer daarentegen zijn we begonnen met mobile first de website bouwen. Hierdoor is het een stuk makkelijker te bedenken wat de belangrijkere dingen zijn die je op telefoon wilt laten zien, en informatie die van minder belang is is bijvoorbeeld wel te zien op een groter, desktop, scherm.

We hebben gebruik gemaakt van verschillende media queries, zodat sommige plaatjes en teksten niet te zien zijn op een mobiel scherm, daarbij is het navigatie systeem anders op mobiel dan op desktop. Zo is er een hamburger menu op mobiel scherm:

![image](https://github.com/koeenm/look-and-feel-corporate-identity/assets/144009715/65e5c4ce-59f5-4f30-aff0-ec617ae043f3)

``` CSS 
/* Basisstijlen voor mobiel */
.hamburger-menu {
  display: block;
}
```

``` CSS
@media screen and (min-width: 630px) {
  /* Verberg het hamburgermenu op tablet/desktop */
  .hamburger-menu {
    display: none;
  }
```

Doordat de minimale schermwijdte op 630px staat, zorgt dit ervoor dat de actie die op het hamburger menu staat pas van toepassing is wanneer de minimale wijdte van het scherm 630px is. Wanneer dit het geval is dan zal het hamburger menu verdwijnen.

Terwijl op desktop dit menu een naast elkaar staand menu is.

![image](https://github.com/koeenm/look-and-feel-corporate-identity/assets/144009715/c83b5cb6-1cfa-4ed8-a7c3-d08e6d8c6caa)

```CSS
  & ul {
    display: none;
  }
```

Het naast elkaar staande menu staat standaar op display: none; wat er voor zorgt dat deze standaard niet te zien is, maar wanneer de scherm wijdte groter is dan 630px is dan zal deze te zien zijn.

Ook verschilt de footer bij verandering van de breedte van het scherm. Op mobiel scherm is alles in de footer onder elkaar gedeeld, maar wanneer je op een groot scherm de website gebruikt, zal de content van de footer over de breedte verspreid zijn.

![image](https://github.com/koeenm/look-and-feel-corporate-identity/assets/144009715/54912d89-589e-477c-b6ba-6d2576796cfe)

![image](https://github.com/koeenm/look-and-feel-corporate-identity/assets/144009715/2568ecd3-76ff-4421-988a-9173fbf995ba)

