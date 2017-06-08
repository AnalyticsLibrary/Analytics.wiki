<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Mutaties per periode|
|Doelstelling|Deze analyse toont de mutaties op het niveau van grootboekrekeningen per periode waarin geboekt is. Hiermee kan eenvoudig worden vast gesteld of sprake is van een seizoenspatroon of andere fluctuaties en welke verbanden tussen grootboekrekeningen of groepen daarvan kunnen worden gelegd.|
|Functionele beschrijving|Om grootboekrekeningen met omschrijving te kunnen tonen, moeten eerst de tabellen `transactions` en `generalLedger` aan elkaar gekoppeld worden op basis van de sleutel `accID` (rekeningnummer). Vervolgens dient de data in een matrix te worden getoond met op de verticale as het veld `accID` en `accDesc`  en op de horizontale as de periodes (`periodNumber`) eventueel gecombineerd met het boekjaar. In de matrix wordt de som van de bedragen uit het veld `trLine_amnt` getoond.|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`|
|Randvoorwaarden|geen|
|Verwijzingen|[ACL script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B1_ACL/A001.bat)|
|            |[Invantive SQL](https://raw.githubusercontent.com/AnalyticsLibrary/Analytics/master/B_ANALYTICS/B2_INVANTIVE_SQL/A001.sql)|