<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Aansluiting aangifte BTW|
|Doelstelling|Vaststellen van de aansluiting tussen de ingediende aangifte BTW en de administratie.|
|Functionele beschrijving|De aansluiting tussen administratie op basis van RGS en de BTW aangifte is vastgelegd in de linkroles behorende bij het entrypoint voor de BTW-aangifte. Dit ligt vast in een XML-bestand (zie link hieronder) waar de relaties in gedocumenteerd zijn. De relaties kunnen hieraan ontleend worden (records met aanduiding xlink:type="arc"). Parsing van dit bestand zal met elke applicatie anders werken maar moet leiden tot een tabel met relaties tussen RGS label en omschrijvingen van BTW aangifte velden (naam `arcroles`). Deze tabel moet gerelateerd worden aan de tabel `generalLedger` op basis het RGS label (`leadReference`). Vervolgens moet de `generalLedger` gelinkt worden aan de tabel `transactions` en moet een intelling worden gemaakt op de aangiftevelden uit de tabel `arcroles`. De analyse kan nog een onderscheid maken in BTW aangifte periodes. Dit gebeurt bij voorkeur met een door de gebruiker in te stellen variabele zodat output aansluit bij aangiftetijdvak behorende bij het auditfile. Indien een auditfile geen RGS bevat, is het mogelijk om in de analyse de mogelijkheid toe te voegen dat rekeningen worden gekoppeld aan RGS labels.|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`|
|Randvoorwaarden|RGS, [linkroles-bestand waarin relatie tussen RGS en taxonomie wordt gelegd.](http://www.nltaxonomie.nl/rgs/10.0/report/rgs/linkroles/rgs-mapping_ob-aangifte-2016.xml)|
|Verwijzingen|[ACL script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B1_ACL/H004.aclscript)|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/H004.txt)|