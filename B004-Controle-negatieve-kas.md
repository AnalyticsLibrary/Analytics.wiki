<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Controle negatieve kassaldi|
|Doelstelling|Inzicht krijgen in verloop van kassaldi per periode-einde gedurende het jaar|
|Functionele beschrijving|Om grootboekrekeningen met omschrijving te kunnen tonen, moeten eerst de tabellen `transactions` en `generalLedger` aan elkaar gekoppeld worden op basis van de sleutel `accID` (rekeningnummer). De grootboekrekeningen voor kas worden bepaald op basis van het RGS-label (`leadReference`) BLimKas. Vervolgens wordt per grootboekrekening het saldo per het einde van elke voorkomende periode opgebouwd door het bedrag (`amnt`) in te tellen op rekeningnummer (`accID`) om zodoende het cumulatieve saldo op te bouwen. Output bestaat uit een overzicht met kassaldi per periode waaruit blijkt of saldi negatief waren per het einde van enige periode.|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`|
|Randvoorwaarden|RGS|
|Overige opmerkingen||
|Verwijzingen||
||[Easy2Analyse script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B6_E2A/E2A_B004.txt)|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/B004.txt)|