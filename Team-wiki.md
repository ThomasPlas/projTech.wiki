Welcome to the projTech wiki!

Feedback 05/06

* Hoger contrast in invulvelden
* Felle contrastkleur toevoegen of paars meer laten terugkomen
* Knoppen en headings constrastkleuren geven
* Bij elke pagina opnieuw events ophalen? Unieke identifier van een event gebruiken op detailpagina als de api dat ondersteunt
* Met build tools css samenvoegen tot 1 stylesheet, maar dat je nog wel in aparte bestanden kan werken
* Linters gebruiken

# In de Team Wiki leggen we elke functie/pagina uit:
## index/login
Jurien
backend

Tess
styling

## registration
we hadden eerst de registratie en login pagina op 1 staan meer omdat we dan makkelijk konden checken of de functies werkte. Later hebben we de registratie onderdelen naar de registration pagina gezet en hierbij hebben wij meer filters toegevoegd.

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



Jurien:
Password hashing
Afbeelding via multer


Thomas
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

Tess 
styling

## overview
Thomas

In onze app hebben we alleen maar Nederlandse concerten dus ik haal op deze manier ook alleen maar Nederlandse concerten binnen:
const urlEvents = `${process.env.API_URL}?countryCode=NL&segmentName=Music&size=100&apikey=${process.env.API_KEY}`;


Thomas styling:
We hebben voor de concert cards een animatie gemaakt met hoe ze in het beeld komen als je scrolled hierbij heb ik alleen css gebruikt en geen javascript:https://codepen.io/ThomasPlas/pen/RNNzPaK 
Ik wou graag dat de eerst volgende card steeds van de andere kant het scherm in zou komen. Hiervoor heb in odd en even child's gebruikt. Voor de animatie heb ik de animation timeline view gebruikt zodat het zich afspeelt in het zichtbare scherm en deze heb ik een start en eind afstand hierbinnen gegeven dat de animatie ook niet meteen start als het in beeld komt maar als hij onder in het scherm binnenkomt zodat dit de gebruiker niet te veel van de andere content afleid.

, Eyso
styling

## detail
Thomas
in de detail pagina hebben we de informatie neergezet vanuit de api waarbij wij het idee hadden om zoveel mogelijk relevante informatie over dit concert te tonen. Dit waren
* een foto van het concert
* de titel van het concert
* stad
* datum
* starttijd
* link naar de tickets
* het genre van het concert

wat we niet meenemen:
* de ticketmap van de sitplaatsen hadden we niet meegenomen want deze bevatte niet de info of plekken al waren uitverkocht
* linkjes naar de verschillende social media van de artiesten
* het land want alle concerten zijn uit nederland dus dit zou niet relevant zijn

Eyso is hierna deze pagina gaan stylen
voor de styling: Eyso styling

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

## matching/concertMatching
De matching pagina is in twee delen opgedeelt een post en een get route waarbij we in de get route mensen ophalen waarmee je kan matchen en in de post routes naar de database sturen of je wel of niet wil matchen. 

In de get route wil je alleen gebruikers tonen die binnen je eerder aangegeven voorkeuren valt. Dus we filteren op min/max leeftijd, genres, het gender waar je mee wil matchen en je voorkeur voor een gesproken taal. Als we alleen dit hadden gedaan had je dus ook mensen gekregen die misschien wel binnen jou voorkeuren valt maar val je ook binnen die van hun is dan de vraag. Hiervoor hebben we ook code toegevoegd om te kijken of naast binnen je eigen voorkeuren jij ook binnen die van hun valt.

bij het matchen van gebruikers wouden wij eerst code gebruiken als groter dan >=, gelijk aan === etc. maar dit lukte niet. dit hebben wij aan chat gevraagd waarom niet en toen gaf hij ons aan dat mongodb eigen operatoren heeft zoals [$gte] wat eigenlijk hetzelfde is als >=. dus dit hebben wij verder gebruikt voor de matching van database gegevens. (https://www.mongodb.com/docs/manual/reference/operator/query/gte/#-gte)

bij het matchen vallen de mensen in matches in 1 van 3 groepen: match, pendingMatch en noMatch. Dit doen we om er voor te zorgen dat je allen wederzijdse matches krijgt. We voegen de noMatch toe zodat je ook de mensen die je op afwijzen heb geswiped niet meer kan zien.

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

## account/profile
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
styling

## profile settings
Lynn


