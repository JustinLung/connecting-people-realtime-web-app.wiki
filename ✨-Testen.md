Tijdens de testfase, hebben wij aantal manieren gebruikt om de applicatie een betere prestatie te geven. Verder hebben wij een aantal dingen getest zoals SEO en caching. 

## 📕 CSS minify
om de CSS te minifyen, hebben wij een aantal packages gebruikt. 
- autoprefixer
- cssnano
- postcss

Met behulp van [🪄 PostCSS](https://postcss.org/), hebben wij de CSS geminified, zodat mijn applicatie sneller werkt. Hierdoor was de snelheid van de applicatie drastisch verbeterd.

## 📒 Compressie
Verder hebben we met behulp van de [🚄 express compression](http://expressjs.com/en/resources/middleware/compression.html) package, een compressie methode gebruikt, omdat het makkelijk te gebruiken was samen met express. Hierdoor worde de downloadbare hoeveelheid gegevens die aan gebruikers worden geleverd vermindert.

### 😺 Caching
We hebben de cache-control methode gebruikt, zodat er niet elke keer een request gedaan wordt naar de server en hierdoor maar om de 5 minuten een request wordt gedaan. 

Na het testen hebben wij de applicatie via [Heroku](https://dashboard.heroku.com/) gedeployed, zodat deze live staat op het internet. Hierdoor kunnen mensen praten over verschillende boeken.

## 📓 Accessibility
De witte tekst op de paarse achtergrond heeft een slecht contrast en de gebruikers lijst bevat geen li-elementen.

### 🔦 Lighthouse
![Schermafbeelding 2022-06-08 185707](https://user-images.githubusercontent.com/69635977/172674022-80437954-5f1f-4128-8570-2092e79c48f7.png)

### 🔍 Contrast Analyser
![Schermafbeelding 2022-06-08 190900](https://user-images.githubusercontent.com/69635977/172676225-253821c5-b16a-4390-9704-c6e82f96bedb.png)




