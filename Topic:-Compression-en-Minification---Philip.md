# Compression en Minification

## Compression
Compression is het kleiner maken van bestandsgrootte. Het gebruiken van compressed files is belangrijk voor meerdere redenen. Hoe kleiner de files die je ontvangt, hoe minder data opslag je nodig hebt. Dit is vooral belangrijk voor grote webapps met veel dataverkeer. Andersom, voor de gebruiker, is het ook belangrijk. Vooral voor gebruikers met minder goed internet is het fijn als images niet hun originele 4k resolutie hebben wanneer ze maar in 200x200 px worden laten zien als profielfoto. Compressie zorgt dus voor minder dataopslag en snellere laadtijden.

### Compression voor GameBuddy
Inmiddels is image compression zeer geanvanceerd. Er zijn verscheidene ingewikkelde compressie methoden waarvan meestal meerderen tegelijk op één image worden toegepast. Color Space Conversion, wat samengaat met Chroma Subsampling en Discrete Cosine Transform gevolgd door nog vele anderen. Gelukkig zijn hier libraries voor die je kan gebruiken, zoals Browser Image Compression op NPM en Compressor.js. 

Deze libraries werken goed, na de demo te hebben geprobeerd en zijn dus ook goede keuzes voor het project. Ik vind image compressie interessant en wil zelf gaan kijken wat ik kan doen om filesize kleiner te maken, deze libraries nemen dat juist uit handen. Ik vind dat dit te verantwoorden valt voor GameBuddy omdat er niet veel media geüpload en geladen wordt op pagina's. Het is niet erg dat images niet zo optimaal compressed zijn als ze hadden kunnen zijn omdat dit qua performance niet zo hard nodig is als webapps waar media een grotere rol speelt.

### Aanpak
De makkelijkste manier om de bestandsgrootte van een afbeelding kleiner te maken is om het aantal pixels te verminderen. Ik ga een stuk code schrijven die het aantal pixels verminderd naar de grootte van de profielfoto's en kijken wat de compressieratio is.      
 

## Minification
Minification is vergelijkbaar met compressie, maar niet helemaal hetzelfde omdat bij minification geen extra stap, zoals decompression, nodig is om hetzelfde resultaat als de originele versie te krijgen. Minification is het verwijderen van alle onnodige karakters in code zonder de functionaliteit te veranderen. Dit zijn dingen als whitespaces, new lines en comments, maar ook code herschrijven in shorthand. Met minification is de bestandsgrootte van de code kleiner, waardoor gebruikers het sneller kunnen laden in hun browser.

## Bronnen
- Minification (programming). (2021, 7 mei). In Wikipedia. https://en.wikipedia.org/wiki/Minification_(programming)
- Fengyuan, C. (2018). Compressor.js. Github. https://fengyuanchen.github.io/compressorjs/
- CWL, D. (2021, 6 januari). npm: browser-image-compression. Npm. https://www.npmjs.com/package/browser-image-compression
- Leo Isikdogan. (2018, 1 augustus). How Image Compression Works [Video]. YouTube. https://www.youtube.com/watch?v=Ba89cI9eIg8&ab_channel=LeoIsikdogan
- Codú Community. (2020, 1 juli). Compress Images Before Uploading for Performance | JavaScript [Video]. YouTube. https://www.youtube.com/watch?v=bXf_UdyDzSA&ab_channel=Cod%C3%BACommunity