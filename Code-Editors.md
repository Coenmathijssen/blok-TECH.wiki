# Code editors
Als developer is het kiezen van een goede code editor misschien wel één van de belangrijkste keuzes. Dit is tenslotte de plek waar je als developer al je code gaat schrijven. Het is dus fijn als je als developer goed overweg kan met de juiste editor. Er zijn een groot aantal code editors op de markt. Maar drie populaire zijn:
- Atom
- Visual Studio Code (VS code)
- Sublime Text

In dit hoofdstuk ga ik deze editors onderzoeken om tot een keuze te komen. 

## Atom
![atom-4-logo-png-transparent](https://user-images.githubusercontent.com/43337909/59553460-938e8200-8f95-11e9-9b78-f387bfd8e711.png)
<br></br>
- [website](https://atom.io/)
- Ontwikkelaar: Git
- Platformen: Windows, Linux, OSX
- Prijs: €0,-

Atom werd in 2014 door Git gelanceerd en wordt beschreven als een erg 'hackable' editor. Dit is mede de reden waarom het in korte tijd een populaire editor is geworden. Met Atom is het mogelijk om extra features toe te voegen via packages, die ook allemaal op Github gehost zijn. Er zijn een enorm aantal themes en packages beschikbaar. Een probleem is dat Atom's kale versie vrijwel niks heeft en dat het moeilijk is om in het begin uit te zoeken welke packages je nodig gaat hebben. Een pluspunt van Atom is dat je bestanden kan verslepen en droppen in de tree view. Daarnaast is er een naadloze integratie met Git, doordat de ontwikkelaar dezelfde naam draagt. Een ander groot pluspunt is de enorme aanpasbaarheid van Atom: alle instellingen zijn te overschrijven op een relatief makkelijk manier. Qua snelheid valt Atom af en toe een beetje tegen. Soms is het openen van bestanden en snel wisselen tussen tabs niet volledig smooth, wat in de loop van tijd toch begint te irriteren. Dit is een belangrijk punt voor mij.

## Visual Studio Code
![visualstudio](https://user-images.githubusercontent.com/43337909/59553566-c8e79f80-8f96-11e9-930a-91d6b0434b4b.png)
<br></br>
- [website](https://code.visualstudio.com/)
- Ontwikkelaar: Jon Skinner (afkomstig van Google)
- Platformen: Windows, Linux, OSX
- Prijs: €70,- met een oneindige trial

Met zijn lancering in 2015 is VS code relatief een jonge editor. Het is over het algemeen een krachtige en flexibele cross-platform editor. Net als velen, heeft ook VS Studio een ingebouwde extensie-manager. In deze bibliotheek zijn een aantal duizend extensies beschikbaar. Ondanks dat het op (vrijwel) dezelfde manier gebouwd is als Atom, met gebruik van Electron, node, HTML en CSS, is het een snellere editor en heb je eigenlijk geen last van haperingen. Daarnaast heeft het een fijne debugger mode. Daarnaast heeft het een goede integratie met Git. Ook het aanpassen van thema's, indentation, wrapping, etc. is geen enkel probleem. 

## Sublime Text 3
![sublime](https://user-images.githubusercontent.com/43337909/59553696-daca4200-8f98-11e9-9ede-7b5e7cec7e82.png)
<br></br>
- [website](https://code.visualstudio.com/)
- Ontwikkelaar: Microsoft
- Platformen: Windows, Linux, OSX
- Prijs: €0,-

Sublime werd al in 2007 gelanceerd, dus dat heeft het genoeg tijd gegeven om te ontwikkelen. In een survey van Stackoverflow (2016) kwam deze editor op plek 3 als meest gebruikte editor. Om packages te kunnen installeren, maak je gebruik Sublime Package Control plugin. Sublime Text kent een enorm aantal packages die gemakkelijk geïnstalleerd kunnen worden met een druk op de knop. Een groot voordeel van Sublime Text is dat het heel gemakkelijk is om te zoeken naar een file en tussen verschillende files. Sublime kan razendsnel een stuk code vinden in honderden bestanden: iets wat je regelmatig moet doen als developer. Net zoals bij Atom, wordt de editor pas echt waardevol met de juiste plugins. Het kost enigzins tijd om de juiste linters, syntax highlighting en plugins te installeren, maar daarna hoef je je er geen zorgen meer over te maken. Daarnaast is Sublime erg aanpasbaar via JSON bestanden die allemaal te configureren zijn. Het grote voordeel van Sublime is: het openen, sluiten, zoeken, etc. is enorm snel. 


## Wat heb ik gekozen?
Elke editor heeft zijn voor- en nadelen, maar over het algemeen zijn ze heel vergelijkbaar. Ik heb uiteindelijk gekozen voor Sublime Text als code editor. Ik heb deze al een tijdje in gebruik en vindt het een erg comfortabele code editor. De interface is fijn en begrijpelijk ingedeeld en heeft veel opties. Zoals live view, handige selecteer opties, multiple cursors, etc. De editor is gemakkelijk je eigen te maken, door het activeren van een thema uit de talloze opties. Ook werken de gebruikelijke extensies zoals Emmet erop. Kortom, het doet niet onder voor de andere editors die ik heb onderzocht. Daarnaast is de editor bliksemsnel. De editors zoals VS code en Atom hadden soortgelijke functies en zijn ook fijn in gebruik. Zoals ook bijvoorbeeld het splitten van schermen, find and replace, auto-completion, en de bovengenoemde. Desondanks lijken deze editors zodanig op elkaar dat ik (nog) geen reden zie om naar een andere editor te switchen.

### Thema van de editor
Na het proberen van een aantal thema's is mijn keuze uiteindelijk gevallen op het 'City Lights blue theme'. Ik vind de blauwe toon in combinatie met de zwarte achtergrond erg prettig lezen en de syntax highlighting is duidelijk en overzichtelijk. Kleurcombinaties van andere thema's bleken na een dag gebruik toch minder prettig voor het oog dan deze. Maar met de enorme hoeveelheid thema's, zal ik binnenkort weer overstappen op iets anders.
<img width="1000" alt="Screenshot 2019-06-15 at 18 32 08" src="https://user-images.githubusercontent.com/43337909/59553881-fbe06200-8f9b-11e9-9ca6-665434e0f1b4.png">

### Packages 
Na het installeren van een aantal packages, werd de editor een stuk fijner in gebruik. Ik ben nog lang niet klaar met het uitproberen en installeren van editors, maar deze zijn in ieder geval een must. 
- A file icon: icoontjes bij de verschillende soorten files in je file tree. Zorgt voor een stuk meer overzicht.
- AutoFileName: autocompletes bestandnamen
- Emmet: hiermee kun je razendsnel HTML code schrijven met afkortingen
- GitGutter: hiermee kun je git diff's zien in gutter
- GitSavvy: naadloze integratie met Git
- Gutter Color: laat leuren zien bij de gutters wanneer dit relevant is.
- LiveReload: zorgt ervoor dat bestanden direct herladen in de browser
- SASS: Syntax plugin
- SCSS compiler: compiler van de SCSS bestanden
- SidebarEnhancements: toevoegingen aan de sidebar (bestanden, folders)
- SublimeLinter: linter frame voor Sublime
<br></br>
<img width="603" alt="Screenshot 2019-06-16 at 13 22 43" src="https://user-images.githubusercontent.com/43337909/59563422-37ca0480-903a-11e9-9a80-bc6c70a8c785.png">

#### Bronnen
- [Atom](https://atom.io/)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Sublime Text](https://www.sublimetext.com/)
- [Code Academy](https://news.codecademy.com/visual-studio-code-sublime-text/)
- [Code Mentor](https://www.codementor.io/mattgoldspink/best-text-editor-atom-sublime-vim-visual-studio-code-du10872i7)