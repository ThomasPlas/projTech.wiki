Welcome to the projTech wiki!

# In de Team Wiki leggen we elke functie/pagina uit:
## index/login
Voor mijn onderdeel heb ik me beziggehouden met het maken van de loginfunctionaliteit. Wanneer een gebruiker probeert in te loggen, wordt er eerst gecontroleerd of het ingevoerde e-mailadres en wachtwoord overeenkomen met een bestaand account in de database. Als dit niet het geval is, krijgt de gebruiker een foutmelding te zien. Bestaat het account wel, dan wordt er een sessie gestart waardoor de gebruiker als ingelogd wordt beschouwd. Deze sessie zorgt ervoor dat de gebruiker toegang krijgt tot beschermde pagina’s binnen de website.

// Middleware for session management
app.use(
  session({
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
      secure: process.env.NODE_ENV === "production", 
      // Use secure cookies in production
      httpOnly: true,
      // Prevent client-side JavaScript from accessing cookies
      maxAge: 1000 * 60 * 60 * 2,
      // Session expires after 2 hours
    },
  })
);

## Registration
We hadden eerst de registratie en login pagina op 1 staan meer omdat we dan makkelijk konden checken of de functies werkte. Later hebben we de registratie onderdelen naar de registration pagina gezet en hierbij hebben wij meer filters toegevoegd.

We willen de registratie veel informatie ophalen van de gebruiker maar het moet niet te lang worden qua vragen want we willen niet dat de gebruiker geen account aanmaakt omdat het te veel stappen heeft.
Onze afwegingen voor de informatie die wij binnenhalen: 
* we hebben er voor gekozen om geen geboorte datum op te vragen omdat dat niet perse nodig is om te matchen en leeftijd vinden wij genoeg
* we vragen wel om een proefielfoto want anders weet je niet met wie je matcht 
* we vragen om je email om in te loggen. we gebruiken geen gebruikersnaam omdat je toch match op je eigen naam en dan kunnen we met email de gebruikers uit elkaar houden
* qua matching halen we ook niet te veel filters binnen want dit zou beteken dat je het zo specifiek kan maken dat je misschien niemand vindt
* we hebben dus gekozen voor:
* * leeftijd
* * favoriete genres
* * taal 
* * gender 

Password hashing
Bij het registreren van een account wordt het ingevoerde wachtwoord niet direct in de database opgeslagen. In plaats daarvan wordt het wachtwoord eerst gehashed met behulp van een veilige hashingfunctie. Dit verhoogt de veiligheid van de applicatie aanzienlijk. Wanneer een gebruiker later probeert in te loggen, wordt het ingevoerde wachtwoord opnieuw gehashed en vergeleken met de gehashte versie in de database. Alleen als deze overeenkomen, wordt de gebruiker ingelogd. Hierdoor is het vrijwel onmogelijk voor kwaadwillenden om wachtwoorden direct uit de database te achterhalen, zelfs als ze toegang zouden krijgen.

// Password hashing and salting with bcrypt
async function hashData(data){
  try {
    const salt = await bcrypt.genSalt(10)
    const hashedData = await bcrypt.hash(data, salt)
    return hashedData
  }
  catch(error) {
    console.log("Error hashing password: ", error)
  }
}

// Compare given and stored data
async function compareData(plainTextData, hashedData) {
  try {
      // Compare the plain text data with the hashed data
      const match = await bcrypt.compare(plainTextData, hashedData);
      return match;
  } catch (error) {
      console.error('Error comparing data:', error);
      throw error;
  }
}

Afbeelding via multer
Ik ben begonnen met het bouwen van de pagina voor het aanmaken van een account. Het versturen van gegevens naar de database werkte uiteindelijk goed, mede dankzij hulp van Berry Mulder tijdens de les. Dankzij hem is het nu ook gelukt om geüploade foto's op de server op te slaan, terwijl de URL van de afbeelding in de database wordt bewaard.

Het opslaan van bestanden zoals foto's in de database zelf is niet efficiënt, omdat databases hier niet voor zijn gemaakt. Een link naar een bestand is daarentegen licht en ideaal. De bestanden worden opgeslagen in een aparte map op de server, genaamd uploads.

Voor het uploaden heb ik gebruikgemaakt van de npm-package Multer. Deze tool zorgt ervoor dat de naam van het bestand automatisch wordt vervangen door een unieke code. Zo voorkom je dat bestanden met dezelfde naam elkaar overschrijven.

Een klein probleem waar we tegenaan liepen, was het behouden van de originele extensie van het bestand. Dit is belangrijk, omdat je wilt dat een .jpg ook daadwerkelijk als .jpg op de server blijft bestaan. Dit probleem is opgelost met behulp van de configuratiemogelijkheden van Multer.

Hoewel Multer in principe met allerlei soorten bestanden kan omgaan, is het in dit geval belangrijk om alleen afbeeldingsbestanden toe te staan. Dit wordt niet in Multer zelf geregeld, maar via het formulier op de website. Hier heb ik een limiet toegevoegd op toegestane bestandstypen, zoals .jpg, .jpeg en .png.

// Configure multer storage
const storage = multer.diskStorage({
    destination: function (req, file, cb) {
        cb(null, 'uploads/')
    },
    filename: function (req, file, cb) {
        // Create filename with original extension
        const uniqueSuffix = Date.now() + '-' + Math.round(Math.random() * 1E9)
        cb(null, uniqueSuffix + path.extname(file.originalname))
    }
})

const upload = multer({ storage: storage })

![Login](https://github.com/user-attachments/assets/f5a0536b-b860-4cc0-9912-f03d315b5ee4)

Dit is de eindversie van de login pagina. Zoals je hier ziet is de submit button ook consistent met de buttons op de registreer pagina. Je kan nu op een linkje klikken om te registreren en er is een button die je naar de homepagina leidt zonder te moeten registreren/inloggen. Deze button is iets anders dan de andere buttons omdat het een andere functie heeft, maar het wel duidelijk moet zijn dat het een actie is.

ik heb labels gemaakt met een input waarin een name staat van het onderdeel waar het over gaat en een value per input zodat ik dit kan opsturen naar de database. dus als de name taal is en de gekozen value is Nederlands word aan de database bij de preferences taal: Nederlands opgeslagen. 

Dit heb ik opgezet voor de voorkeuren: leeftijd, geslacht en genre. maar bij genre was het wat lastiger omdat ik die ophaal uit de api dus dat heb ik zo neergezet in de ejs om er voor te zorgen dat de value ook het genre is wat je dan kiest:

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


![Screenshot 2025-06-22 at 19 23 57 1](https://github.com/user-attachments/assets/02319db3-4757-4673-8172-2efdccdc5f09)
![Screenshot 2025-06-22 at 19 24 12 1](https://github.com/user-attachments/assets/50b057ff-d995-4ad3-99be-4af89dfad512)
![Screenshot 2025-06-22 at 19 24 30 1](https://github.com/user-attachments/assets/f0c69493-f8f7-4793-8f0a-c7dd2b654ea3)
![Screenshot 2025-06-22 at 19 24 54 1](https://github.com/user-attachments/assets/c21f8a40-8900-4645-8e34-d62f7c4f29c1)

De registratie is opgesplitst in meerdere stappen om het proces overzichtelijker te maken voor de gebruiker. Dit was een bewuste keuze die we al vroeg in het proces hebben besproken. Op de eerste pagina vul je je persoonlijke gegevens in, en op de tweede je matchingvoorkeuren.

De styling is ontworpen met toegankelijkheid en duidelijkheid in gedachten. Zo hebben we bewust gewerkt met twee verschillende kleuren knoppen: een voor "volgende" en "submit", en een andere voor "vorige", om het verschil in actie duidelijk te maken. Op basis van feedback hebben we ook de tekstkleur op de knoppen aangepast naar wit, omdat de eerdere kleur onvoldoende contrast bood.

Na feedback hebben we de tekst in de invoervelden iets witter gemaakt, zodat deze beter leesbaar is tegen de achtergrond. De ‘choose file’-knop wilden we eigenlijk ook aanpassen, maar dit had minder prioriteit en is bewust niet gedaan vanwege tijdgebrek.

De styling is opgezet door mij, en Juriën heeft meegeholpen bij de stap-voor-stap structuur nadat de styling afgerond was.


## Overview
In onze app hebben we alleen maar Nederlandse concerten dus ik haal op deze manier ook alleen maar Nederlandse concerten binnen:
const urlEvents = `${process.env.API_URL}?countryCode=NL&segmentName=Music&size=100&apikey=${process.env.API_KEY}`;

We hebben voor de concert cards een animatie gemaakt met hoe ze in het beeld komen als je scrolled hierbij heb ik alleen css gebruikt en geen javascript:https://codepen.io/ThomasPlas/pen/RNNzPaK 
Ik wou graag dat de eerst volgende card steeds van de andere kant het scherm in zou komen. Hiervoor heb in odd en even child's gebruikt. Voor de animatie heb ik de animation timeline view gebruikt zodat het zich afspeelt in het zichtbare scherm en deze heb ik een start en eind afstand hierbinnen gegeven dat de animatie ook niet meteen start als het in beeld komt maar als hij onder in het scherm binnenkomt zodat dit de gebruiker niet te veel van de andere content afleid.

Eyso styling:
Op basis van die wireframes ben ik gestart met de overzichtspagina. Hier heb ik de zoekbalk, filterknop en sorteerknop toegevoegd. Deze onderdelen moesten uiteindelijk allemaal functioneel worden.

<img width="274" alt="Scherm­afbeelding 2025-06-23 om 17 28 35" src="https://github.com/user-attachments/assets/ce1992e3-a25c-4557-978c-214564aa21a2" />
<img width="313" alt="Scherm­afbeelding 2025-06-23 om 17 30 41" src="https://github.com/user-attachments/assets/7c7aa59f-5da8-428e-92ef-ee323504ef40" />

Tijdens het bouwen ontstond er nog wat discussie over waar de sorteerfunctie het beste geplaatst kon worden en welke opties relevant waren voor onze gebruikers. Uiteindelijk hebben we gekozen voor sorteren op alfabet en datum. De sorteerfunctie hebben we als losse knop op de pagina geplaatst (en dus niet in het pop-up filtermenu), omdat dit duidelijker en sneller te vinden is voor de gebruiker. Ook zorgt het visueel voor meer balans op de pagina.

<img width="310" alt="Scherm­afbeelding 2025-06-23 om 17 21 09" src="https://github.com/user-attachments/assets/25006a46-3d89-4935-a8e5-4a2d8c3637e5" />


De filterknop is vormgegeven in een opvallende kleur, omdat we deze als belangrijkste actie op de pagina zien. De sorteerknop heeft een neutralere stijl. Beide knoppen blijven zichtbaar wanneer je door de concerten scrollt, zodat je altijd makkelijk kunt filteren of sorteren. Het filtermenu is uiteindelijk als popup gebouwd die het volledige schermoppervlakte inneemt. Het menu en de input types heb ik vervolgens naar onze huisstijl gestyled. Ook heb ik voor de gebruiksvriendelijkheid nog een filter count toegevoegd zodat gebruikers weten dat er wel of geen filters zijn toegepast tijdens het scrollen op de pagina. Met hulp van Thomas is het filteren vervolgens functioneel gemaakt.

<img width="312" alt="Scherm­afbeelding 2025-06-23 om 17 20 59" src="https://github.com/user-attachments/assets/248203f4-a172-446d-935e-d2082dfc03e6" />


De concerten zelf worden weergegeven in cards met data uit de Ticketmaster API. We hebben ervoor gekozen om per card alleen de belangrijkste info te tonen: afbeelding, titel, stad, datum en genre(s). Na een feedbackmoment bleek dat de datum niet zo handig werd weergegeven. Ik heb toen besloten om de datum bovenop de afbeelding te plaatsen. Hierdoor kwam er ook ruimte vrij om de locatie van het evenement toe te voegen op de card.

<img width="312" alt="Scherm­afbeelding 2025-06-23 om 17 39 35" src="https://github.com/user-attachments/assets/16248cf5-4a52-4660-b71b-093698417995" />

De teksten op de cards gebruiken afwisselend wit en paars om ze goed van elkaar te onderscheiden. Genres staan aan de rechterkant van de card voor wat extra symmetrie. Ook heb ik verschillende achtergrondkleuren gekozen voor genre en subgenre, zodat het verschil daartussen duidelijk is.

## Detail
in de detail pagina hebben we de informatie neergezet vanuit de api waarbij wij het idee hadden om zoveel mogelijk relevante informatie over dit concert te tonen. Dit waren
* een foto van het concert
* de titel van het concert
* stad
* datum
* starttijd
* link naar de tickets
* het genre van het concert

Wat we niet meenemen:
* de ticketmap van de sitplaatsen hadden we niet meegenomen want deze bevatte niet de info of plekken al waren uitverkocht
* linkjes naar de verschillende social media van de artiesten
* het land want alle concerten zijn uit nederland dus dit zou niet relevant zijn

Eyso is hierna deze pagina gaan stylen
Op de detailpagina was er meer ruimte voor extra informatie, zoals de begintijd van het concert. Die heb ik een eigen achtergrondkleur gegeven en voorzien van een klokicoon zodat deze makkelijk opvalt.

<img width="313" alt="Scherm­afbeelding 2025-06-23 om 17 21 51" src="https://github.com/user-attachments/assets/1b58b0f8-1521-40a0-81b8-84f26b415f46" />

Ik heb ook de favorietfunctie toegevoegd: een harticoon dat van leeg naar paars gevuld verandert als je een concert opslaat. Daarbij zit een kleine hartslaganimatie voor wat extra leven in de interface.

<img width="63" alt="Scherm­afbeelding 2025-06-23 om 17 22 05" src="https://github.com/user-attachments/assets/788d058c-7708-4c06-bba8-7ef988a0da39" />
<img width="349" alt="Scherm­afbeelding 2025-06-23 om 17 37 00" src="https://github.com/user-attachments/assets/44fd10fa-ee98-4f8e-b777-da726b015b38" />


Onderaan de pagina vind je twee knoppen waarmee je kunt aangeven dat je naar dit concert gaat en matches wilt vinden. Deze zijn ontworpen door Thomas. Verder staat er nog een subtiele link naar Ticketmaster waarmee je direct tickets kunt kopen.

Om vanuit de detailpagina weer terug te gaan naar het overzicht, kun je op het kruisje klikken rechtsboven op de afbeelding. Die knop blijft altijd zichtbaar, zodat je makkelijk terug kunt navigeren.

Later hadden we vanuit de feedback van de feedbacksessie wat extra punten gekregen over de buttons aan de onderkant van de pagina: 
de twee knoppen hadden niet echt iets met elkaar te makenmaar het leek nu op een toevoegen of afwijzen knop terwijl het een ik ga naar dit concert knop was en het checken of er nog tickets waren dus dit hebben we anders gedaan. 
Ik heb nu twee knoppen aan elkaar vast gemaakt waarbij je kan aangeven dat je naar een concert gaat en als je dat doet dan word de tweede knop actief waarmee je opzoek kan gaan naar matches bij dit specifieke concert:
<img width="311" alt="knop" src="https://github.com/user-attachments/assets/915c118e-f775-47d6-9d8a-a91efb71ed4d" />
<img width="305" alt="knop2" src="https://github.com/user-attachments/assets/44ccedd5-e1eb-433a-961c-d99e1fd624f5" />


Als je een ander keer ook op deze pagina komt zie je meteen of je al heb aangegeven of je naar dit concert gaat door deze code:
if (currentUser && Array.isArray(currentUser.goingEvents)) {
    isGoing = currentUser.goingEvents.includes(eventId);
  }
}

De link naar de tickets hebben we nu iets meer ruimte gegeven zodat die nu ook op zichzelf staat.

We halen de pagina op met deze get:
app.get('/detail/:id', async (req, res) => {
const eventId = req.params.id;
Dit zorgt ervoor dat het id ook word ingeladen in de url en het tweede stuk code maakt een const aan warmee we op de pagina de relevante informatie opgehaald kan worden vanuit de api met de id van het specifieke concert.

## Matching/concertMatching
De matching pagina is in twee delen opgedeelt een post en een get route waarbij we in de get route mensen ophalen waarmee je kan matchen en in de post routes naar de database sturen of je wel of niet wil matchen. 

In de get route wil je alleen gebruikers tonen die binnen je eerder aangegeven voorkeuren valt. Dus we filteren op min/max leeftijd, genres, het gender waar je mee wil matchen en je voorkeur voor een gesproken taal. Als we alleen dit hadden gedaan had je dus ook mensen gekregen die misschien wel binnen jou voorkeuren valt maar val je ook binnen die van hun is dan de vraag. Hiervoor hebben we ook code toegevoegd om te kijken of naast binnen je eigen voorkeuren jij ook binnen die van hun valt.

bij het matchen van gebruikers wouden wij eerst code gebruiken als groter dan >=, gelijk aan === etc. maar dit lukte niet. dit hebben wij aan chat gevraagd waarom niet en toen gaf hij ons aan dat mongodb eigen operatoren heeft zoals [$gte] wat eigenlijk hetzelfde is als >=. dus dit hebben wij verder gebruikt voor de matching van database gegevens. (https://www.mongodb.com/docs/manual/reference/operator/query/gte/#-gte)

Bij het matchen vallen de mensen in matches in 1 van 3 groepen: match, pendingMatch en noMatch. Dit doen we om er voor te zorgen dat je allen wederzijdse matches krijgt. We voegen de noMatch toe zodat je ook de mensen die je op afwijzen heb geswiped niet meer kan zien.

Dat doen we met de volgende code:

    const excludedIds = [
      ...(currentUser.pendingMatch || []),
      ...(currentUser.noMatch || []),
      ...(currentUser.match || [])
    ];
de spread (...) zorgt er voor dat de items zichtbaar worden als een array achter elkaar neergezet en niet los omdat ze uit apparte arrays komen. daarna checkt hij of je met deze persoon al een keer heb gematched en als laatst maakt hij een lege array op het moment dat er geen informatie is om een fout tegen te gaan.

De concert matching pagina is ietsjes anders. Bij het ophalen van de matches hebben wij de genres er uit gehaald want als ik naar een rock concert wil voor 1 keer en deze niet in mijn genres heb staan zal de kans op een match zeer klein zijn. Bij het matchen wordt ook het concert meegegeven als je met iemand matched. 

Later bij het maken van de concertmatching pagina kregen we een fout in het matchen dit kwam omdat er nu een id werd meegegeven naast de gematchte persoon en dit werd dan in een object gezet. Om dit op te lossen hebben we deze code toegevoegd:

const excludedIdStrings = excludedIds.map(item => {
      if (typeof item === 'object' && item !== null && item._id) {
        return item._id.toString();
      }
      return item.toString();
    });

dit zorgt er nu voor dat objecten met een id van de gebruiker en concert ook worden omgezet naar een string.

In de post route staat nu deze code om te kijken of er een match is:

const hasMatchedMe = (targetUser.pendingMatch || []).some(match => {
      if (typeof match === 'object' && match._id) {
        return match._id.toString() === currentUserId &&
               (!eventId || match.eventId === eventId);
      }
      return match === currentUserId; 
    }

hierbij checken wij of de andere gebruiker mijn id heeft staan bij pendingMatch en als dit zo is wordt deze persoon bij mij als match opgeslagen en bij de ander doet hij dan hetzelfde.

Om er dan voor te zorgen dat je niet een persoon als match en pendingMatch heb tegelijkertijd hebben halen wij de pendingMatch weg zodra er een match is:

if (hasMatchedMe) {
      // Wederzijdse match!
      await dbUsers.updateOne(
        { _id: new ObjectId(currentUserId) },
        {
          $addToSet: {
            matched: { _id: new ObjectId(targetUserId), ...(eventId && { eventId }) }
          },
          $pull: {
            pendingMatch: { _id: new ObjectId(targetUserId), ...(eventId && { eventId }) }
          }
        }
      );

hierna doe ik dan ook hetzelfde bij de targetUserId wat ikhier doe bij currentUserId

## Account/profile
Op de pagina kijken wij of je bent ingelogd omdat je anders geen profiel zou kunnen zien. daarvoor heb ik deze code gebruikt:
if (!userId || !ObjectId.isValid(userId)) {
  return res.redirect("/");
}
hierbij wordt je terug gestuurd naar de inlogpagina als je nog geen account heb

Op de pagina van de gebruiker zijn account wouden wij een aantal dingen tonen:
* je eigen informatie die je opgeeft bij het registreren dus je
* * genres
* * persoonsgegevens
* * matchvoorkeuren
* je matches
* je favorieten
* concerten waar je heen gaat

we hadden ook de awaiting matches toe kunnen voegen maar als er dan eentje uitvalt voelt het alsof je bent afgewezen. En dit wouden we niet.

De matches halen we op door te kijken of er matches zijn via de matched id's in je profiel. als je matches heb halen we van deze persooon zijn naam, achternaam en profielpagina op en dit zetten we in een array:
const matchedIds = gebruiker.matched
  .map(item => (item._id ? item._id.toString() : null))
  .filter(id => id && ObjectId.isValid(id))
  .map(id => new ObjectId(id));
if (matchedIds.length > 0) {
  matchedUsers = await db.collection('users')
    .find({ _id: { $in: matchedIds } })
    .project({ firstName: 1, lastName: 1, imagePath: 1 })
    .toArray();
}

Daarnaast halen wij de de favoriete op door te kijken of de gebruiker favoriete in array een favoriet concert hebben opgeslagen in zijn account:
Ik kijk of er een array is met daarin favorites en hiervanuit 
if (Array.isArray(user.favorites) && user.favorites.length > 0) {
}
ik doe het zelfde bij het ophalen van de concerten waar je geen gaat.

We gebruiken een kopie van deze code voor de profile pagina wat de pagina is van een van jou matches waar je meer info van hun kan vinden. we hebben hier wel de matches van deze gebruiker weg gehaald want wij vonden het niet netjes om de matches van iemand anders te laten zien dit kan als prive worden beschouwd door een gebruiker.

Tess

![Screenshot 2025-06-23 at 12 20 16 1](https://github.com/user-attachments/assets/0cff86c4-ed9b-451c-b15b-c5b5a721a89a)
![Screenshot 2025-06-22 at 19 20 49 1](https://github.com/user-attachments/assets/4c6cb11d-c991-451b-9180-35d9807a30e8)
![Screenshot 2025-06-22 at 19 21 12 1](https://github.com/user-attachments/assets/d8ec8297-a42a-4a78-b081-16de5e71c71b)
![Screenshot 2025-06-22 at 19 21 37 1](https://github.com/user-attachments/assets/667957ec-3fd4-4c26-a329-91d5167aa72f)

De accountpagina toont de persoonlijke informatie van de gebruiker op een overzichtelijke en consistente manier. Bovenaan zie je de profielfoto en naam. De locatie-informatie (regio) is vervangen door de datum waarop iemand zich heeft geregistreerd. Dit zie je als "Buddy sinds".

De favoriete genres worden weergegeven met een nummer erboven, als een soort persoonlijke toplijst. Deze volgorde is willekeurig, maar de genummerde stijl geeft het een speels en persoonlijk karakter. Dit is net als de matches, favorieten en events waar je naartoe gaat, horizontaal scrollbaar. Hierdoor blijft de pagina overzichtelijk en wordt verticale scroll vermeden zodat de pagina niet zo lang wordt.

De sectie met matchingvoorkeuren is bewust simpel gehouden, zonder opvallende vormen omdat de focus vooral ligt op de matches en evenementen. De matches worden getoond met profielfoto en naam, en ook dit onderdeel scrollt horizontaal voor consistentie.

De weergegeven evenementen (favorieten en "ik ga naar") zijn in dezelfde stijl als op de homepage. Zo blijft de interface herkenbaar en kunnen gebruikers in één oogopslag de belangrijkste info per event zien.

Onderaan staat een link naar de profielinstellingen. Deze is bewust niet vormgegeven als opvallende knop, omdat het een secundaire actie is, de focus moet liggen op de matches en events als hoofdonderdelen van de pagina.


## Profile settings
Bovenaan begint het met een blok waar je je profielinstellingen kan zien en aan kan passen, zoals profielfoto en (gebruikers)naam. Daarna komen instellingen die te maken hebben met privacy, beveiliging en andere account-gerelateerde instellingen. Dan komen instellingen over de content/mensen die je te zien krijgt binnen de app. Onderaan kun je uitloggen en staan de support instellingen zoals terms of service en community guidelines.
Kort gezegd staan de instellingen gerangschikt van persoonlijk (bovenaan) naar globaal (onderaan).

Dus, wat wil de gebruiker allemaal aan kunnen passen?
1.⁠ ⁠Alle informatie die tijdens de onboarding is ingesteld
2.⁠ ⁠Accountmanagement: aanpassen van email/telefoonnummer, gebruikersnaam en wachtwoord, geboortedatum, geslacht, provincie, bio, account verwijderen.
3.⁠ ⁠Mijn concertvoorkeuren: genre’s, artiesten, sfeer, locatie/provincie.
4.⁠ ⁠Mijn matchvoorkeuren: kies met welke leeftijdscategorieën, geslachten en provincies je gematched wil worden.
5.⁠ ⁠Mijn chatvoorkeuren: geblokkeerde accounts.
6.⁠ ⁠Notificaties: pas aan of je chatnotificaties en concertnotificaties van favoriete artiesten/genre’s/sfeer/locatie wil krijgen.
7.⁠ ⁠Uitloggen
8.⁠ ⁠(Support: help, about)


Schetsen
Toen zijn we eerste ideeën voor de mogelijke instellingenpagina lay-out gaan schetsen. Er is gekeken naar apps zoals Pinterest en Instagram ter inspiratie. Daarnaast hebben we rekening gehouden met de stijlgids door bijvoorbeeld ronde knoppen te gebruiken.

Schermontwerpen
Voordat er werd begonnen met coderen, hebben we de schetsen uitgewerkt tot ontwerpen in Figma op basis van het proces tot dan toe.

![Frame 1 (2)](https://github.com/user-attachments/assets/3a213505-388d-4dbb-a6a7-1a87e727db5b)

Code
Er wordt gebruik gemaakt van Multer om de informatie uit het formulier op te halen.

D.m.v. de uitleg op deze pagina (https://www.npmjs.com/package/multer) is Multer geïmplementeerd in de pagina. Eerst werd er gewerkt met een dummy user en een locale uploads folder, dit is later vervangen door de database.

In de commits in branche Lynn is te zien hoe de pagina stukje voor stukje werkend is gemaakt, zodat de informatie wordt opgehaald uit de database en aangepast kan worden. Dit is gedaan op basis van de code die is geschreven op de registratiepagina. De gekozen instellingen worden vanuit het registreren opgeslagen in de database. Op de instellingenpagina wordt die informatie weergegeven, en via de bewerk knop wordt dit ontgrendeld en kan het bijgewerkt worden. Elk onderdeel is stukje voor stukje volledig werkend en gecommit voordat er aan de volgende werd begonnen en tussendoor zijn er steeds wat CSS changes gedaan. De overbodige CSS is er op het einde uitgehaald. De pagina is zo goed als af, het is  alleen niet gelukt om de uitlogknop helemaal werkend te maken. Voor nu leidt die terug naar de inlogpagina, zo is het idee in ieder geval helder.

Hier volgt een toelichting van de belangrijkste code uit server.js.:
⁠Uploadmap aanmaken
const uploadDir = path.join(__dirname, 'uploads');
if (!fs.existsSync(uploadDir)) {
  fs.mkdirSync(uploadDir);
}
Controleert of de map uploads bestaat; zo niet, dan wordt deze aangemaakt. Dit is nodig voor het opslaan van geüploade bestanden (profielfoto’s). het voorkomt fouten bij het ontbreken van de map.

⁠Gebruiker ophalen via sessie
const userId = req.session.user && req.session.user.id;
if (!userId) {
  return res.redirect('/');
}
Haalt de ingelogde gebruikers-ID uit de sessie. Als de gebruiker niet is ingelogd (geen sessie) wordt de gebruiker doorgestuurd naar de homepage. Dit is een belangrijke stap voor de beveiliging.

⁠Taalvoorkeur correct afhandelen
let gekozenTaal = taal;
if (taal === 'anders') {
  gekozenTaal = req.body.taalAnders || null;
}
De taalkeuze wordt automatisch aangepast als de gebruiker de optie anders kiest. Er kan dan een taal in een tekstvak getypt worden die wordt opgeslagen.


⁠Omgaan met één of meerdere genres
genres: Array.isArray(genres) ? genres : [genres]
Voorkomt fouten wanneer maar één genre is geselecteerd, want dan komt het als string binnen. Dit zorgt ervoor dat het altijd wordt omgezet naar een array.

Afbeelding uploaden en pad opslaan
if (req.file) {
  updateData.imagePath = ⁠ /uploads/${req.file.filename} ⁠;
}
Controleert of een afbeelding is geüpload. Als dat klopt wordt het pad opgeslagen in de database, zodat deze later weer kan worden weergegegeven.


