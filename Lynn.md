Elke week begint met het datumbereik en een bulletpoint samenvatting, vervolgens ga ik dieper in op de genoemde punten. Soms verwijs ik naar code die te vinden is in mijn commits in branche lynn. Die is daar makkelijker te lezen.

# Week 1
(14/04 - 20/04)
## Wat heb ik gedaan?
- Kennis terug opgehaald
- Thuis in vrije tijd coderen geoefend op Codecademy

Ik heb naast de opdrachten uit de les ook geoefend op Codecademy met Javascript, om zo weer alles naar boven te halen.


# Week 2
(21/04 - 27/04)
## Wat heb ik gedaan?
- Groepjes gemaakt
- API Ticketmaster gevonden
- Gekozen om een matching app voor concerten te maken
- Job Stories opgesteld
- Requirements List opgesteld
- Figma gestart, gewerkt aan Stylesheet

Deze week ben ik ingedeeld in een groepje met Thomas, Eyso, Juriën en Tessa. We hebben besproken wat iedereens teamrol zou worden. Thomas en Juriën gingen backend doen en Eyso, Tessa en ik frontend. Ik wilde er ook een stukje backend bij doen, omdat mij dat interessant en uitdagend leek. We hebben in die les ook gelijk bepaald wat we wilden gaan maken. We hadden 3 beginideeën: huisdier uitlaatservice, vind een reisbuddy en vind een concertbuddy. We hadden niet echt een voorkeur voor een specifiek idee, dus we hebben een keuze gemaakt door te kijken naar waar we de beste API bij konden vinden. Reisbuddy leek ons al snel te uitgebreid, omdat we dan te maken zouden krijgen met locaties verspreidt over de hele wereld. De uitlaatservice was lastig doordat we er niet echt een API bij konden vinden, dus dan zouden we zelf alle data moeten verzinnen. Ik zag een API van concerten/evenementen uit Ticketmaster voorbijkomen die goed te implementeren leek, dus uiteindelijk hebben we gekozen voor vind een concertbuddy.

We hebben het concept verder uitgewerkt: Concertbuddy is een matching app waarmee muziekliefhebbers elkaar kunnen vinden om samen naar concerten te gaan. Matching gebeurt op basis van de voorkeuren van de gebruiker met betrekking tot concerten (genre’s, artiesten, sfeer, locatie) en de gebruikers waarmee zij gematcht willen worden (leeftijd, geslacht, provincie).

De doelgroep: Onze doelgroep bestaat uit jongeren tussen de 18 en 30 jaar die sociaal en muzikaal zijn. Ze wonen vaak in stedelijke gebieden en zijn veelal studenten of young professionals die verhuisd zijn voor studie of werk. Hierdoor hebben ze niet altijd een vaste concertbuddy in de buurt en staan ze open voor nieuwe connecties. Of hun vrienden delen niet altijd dezelfde muzieksmaak of houden simpelweg niet van concerten, waardoor ze vaak alleen blijven zitten met een ticket en een gemiste kans.

Toen zijn we job stories op gaan zetten, ieder bedacht er 5. Ik heb deze in mijn achterhoofd gehouden tijdens het ontwerpen van mijn pagina. Dit zijn die van mij:
1. Wanneer ik een concert vind die mij leuk lijkt, wil ik in contact komen met anderen die dit ook vinden, zodat ik niet in mijn eentje hoef te gaan.
2. Wanneer ik ben gematched, wil ik meer te weten komen over die persoon en met ze kunnen praten, zodat ik ze leer kennen en er een gezellige sfeer is.
3. Wanneer ik aangeef dat ik naar een concert wil, wil ik kunnen zien wie nog meer geïnteresseerd zijn, zodat ik met een groep kan gaan i.p.v. met z'n tweeën.
4. Wanneer ik een match met iemand heb, wil ik deze zelf nog kunnen weigeren/accepteren voordat hij definitief wordt gemaakt, zodat ik geen contact leg met mensen waarmee ik dat niet wil.
5. Wanneer ik bij iemand naar voren kom als een potentiële match, wil ik niet dat er allerlei gevoelige persoonsgegevens (woonplaats, exacte leeftijd, ect) bekend worden gemaakt maar wil ik dat deze in de achtergrond worden gebruikt om matches te vinden, zodat mijn gegevens veilig zijn tegen onbekenden.

We hebben hierna een requirements list opgesteld op basis van alle job stories:
Concert Zoeken & Filteren
- Gebruikers kunnen zoeken op genre, datum en locatie.
- Concerten moeten gesorteerd kunnen worden op datum of afstand.
- Filters moeten meerdere criteria tegelijk ondersteunen.
Concert Selecteren
- Gebruikers kunnen een concert toevoegen aan hun favorieten.
- Concerten moeten gemarkeerd kunnen worden met een "favorieten" knop.
- Concerten kunnen worden bekeken op een favorietenpagina.
Matchen
- Gebruikers met dezelfde concertinteresses worden automatisch gematcht.
- De match moet gebaseerd zijn op gedeelde muziek- en profielvoorkeuren.
- Gebruikers ontvangen notificaties bij een succesvolle match.
Technische Vereisten
- Integratie van Ticketmaster API voor concertdata.
- Integratie van Spotify API voor muzieksmaak (optioneel).
- Gebruikers kunnen inloggen met accounts (e-mail/wachtwoord).

Samen met Thomas heb ik de stijlgids gemaakt. We zijn begonnen door een moodboard te maken voor de look-and-feel van de app. Bij concerten hangt meestal een hele typerende samenstelling: je bevindt je in een donkere zaal waarbij de gekleurde verlichting grotendeels de sfeer bepaalt, samen met de staging props (en natuurlijk de muziek zelf). De verlichting is zo afgesteld, dat het de gevoelens die opkomen bij de bepaalde muziek verder versterkt. Ze werken samen om de juiste sfeer over te brengen op het publiek. Dit principe willen we doortrekken naar onze app. De gebruiker moet vanuit het ontwerp van de app al het gevoel krijgen dat de inhoud concerten betreft. Daarom hebben we gekeken naar de sfeerverlichting bij concerten en is dit grotendeels naar voren gekomen in het moodboard. Veelvoorkomende kleuren waren paars en blauw, dus hebben we deze als onze accentkleuren gekozen naast zwart, grijs en wit voor de achtergronden en tekst. Dit zorgt voor genoeg contrast voor de leesbaarheid en gebruiksvriendelijkheid van de app.

![Frame 13 (1)](https://github.com/user-attachments/assets/add218b1-1485-456e-b9d6-c64758010649)


# Week 3
(05/05 - 11/05)
## Wat heb ik gedaan?
- Bepaald hoeveel/welke pagina’s er nodig zijn en het ontwerpen hiervan verdeeld over Eyso, Tessa en mij
- Ik ga de matchmaking pagina, chat/community pagina en de profielinstellingen pagina ontwerpen
- Schetsen gemaakt

Ik heb deze week met Eyso en Tessa gekeken naar welke pagina's er nodig zijn en hier een overzicht van gemaakt. We hebben het ontwerp ervan ook gelijk verdeeld onder ons drieën.

<img width="247" alt="paginaverdeling" src="https://github.com/user-attachments/assets/0f3b940d-68fe-4315-a79a-68c9fbacdc0f" />


Toen ben ik mijn eerste ideeën voor de mogelijke instellingenpagina lay-out gaan schetsen. Ik ben specifiek begonnen met die pagina, omdat die op dat moment de hoogste prioriteit had. We zouden later een beter beeld kunnen volmen bij de matchingpagina, wanneer er al was besloten wat voor informatie over de gebruikers en concerten er precies nodig is. Daarom was het belangrijk om eerst die informatie vast te stellen.
Ik heb gekeken naar apps zoals Pinterest en Instagram ter inspiratie. Daarnaast heb ik rekening gehouden met de stijlgids door bijvoorbeeld ronde knoppen te gebruiken.

![WhatsApp Image 2025-06-13 at 15 18 29](https://github.com/user-attachments/assets/46f95488-7989-469e-a8f1-956888c37dc4)
![WhatsApp Image 2025-06-13 at 15 18 29 (1)](https://github.com/user-attachments/assets/23dd3bed-e1ed-4421-ba7d-53124373514d)


# Week 4
(12/05 - 18/05)
## Wat heb ik gedaan?
- Coderen van de pagina’s verdeeld
- Begonnen met onderzoek doen waaruit ik de instellingenpagina kan onderbouwen

Deze week hadden we definitief besloten wie welke pagina ging coderen. Ik ga de front- en backend van de instellingenpagina doen.

Om een duidelijk beeld te krijgen van wat er allemaal op de pagina moet komen ben ik begonnen met het vaststellen van de gebruikersbelangen. Dit heb ik vastgesteld door de lay-out van 5 verschillende apps met elkaar te vergelijken en de gevonden patronen toe te passen. Ik heb ervoor gekozen om apps die met instellingen over persoonlijke informatie werken te vergelijken, omdat dat het dichtste in de buurt komt bij waar wij mee bezig zijn.

![Frame 1 (1)](https://github.com/user-attachments/assets/e84560ab-d809-44d3-bc01-7aef9c23bd50)

Bovenaan begint het met een blok waar je je profielinstellingen kan zien en aan kan passen, zoals profielfoto en (gebruikers)naam. Daarna komen instellingen die te maken hebben met privacy, beveiliging en andere account-gerelateerde instellingen. Dan komen instellingen over de content/mensen die je te zien krijgt binnen de app. Onderaan kun je uitloggen en staan de support instellingen zoals terms of service en community guidelines.
Kort gezegd staan de instellingen gerangschikt van persoonlijk (bovenaan) naar globaal (onderaan).

Dus, wat wil de gebruiker allemaal aan kunnen passen?
1. Alle informatie die tijdens de onboarding is ingesteld
2. Accountmanagement: aanpassen van email/telefoonnummer, gebruikersnaam en wachtwoord, geboortedatum, geslacht, provincie, bio, account verwijderen.
3. Mijn concertvoorkeuren: genre’s, artiesten, sfeer, locatie/provincie.
4. Mijn matchvoorkeuren: kies met welke leeftijdscategorieën, geslachten en provincies je gematched wil worden.
5. Mijn chatvoorkeuren: geblokkeerde accounts.
6. Notificaties: pas aan of je chatnotificaties en concertnotificaties van favoriete artiesten/genre’s/sfeer/locatie wil krijgen.
7. Uitloggen
8. (Support: help, about)

De feedbacksessie op 16/05:
Meteen een account moeten maken voordat je een app kan gebruiken kan voor sommige gebruikers een reden zijn om de app gelijk te verwijderen. Daarom is het een goed idee om sommige functionaliteiten toegankelijk te maken d.m.v. een demo account. Zo vergroot je de kans dat een gebruiker benieuwd wordt naar de volledige app en een account aanmaakt. Maak gebruik van templating voor de terugkomende onderdelen op de website. Het was goed dat ik eerst ben begonnen met onderzoek doen, zodat ik mijn ontwerp kan onderbouwen.


# Week 5
(19/05 - 25/05)
## Wat heb ik gedaan?
- Multer op de profileSettings page en (nog niet gekoppeld aan MongoDB)

Ik heb ervoor gekozen om aan de slag te gaan met Multer, omdat ik dat nodig heb op mijn pagina om form data op te halen en aan te passen.

D.m.v. de uitleg op deze pagina (https://www.npmjs.com/package/multer) ben ik aan de slag gegaan. Ik had het nog niet gekoppeld aan MongoDB, maar had een dummy user en een locale uploads folder aangemaakt om dit mee uit te proberen.

In mijn profileSettings.ejs:

`<form action="/profile-settings" method="POST" enctype="multipart/form-data">`

In server.js:

`app.get('/profile-settings', function(req, res) {
    res.render('pages/profileSettings');
const multer = require('multer');
const path = require('path');
const fs = require('fs');
const port = 3000;`

`// zorgt dat de uploads folder altijd bestaat
const uploadDir = path.join(__dirname, 'uploads');
if (!fs.existsSync(uploadDir)) {
  fs.mkdirSync(uploadDir);
}`

`// EJS view engine
app.set('view engine', 'ejs');`

`// Middleware om URL-encoded form data te verwerken
app.use(express.urlencoded({ extended: true }));`

`app.use('/uploads', express.static(uploadDir));
app.use('/public', express.static(path.join(__dirname, 'public')));`

`// Multer storage configuratie
const storage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, 'uploads/');
  },  filename: (req, file, cb) => {
    const ext = path.extname(file.originalname);
    const uniqueName = Date.now() + '-' + Math.round(Math.random() * 1e9) + ext;
    cb(null, uniqueName);
  }
});
const upload = multer({ storage });`

`// In-memory user data (vervang door database)
let user = {
  username: 'johndoe',
  email: 'john@example.com',
  profilePic: null
};`

`// Render profile settings page
app.get('/profile-settings', (req, res) => {
  res.render('pages/profileSettings', { user });
});`

`// formulier uploaden
app.post('/profile-settings', upload.single('profilePic'), (req, res) => {
  const { username, email } = req.body;
  user.username = username;
  user.email = email;
  if (req.file) {
    user.profilePic = req.file.filename;
  }
  // terug naar profile settings page
  res.redirect('/profile-settings');
});`

`app.listen(port, () => {
  console.log(`Server running at http://localhost:${port}`);
});`

Duidelijker te zien in branche lynn -> commits -> multer form (19 mei).

# Week 6
(26/05-01/06)
- Ziek en geen les, thuis gewerkt
- Ontwerp uitgewerkt in Figma
- Eindoplevering special, dus iets minder tijd gehad voor dit project

Voordat ik begon met coderen, heb ik mijn schetsen uitgewerkt tot ontwerpen in Figma op basis van het proces tot nu toe.

![Frame 1 (2)](https://github.com/user-attachments/assets/3a213505-388d-4dbb-a6a7-1a87e727db5b)

Hiernaast heb ik ook ontwerpen uitgewerkt voor de chat/community pagina.

![Frame 2](https://github.com/user-attachments/assets/cfa0e299-1f59-45b8-984c-aa343788512f)


Ik heb thuis verder gewerkt aan mijn ejs pagina. Het is veel code wat makkelijker leest in branche lynn -> commits -> invulvelden. Ik heb gewacht met dit committen en pullen van dev totdat ik weer les had met mijn groepje, omdat ik bang was dat ik iets kapot zou maken.

# Week 7
(02/06-08/06)
- Verder gewerkt aan pagina
- Ontwerp uitgewerkt in Figma
- Tussentijdse reflectie

Ik heb deze week verder gewerkt aan mijn pagina en meerdere pushes en pulls gedaan. Ik heb hiërarchie toegevoegd in mijn HTML ter verduidelijking van de onderdelen op de pagina. Ook ben ik begonnen met de CSS op de pagina. Dit is allemaal te zien in de commits op branche lynn in de periode 02/06-05/06.

Ik heb een tussentijdse STARR reflectie gedaan:

_Situatie_

Ik ben bezig met het maken van een matchingsapp m.b.t. concerten samen met mijn groepje. De bedoeling is dat gebruikers met elkaar kunnen matchen op basis van hun concert- en matchingsvoorkeuren. We hebben hier +/- 8 weken de tijd voor naast de eerste twee lesweken.

_Taak_

Ik ben een van de frontenders in mijn groepje. Mijn rol is het ontwerpen en stylen van de instellingenpagina, maar ik probeer hier ook voor zover mogelijk de backend bij te maken. Ik heb ook een ontwerp gemaakt voor de chatpagina, maar het is niet aan mij om die verder uit te werken.

_Actie_

Ik ben begonnen door onderzoek te doen naar hoe je een gebruiksvriendelijke instellingenpagina ontwerpt. Vervolgens ben ik gaan schetsen en heb ik die schetsen uitgewerkt tot schermontwerpen in Figma. Deze heb ik gekleurd volgens de stijlgids die ik samen met Thomas heb gemaakt. Ik vond dit fijn om te doen, zodat ik al een visueel voorbeeld had wat ik na kon gaan maken. Toen ben ik de pagina gaan coderen. Ik wilde eerst zorgen dat alles functioneel was voordat ik het ging stylen, maar ik kwam er al snel achter dat ik daar wat meer hulp bij nodig had. Dus toen ben ik verder gaan werken aan de styling, wachtend op een goed moment om met de anderen te gaan zitten om het functioneel te maken. 

_Resultaat_

Nu ben ik bijna klaar met de styling en heb ik een moment gepland met de anderen om alles functioneel te maken. Ik vind backend heel ingewikkeld, maar vind het wel interessant en ik wilde er graag over gaan leren. Naar mijn mening is dat ook gelukt, ik ben heel blij met de voortgang die ik heb geboekt binnen 10 weken. Ik heb van Juriën en Thomas veel geleerd over backend en hoe je het beste een project zoals dit opzet.

_Reflectie_

Ik heb gedurende dit project enorme stappen gemaakt m.b.t. coderen. Ik had al wel met HTML, CSS en Javascript gewerkt, maar nog nooit op dit niveau. Ik vind de samenwerking in het groepje heel fijn gaan, iedereen staat open voor hulp en wilt ook graag de anderen helpen met ieders kennis. Ik ben van plan om ergens in de laatste weken een feedbackmoment in te plannen met mijn groepje, om te bespreken hoe we de samenwerking vonden gaan. Ten slotte doe ik nog een volledige eindreflectie.


# Week 8
(09/06-15/06)
- Druk geweest door mijn verjaardag
- Bezig geweest met het maken van Design Rationale 0.5
- Verder gewerkt aan pagina

Ik heb verder gewerkt aan mijn pagina tot de commit van 13 juni, deze heet 'waar ik ben voor design rationale 0.5'. Daarna ben ik de Design Rationale 0.5 gaan opstellen en heb ik die ingeleverd. In het weekend heb ik niet zo veel meer kunnen doen door mijn verjaardag.


# Week 9
(16/06-22/06)
- Deel voor deel gewerkt aan de pagina
- Compleet werkend gemaakt

In mijn commits van deze week is te zien hoe ik stukje voor stukje de pagina werkend heb gemaakt, zodat de informatie wordt opgehaald uit de database en aangepast kan worden. Ik heb dit gedaan op basis van de code die is geschreven op de registratiepagina. De gekozen instellingen worden vanuit het registreren opgeslagen in de database. Op de instellingenpagina wordt die informatie weergegeven, en via de bewerk knop wordt dit ontgrendeld en kan het bijgewerkt worden. Ik heb steeds elk onderdeel volledig werkend gemaakt en gecommit voordat ik aan de volgende begon en ik heb steeds wat CSS changes tussendoor gedaan. Ook heb ik de overbodige CSS die ik er nog had staan, weggehaald. De pagina is zo goed als af, het is mij alleen niet gelukt om de uitlogknop helemaal werkend te maken. Ik heb het voor nu terug laten leiden naar de inlogpagina, zo is het idee in ieder geval helder.

Hier volgt een toelichting van de belangrijkste code uit server.js.

1. Uploadmap aanmaken

const uploadDir = path.join(__dirname, 'uploads');
if (!fs.existsSync(uploadDir)) {
  fs.mkdirSync(uploadDir);
}

Controleert of de map uploads bestaat; zo niet, dan wordt deze aangemaakt. Dit is nodig voor het opslaan van geüploade bestanden (profielfoto’s). het voorkomt fouten bij het ontbreken van de map.


2. Gebruiker ophalen via sessie

const userId = req.session.user && req.session.user.id;
if (!userId) {
  return res.redirect('/');
}

Haalt de ingelogde gebruikers-ID uit de sessie. Als de gebruiker niet is ingelogd (geen sessie) wordt de gebruiker doorgestuurd naar de homepage. Dit is een belangrijke stap voor de beveiliging.


3. Genres ophalen via externe API

const urlGenres = `${process.env.API_URL_GENRES}?apikey=${process.env.API_KEY}`;
const response = await fetch(urlGenres);

Gebruikt de Ticketmaster API om de muziekgenres op te halen. Door process.env te gebruiken zijn de gevoelige gegevens veilig opgeslagen in het .env bestand.


4. Taalvoorkeur correct afhandelen

let gekozenTaal = taal;
if (taal === 'anders') {
  gekozenTaal = req.body.taalAnders || null;
}

De taalkeuze wordt automatisch aangepast als de gebruiker de optie anders kiest. Er kan dan een taal in een tekstvak getypt worden die wordt opgeslagen.


5. Omgaan met één of meerdere genres

genres: Array.isArray(genres) ? genres : [genres]

Voorkomt fouten wanneer maar één genre is geselecteerd, want dan komt het als string binnen. Dit zorgt ervoor dat het altijd wordt omgezet naar een array.


6. Afbeelding uploaden en pad opslaan

if (req.file) {
  updateData.imagePath = `/uploads/${req.file.filename}`;
}

Controleert of een afbeelding is geüpload. Als dat klopt wordt het pad opgeslagen in de database, zodat deze later weer kan worden weergegegeven.



# Week 10
(23/06-29/06)
- eindoplevering
- eindreflectie

Eindreflectie op teamrol volgens de STARR-methode:

_Situatie_

Ik heb 10 weken gewerkt aan een matchingsapp m.b.t. concerten samen met mijn groepje. Concertbuddy is een platform waarop gebruikers met elkaar kunnen matchen om samen naar een concert te gaan. 

_Taak_

Ik ben een van de frontenders in mijn groepje, maar ik heb ook de backend van mijn pagina gemaakt. Mijn rol was het volledige ontwerp en coderen van de instellingenpagina. Ik heb ook een ontwerp gemaakt voor de chatpagina, maar het was niet aan mij om die verder uit te werken.

_Actie_

Ik heb onderzoek gedaan, geschetst, schermontwerpen uitgewerkt in Figma volgens de stijlgids en met de ontwerpen als richtlijn de pagina gecodeerd. Ik vond dit fijn om te doen, zodat ik al een visueel voorbeeld had wat ik na kon gaan maken. Ik wilde eerst zorgen dat alles functioneel was voordat ik het ging stylen, maar ik kwam er al snel achter dat ik daar wat meer hulp bij nodig had. Dus toen ben ik verder gaan werken aan de styling, wachtend op een goed moment om met de anderen te gaan zitten om het functioneel te maken. Nadat Thomas en Juriën mij hadden geholpen met de foutmeldingen waar ik op vastliep, ben ik verder gegaan met het functioneel maken van de pagina. Bijna alles is me uiteindelijk gelukt, ik kwam alleen niet meer uit de uitlogknop. Ik heb die laten terugkeren naar de login pagina zodat visueel wel duidelijk is wat de bedoeling was.

_Resultaat_

De pagina is af en helemaal werkend. Ik ben heel erg blij met het resultaat, als je mij aan het begin van dit project had verteld dat ik dit nu zou kunnen had ik het niet geloofd. Ik heb heel veel geleerd over het maken van een webapplicatie. Ik ben trots op het eindresultaat en ik ben heel blij met de voortgang die ik heb geboekt binnen 10 weken. Ik heb van Juriën en Thomas veel geleerd over backend en hoe je het beste een project zoals dit opzet.

_Reflectie_

Ik heb gedurende dit project enorme stappen gemaakt m.b.t. coderen. Ik had al wel met HTML, CSS en Javascript gewerkt, maar nog nooit op dit niveau. De samenwerking ging heel fijn, we schoten elkaar te hulp en communiceerden duidelijk welke afspraken en verwachtingen we met elkaar hadden gesteld. Ik heb veel geleerd van de werkwijze van de anderen. Ik neem de duidelijke opzet van dit project en de nieuwe kennis die ik heb geleerd mee naar volgende projecten, zodat ik die daar ook kan gebruiken.
