## Week 3

In deze week zijn de groepjes gemaakt.
Begonnen met wat ideeën;
* Huissdieren uitlaat service
* Een app om iemand te vinden om mee naar een concert te gaan

Begonnen met GitHub aan te maken en op iedereen zijn computer te krijgen
[Figma](https://www.figma.com/design/5gI4uNLuEbqr03MOTXNXnr/Project-tech?node-id=0-1&p=f&t=1cFFreCNhqwlPssH-0) bestand aangemaakt en begonnen met de wireframes


## Week 4

Een database aan gemaakt en in het project een connectie gemaakt. Begin gemaakt aan het versturen van data naar de database.

### Feedback sessie 1

Tijdens de feedback sessie heb ik laten zien welke data we willen gaan opslaan voor de gebruikers. Daarnaast heeft Thomas de API gekoppeld waar we de concert data vandaan gaan halen. Tijdens de sessie heb ik gevraagd welke data we wel en niet op moeten gaan slaan. Tijdens het overleg zijn we er uit gekomen dat we de data van de app niet zelf gaan opslaan omdat dit heel veel is. Wanneer we een concert opslaan slaan we alleen de id hiervan op in onze eigen database. Daarnaast slaan we uiteraard gewoon alle data van de gebruikers zelf op in onze database.

## Week 5

Begonnen aan de pagina account maken. Het versturen van data naar de database en uiteindelijk in de les samen met Berry Mulder werkend gekregen. Doormiddel van Mulder heb ik nu werkend gekregen dat wanneer je een foto upload deze op de server wordt opgeslagen en de url hiervan in de database. Bestanden als foto's wil je niet opslaan in de database zelf, het is hier niet voor gemaakt en erg zwaar. Een linkje daarin tegen is uitermate geschikt voor de database. De server zelf is dan weer juist gemaakt om bestanden op te slaan. Ik heb hier een mapje uploads gemaakt waar alle bestanden worden opgeslagen. Multer verandert ook de naam van het bestand naar een unieke code. Dit zorgt er voor dat je nooit problemen krijg wanneer mensen bestanden uploaden met de zelfde naam. Een probleem wat we hadden is dat je graag de originele extention wilt houden zodat het bestand goed werkt. Wanneer je een jpg upload wil je dat dat op de server ook een jpg blijft. Dit is uiteindelijk ook gelukt met behulp van Multer. Naar mijn weten kan Multer allerlei soorten bestanden afhandelen. Omdat het om een profiel foto gaat zijn alleen foto bestanden geschikt. Dit is iets wat niet in Multer geregeld wordt maar in het formulier zelf. Hier heb ik een limiet op bestandstypes toegevoegd. In dit geval de meest bekende, jpg, jpeg, png ect.. 


### Feedback sessie 2


Tijdens de feedback sessie heb ik de bestand upload functie laten zien. Hier had ik verder geen vragen over omdat we dit eigenlijk de dag hiervoor hadden besproken. 

## Week 6

### Feedback sessie 3

## Week 7
Begin van de week ben ik samen met Thomas bezig geweest met het registratie formulier. Deze had ik deels al gemaakt om te testen of we data in de database kregen en om foto's te kunnen uploaden. Nu was het tijd om dit uit te breiden met alle info die we nodig hebben voor de accounts. Thomas heeft voor de filters al alle genres opgehaald. Dit hebben we nu ook gebruikt om als keuze mee te geven tijdens het maken van je account. Daarnaast is er ook een leeftijd slider toegevoegd waarmee je de minimale en maximale leeftijd van je matches kan doorgeven. Omdat dit een best lang formulier is geworden hebben we alles gegroepeerd en in fieldsets gezet. Hierdoor kunnen we later met CSS een multi step formulier van maken. Dit is voor de gebruiker veel overzichtelijker om dit in te vullen.

### Feedback sessie 4
Deze feedback sessie heb ik niet bij kunnen wonen ivm een huisarts afspraak. De woensdag er voor heb ik wel mijn werk en vragen met Thomas besproken. Hij heeft uiteindelijk op donderdag een presentatie gegeven en daar feedback op gehad. Een van de dingen die ik later heb opgepakt is het toevoegen en gebruiken van Linters.

## Week 8

Deze week heb ik samen met Thomas het voor elkaar gekregen om de matching pagina technisch voor elkaar te krijgen. Wanneer je een account aanmaakt kan je je match voorkeuren invullen. Deze gegevens gebruiken we nu om de personen naar voren te halen. Daarnaast filteren we nu je eigen account uit de lijst.

### Feedback sessie 5
Gast account, hoe gaan we dit in de database doen
Matching opslaan en laten zien in je account
Uit eindelijk tot de conclusie gekomen dat een database Collection hier het beste voor is. Deze Collection is dan gekoppeld aan de gebruiker. Dit is iets waar we later naar gaan kijken. Voor nu hebben we binnen de collection van de gebruiker zelf dat we opslaan wie deze gebruiker wel of niet heeft toegevoegd.

## Week 9
Het begin van de week heb ik de login pagina uitgebreid. Er is nu een optie om je wachtwoord te zien. Daarnaast heb ik de opties toegevoegd om te kunnen registreren en om verder te gaan als gast.

## Week 10