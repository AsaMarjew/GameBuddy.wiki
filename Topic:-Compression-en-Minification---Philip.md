# Compression en Minification

## Compression
Compression is het kleiner maken van bestandsgrootte. Het gebruiken van compressed files is belangrijk voor meerdere redenen. Hoe kleiner de files die je ontvangt, hoe minder data opslag je nodig hebt. Dit is vooral belangrijk voor grote webapps met veel dataverkeer maar andersom, voor de gebruiker, is het ook nuttig. Vooral voor gebruikers met minder goed internet is het fijn als images niet hun originele 4k resolutie hebben wanneer ze maar in 100x100 pixels worden laten zien als profielfoto. Compressie zorgt dus voor minder dataopslag en snellere laadtijden.

### Compression voor GameBuddy
Inmiddels is image compression zeer geanvanceerd. Er zijn verscheidene ingewikkelde compressie methoden waarvan meestal meerderen tegelijk op één image worden toegepast. Gelukkig zijn er libraries met allerlei opties die je kan gebruiken, zoals Browser Image Compression op npm en Compressor.js waar je compressie kwan tweaken zoals je zelf wil.

Deze libraries werken goed, na de demo te hebben geprobeerd, en zijn dus ook goede keuzes voor het project. Echter vind ik image compressie interessant en wil liever zelf gaan kijken wat ik kan doen om filesize kleiner te maken in plaats van deze libraries te gebuiken. Documentatie van libraries lezen ga ik nog vaak genoeg doen dus hier leer ik meer van. 

### Aanpak
Er zijn twee makkelijke manieren van compressie voor images. De eerste is het aantal pixels omlaag halen en de tweede is converteren naar .JPEG. De eerste stap is de geüploade image pakken, een nieuwe image aanmaken waar je de width en height van verkleind, vervolgens zorg je dat de src een jpeg heeft in plaats van een ander bestandsnaam, deze nieuwe src kan de db in.

### JPEG
JPEG is een bestandstype dat compressie uitvoert op afbeeldingen.    
 

## Minification
Minification is vergelijkbaar met compressie, maar niet helemaal hetzelfde omdat bij minification geen extra stap, zoals decompression, nodig is om hetzelfde resultaat als de originele versie te krijgen. Minification is het verwijderen van alle onnodige karakters in code zonder de functionaliteit te veranderen. Dit zijn dingen als whitespaces, new lines en comments, maar ook code herschrijven in shorthand. Met minification is de bestandsgrootte van de code kleiner, waardoor gebruikers het sneller kunnen laden in hun browser.

## Bronnen
- Minification (programming). (2021, 7 mei). In Wikipedia. https://en.wikipedia.org/wiki/Minification_(programming)
- Fengyuan, C. (2018). Compressor.js. Github. https://fengyuanchen.github.io/compressorjs/
- CWL, D. (2021, 6 januari). npm: browser-image-compression. Npm. https://www.npmjs.com/package/browser-image-compression
- Leo Isikdogan. (2018, 1 augustus). How Image Compression Works [Video]. YouTube. https://www.youtube.com/watch?v=Ba89cI9eIg8&ab_channel=LeoIsikdogan
- Codú Community. (2020, 1 juli). Compress Images Before Uploading for Performance | JavaScript [Video]. YouTube. https://www.youtube.com/watch?v=bXf_UdyDzSA&ab_channel=Cod%C3%BACommunity