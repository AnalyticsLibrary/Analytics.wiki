SQL kent vele praktische implementaties gebaseerd op een solide, theoretische fundering. Leveranciers zullen uiteraard verschillen in de manier waarop ze deze theorie implementeren, evenzo als onze eigen SQL engine. Maar over het algemeen, wanneer je voldoende bent opgeleid wat betreft logica en wiskunde, zou je gemakkelijk je vragen verzoeken moeten kunnen formuleren. 

Echter, SQL kan ook gemakkelijk worden misbruikt door deze toe te passen als een taal binnen scenarios waar dit niet past. Een Turing machine bouwen in SQL? Natuurlijk, dit is mogelijk, maar niet aan te raden. De sinus van een getal berekenen met uitsluitend SQL? Ga je gang, uitvoerbaar, maar ik zou aanraden om te wisselen naar een taal die beter geschikt is voor wiskundige formules.

En in de van de gevallen waar SQL wel een goede taal van keuze is, zijn er meerdere manieren om tot een correct resultaat te komen en zelf nog meer manieren om tot een ogenschijnlijk correct resultaat te komen.

De gekozen aanpak is vaak gerelateerd aan de leverancier-specifieke functionaliteit, zoals met Oracle 6, waar je alleen de regel-gebaseerde optimizer had en zelf lichtelijk verwarrende semantische overeenkomsten en verschillen had tussen '' en null.

Maar zelfs op een leverancier-specifiek platform zijn er een aantal vuistregels, die wanneer toegepast, de juistheid en onderhoudbaarheid drastisch verbeteren. 
Wij vragen dat deze regels zijn toegepast op code voordat we zaken op onze SQL-engine accepteren (tenzij het natuurlijk een geval is waarbij het toepassen van de regels een probleem in onze SQL-engine omzeilt).

## Gebruik Kolomindeling

Ondanks dat schermen steeds breder en breder worden, het gebruik van kolommen om je code in te delen maakt het gemakkelijker om fouten in je code te vinden:

    select EXPRESSION
    ,      EXPRESSION
    from   TABLE
    where  BOOLEAN
    and    BOOLEAN
    and    ( BOOLEAN
             or
             BOOLEAN
           )
    order
    by     EXPRESSION

De eerste kolom bevat de sleutelwoorden zoals 'select', 'from', 'update', etc. De breedte in karakters is bepaald door de lengte van het meest voorkomende sleutelwoord 'select' plus een karakter voor de spatie. Sommige gecombineerde sleutelwoorden zoals 'order by' zijn langer en worden daarom gesplitst over twee regels.

De komma-scheider en andere scheiders worden altijd in de voorvoegselnotatie aan de linkerkant van de regel geplaatst. Waarom? Omdat dit samen met de regelopmerking '--' het gemakkelijk maakt een regel uit te sterren zonder na te denken, of het nu een uitdrukking vroeg in de lijst is, in het midden og aan het eind. 

De 'and' wordt ook als scheider beschouwd. Soms zijn de 'and-ed' argumenten simpel en kort, en in dat geval is het gerechtvaardigd om ze samen op een regel te plaatsen. Maar over het algemeen heeft elke 'and' een zakelijke achtergrond en het plaatsen hiervan op een eigen regel geeft je de ruimte deze zakelijke achtergrond te beschrijven in regel opmerking voor de 'and'.

De 'and' en 'or' zijn lastig te lezen en begrijpen wanneer het voorafgaande niet expliciet is aangegeven met '(' en ')'. Verder is 'or-optimalisatie' een op zichzelf staand geval.

Type bij uitdrukkingen altijd een spatie achter een komma, dubbele punt, puntkomma, vraagteken en uitroepteken. Net als in het Nederlands. Dit duidt altijd een goede plek aan voor lijnonderbrekingen wanneer bekeken op een apparaat met beperkte ruimte. Maar juiste spatiëring helpt het menselijk oog ook met het begrijpen van de structuur.

Meer leren over de impact van indeling op de productiviteit van medewerker en risicobeheer? Hoewel oud, mijn persoonlijke favoriet is nog steeds: Ergnomics at Work door David J. Oborne om zijn toegankelijkheid, goed gekozen voorbeelden en stevige theoretische fundering. Vekrijgbaar voor een paar euro op Amazon.

## Kleine letters waar mogelijk

Een essentieel onderdeel van goed te onderhouden en te analyseren code is het gebruik van gemengde of kleine letters en niet hoofdletters. Wat? Ja, het is een essentieel onderdeel. Grondig onderzoek naar de productiviteit van een programmeur binnen onderhoud en coderen bij partijen als IBM en Microsoft laten zien dat dit een grote impact heeft op deze aspecten en daarom ook op kwaliteit en kosten. 

Het menselijk oog scant niet ieder karakter individueel maar herkent de vorm van het woord. Deze twee representaties van een woord hebben soortgelijke vormen: "IBM" en "HAL" wanneer van een afstand bekeken. Beide bezetten een rechthoekig gebied. Maar deze twee zijn compleet verschillend: "imb" en "hal". "ibm" heeft een losse punt ergens aan de linkerkant en een uitgestrekte streep boven het midden van de tekst. 

Gebruik daarom niet enkel hoofdletters, behalve wanneer je het gebruik ervan kan rechtvaardigen. 

En zelf in het geval van gemengd hoofdlettergebruik, pas deze alleen toe wanneer dit consequent gebeurt. Om dezelfde redenen als eerder genoemd, het menselijk oog herkent "myBestMethod" en "mybestmethod" (of "my_best_method") niet gemakkelijk als hetzelfde. 

## Commentaarstijl

Gewoonlijk gebruik ik de mogelijkheid tot opmerkingen voor twee niet verwante activiteiten:

* Uitleg over wat de code zou moeten doen in zakelijk taalgebruik en/of het beschrijven van beweegredenen om te kiezen voor een specifieke benadering van implementatie.
* Als een stuk gereedschap voor 'refactoring' and 'debugging' van code, bijvoorbeeld wanneer het analyseren van de data zorgt voor discrepanties tussen mijn verwachtingen en de werkelijke uitkomst.

De opmerking voor de eerste vorm van activiteit is gewoonlijk langdurig, waar de tweede vorm tijdelijk is. Om in staat te zijn grote stukken van de code uit te sterren tijdens de tweede vorm van activiteit, is het gemakkelijker om de /*..*/ stijl te gebruiken. Echter kan /*..*/ niet worden genest, dus voor de eerste activiteitssoort is het beter om een andere vorm van 'uitsterstijl' te kiezen.

Gelukkig ondersteunt SQL ook de regel-opmerking modus met '--'. Daarom levert dat betere resultaten op wanneer je '--' gebruikt voor opmerkingen over wat de code zou moeten doen en /*..*/ slechts voor 'debugging', 'refactoring' en analyse.

## Inline Weergaves

In de twee-kolom indeling hierboven beschreven, kun je uiteraard nog een inline-weergave hebben binnen een from-clausule, zoals:

    select EXPRESSSION
    from   ( select EXPRESSION
             from TABLE
           )

In deze gevallen, formatteer de inline-weergave ook in twee kolommen. Plaats vervolgens de inline-weergave in kolom 2 na de 'from', zodat je in werkelijkheid 3 kolommen hebt.

## Spaties en Tabs

Hoe aanlokkelijk ze ook mogen lijken, het gebruik van tabs is niet verstandig tenzij je werkt in een erg beperkt omgeving. Historisch gezien is de tab iets dat kon worden teruggevonden op een typemachine lange halen te maken. Maar de spatiëring varieerde per model typemachine en per fabrikant. Sommige typemachines waren flexibel, sommigen hadden harde instellingen.

Zoals ook met de overgang van paard-getrokken tot auto's, sommige historische elementen zijn voor het gemak van de overgang behouden en datzelfde geld voor de tabtoets. Op sommige platformen staat de tabtoets voor een horizontale beweging van twee normale spaties, op andere voor vier en weer anderen springen naar specifieke horizontale plekken.


Daarom: gebruik geen tabs en in plaats daarvan spring in per kolom of twee spaties. 

## Alias Naamgeving

Ondanks dat er meer mogelijkheden zijn om de kwaliteit van je code te verbeteren middels het toepassen van standaarden, de laatste in deze versie van dit document is alias naamgeving gebruik. Er komt een dag dat je je eerste join maakt, waarmee je data samenbrengt vanuit meerdere sets/tabellen in een lijst. Op dat moment moet je steunen op je geest om te herkennen welke kolommen nu uit welke tabel komen. De SQL engine probeert heel vriendelijk uit te zoeken of het een unieke overeenkomst is en de corresponderende tabel erbij te zoeken. Maar dat is geen garantie voor succes; de volgende die het moet onderhouden is natuurlijk minder slim dan jij (of niet zo'n nerd) en een andere die het moet gaan onderhouden zal misschien een kolom toevoegen aan een van de in de join gebruikte tabellen met een identieke kolomnaam die nu nog maar een keer voorkomt. 

Daarom zou je altijd aliassen moeten toevoegen aan kolommen wanneer je joins gebruikt zoals `pjt.code` of `code`.

Maar hoe contrueer je zinvolle aliassen? Aliassen zoals 't', 'a' zijn onduidelijk, en het gebruik van de volledige tabelnaam zoals `ExactOnlineRest.Projects.Projects.code` maakt het moeilijker je code te begrijpen.

Een praktische manier is om de alias de zakelijke inhoud van jouw data te laten reflecteren. De meeste SQL tabellen stammen al direct af van de originele entiteiten in de ERD, zoals `Projects` or `TransactionLines`. Om een zinvolle, beknopte en korte alias te verkijgen, gebruik de volgende aanpak:

* Neem de enkelvoudige vorm van de tabelnaam (`Projects` wordt `Project` en `TransactionLines` wordt `TransactionLine`).
* Gebruik een spatie in plaats van camel case of een laag streepje om individuele woorden op te breken (`Project` wordt `Project` en `TransactionLine` wordt `Transaction Line`).
* Wanneer het resultaat een of meer woorden heeft: neem de eerste letter van het eerste woord, de eerste letter van het tweede woord en de laatste letter van het laatste woord. Dus `Transaction Line` word `tle`.
* Wanneer het resultaat twee of meer lettergrepen heeft: neem de eerste letter van de eerste lettergreep, de eerste letter van de tweede lettergreep en de laatste letter van het woord. Dus `Project` wordt `pjt`.
* Wanneer het resultaat drie of meer letters heeft: neem de eerste twee letters en de laatste letter. Dus `care` wordt `cae`.
* Wanneer Als al het andere mislukt: paniekeer en kies zelf iets.

Het gebruik van dergelijke aliassen zorgt ervoor dat jij en toekomstige onderhouders gemakkelijk de SQL code kunnen begrijpen en gemakkelijker fouten en mogelijke problemen kunnen detecteren. 
