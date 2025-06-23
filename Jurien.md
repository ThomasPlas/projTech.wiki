## Week 3

In deze week zijn de groepjes gemaakt. Begonnen met wat ideeën:

- Huisdieren uitlaatservice
- Een app om iemand te vinden om mee naar een concert te gaan

We zijn begonnen met het aanmaken van een GitHub repository en het project op iedereens computer werkend krijgen. Ook is er een [Figma-bestand](https://www.figma.com/design/5gI4uNLuEbqr03MOTXNXnr/Project-tech?node-id=0-1\&p=f\&t=1cFFreCNhqwlPssH-0) aangemaakt en zijn we gestart met de wireframes voor de app.

---

## Week 4

We hebben een MongoDB database opgezet en gekoppeld aan het project. De eerste routes zijn gemaakt om gebruikersdata naar de database te sturen. Tijdens de feedbacksessie hebben we besproken welke data we wel en niet moeten opslaan. Omdat concertdata erg groot is, slaan we alleen het concert-ID op en niet de volledige dataset.

### Feedback sessie 1

Tijdens de feedbacksessie heb ik laten zien welke data we willen opslaan voor gebruikers. Thomas heeft de API gekoppeld waarmee we concertdata ophalen. We hebben besloten om enkel de concert-ID op te slaan in de database.

**Voorbeeldcode:**

```js
app.post('/form', upload.single('img'), async (req, res) => {
    const newUser = { ... };
    await db.collection('users').insertOne(newUser);
    res.redirect('/');
});
```

---

## Week 5

Ik ben begonnen aan de pagina voor het aanmaken van een account. Het versturen van data naar de database werkte uiteindelijk goed, mede dankzij hulp van Berry Mulder tijdens de les. Dankzij hem is het ook gelukt om geüploade foto's op te slaan op de server, terwijl de URL van de afbeelding in de database wordt opgeslagen.

Multer wordt gebruikt voor het uploaden van bestanden. De afbeeldingen worden opgeslagen in een aparte map (`/uploads`). Multer geeft elk bestand een unieke naam om te voorkomen dat bestanden met dezelfde naam elkaar overschrijven. We hebben ook ingesteld dat de originele bestandsextensie behouden blijft en alleen afbeeldingsformaten als `.jpg`, `.jpeg` en `.png` worden geaccepteerd.

### Feedback sessie 2

Tijdens deze sessie heb ik de uploadfunctie voor bestanden laten zien. Omdat dit al een dag eerder met Berry was besproken, had ik geen aanvullende vragen meer.

**Voorbeeldcode Multer setup:**

```js
const storage = multer.diskStorage({
    destination: function (req, file, cb) {
        cb(null, 'uploads/')
    },
    filename: function (req, file, cb) {
        const uniqueSuffix = Date.now() + '-' + Math.round(Math.random() * 1E9)
        cb(null, uniqueSuffix + path.extname(file.originalname))
    }
});
const upload = multer({ storage: storage });
```

---

## Week 6

De focus lag deze week op het verder verbeteren van bestaande functies en het verwerken van feedback. Er zijn geen grote nieuwe features toegevoegd, maar wel meerdere kleine verbeteringen in gebruiksvriendelijkheid en foutafhandeling.

### Feedback sessie 3



---

## Week 7

Begin van de week ben ik samen met Thomas bezig geweest met het registratieformulier. Deze had ik deels al gemaakt om te testen of we data in de database kregen en om foto's te kunnen uploaden. Nu was het tijd om dit uit te breiden met alle informatie die we nodig hebben voor gebruikersaccounts. Thomas had alle genres al opgehaald voor de filters; die hebben we nu ook gebruikt als opties in het registratieformulier.

Daarnaast is er een leeftijdsslider toegevoegd waarmee je de minimale en maximale leeftijd van je matches kunt instellen. Omdat het formulier vrij lang werd, hebben we dit onderverdeeld in fieldsets zodat we hier later een multi-step formulier van kunnen maken met CSS.

### Feedback sessie 4

Ik kon deze sessie niet bijwonen wegens een huisartsafspraak. De woensdag ervoor heb ik mijn werk en vragen besproken met Thomas, die op donderdag de presentatie heeft gedaan en daar feedback op heeft gekregen. Eén van de dingen die ik daarna heb opgepakt, is het toevoegen van een Linter aan het project.

---

## Week 8

Deze week heb ik samen met Thomas gewerkt aan de matchingpagina. Wanneer je een account aanmaakt, vul je je matchvoorkeuren in. Op basis daarvan worden nu geschikte personen weergegeven. Daarbij filteren we automatisch je eigen account eruit.

We slaan in de gebruiker-collectie op welke personen een gebruiker wel of niet heeft geliked. Dit maakt het mogelijk om matches op te slaan en later terug te tonen in het profiel.

### Feedback sessie 5

Tijdens deze sessie hebben we besproken hoe we een gastaccount kunnen verwerken in de database. Ook hebben we gekeken naar hoe we matches kunnen opslaan en laten zien. De conclusie was dat we dit het beste kunnen doen via een aparte collection gekoppeld aan de gebruiker. Voor nu slaan we deze informatie binnen de bestaande user-collectie op.

**Voorbeeldcode matching logic:**

```js
const initialQuery = {
  _id: { $ne: new ObjectId(currentUserId) },
  age: { $gte: prefs.minAge, $lte: prefs.maxAge }
};
```

---

## Week 9

Ik heb de loginpagina uitgebreid. Er is nu een optie om je wachtwoord zichtbaar te maken. Daarnaast zijn de opties toegevoegd om een nieuw account aan te maken of verder te gaan als gastgebruiker. Ook zijn er pop-ups toegevoegd voor matches en zijn de profielen van gematchte gebruikers publiek zichtbaar gemaakt. Op de vrijdag zijn Thomas en ik ongeveer de hele vrijdag bezig geweest om alle code van idereen samen te voegen. Niet iedereen was blijkbaar up to date waardoor na het samenvoegen code weer weg was en delen van de app niet werkte.

```js
 // Popup logica
let match = null;
if (req.query.matchId) {
    match = await db.collection('users').findOne({ _id: new ObjectId(req.query.matchId) });
}
```

---

## Week 10

De laatste week stond in het teken van afronding en finetuning. Alle variabele- en klassenamen zijn omgezet naar camelCase en Engels voor meer consistentie in het project. Deze standaarden hebben we in het begin van het project met elkaar afgesproken alleen is het niet iedereen gelukt om zich daar aan te houden. Het heeft Thomas en mij ruim een halve dag gekost om dit over het hele project recht te trekken.

