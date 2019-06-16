# Onderzoek naar de juiste linter
## Wat zijn linters?
Een linter is een programma dat verifieert of een programmeur zijn code heeft geschreven volgens de richtlijnen die het programma of hijzelf (met configuratie) opstellen. De code kan op verschillende momenten worden geanalyseerd: in de text editor tijdens het schrijven, bij het compilen van de code, etc. Een linter kan foutmeldingen geven voor code die verkeerd is geschreven en niet zal werken, maar ook waarschuwingen voor code die beter of mooier geschreven had kunnen worden. Dit zijn stilistische fouten. Een linter is essentieel bij het schrijven van goede en consistente code. Bovendien is het erg handig als een groot gedeelte van fouten in code vooraf wordt aangegeven, in plaats van de developer die zelfstandig opzoek moet gaan naar de fout.

Om de beste linter te vinden, ga ik de drie meest populaire linters onderzoeken. Deze zijn:
- JSLint
- JSHint
- ESLint

## JSLint
![jslint](https://user-images.githubusercontent.com/43337909/59562261-e403ef00-902a-11e9-8bf5-018e25ee8366.gif)
<br></br>
JSlint is de oudste linter van de drie; deze is gemaakt in 2002 door Douglas Crockford om de goede stukken van Javascript (naar zijn mening) af te dwingen. Het is makkelijk te installeren en werkt direct. Nadeel is dat het niet aanpasbaar of uit te breiden is met andere extensies. Veel features kan je niet uitzetten en de documentatie is ook lang niet altijd behulpzaam. Deze documentatie is ook aardig verouderd door de jaren heen. De voor- en nadelen op een rijtje:

**Voordelen:**
- Vooraf ingesteld en direct te gebruiken

**Nadelen:**
- Er is geen configuratie file, dus het aanpassen van instellingen kan je vergeten
- Veel regels kunnen niet uitgezet worden
- Je kan niet je eigen regels toevoegen
- Veel van de features staan niet in de documentatie
- Moeilijk te vinden welke regel welke error veroorzaakt
- Zwakke documentatie
- Geen support voor ES6 of React.

## JSHint
![jshint](https://user-images.githubusercontent.com/43337909/59562602-c6d11f80-902e-11e9-917c-9ee90b0018c0.png)
<br></br>
JSHint is de aanpasbare opvolger van JSLint. Je kan elke regel aanpassen/toevoegen in het configuratiebestand. Daarnaast heeft het een goede documentatie voor alle regels en is het makkelijk te integreren in je code editor. Een nadeel is dat je het wel even moet instellen voordat je ermee aan de slag gaat; het is minder ready-to-go dan JSLint. Daarnaast is het, in tegenstelling tot ESLint, moeilijker om uit te vinden welke regels je moet aanpassen om bepaalde foutmeldingen aan of uit te zetten. De voor- en nadelen:

**Voordelen:**
- Bijna alle instellingen zijn aanpasbaar
- Heeft een handige configuratie file
- Support voor veel JS libraries, zoals JQuery, NodeJS, Mocha, etc.
- ES6 Support (basic)
- Hele goede community support

**Nadelen:**
- Moeilijk te zien welke regel welke error veroorzaakt
- Geen support voor eigen geschreven regels
- Geen support voor React
- Heeft twee opties: enforcing (strict) en relaxing (negeert warnings), wat voor verwarring zorgt bij de configuratie.

## ESLint
![eslint](https://user-images.githubusercontent.com/43337909/59562601-c6d11f80-902e-11e9-8898-f55e4652a045.png)
<br></br>
ESLint is de jongste linter van de drie. Het is zeer aanpasbaar, werkt met zelfgeschreven regels, en is makkelijk te installeren in de vorm van plugins. Het geeft beknopte errors, maar geeft altijd aan welke regel de error veroorzaakt. De documentatie is over het algemeen overzichtelijk en logisch ingedeeld. De configuratie instructies zijn echter een klein beetje verwarrend. De documentatie beschrijft wel goed hoe je het integreert met bijvoorbeeld je editor of plugins.

**Voordelen:**
- Flexibel: elke regel kan aan of uit worden gezet en veel regels hebben aanpasbare instellingen
- Erg uitbreidbaar met veel plugins
- Output is goed begrijpbaar
- Je kan je eigen regels toevoegen
- Heeft meer regels dan andere linters
- Beste linter voor ES6 en JSX
- Support voor React
- Regels zijn erg goed gedocumenteerd
- Makkelijk te configureren via een JSON --> makkelijk te delen met teamleden
- Je kan je eigen error logs toevoegen

**Nadelen:**
- Een beetje configuratie is noodzakelijk
- Af en toe enigszins traag

## Conclusie
Als we alles op een rijtje zetten, is ESLint de duidelijke winnaar. Het is het meest aanpasbaar, heeft goede support voor ES6 (waar ik in schrijf), is flexibel, goed gedocumenteerd, etc. Daarom heb ik er voor gekozen om ESLint te gebruiken binnen mijn project. Ik heb deze geïnstalleerd en werkt nu via een package in mijn Sublime Text 3. 

#### Bronnen

- [JSHint](https://jshint.com/)
- [JSLint](https://www.jslint.com/)
- [ESLint](https://eslint.org/)
- [Codeburst](https://codeburst.io/javascript-linting-tools-comparison-ebcb4aa23c49)
- [Sitepoint](https://www.sitepoint.com/comparison-javascript-linting-tools/)
