# Breek het web
## Afbeeldingen :shipit:
### problemen met images op het web
- Ze kunnen uit staan door een of andere reden
- Ze kunnen langzaam laden.
### Waarom afbeeldingen uit kunnen staan?
_**Uitgeschakeld in de instellingen**_

Als het zo is dat op alle websites geen plaatjes te zien zijn in de browser, dan is de browser waarschijnlijk geconfigureerd om helemaal geen plaatjes te laten zien. Dit kan je testen door te switchen naar een andere browser, of door te checken in je browser settings te checken of images toe gelaten worden. 

Als dit niet door een of andere reden perongeluk is gegaan, kan het uitzetten van images er voor zorgen dat het browsen van het internet sneller wordt. Want je hoeft niet steeds plaatjes te downloaden en te renderen. Wij hier in in Nederland kunnen ons dat waarschijnlijk niet voorstellen, maar er zijn delen van de wereld waar het internet zo langzaam is, dat dit een goede optie is voor het verhogen van je internet. 

_**Design of fetching issue**_

Als plaatjes alleen op sommige sites niet te zien zijn, kan het komen door een fout tijdens het ophalen van de image of door een design fout van de developer. Deze problemen kunnen veroorzaakt worden door adblockers, beveiligingsprogramma's, of ISP's die plaatjes blocken.  

Het meest voorkomende probleem is dat het plaatje niet meer is waar het gehost werd. Als de site nu het plaatje wilt ophalen om het te renderen, krijg je een x image. Ook is het mogelijk dat de developer van de site, tijdens het invullen van de image URL een fout maakt. 

### Hoe kan je dat testen wat een gebruiker ziet als plaatjes geblocked zijn?
De hoofd manier om dit te simuleren is door het weergeven van afbeeldingen uit te zetten in instellingen van je browser. Of door een browser extensie te downloaden die afbeeldingen blokkeert.

### Voorbeeld Afbeeldingen
Ik test wat er gebeurt als je geen afbeeldingen ziet, door het weergeven van images uit te zetten in de settings van de chrome browser. Daarna ga op pinterest om te kijken wat een gebruiker dan ervaart. 

_**Pinterest no Images**_

Als de plaatjes op de pinterest site uit staan, kan je nog steeds heel goed door de site navigeren. Alleen zijn de plaatjes, waar pinterest om draaid, niet meer zichtbaar. Wel zijn de blokken waar de plaatjes normaal instaan zichtbaar en gevuld met mooie kleurtjes, dus het is niet een witte lelijke pagina net "broken image" icoontjes.
Alhoewel de plaatjes niet meer zichtbaar zijn, zijn de gifjes van reclames nog wel te zien.

_**Youtube no thumbnail**_

Als de images op een Youtube pagina uit staan, is de site ook nog goed te gebruiken alleen zijn alle thumbnails van de videos niet zichtbaar. Dit maakt het klikken van een video minder aantrekkelijk, omdat er geen interessante lok foto's meer zichtbaar zijn. Ook zijn de fotos van de gebruikers niet meer te zien, maar dat is niet een heel groot probleem.

## Breedband internet :hourglass:
_**Problemen met breedband**_
- minder geduld
- langzaam
- ISP kan data blokkeren

_**Redenen waarom slecht internet kan onstaan**_

Langzaam internet kan worden veroorzaakt door: te veel gebruikers in je huis, te veel gebruikers in jouw buurt(als je de zelfde provider hebt), als jouw data op is, slecht wifi signaal en of oude apparaten. 

_**Gevolgen slecht internet**_

Dit zorgt ervoor dat je internet ervaring veel slechter wordt, want het laden van data duurt heel lang. Dit kan er zelfs voor zorgen dat bepaalde sites niet te gebruiken zijn, omdat ze te veel data gebruiken. Dit ga ik testen voor mijn internet te vetragen en youtube en netflix te gebruiken.

_**Hoe kan klant langzaam internet verhelpen**_

Het verhelpen van langzaam internet hangt af van de reden waarom jouw internet langzaam is. 
Als het komt door het internet gebruik in jouw huis, moet je kijken of het mogelijk is om je data plan te verhogen. Als dat niet kan, moet je het internet gebruik in jouw huis gaan verdelen.

Als het komt door het internet gebruik in de buurt, zou je kunnen switchen naar een andere ISP of internet gebruiken tijdens dal uren.

Als jouw langzame internet komt omdat je data op is, zijn de opties die je hebt binnen je data plan blijven, door sites of applicaties die veel data nodig hebben te mijden. Of door je data plan te verhogen.

Als je internet langzaam is door een slecht signaal, kan je kijken om je internet te verhogen door je router te verplaatsen en te plaatsen op een centrale plek. Hierdoor is het dichtbij iedereen die gebruik wilt maken van het internet.<br>
Een andere optie is een router te kopen waarvan de range groter is, of je kan een signaal versterker kopen.

Als je slechte signaal komt door outdated apparaten, is het misschien tijd om het apparaat dat je gebruikt, of de router te vervangen.

_**Hoe kan developer rekening houden met langzaam internet**_
- Minimalistisch met de designs
- Twee websites creeeren, een voor langzaam en een voor snel internet
- Responsive designen. detecteer langzaam internet en filter de content die veel bandwidth nodig heeft weg.<br>

_**Redenen waarom slecht internet kan ontstaan**_<br>
Je kan langzaam internet testen door gebruik te maken van de browser devtool. De browser die ik gebruik is de chrome browser, die maakt het mogelijk om de internet snelheid te verlagen naar 3g.

### testen 
_**youtube**_-
Als ik de snelheid van de browser op 3g-slow zet, wordt de site natuurlijk een stuk langzamer, maar niet zo langzaam dat het niet meer te gebruiken is. Wel moeten de videos nu afgespeeld worden in 144p, inplaats van 1080 tot 720p. Want op 720p of hoger duur het laden van de videos veel te lang.

_**Netflix**_-
Door het internet te verlagen naar 3g-slow en op netflix de ervaring the testen, ben ik erachter gekomen dat het nog te doen is. Videos speelde normaal af en scrollen door de site deed het ook naar behoren. Alleen duurde het laden van videos, net als bij youtube, wat langer. Ook werd er minder van de video geladen tijdens het afspelen.
## Bronnen
### Afbeeldingen
* [Waarom plaatjes niet werken](https://www.computerhope.com/issues/ch000813.htm)
* [Waarom je plaatjes uit zou zetten](https://www.maketecheasier.com/disabling-images-in-browser/)
### Breedband
* [Langzaam internet oorzaken en oplossingen](https://www.highspeedinternet.com/resources/why-is-my-internet-so-slow)
* [develop for slow internet](https://www.wholegraindigital.com/blog/design-for-train-internet/)
* [Ervaar dailup internet](http://www.56k-emulator.co.uk/?url=https://www.youtube.nl)
