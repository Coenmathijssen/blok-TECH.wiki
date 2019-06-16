# Over de terminal
De terminal is voor een developer erg belangrijk. Wanneer je deze goed beheerst en je er comfortabel mee bent, kan dit je werktempo enorm verhogen. De terminal is eigenlijk hetzelfde als je finder en computer in MacOS, alleen heeft het een andere interface. De terminal is een CLI (command line interface). In tegenstelling tot MacOS, dit is namelijk een GUI (Graphical User interface). Het gebruik van een terminal is even wennen, maar met goede beheersing is het essentieel voor een (web)developer. Met de terminal kan je bijvoorbeeld:
- NPM packages installeren
- Door bestanden bewegen, bestanden/mappen aanmaken en verwijderen
- Permissies geven
- programma's installeren met Brew
- Bestanden beheren met Git

Elk besturingssysteem kent een terminal en elke terminal kent een shell. De terminal is het omvattende programma die de shell laat runnen. De shell zorgt ervoor dat er ook werkelijk commando's uitgevoerd kunnen worden en output terug geeft. Ik maak gebruik van OSX en hierbij is de default shell Bash. Dit is overigens ook de default shell voor Linux. Dit komt omdat MacOS onderwater draait op Linux. Naast Bash heb je ook andere shells. Ik ga hier onderzoeken welke shell het beste bij mijn preferenties en niveau past. Ik ga er twee onderzoeken:
- Bash
- ZSH

## Bash
![bash](https://user-images.githubusercontent.com/43337909/59563607-7660be80-903c-11e9-8a66-2b54d54f62fd.png)
<br></br>
Zoals al eerder gezegd, is bash de default shell voor MacOs. De naam staat voor de 'Bourne-again shell'. De shell kwam gelijktijdig met ZSH op de markt: in 1989. Brian Fox wordt gezien als de maker van deze shell. De commands en algemene interactie is vrijwel identitiek aan ZSH. Alleen zijn er een hoop functies die bij Bash ontbreken. 

## ZSH (met oh my zsh)
![zsh](https://user-images.githubusercontent.com/43337909/59563706-dd32a780-903d-11e9-809e-ca504d5ba4ad.jpg)
<br></br>
De ZSH shell, ook wel de Z Shell genoemd, is een populaire shell op MacOs. De eerste versie kwam vrij in 1990 en werd ontwikkeld door Paul Falstad. De ZSH heeft de mogelijkheid om het oh-my-zsh framework te runnen. Dit is een community die third-party plugins en themes aanbied voor de ZSH shell. In 2018 waren hier zo'n 2000 plug-ings en 140 thema's voor. De ZSH shell wordt binnenkort de default shell voor MacOs. Een pluspunt is dat de shell een auto-update functie heeft om alles bij te houden. Hier zijn nog een aantal extra voordelen van de ZSH shell:
- Een uitgebreide auto-complete feature. Met een tab worden commando's of file paths afgemaakt. Dit is heel handig als je niet zeker meer bent van het commando of de juiste bestandsnaam. Dit scheelt veel tijd.
- Het is mogelijk om bestanden te vinden zonder het hele path te typen
- Met ls kan je de bestanden in een bepaalde map op tientallen verschillende manieren weergeven
- Wanneer je een typefout maakt, probeert ZSH te raden wat je waarschijnlijk wou gaan typen en dit weergeven (bij Bash zou je slechts een 'error: command not found' krijgen)
- ZSH is niet gevoelig voor hoofdletters
- Je kan URL's meteen openen door de CMD toets vast te houden
- Er is goede color highlighting voor meer overzicht
- Het is zeer aanpasbaar in looks en performance

## Conclusie
ZSH heeft een hoop features die bash niet heeft. Deze kunnen heel complex worden, maar zelfs voor een beginner is het niet te ontkennen dat er features zijn die de workflow een stuk verbeteren. Daarnaast wordt ZSH binnenkort de default shell, dus het lijkt me goed om er maar meteen aan te wennen. Ik heb dus gekozen om ZSH (met oh-my-zsh) te gebruiken als mijn shell.

### Thema
Na een aantal thema's te hebben geprobeerd kwam ik er toch op uit dat ik het robbyrussell thema het meest prettig vond. Dit heb ik in combinatie met iTem2 en zorgt voor dit resultaat:
<img width="682" alt="Screenshot 2019-06-16 at 14 21 30" src="https://user-images.githubusercontent.com/43337909/59564044-369cd580-9042-11e9-80e6-e3f8bad7972a.png">

#### Bronnen
- [Stack abuse](https://stackabuse.com/zsh-vs-bash/)
- [SunlightMedia](https://sunlightmedia.org/bash-vs-zsh/)
- [Superuser](https://superuser.com/questions/144666/what-is-the-difference-between-shell-console-and-terminal)

