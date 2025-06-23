# week 3
Er waren groepjes gemaakt en we zijn in de eerste les in discussie gegaan over een het idee wat we graag uit wouden werken. Daarbij kwamen wij uit op: 
* een app om concerten te zoeken 
* een app voor je huisdieren zodat andere mensen jou dieren kan uitlaten 
* en nog een aantal andere ideeën die niet concreet waren. 


Onze afweging om voor de concerten app te kiezen kwam uit het idee dat wij daar makkelijker een API konden vinden. We hebben toen gekeken naar een API en kwamen snel uit op de API van Ticketmaster omdat deze heel compleet was en ook nog gratis. Deze API bevat: 
* Nieuwe concerten 
* datum van het concert 
* artiest 
* extra uitleg over het evenement 
* genres 
* start/eind tijd
***
Ik heb hierna de rol gekregen om de REPO aan te maken en iedereen toe te voegen. We hebben voor de eerste week een verdeling gemaakt van het maken van een stylesheet en wireframes. Ik zou samen met Lynn een style sheet maken en Jurrien, Eyso en Tess gingen aan de wireframes. Hier in onze figma pagina staan onze uitwerkingen: https://www.figma.com/design/5gI4uNLuEbqr03MOTXNXnr/Project-tech?node-id=0-1&p=f&t=1cFFreCNhqwlPssH-0
Ik ben begonnen met een soort moodboard maken met allemaal fotos, fonts en vormen die aansluiten bij concerten om de app ook dit zelfde gevoel te gaan geven. Dit heeft Lynn toen ook gedaan en daarvan uit hebben we gekeken naar welke kleuren goed bij elkaar paste. Dit waren blauw paarse kleuren en we hebben hier dan ook wit gekozen als kleur die hier boven op valt zodat de app goed leesbaar is. Voor de rest hebben wij gekozen voor ronde vormen. we hebben gekozen voor afgeronde vormen omdat harde puntige vormen vaak heel serieus zijn en wij wouden een iets meer informeel omdat concerten niet heel serieus zijn maar juist leuk.
 
# week 4
In week twee heb ik mij bezig gehouden met het opzetten van de basis van de volledige site. Hierbij heb ik vanuit de requirement list en wireframes een lijst gemaakt met alle pagina's die wij nodig hadden binnen de site. Deze pagina's heb ik daarna allemaal gemaakt als ejs pagina's. Ik heb voor al deze pagina's de head geschreven met daar al vast de styles.css gekoppeld met de standart styling die voor alle pagina's geldt. Verder heb ik een partial footer en header op elke pagina gezet. Als laatst heb ik met een app.get alle pagina's in de server.js gezet zodat ze allemaal gerenderd zouden worden. Dit heb ik toen gepusht zodat het hele team kon werken in de gemaakte pagina's en hier geen verwarring zou ontstaan of verschillende manieren van code schrijven. Dit zorgde voor structuur.

Ik ben deze week zelf verder gegaan met de API. Ik wou weten wat ik allemaal kon doen met onze API dus ik heb in de overzichtspagina alle mogelijke informatie geplaatst en gekeken wat ik hier mee zou kunnen doen.

## Feedback sessie 1
Ik had zelf de volledige code met mijn apikey in de code staan die op github stond maar ik kreeg hier feedback op dat het verstandig was om mijn apikey in de env. te plaatsen omdat anders andere mensen mijn persoonlijke key zouden kunnen gebruiken om bij de api data te komen.

# week 5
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

# week 6
Ik heb in week 3 de genres toegevoegd aan de overview pagina maar via de link die ik nu heb gebruikt om ook de concerten in te laden krijg ik alleen de genres van de concerten die dus binnen zichtbaar zijn maar we willen juist via de genres kunnen filteren naar de concerten die we niet kunnen zien. Dus ik heb met een nieuwe link geregeld dat alle genres worden ingeladen. nu is er 1 ding binnen elk genre zijn nog meer genres. bijvoorbeeld binnen alternative zitten alternative r&b en alternative pop. We hebben er voor gekozen dit niet mee te nemen omdat dan het scherm niet meer overzichtelijk zijn met te veel genres.

# week 7
Ik ben deze week bezig met het werkend maken van de filters.

ik heb op woensdag mij samen met Jurjen bezig gehouden met het maken van het registratie formulier. we wouden hier ook een slider toevoegen voor met welke leeftijd je wou matchen maar ik wist niet hoe je een dubbele slider kon maken omdat hier ook geen vast html tag voor is alleen voor een enkele. dus ik had deze code vanuit een codepen gebruikt: https://codepen.io/alexpg96/pen/xxrBgbP.

Ik heb daarnaast ook labels gemaakt met een input waarin een name staat van het onderdeel waar het over gaat. er staat een value per input zodat ik dit kan opsturen naar de database. dus als de name taal is en de gekozen value is Nederlands word aan de database bij de preferences taal: Nederlands opgeslagen.
 
Dit heb ik opgezet voor de voorkeuren: leeftijd, geslacht en genre. Maar bij genre was het wat lastiger omdat ik die ophaal uit de api dus dat heb ik zo neergezet in de ejs om ervoor te zorgen dat de value ook het genre is wat je dan kiest:
 
    	<fieldset class="genres">
        	<legend>Genres</legend>
        	<ul>
          	<% genres.forEach(function(genre) { %>
            	<li>
                	<label for="<%= genre %>">
                  	<input type="checkbox" name="genres[]" value="<%= genre %>" id="<%= genre %>">
                  	<%= genre %>
                	</label>
            	</li>
          	<% }); %>
        	</ul>
      	</fieldset>

Ik heb ze daarnaast ook nog in checkboxes gezet zodat het mogelijk is om meerdere genres te kiezen. Deze genres haal ik in de app.get op en hierbij haal ik alleen de genres op die onder muziek vallen omdat ticketmaster ook kaarten verkoopt voor sportwedstijden bijvoorbeeld en dan zou een genre ook een sport kunnen zijn: 
  classifications.forEach(classification => {
	const segment = classification.segment;
	if (segment?.name === "Music" && segment._embedded?.genres) {
  	segment._embedded.genres.forEach(genre => {
    	if (genre.name) {
      	genresSet.add(genre.name);
    	}
  	});
	}
  });

## Feedback sessie 3
In de les moesten wij ons werk tot nu toe presenteren als feedback sessie en ik was degene voor mijn groepje die dit ging doen. De feedback die we kregen vanuit deze presentatie was dat er een paar keer tekst stond die slecht leesbaar was. en zelf kwam ik nog met de vraag over een tweede API toevoegen voor het matchen omdat we nu geen artiesten los konden oproepen met de API van ticketmaster en dit is wel iets waarop wij willen matchen. dit vond Danny een goed plan maar we moesten wel goed kijken welke we zouden nemen omdat ik zelf met last.fm kwam maar die schijnt niet goed ondersteund te zijn. Als laatst wou ik nog weten hoe ik specifiek de concerten die je aanklikt op de overzicht pagina zichtbaar kan maken op de detail pagina. Hier moest ik het id van het concert voor gebruiken maar die moest ik eerst nog wel even nakijken want ik had nog geen id aangeroepen met de API maar hij is er. 

Op vrijdag heb ik het laatste deel van de feedbacksessie toegepast. Dus nu is de overview klikbaar en kom je op de detail.
ik heb een a link in mijn list item geplaatst om hier dus naar toe te navigeren: <a class="card-link" href="/detail/<%= event.id %>"></a> hier roep ik dan de detail pagina aan en het specifieke id van dat concert.
We hadden de cards al gestyled dus met deze code zorg ik er voor dat de a dezelfde grote is als het list item: 
.card-link {
  position: absolute;
  inset: 0; 
  z-index: 10;
  text-decoration: none;
  color: inherit;
}
Als laatst heb ik een route gemaakt in de server om naar de specifieke detail pagina te komen maar dit ging vrij lastig omdat ik foutmeldingen kreeg waar ik niet mee wist wat ik moest doen. Hij gaf aan dat hij geen informatie kon inladen die bij het klikken van het event nog wel zichtbaar waren. Ik kwam er uiteindelijk achter dat het .json in mijn link achter de id moest komen dus dit heb ik aangepast en dit is dan de code:

app.get('/detail/:id', async (req, res) => {
    const eventId = req.params.id;
    const url = `${process.env.API_URL_DETAIL}/${eventId}.json?apikey=${process.env.API_KEY}`;
  
    try {
      const response = await fetch(url);
  
      if (!response.ok) {
        throw new Error(`API error: ${response.status} ${response.statusText}`);
      }
  
      const event = await response.json();
  
      res.render('pages/detail', { event });
    } catch (error) {
      console.error("Fout bij ophalen event detail:", error);
      res.render('pages/detail', { event: null, error: 'Event niet gevonden.' });
    }
  });


# week 8
Maandag:

Dinsdag:
ik heb vandaag gewerkt aan de flow van pagina naar pagina zodat we de werking al kunnen testen en kunnen zien wat we daar missen;
ik heb ook de registratie pagina afgemaakt met de verschillende voorwaardes voor het matchen: genre, leeftijd, geslacht, taalvoorkeur.
Je kan nu de app volledig gebruiken van een account maken buiten het matchen om. 

Woensdag:
vandaag zijn we begonnen aan het matchen. we krijgen twee match pagina's. 1 voor een specifiek concert en 1 voor iemand die gelijke intresses heeft. we geven bij de registratie pagina match voorkeuren mee die we bij beide pagina's gaan ophalen. maar bij de 1 zullen we de favoriete genres niet meenemen omdat je wil matchen voor een specifiek concert inplaats van voor een algemene buddy.
Ik heb vooral de front end van de matching gedaan omdat ik nog wat vragen had over hoe ik het in de server aan moest pakken.

<img width="313" alt="screen" src="https://github.com/user-attachments/assets/dcc2059b-f23c-47a7-ac2d-e18ebed1f6f3" />

Vrijdag:
In week 8 heb ik vooral feedback gevraagd over de indeling van de appen een aantal keuzes qua matching. De drie hoofdvragen waren:
* Wat een goeie homepagina zou zijn. Ik vond zelf dat een inlogpagina niet goed functioneert als “home” pagina dus vanuit de feedback kwamen twee opties: de concerten pagina of een pagina met gecureerde concerten en misschien een aantal matches specifiek voor jou.
* Mijn tweede vraag ging over het matchen en hoe wij dit specifiek konden aanpakken. Nu had ik dit ook al donderdag besproken met Berry dat we voor een: match, afgewezen en wachten op match status wouden aanmaken maar nu werd daar nog op aangevuld met een collection in mongo dus daar ga ik mij in inlezen
* Als laatste had ik de vraag over twee buttons op de detail pagina omdat die voor mij niet even belangrijk waren maar nu wel zo leken. Hieruit kwam dat de ticketknop kleiner mocht zodat ze minder met elkaar te maken hadden en dat de aandacht vooral naar de knop gaat voor het matchen en aangeven of je naar het concert gaat.


# week 9
Idee voor maandag wat ik ga proberen uit te werken voor de matching pagina. Ik heb al een functie waarbij je mensen te zien krijgt, en er zijn nu twee knoppen: een toevoegen-knop en een verwijderen-knop. Wat ik wil is dat bij beide knoppen het concert uit de lijst wordt gehaald, en dat het concert-ID wordt opgeslagen in één van drie lijsten in de database:
* een lijst met geen match (als je iemand afwijst),
* een lijst met wachten op match (als jij iemand toevoegt maar diegene jou nog niet),
* en een lijst met match (als het wederzijds is).

Dus stel: ik voeg iemand toe, dan checkt het systeem eerst of die ander mij ook al had toegevoegd. Als dat zo is, dan is het een match en gaat het concert-ID bij ons allebei naar de match-lijst. Als dat nog niet zo is, dan wordt het concert-ID bij mij opgeslagen in ‘wachten op match’. Als ik iemand afwijs, komt dat concert-ID dus gewoon in de 'geen match'-lijst en zie ik die persoon niet meer terug.

In de laatste les hebben wij de gekeken of hoever we van het eindproduct af zaten omdat we graag op vrijdag alles wilde inleveren. Ik heb zelf Tess en Eyso geholpen met hun delen die nog niet af waren in de site en ik ben bezig geweest met het netjes maken van de teamwiki. Richting het einde van de les gingen er meerdere dingen op de site stuk vanwege een merge met de dev en waren delen van oude code ineens weg. Dit was wel een beetje een gedoe maar dit was uiteindelijk opgelost omdat op een andere branch deze code gellukig nog wel stond.

Voor vrijdag hadden wij een planning gemaakt om de laatste delen van de site te maken van 10:00 tot 14:00 en dan na 14:00 de puntjes op de i  zetten. ik ben erg blij dat dit onze planning was want als we dit maandag hadden gedaan hadden wij het niet gehaald want we waren tot 22:00 bezig inplaats van 14:00. We kwamen er achter dat er nog meer dingen niet klopte vanuit de merge van donderdag en niet iedereen was het eens met wat nog gedaan moest worden. Vooral de overview pagina was vooral veel werk omdat het weer op oude code leek en sommige code weer niet werkte dus ik ben nu een beetje bang dat er nog meer nu niet meer zo werkt als eerst.


# week 10
Wij wouden graag alles vrijdag inleveren maar het bleek meer werk te zijn dan wij hadden verwacht had ik eerst een dealine gesteld aan iedereen om zondag avond al hun wikis af te hebben maar deze werd verplaatst naar maandag 14:00 omdat niet iedereen in het weekend tijd had gehad om alles compleet te maken. Ik heb samen met Jurien alle code doorgelopen voor gekken dingen en we hebben alle id's, classes, functions, variabele, constante omgezet naar camelcase omdat wij dit hadden afgesproken aan het begin van het blok maar dit was niet bij iedereen goed gegaan dus wij zijn door de volledige site heen gegaan om het zo goed mogelijk op te lossen. Hierna heb ik de video gemaakt van een rondleiding door de site terwijl de rest nog bezig was met het schrijven van hun wiki, teamwiki en design rationale want ik was de enige die zondag dat al af had. We leveren nu alles rond 16:00 in. We missen alleen nog wat wiki uitleg van eyso maar we denken dat hij dit vanavond nog voor de deadline toevoegd en dan extra inleverd.