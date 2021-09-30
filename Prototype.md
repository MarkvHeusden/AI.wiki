## Ons prototype

Ons uiteindelijke product van PostureBot is een prototype geworden die werkt door middel van Teachable Machine. Je kunt deze zelf [hier uit proberen.](https://markvheusden.github.io/AI/) Om PostureBot goed te laten werken is het van belang dat de schouders van de persoon goed in beeld zijn.

## Hoe hebben we dit prototype gemaakt
In de les hebben we kennis gemaakt met veel verschillende AI technologieën. We zijn met een aantal van deze ook kort aan de slag geweest, waaronder Teachable Machine. Door deze kennis vanuit de les wisten we eigenlijk al gelijk dat we Teachable Machine goed konden gebruiken om ons probleem op te lossen. We zijn dan ook gelijk hier mee gaan experimenteren.

### Stap 1: Teachable Machine
Om ons prototype in Teachable Machine werkend te maken hebben we alle 3 een project gestart hierin. Hierbij hebben we 3 classes toegevoegd: 1 voor de neutrale positie, 1 voor teveel naar links en 1 voor teveel naar rechts. Hierin hebben we vervolgens de AI laten trainen om zo goed mogelijk onze houding te waarnemen.


### Stap 2: Testen
Vervolgens zijn we alle 3 onze prototypes gaan testen op elkaar. De ene persoon had veel meer foto's laten maken door Teachable Machine dan de ander, waardoor ze niet allemaal even goed werkte ook. Uiteindelijk bleek het prototype van Esther het beste te werken. Hier aan hebben we handmatig (in teachable machine) extra data toegevoegd, omdat het nog niet perfect werkte als iemand naar de zijkant keek. Hierna werkte het een stuk beter en konden we verder.

### Stap 3: PostureBot V1
Nadat onze houding goed herkend werd hebben we dit prototype geëxporteerd naar ons PostureBot project. Vervolgens hebben wat simpele aanpassingen CSS toegevoegd en getest of alles nog werkte naar behoren.

### Stap 4: Extra functionaliteit
Nu we een goede basis hadden konden extra functionaliteiten toevoegen. We wilde namelijk dat gebruikers een melding kregen wanneer zij enige tijd in een slechte houding zaten. Hiervoor hebben we in JavaScript geëxperimenteerd met alerts. Het probleem hierbij was echter dat gebruikers direct een melding krijgen wanneer zij ook maar een milliseconde verkeerd zaten. Dit is natuurlijk niet de bedoeling. Ook bleven zij die melding constant krijgen wat erg vervelend werkt. Daarom hebben we op basis van de tijdsduur van dit project besloten om hier een lichtje/indicator van te maken. Je ziet nu onder de bot een rood of groen lampje of je goed zit of niet. Dit werkt net zo fijn en is voor dit prototype een stuk minder storend.