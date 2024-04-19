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

```html
        <%- include('./partials/section.ejs', { 
            data: data, 
            item: 'book', 
            listClass: 'boeken_lijst', 
            scrollAmount: 200,             
            title: 'Jouw recent bekeken leeslijst: ',
            title_span: "boeken",
            description: "Deze boeken heb je toegevoegd aan jouw leeslijst en wil je ooit nog lezen!",
            linkText: 'Bekijk Leeslijst' }) %>
    </article>
```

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