# week 1
Er waren groepjes gemaakt en we zijn in de eerste les in discussie gegaan over een het idee wat we graag uit wouden werken. Daarbij kwamen wij uit op: 
* een app om concerten te zoeken 
* een app voor je huisdieren zodat andere mensen jou dieren kan uitlaten 
* en nog een aantal andere ideeën die niet concreet waren. 


Onze afweging om voor de concerten app te kiezen kwam uit het idee dat wij daar makkelijker een API konden vinden. We hebben toen gekeken naar een API en kwamen snel uit op de API van Ticketmaster omdat deze heel compleet was en ook nog gratis. Deze API bevat: 
* Nieuwe concerten * datum van het concert 
* artiest 
* extra uitleg over het evenement 
* genres * start/eind tijd
***
Ik heb hierna de rol gekregen om de REPO aan te maken en iedereen toe te voegen. We hebben voor de eerste week een verdeling gemaakt van het maken van een stylesheet en wireframes. Ik zou samen met Lynn een style sheet maken en Jurrien, Eyso en Tess gingen aan de wireframes. Hier in onze figma pagina staan onze uitwerkingen: https://www.figma.com/design/5gI4uNLuEbqr03MOTXNXnr/Project-tech?node-id=0-1&p=f&t=1cFFreCNhqwlPssH-0
Ik ben begonnen met een soort moodboard maken met allemaal fotos, fonts en vormen die aansluiten bij concerten om de app ook dit zelfde gevoel te gaan geven. Dit heeft Lynn toen ook gedaan en daarvan uit hebben we gekeken naar welke kleuren goed bij elkaar paste. Dit waren blauw paarse kleuren en we hebben hier dan ook wit gekozen als kleur die hier boven op valt zodat de app goed leesbaar is. Voor de rest hebben wij gekozen voor ronde vormen. we hebben gekozen voor afgeronde vormen omdat harde puntige vormen vaak heel serieus zijn en wij wouden een iets meer informeel omdat concerten niet heel serieus zijn maar juist leuk.
 
# week 2
In week twee heb ik mij bezig gehouden met het opzetten van de basis van de volledige site. Hierbij heb ik vanuit de requirement list en wireframes een lijst gemaakt met alle pagina's die wij nodig hadden binnen de site. Deze pagina's heb ik daarna allemaal gemaakt als ejs pagina's. Ik heb voor al deze pagina's de head geschreven met daar al vast de styles.css gekoppeld met de standart styling die voor alle pagina's geldt. Verder heb ik een partial footer en header op elke pagina gezet. Als laatst heb ik met een app.get alle pagina's in de server.js gezet zodat ze allemaal gerenderd zouden worden. Dit heb ik toen gepusht zodat het hele team kon werken in de gemaakte pagina's en hier geen verwarring zou ontstaan of verschillende manieren van code schrijven. Dit zorgde voor structuur.

Ik ben deze week zelf verder gegaan met de API. Ik wou weten wat ik allemaal kon doen met onze API dus ik heb in de overzichtspagina alle mogelijke informatie geplaatst en gekeken wat ik hier mee zou kunnen doen.

## Feedback sessie 1
Ik had zelf de volledige code met mijn apikey in de code staan die op github stond maar ik kreeg hier feedback op dat het verstandig was om mijn apikey in de env. te plaatsen omdat anders andere mensen mijn persoonlijke key zouden kunnen gebruiken om bij de api data te komen.

# week 3
In de start van week 3 heb ik aan de styles.css de custom properties, fonts en algemene styling toegevoegd zodat alle pagina's nu aan dezelfde basis styling voldoen. verder hadden we aan het begin van de week besproken dat we een animatie wouden bij de concert cards. 

Deze heb ik toen gemaakt in een codepen. Hierbij heb ik alleen css gebruikt en geen javascript:https://codepen.io/ThomasPlas/pen/RNNzPaK
Ik wou graag dat de eerst volgende card steeds van de andere kant het scherm in zou komen. Hiervoor heb in odd en even child's gebruikt. Voor de animatie heb ik de animation timeline view gebruikt zodat het zich afspeelt in het zichtbare scherm en deze heb ik een start en eind afstand hierbinnen gegeven dat de animatie ook niet meteen start als het in beeld komt maar als hij onder in het scherm binnenkomt zodat dit de gebruiker niet te veel van de andere content afleid.

In de les hebben ik samen met Eyso gekeken naar de styling van de concert cards die hij had gemaakt en deze hebben we samengevoegd met de animatie die ik had gemaakt. Ook hadden we hier de informatie van de API weer naar voren gehaald om deze zichtbaar te maken binnen de concert card. we hadden besloten om niet alle informatie te tonen omdat er dan geen reden zou zijn om een detail pagina te hebben en omdat er dan heel veel informatie op een klein stuk geplaatst zou moeten worden. De informatie die we hadden gekozen was het genre, de titel, de datum en een foto omdat wij vonden dat dit een algemeen beeld gaf van het concert.

## Feedback sessie 2
In de tweede feedback sessie was mijn vraag hoe ik het beste mijn css animatie mooier kon maken. het ging hier dan over dat de bovenste concert card steeds onder de eerst volgende zat en dat zag er niet mooi uit. Nu wist ik dat ik dit met een Z-index moest doen maar of ik dit met css kon doen of toch gewoon javascript was mijn vraag en hierop kreeg ik het antwoord dat javascript de beste manier zou zijn.

ik heb daarvoor deze code geschreven: 

const concertCard = document.querySelectorAll('article li');
concertCard.forEach((li, index) => {
  const zIndex = concertCard.length - index; 
  li.style.zIndex = zIndex;
});

Hier zorg ik ervoor dat het bovenste item altijd de hoogste z-index heeft. dit doe ik door de concertCard.lenght te pakken dit is alle li items bij elkaar opgeteld en dan doe ik - index zodat de eerste - 0 krijgt de tweede -1 dan -2 enzovoort.

# week 4
Ik heb in week 3 de genres toegevoegd aan de overview pagina maar via de link die ik nu heb gebruikt om ook de concerten in te laden krijg ik alleen de genres van de concerten die dus binnen zichtbaar zijn maar we willen juist via de genres kunnen filteren naar de concerten die we niet kunnen zien. Dus ik heb met een nieuwe link geregeld dat alle genres worden ingeladen. nu is er 1 ding binnen elk genre zijn nog meer genres. bijvoorbeeld binnen alternative zitten alternative r&b en alternative pop. We hebben er voor gekozen dit niet mee te nemen omdat dan het scherm niet meer overzichtelijk zijn met te veel genres.

# week 5
Ik ben deze week bezig met het werkend maken van de filters.

## Feedback sessie 3

# week 6

# week 7

# week 8
presentatie