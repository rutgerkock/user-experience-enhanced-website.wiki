# Refactoren

Ik heb vooral aan mijn CSS gewerkt, mijn EJS code en mijn Node code was al erg overzichtelijk. Mijn CSS was erg rommelig. De dingen die ik heb gedaan is bovenin mijn bestand alle generieke CSS, en daarna op volgorde per element de andere CSS. Maar wat betreft de EJS code heb ik duplicaten weggehaald in mijn caroussel element, bij invullen van de specifieke waardes per element.

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Poppins', sans-serif;
    scroll-behavior: smooth;
}

:root {
    --primary-accent-color: #0064c8;
    --primary-background-color: #f6f6f6;
    --primary-dark-color: #222222;
    --primary-light-color: #ffffff;
    --primary-button-color: #efefef;
    --secondary-button-color: #e5e5e5;

}

h1 {
    font-size: 2em;
    font-weight: bold;
    color: var(--primary-dark-color);
}

h2 {
    font-size: 2em;
    font-weight: bold;
    line-height: 1.5em;
    color: var(--primary-dark-color);
}
```
Voorheen had ik hier meer tekst en button-content die helemaal niet specifiek is per carrousel, dit heb ik weggehaald.

```html
        <%- include('./partials/section.ejs', { 
            data: data, 
            item: 'cd', 
            listClass: 'cd_lijst', 
            scrollAmount: 200,           
            title: 'Jouw recent beluisterde: ',
            title_span: "CD's",
            description: "Deze CD's heb je toegevoegd aan jouw luisterlijst en wil je ooit nog luisteren!",
            linkText: 'Bekijk Luisterlijst' }) %>
    </article>
```


# Like button
Ik heb de like-button verwerkt in mijn carrousel component, zodat ik hem gemakkelijk kan hergebruiken. De basisfuncties werken in HTML en de button wordt mooier/prettiger om te gebruiken door het gebruik van CSS en er komt extra feedback met JS. Ik gebruik een SVG element om via de CSS de kleur te kunnen veranderen. Zie 

```
.heart-button:hover svg {
    fill: #f00; 
    transform: scale(1.2); 
}
```

```
<button onclick="console.log('itemId:', '<%= filteredItem.id %>'); addToFavorites('<%= filteredItem.id %>'); alert('Item successfully added to favorites!');" type="button" class="heart-button">
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24">
        <path class="filled" d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5c0-2.5 2.02-4.5 4.5-4.5 1.74 0 3.29.99 4.5 2.45C13.21 4.49 14.76 3.5 16.5 3.5 18.98 3.5 22 5.5 22 8.5c0 3.78-3.4 6.86-8.55 11.53L12 21.35z"/>
        <path d="M0 0h24v24H0z" fill="none"/>
    </svg>
</button>

```

De button is verrijkt door het gebruiken van een alert in JS, die een melding kan geven om de gebruiker te voorzien van extra feedback.

De knop functioneert met minimale vereisten, wordt steeds prettiger om te gebruiken en voorziet de gebruiker in meerdere lagen van feedback wanneer mogelijk.
