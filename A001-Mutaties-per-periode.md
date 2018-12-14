<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Mutaties per periode|
|Doelstelling|Deze analyse toont de mutaties op het niveau van grootboekrekeningen per periode waarin geboekt is. Hiermee kan eenvoudig worden vast gesteld of sprake is van een seizoenspatroon of andere fluctuaties en welke verbanden tussen grootboekrekeningen of groepen daarvan kunnen worden gelegd.|
|Functionele beschrijving|Om grootboekrekeningen met omschrijving te kunnen tonen, moeten eerst de tabellen `transactions` en `generalLedger` aan elkaar gekoppeld worden op basis van de sleutel `accID` (rekeningnummer). Vervolgens dient de data in een matrix te worden getoond met op de verticale as het veld `accID` en `accDesc`  en op de horizontale as de periodes (`periodNumber`) eventueel gecombineerd met het boekjaar. In de matrix wordt de som van de bedragen uit het veld `trLine_amnt` getoond. Hierbij dient voor de balansrekeningen dus telkens het cumulatieve bedrag van de mutaties per periode te worden getoond om ook daadwerkelijk de balanspost te tonen (uiteraard dient ook de beginbalans onderdeel te zijn van de transacties om tot de juiste balansposten te komen).|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`|
|Randvoorwaarden|geen|
|Verwijzing|[ACL script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B1_ACL/A001.aclscript)|
||[IDEAscript](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B7_IDEA/A001%20-%20Saldibalans%20per%20periode%20Rev01.2.iss)|
||[Easy2Analyse script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B6_E2A/E2A_A001.txt)|
||[Invantive SQL](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B2_INVANTIVE_SQL/A001.sql) ([Plaatje](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B2_INVANTIVE_SQL/A001.png), [Excel](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B2_INVANTIVE_SQL/A001.xlsx))|
||[Power BI](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B4_PowerBI/AnalyticsLibrary%20A001%20tm%20A005%20-%20V1%2020170630%20-%20met%20test%20audtfiles.pbix) ([Plaatje](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_POWER_BI/A001.png))|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/A001.txt)|


https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B7_IDEA/A001%20-%20Saldibalans%20per%20periode%20Rev01.2.iss