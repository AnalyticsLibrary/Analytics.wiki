<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Inzicht in geschatte vrije ruimte en gebruik daarvan|
|Doelstelling|Doelstelling is om te beoordelen in hoeverre de vrije ruimte is benut op basis van transacties in het grootboek. Tevens onderzoek de analyse of in het grootboek nog analyses voorkomen die mogelijk in aanmerking moeten worden genomen bij het beoordelen van de vrije ruimte.|
|Functionele beschrijving|Om grootboekrekeningen met omschrijving te kunnen tonen, moeten eerst de tabellen `transactions` en `generalLedger` aan elkaar gekoppeld worden op basis van de sleutel `accID` (rekeningnummer). De vrije ruimte wordt geschat op basis van de de salariskosten in het grootboek. Het standaard script gaat daarbij uit van alle kosten die in de RGS categorie `WPerLes` zijn geboekt. Dit moet per onderneming mogelijk specifiek worden gemaakt. De vrije ruimte wordt bepaald als 1.2% van deze kosten. Vervolgens wordt dit vergeleken met de kosten (inclusief BTW) die ten laste van de vrije ruimte moeten komen (RGS `WPerWkf`). Ook dit wordt per periode berekend en in een tabel afgezet tegen de vrije ruimte. Voor de inhoudelijke beoordeling is het zinvol om de t.l.v. de vrije ruimte geboekte kosten te specificeren. Verder kan de analyse uitgebreid worden met een overzicht van kosten die niet op RGS code `WPerWkf` zijn geboekt maar op basis van omschrijving wel als risico-post worden gezien.|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`|
|Randvoorwaarden|RGS -LET OP: deze analyse is slechts een benadering van de benutte vrije ruimte. Exacte berekeningen dienen te worden gemaakt op basis van de juiste grondslag volgens de salarisadministratie.|
|Verwijzingen|nog aan te vullen|