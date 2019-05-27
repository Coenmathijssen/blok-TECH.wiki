# Week 4 exercises

## Code editor
Ik heb gekozen voor Sublime Text als code editor. Ik heb deze al een tijdje in gebruik en vindt het een erg comfortabele code editor. De interface is fijn en begrijpelijk ingedeeld en heeft veel opties. Zoals live view, handige selecteer opties, multiple cursors, etc. De editor is gemakkelijk je eigen te maken, door het activeren van een thema uit de talloze opties. Ik heb het 'City lights blue theme' geïnstalleerd om de kleuren eigen te maken.  Ook werken de gebruikelijke extensies zoals Emmet erop. Kortom, het doet niet onder voor de andere editors die ik heb onderzocht. De editors zoals VS code en Atom hadden soortgelijke functies en zijn ook fijn in gebruik. Zoals ook bijvoorbeeld het splitten van schermen, find and replace, auto-completion, en de bovengenoemde. Desondanks lijken deze editors zodanig op elkaar dat ik (nog) geen reden zie om naar een andere editor te switchen.

## Linter
De meestgebruikte linter van Sublime Text is SublimeLinter. Dit is een van de packages die worden aangeboden onder de linters. Voor elke taal is een individuele extensie van SublimeLinter te installeren. De Linter is enigszins moeilijk aan te passen, maar met de documentatie kom je er wel uit. De linter is desondanks goed aanpasbaar en werkt fijn met specifieke en behulpzame foutmeldingen en waarschuwingen. 

## Extensions
Ik heb een aantal extensions geïnstalleerd die erg handig zijn in gebruik. Zoals het welbekende Emmet, waarmee HTML razendsnel in elkaar gezet kan worden. Ook heb ik extensions zoals SASS (een CSS waarmee dingen mogelijk worden zoals het nesten van CSS, globale variabelen aan CSS code meegeven, het importen van andere CSS bestanden, mixins (soort variabelen) te gebruiken voor alle verschillende prefixes, en nog meer) , babel (een compiler), Git (het gebruik van git in de editor), terminal (het kunnen gebruiken van de terminal in de editor, liveview (het live weergeven en kunnen aanpassen van code), GitGutter (in je editor kunnen zien welke bestanden zijn geüpload, wanneer, door wie en welke commit messages erbij stond. Dit is een handig overzicht in kleurcodes naast de 
filenames).

## Usability test 
Voor de usability test ga ik een aantal taken voorleggen die een klasgenoot moet uitvoeren. Hierbij ga ik het gedrag van mijn klasgenoot en de aanrakingen op het scherm vastleggen om erachter te komen of er nog iteraties doorgevoerd moeten worden in het statische prototype. Vervolgens kan ik deze doorvoeren in mijn ontwerp.

#### 1. Doel van de test
- Snapt de gebruiker wat de app doet?
- Kan de gebruiker zijn berichten en matches vinden?
- Kan de gebruiker makkelijk wijzigen wie hij zelf is en wie hij zoekt?

#### 2. Aannames gebruikers
Ik denk dat de connectie tussen de onderste menubalk en de bovenste menubalk niet goed wordt gemaakt. Daarnaast denk ik dat de gebruiker niet door heeft dat er een verband is tussen deze twee. Ook denk ik dat de gebruiker moeite gaat hebben met zijn profiel wijzigen.

#### 3. Onderzoeksvragen
- Welk gevoel krijgt de gebruiker bij de app?
- Voor wie denkt de gebruiker dat de app is bedoeld?
- Zijn er irritaties / verbeteringen waar de gebruiker aan kan denken?
- Is alles logisch ingedeeld voor de gebruiker?

#### 4.1 Hoe ziet het model er uit? Beschrijf applicatie.
I'm down is een dating app voor mensen met een mentale of fysieke beperking. Met de app kan gezocht worden naar liefde, vriendschap of een community. De app matcht jouw persoonlijkheid met dat van een ander door middel van een questionnaire en een karaktertest. Met de app kan je chatten, maar ook video's sturen, gifjes sturen en videobellen.

#### 4.2 Hoe ziet de onderzoeksomgeving eruit?
Rustige omgeving, goed verlicht, veel tijd.

#### 4.3 Wie zijn de testpersonen? 
Ik heb mijn usability test uitgevoerd bij Lars, Kevin en Olaf van TECH 4. Dit zijn allemaal technisch aangelegde personen en zijn allemaal op zoek naar een nieuwe liefde.


#### 5. Scenario en vragen
_Stel je even voor: jij bent iemand met een beperking. Jij bent opzoek naar vriendschap, zowel liefde. Je hebt deze app net geïnstalleerd om te bekijken of dit iets is wat je verder kan helpen._ 

**_Ik wil deze persoon liken, hoe doe ik dat?_**

**_Deze persoon heeft jou vervolgens terug geliked, hoe chat ik met diegene?_**

**_Hoe bekijk ik mijn matches?_** 

**_Hoe kan ik mijn matches videobellen?_**

**_Hoe pas ik mijn persoonlijke informatie aan en naar wie ik op zoek ben?_**

#### 6. Conclusies: bbelangrijke feedback die ik eruit heb gehaald
- Het is aanstootgevend om de beperking 'de ziekte van...' te noemen, dit mag vriendelijker.
- De tekst van de navigatiebalk bovenin het scherm moet iets groter. Één testpersoon dacht op het eerste gezicht dat er alleen een onderste navigatiebalk was.
- De algehele flow van de webapp is logisch en alle testpersonen wisten in korte tijd de verschillende schermen te vinden om een taak uit te voeren.
- De videobelfunctie staat logisch bij de chatgesprekken.
- Het verticale swipen is onlogisch en wordt in de praktijk vrijwel nooit toegepast. Dit verwart de gebruikers. Het swipen door de verschillende matches moet dus horizontaal gebeuren.

## Requirements list met behulp van de MoSCoW-methode

#### Must haves
- De functionaliteit om een persoon te blokkeren/de-blokkeren bij de detailpagina van zijn/haar account. Dit omdat andere gebruikers iemand kunnen benaderen met verkeerde bedoelingen. Het moet dus mogelijk zijn om met een toggle al het contact over en weer te blokkeren.
- Bij het invullen van jouw ideale match is het belangrijk dat de gebruiker kan aangeven naar welke beperking(en) hij/zij zoekt. Dit zal gaan werken in de vorm van een dropdown met alfabetisch georganiseerde beperkingen. Wellicht kan hier ook een zoekfunctie in verwerkt worden. Het aangeven hiervan zal niet verplicht worden. Dit is een USP waardoor deze doelgroep mijn app gaat gebruiken. Daarom is het ook noodzakelijk dat je kan filteren op beperking.

#### Should haves
- Met een karaktermatch is de kans op een succesvolle match een stuk groter. Daarom zou het erg fijn zijn om deze feature in mijn webapp te verwerken. In je profiel kan je aangeven naar wie je op zoek bent en wie jij zelf bent. Dit zullen twee formulieren zijn met de basic informatie. Maar je zult ook karaktereigenschappen moeten aangeven, zoals of je introvert of extrovert bent. Naar aanleiding van deze eigenschappen zul je matchende profielen tegenkomen.
- Mijn gebruikersgroep heeft een beperking en daardoor zal een groot aantal gebruikers moeite hebben met foutloos typen. Daarom is een autocorrect functie binnen de gesprekken een goed idee. Het vermindert frustratie bij een hoop gebruikers en zorgt voor vloeiende communicatie. Deze autocorrect zal constant een aantal woorden als suggestie geven als volgende woord en fout getypte woorden automatisch corrigeren.
- Uit mijn onderzoek kwam voort dat een groot deel van mijn gebruikersgroep niet alleen op zoek gaat naar liefdesrelaties, maar ook naar vriendschappen en community's. Daarom zou het goed zijn als mijn app een apart scherm heeft waarbij alle actieve community chats in een lijst staan met een mogelijkheid om verschillende community's te zoeken / creëeren.

#### Could haves
- Uit mijn onderzoek kwam voort dat mijn doelgroep het liefst niet alleen met tekst wil communiceren. Het is spannender en diverser wanneer er meer vormen van communicatie mogelijk is. Zoals een mogelijkheid tot video's en gifjes te sturen en te videobellen. De app is nog steeds goed bruikbaar zonder deze functies en het is niet de belangrijkste feature van deze app, maar het zou de user experience wel verbeteren.