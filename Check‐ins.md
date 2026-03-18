# Check-ins

## 18-02-26
We hebben vandaag in groepsverband een opdracht gemaakt. Deze is nog niet helemaal af, maar de belangrijkste punten staan er. De rest kan morgenochtend nog. Ik had in eerste instantie moeite met Github gebruiken in een team. Dit was al een tijd geleden voor mij en iedereen had andere ideeën over het gebruik van branches. Er waren ook een paar merge conflicten, waaronder eentje waarbij de website een tijdje helemaal kapot was. De communicatie was wel goed, veel van onze ideeën bloeiden samen tot een goede website.

## 19-02-26
Vandaag hebben we een presentatie gegeven over de kennismakingsopdracht. Ik heb het gevoel dat ik nu een beter idee heb van wat mogelijk is in CSS. Ik was blij met het onderwerp dat wij hadden, dit leek mij het meest nuttig. Hierna was een intro van de eindopdracht. Ik heb de Rubik's cube gekozen, omdat ik zelf een kleine verzameling heb, en geïnteresseerd ben in hoe dit in CSS kan werken. Het lijkt me een goede uitdaging. Ik had de check-out met Arvid.

## Weeksamenvatting
Deze week heb ik veel nieuwe properties van CSS geleerd. Dit geeft me een beter beeld van wat mogelijk is in CSS en wat voor cools je er wel niet mee kan doen. Op het feedbackgesprek van vrijdag heb ik mijn idee verteld over dat ik anchor points zou kunnen gebruiken voor de Rubiks cube. Maar dat kan helaas niet, omdat anchor points niet werken op een 3d object. Dus nu moet ik weer wat nieuws bedenken😬

## 04-03-26
Vandaag heb ik de kubus opgebouwd. Ik heb variabele kleuren gegeven aan de zijkanten, zodat ik deze later gemakkelijk thema's kan geven. Na Sanne te hebben gesproken, ga ik mijn Rubik's cube weer omgooien, omdat de manier hoe ik het deed, niet goed te roteren was. Dit staat in de commit van 04-03-26. Ik ga de positionering die ik had weghalen, om opnieuw te beginnen met variabele rotaties. Dit lukte nog niet zo goed, omdat dit zo anders werkt dan wat ik eerst had, ik heb de hele middag het geprobeerd, maar ik ben toch van plan om mijn originele manier van positioning weer toe te passen. Ik had de check-out met Mila. Zij zei dat ik misschien geen binnenste kubus nodig zou hebben, ik ga morgen kijken of het dan wel lukt.

## 05-03-26
Ik was eerst vandaag heel koppig aan het doen, en toch op mijn manier te positioneren en animeren. Dit werkte natuurlijk niet 😥. Uiteindelijk heb ik dus toch maar wel geluisterd naar Sanne. Dit lukte me in eerste instantie ook niet, maar na het nummeren van de kubussen in de Rubiks, ben ik er uiteindelijk wel uitgekomen! De eerste draai staat er nu ook op. En ik heb een leuke transformer modus gemaakt. Ik had de check-out met Rafi.

## Weeksamenvatting
Ik zie het CSS leven volgens Sanne weer zitten 😅, daar ben ik het zelf ook wel mee eens. Ik ga volgende week aan de gang met extra rotaties en style queries. Ook wil ik de typografie cursus volgen voor een coole heading. 

## 11-03-26
Vandaag heb ik de eerste vijf rotaties gemaakt in CSS. Dit werkt op een blokje na. Deze lukt me nog niet met het animeren. Ik heb een cursus over style queries gevolgd. Ik weet nog niet zeker hoe ik deze wil gaan toepassen. Voor translates voor bijv de transformer modus, lijkt mij niet handig, dan moet ik veel dubbele code schrijven. Ik had de check-out met Romy. Ik heb met Sanne een oplossing bedacht voor de rotaties. Ik ga nu per stap, een andere rotation doen, ipv dezelfde property blijft aanpassen.

## 12-03-26
Ik heb vandaag de andere manier van roteren geprobeerd. Ik ben nu tot de 14 rotaties gekomen! Ik wil eigenlijk tot de 16, maar dat gaat me wel snel lukken denk ik. Ik heb ook een idee voor de typografie. Ik wil een soort multiply-layer, zodat de text de tegenovergestelde kleur wordt van de kubus. Ik heb het geprobeerd met een mix-blend-mode, maar dit werkt nog niet. Ik had de check-out met Senna.

## Weeksamenvatting
De rotaties zijn af!! Ik zou nu graag willen dat hij bij de transformer:checked een andere animatie doet. Maar eerst wil ik kijken of ik nog een coole overlay van de tekst kan maken. 

## 17-03-26
Ik heb vandaag onderzoek gedaan naar de mix-blend-mode in CSS. ik merkte dat dit niet deed wat ik voor ogen had, omdat de kubus in een 3D scene staat. Ik had naar aanleiding daarvan, het artikel gelezen van Ana Tudor - Things to Watch Out for When Working with CSS 3D. Ik wilde hiermee een soort omzeiling vinden voor het probleem. Ik was het artikel aandachtig aan het lezen, tot ik opeens een kopje zag met mix-blend-mode, en dat dit dus niet zou werken. Gelukkig kwam ze ook met een oplossing. Voor mij betekende dit dat ik een extra container tussen de H1 en de Rubiks moest zetten, en daarop de mix-blend-mode, perspective, etc. Nu is dat gelukt!! Ik vind het alleen visueel niet echt mooi, dus ik heb het een optie gemaakt met een checkbox. Ik had de check-out met Alisha.

# Eind documentatie
Ik heb uiteindelijk een 3D Rubiks kubus gemaakt die op een hover roteert tot een patroon van 16 moves. De site heeft 3 verschillende checkboxes met de thema's: Transparent mode, Transformer mode en Opposite Day. Transparent mode maakt de kleuren van de kubus transparant. De Transformer mode verandert de kubus in een poppetje. Als deze thema's allebei aan staan, zie je dat de transformer ook organen heeft. Opposite Day zorgt ervoor dat de kleuren tegenovergesteld worden, en dat de letters van de header hier doorheen schijnen.

<img width="33%" alt="hero" src="https://github.com/user-attachments/assets/349f8e8d-cd7a-43ee-b85b-9f6985f58405" />
<img width="33%" alt="transformer" src="https://github.com/user-attachments/assets/4977bf9a-0851-401c-94cf-3e83a5d9faa2" />
<img width="33%" alt="opposite-day" src="https://github.com/user-attachments/assets/b9da6d05-15bd-4c4f-b2ab-cae5ac2790aa" /><br><br>

Mijn eerste en tweede aanpak van de kubus rotaties werkten tot een bepaald punt, maar daarna werd het te ingewikkeld en kon mijn manier niet meer. Ik heb nog een tijd toch geprobeerd om het op mijn manier te laten werken, terwijl Sanne al lang had gezegd dat dit niet zou kunnen. Achteraf gezien wil ik niet zeggen dat ik spijt heb van de koppige experimenten die ik daarna heb gedaan, want het heeft me wel meer kennis gegeven over wat ik aan het doen was. Daarom snapte ik later ook beter hoe het wel moest en verliep dat juist erg soepel.

Ik ben trots op de hoeveelheid kennis die ik heb opgedaan tijdens dit vak. Ik heb het gevoel dat ik veel heb geleerd en dat snel heb kunnen toepassen. Ik wist voor dit vak nog niets over 3D in CSS, en nu kan ik opeens in 3D animeren en weet ik waar de valkuilen van 3D CSS zitten.

Het lijkt me leuk om in de toekomst meer met 3D te doen in websites. Ik wil ook graag three.js leren. Dan weet ik namelijk in bepaalde gevallen welke optie handiger is om te gebruiken: 3D CSS of three.js. 



