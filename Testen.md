# Image Performance
## /home
Ik kreeg in de Lighthouse Performance test een probleem rondom next-gen image formats die ik niet gebruik.
<img width="614" alt="Screenshot 2024-04-24 at 11 03 12" src="https://github.com/rutgerkock/user-experience-enhanced-website/assets/114153177/b7912b1c-64ad-4c55-a190-8fa68a228f5d">

Heb dat verholpen met deze code:
```html
<picture>
    <source srcset="https://fdnd-agency.directus.app/assets/<%= filteredItem.afbeelding %>?format=avif" type="image/avif">
    <source srcset="https://fdnd-agency.directus.app/assets/<%= filteredItem.afbeelding %>?format=webp" type="image/webp">
    <img src="https://fdnd-agency.directus.app/assets/<%= filteredItem.afbeelding %>" alt="<%= filteredItem.title %> Image">
</picture>
```

Daarmee gingen mijn image laad tijden naar beneden.
<img width="614" alt="Screenshot 2024-04-24 at 11 03 12" src="https://github.com/rutgerkock/user-experience-enhanced-website/assets/114153177/4895a0a1-32c4-4038-8f12-9da2cd14b03f">
<img width="614" alt="Screenshot 2024-04-24 at 11 03 53" src="https://github.com/rutgerkock/user-experience-enhanced-website/assets/114153177/79e51dd2-8ef0-457b-85b1-c92ba847d491">

## /user_select
Ook op de user-select pagina heb ik de tijden drastisch verbeterd. Ik pas hier ook het formaat van een afbeelding aan, waardoor de afbeelding van bijna 13mb naar 1.1mb gaat.
<img width="614" alt="Screenshot 2024-04-24 at 11 15 09" src="https://github.com/rutgerkock/user-experience-enhanced-website/assets/114153177/de2f431a-421a-4396-a95f-e8be5b2927c3">
<img width="614" alt="Screenshot 2024-04-24 at 11 15 32" src="https://github.com/rutgerkock/user-experience-enhanced-website/assets/114153177/452c63bf-b05b-40f0-bc74-277ca05b6d50">

```html
<picture>
    <source srcset="https://fdnd-agency.directus.app/assets/<%= profile.avatar%> %>?format=avif" media="(max-width: 160px)" type="image/avif">
    <source srcset="https://fdnd-agency.directus.app/assets/<%= profile.avatar%>?format=webp" type="image/webp">
    <img onclick="window.location.href='/home/<%= profile.id %>'"src="https://fdnd-agency.directus.app/assets/<%= profile.avatar%>"/>
</picture>
```

# Lazy loading
Ook heb ik mochten de nieuwere afbeelding formaten niet beschikbaar zijn een lazy-loading functie toegevoegd zodat wanneer de afbeeldingen niet snel geladen kunnen worden, ze ook geen prioriteit hebben.

```html
<picture>
    <source srcset="https://fdnd-agency.directus.app/assets/<%= filteredItem.afbeelding %>?format=avif" type="image/avif">
    <source srcset="https://fdnd-agency.directus.app/assets/<%= filteredItem.afbeelding %>?format=webp" type="image/webp">
    <img loading="lazy" src="https://fdnd-agency.directus.app/assets/<%= filteredItem.afbeelding %>" alt="<%= filteredItem.title %> Image">
</picture>
```


# Progressive enhancement
Tijdens het bouwen heb ik rekening gehouden met dat basisfunctionaliteit altijd functioneert. Mijn pagina's zijn zonder Javascript niet fraai, maar wel bruikbaar, voorheen gebruikte ik bijv. onclick functies voor het wisselen van pagina's, door mijn html een betere structuur te geven heb ik hier <a> elementen van gemaakt waardoor ik nu zonder javascript kan navigeren. 

Als bijv. javascript wel aan staat maar bepaalde functies in CSS niet functioneren, zoals scroll-snap, dan kan de gebruiker nog steeds gebruik maken van elementen doordat ze scrollbaar zijn.


# Feedback 26 april
Geen werkwoorden in URL, in de app.get/post/fetch vertel je al wat ie doet. Denken aan comments in code. Eerst neppe data gebruiken, gaat om dynamische data niet per se om data uit een server. Eerst formulier maken, met neppe data, database kan later. ```<li>``` onclick bijzonder lelijk, die ```<a>```. 
