<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Controle kastransacties boven grens objectieve indicatoren WWFT|
|Doelstelling|Inzicht krijgen in kastransacties met een waarde groter dan de € 15.000 (niet zijnde geldtransfers waarvoor de grens € 2.000 is).|
|Functionele beschrijving|Om grootboekrekeningen met omschrijving te kunnen tonen, moeten eerst de tabellen `transactions` en `generalLedger` aan elkaar gekoppeld worden op basis van de sleutel `accID` (rekeningnummer). De grootboekrekeningen voor kas worden bepaald op basis van het RGS-label (`leadReference`) BLimKas. Vervolgens wordt voor deze rekeningen beoordeeld bij welke transacties de absolute waarde van het bedrag (veld `amnt`) groter is dan € 15.000. Van deze transacties wordt op basis van veld `nr` de totale boeking opgezocht. Output bestaat uit alle boekingen waarbij de genoemde grens voor kasmutaties is overschreven.|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`|
|Randvoorwaarden|RGS|
|Overige opmerkingen||
|Verwijzingen||
||[Easy2Analyse script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B6_E2A/E2A_B005.txt)|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/B005.txt)|
