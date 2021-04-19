Welcome to the DatingApp2021 wiki!

# Introduction

# Concept

## Job stories
1. Filter
Wanneer ik een profiel aangemaakt heb en andere profielen van andere gebruikers zie, wil ik de mogelijkheid hebben om te kunnen filtreren tussen deze profielen, zodat ik profielen zie die het beste bij mij aansluiten.

2. Inloggen
Wanneer een persoonlijk profiel heb aangemaakt, wil ik dat mijn gegevens veilig zijn en dat ik de mogelijkheid hebben om in te loggen op dit profiel, zodat ik een persoonlijke pagina heb waar ik mijn gegevens in kan zien.

3. Chatten
Wanneer ik een match heb gevonden, wil ik de mogelijheid hebben om te kunnen chatten met deze persoon, zodat ik hem of haar beter leer kennen.

4. Match
Wanneer ik gebruik maak van een dating app, wil ik dat de app mij suggesties geeft van een mogelijke match, zodat ik makkelijker de matches kan vinden en een connectie kan leggen.

5. Profiel (aanpassen)
Wanneer ik gebruik maak van een dating app, wil ik een persoonlijk profiel kunnen maken en aanpassen, zodat ik gematched wordt op basis van mijn intresses.

### Profiel (aanpassen)
Requirements list
* Valide inputvelden (formulier): 
 Wachtwoord (gecensureerd),
 Wachtwoord controle (gecensureerd),
 Geboortedatum,
 Woonplaats,
 Geslacht,
 Intresses (veld),
 Op zoek naar (veld)
* Afbeelding(en) toevoegen
* Opslag
* Background data in database
* Submit button

## Target audience
Perfect plant buddy
Do I need to be rich to be happy?
What do I need to eat tonight?
Flower match = Welke bloem past bij jou?


# Configuration

# Server-side

Vragen:

- How does `require` work under the hood?
- What's the difference between `dependencies` and `devDependencies`?
*Aan devdependencies heeft alleen de developer wat, het zijn tools handig voor developing en niet packetten die je gaat gebruiken in de applicatie*
- What are the differences between `global` and `local` dependencies?
*Global betekend dat het op de pc is geïnstaleerd. Het is nu mogelijk om het packet in de teminal te gebruiken.*
- What tasks can you run with `npm run scripts`?
*Je kan dan custom scripts runnen vanuit de boilerplate*

- The server you just wrote? Where does it live? What happens if you turn off your computer?
*Het is een [localhost](http://localhost) - lokaal op de host dus op mijn computer*
- What's `localhost` and how does it defer from a full domain?
*Full domain is altijd beschikbaar op hoge capaciteit omdat het op een externe server wordt gehost. Local alleen op de pc, dus beperkt beschikbaar.*

# Client-side

# Theorie

## Version Control
Versie controlle is een systeem die veranderingen bijhoudt. Het maakt het mogelijk om vorige versies op te halen om bijvoorbeeld veranderingen te vergelijken. Dus wanneer er iets fout gaat kan er altijd terug gekeken worden naar de laatst werkende staat.

Local Version Control Systems = Simpel weg opslaan in een andere directory. Echter zeer fout gevoelig en niet geschikt voor team projecten.

Centralized Version Control Systems = Een single server die alle versie bestanden bijhoudt. Geschikt voor meerdere ontwikkelaars, doordat iedereen idividueel de bestanden van de server erop kan zetten of er vanaf kan halen. Nadelen aan deze manier zijn dat de server aan moet zijn om bij de bestanden te kunnen. Als de hard disk van de database corrupt is, is alles verloren. 

Distributed Version Control Systems (DVCSs) = De gebruikers hebben de repository van de server lokaal opgeslagen. Zo ontstaan er meerdere "clonen" van de server, die wanneer de server corrupt raakt kan herstellen. Dit wordt toegepast bij Git. 

## Git
Git slaat zijn data op in "snapshots", elke keer wanneer je "commit", of de staat van je project opslaat, maakt Git een foto van hoe je bestanden er uitzien op dat moment. Vervolgens kijkt hij welke files niet zijn veranderd en slaat deze niet op omdat deze van de vorige versie al is opgeslagen. Git ziet zijn data meer als "stream of snapshots". 

De drie staten
Modified = betekend dat het bestand is veranderd maar nog niet is gecommit.
Staged = betekend dat het bestand is gemarkeerd om gecommit te worden in de huidige versie.
Committed = betekend dat de data veilig is opgeborgen in de lokale database.

> Tip: Probeer zo vaak mogelijk te committen tussen het werken door. Denk aan 5 á 6 kleine commits tussendoor en aan het einde van de werkdag een grote commit.

Branch
Een branch is een vertakking van je main project, dit wordt een nieuwe omgeving. Hier kun je vrijuit nieuwe ideeën uitwerken zonder dat het de main branch aangetast wordt. De commits komen ook op de aftakking en wanneer je uitwerking klaar is kan deze gecontroleerd worden door andere waarmee je samen werkt om vervolgens toe te voegen aan de main branch.

License
Een license is nodig wanneer de ontwikkelaar van een project wilt dat zijn of haar code open source wordt. Open source betekend dat iedereen vrij is om de geschreven code te gebruiken, studeren, aan te passen en te distributeren naar zijn of haar eigen project. Standaard valt geschreven code onder de copy-write wet, waarbij het dus illegaal is geschreven code door een ander te gebruiken. Een open source license kan overgenomen worden van via [choosealicense.com](https://choosealicense.com/), er zijn een aantal gestandaardiseerde licenties.


### Cheat sheet
Gebruik `git add file_name` of `git add *` om bestanden toe te voegen aan modified files.
Gebruik `git commit` om deze bestanden op te bergen in de lokale database.
Gebruik `git push` om de bestanden op de lokale database toe te voegen aan de online database van de Github.
Gebruik `npm init -yes` om de inhoud van de package.json weer te geven.


# Meta

[https://www.digitalocean.com/community/tutorials/how-to-create-a-web-server-in-node-js-with-the-http-module](https://www.digitalocean.com/community/tutorials/how-to-create-a-web-server-in-node-js-with-the-http-module)