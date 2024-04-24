# Image Performance
Ik kreeg in de Lighthouse Performance test een probleem rondom next-gen image formats die ik niet gebruik.
![image](https://github.com/rutgerkock/user-experience-enhanced-website/assets/114153177/b7912b1c-64ad-4c55-a190-8fa68a228f5d)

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
<img width="615" alt="Screenshot 2024-04-24 at 11 03 53" src="https://github.com/rutgerkock/user-experience-enhanced-website/assets/114153177/79e51dd2-8ef0-457b-85b1-c92ba847d491">
