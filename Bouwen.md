De bouwfase begon vooral met het verkennen van mijn opties voor de kaart. Ik kwam al snel de javascript api voor google maps tegen en begon de api documentation te bestuderen. Na wat rond gegoogled te hebben was het al snel duidelijk dat dit mijn beste optie was voor mijn doel met mijn huidige vaardigheid. Het was wel de eerste keer dat ik een API zou gebruiken en uiteraard de eerste keer dat ik deze specifieke API zou gebruiken. De documentatie is gelukkelig erg duidelijk en ik kon met weinig moeite de benodigde informatie vinden.

Nadat ik de keuze had gemaakt begon ik met een initiele html structuur neer zetten zoals beschreven in de breakdown schets. Dit was zonder de latere divs die nodig bleken voor het wrappen van verschillende elementen.

![image](https://user-images.githubusercontent.com/45001009/195729087-d79bb94c-37c5-437c-b497-21163be4bc28.png)

Ook begon ik de eerste implementatie van de kaart via javascript. Ik had toevallig voor een eerder project een api key bij google aangemaakt, deze kon ik vervolgens makkelijk gebruiken voor de maps api. De eerste implementatie was na wat gedoe een succes en ik kon een kaart weergeven en bewerken via Javascript.

![image](https://user-images.githubusercontent.com/45001009/195729743-7a834195-53fd-419b-a579-437b0277a8c3.png)

Het volgende onderdeel was het toevoegen van markers op de locaties van de verschillende smart zones. Hier kwam ik ook mijn eerste probleem tegen, namelijk het gebruik van een JSON bestand. De informatie over de smart zones is namelijk doorgegeven in een JSON bestand dus ik had het idee om dit direct te gebruiken in mijn code. Ik begon informatie opzoeken over gebruik hiervan aangezien ik dit niet eerder had gedaan. Ik kwam al snel tegen het feit aan dat dit op verschillende manieren kon dus ik begon met experimenteren.

![image](https://user-images.githubusercontent.com/45001009/195731966-92f718ca-8357-4746-bc92-15529067c19e.png)

Na wat rondgespeeld te hebben koos ik ervoor om het toch te laten liggen omdat het gebruik buiten de scope van de opdracht viel en ik al genoeg te leren had met de nieuwe API. Ik heb er toen voor gekozen om zelf een array op te zetten met de verschillende longitudes en latitudes en een titel. Locaties worden in javascript en de api aangegeven door de longitudes en latitudes waardes die samen een punt op de aarde representeren. Deze implementatie ging goed en met hulp van een for loop en de documentatie heb ik een functie opgezet die markers neerplaatst gebaseerd op de waardes in het array. Ook worden deze markers klikbaar gemaakt door een eventlistener. Deze markers zullen dan een infowindow boven de marker weergeven met informatie.

![image](https://user-images.githubusercontent.com/45001009/195732731-d0a5d9e7-3d47-4fe5-b5bc-e443852bb22c.png)

Ik begon hier ook te werken aan de algemene styling voor de pagina zodat ik de elementen in de goede plaats had. Hier realiseerde ik me dat ik verschillende buttons had die allemaal dezelfde functie hadden, namelijk het centreren van de map op een bepaald punt. Ik heb hier toen gebruik gemaakt van queryselectorAll en een for loop om een functie te maken die alle buttons met een bepaalde class linkt aan een locatie in het eerder opgezete array en hier vervolgens op centreert.

![image](https://user-images.githubusercontent.com/45001009/195733080-87bd8350-9858-4763-8cf5-348441adcda5.png)
![image](https://user-images.githubusercontent.com/45001009/195733107-ace9c73b-6c96-4720-bb17-135739714edb.png)

Hiermee was de basis van het project volledig opgezet en dit kwam toevallig overeen met het einde van week 2. Week 3 bestond vooral uit het toevoegen van functies van minder groot belang en het stylen van de pagina. Hier schreef ik de eerste functie voor mijn uitklappende lijst waar ik gebruik gemaakte van classlist in js en een animatie in CSS. Dit werkte zoals verwacht totdat ik er achter kwam dat ik op mobiel de lijst ingeklapt wou hebben en op desktop uitgeklapt. Dit zorgde ervoor dat ik dit omzette naar een toggle met een class en een transition wat een stuk beter werkte en dit liet werken zoals ik wou.

![image](https://user-images.githubusercontent.com/45001009/195733589-4c0bd17d-54d7-4cc4-be39-fc4e1af9c660.png)

Het laatste deel van de bouw fase bestond vooral uit de styling met toevoeging van hovers en dergelijke en het optimaliseren van de mobiele layout. Om dit te bereiken heb ik de zoekbar verstopt na de verschillende media breakpoints en vervangen door een zoek icoon. Na hier op te klikken komt er een extra zoekbar te voorschijn onder de header.

![image](https://user-images.githubusercontent.com/45001009/195739153-238bcb00-2495-48fa-a42d-639a90b3e368.png)
![image](https://user-images.githubusercontent.com/45001009/195739178-6b2e72fe-0041-458e-88c7-d76adeca2e6a.png)

