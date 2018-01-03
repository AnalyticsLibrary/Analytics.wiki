<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Overzicht van inkopen en verkopen per relatie|
|Doelstelling|Inzicht krijgen in omvang van inkopen per leverancier en verkopen per klant. Bijvoorbeeld om afhankelijkheden te identificeren en een beeld te krijgen van volume van transacties per relatie. |
|Functionele beschrijving|Om relaties met namen te kunnen tonen, moeten eerst de tabellen `transactions` en `customersSuppliers` aan elkaar gekoppeld worden op basis van de sleutel `custSupID`(relatienummer). De analyse gaat vervolgens uit van de factuurwaarde geboekt op debiteuren of crediteuren (op basis van RGS label: `leadReference` = BVorDebHad voor debiteuren, BSchCreHac voor crediteuren) waarvan de BTW wordt afgetrokken (waarde van het veld `vatAmnt`). Output bestaat uit een overzicht van relaties met totaal factuurwaarde, aantal facturen, aantal credit nota's en gemiddelde factuurwaardes.|
|Gebruikte data|XAF: `header`, `transactions`, `customersSuppliers`, `generalLedeger`|
|Randvoorwaarden|geen|
|Verwijzingen|[Easy2Analyse script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B6_E2A/E2A_A004.txt)|
||[Power BI](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B4_PowerBI/AnalyticsLibrary%20A001%20tm%20A005%20-%20V1%2020170630%20-%20met%20test%20audtfiles.pbix)|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/A004.txt)|
||[SQLlite](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B5_SQL/A004%20SQL(ite)%20Totalen%20per%20relatie.txt)|