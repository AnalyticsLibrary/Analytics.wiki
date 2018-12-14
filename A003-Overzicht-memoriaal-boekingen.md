<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Overzicht van via memoriaal geboekte transacties|
|Doelstelling|Inzicht verkrijgen in aard en omvang van handmatig geboekte journaalposten per periode.|
|Functionele beschrijving|Om grootboekrekeningen met omschrijving te kunnen tonen, moeten eerst de tabellen `transactions` en `generalLedger` aan elkaar gekoppeld worden op basis van de sleutel `accID` (rekeningnummer). Vervolgens worden alle transacties van de memoriaal-dagboeken gefilterd uit de tabel `transactions`. Omdat dit meerdere dagboeken kunnen zijn, genereert de analyse eerst een overzicht van gebruikte dagboeken (`jrnID` en `desc`) zodat bepaald kan worden wat de relevante dagboeken zijn. De analyse bestaat derhalve uit twee stappen. De tweede stap wordt pas uitgevoerd op het moment dat bekend is welke dagboeken moeten worden onderzocht.|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`|
|Randvoorwaarden|geen|
|Verwijzingen||
||[IDEA script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B7_IDEA/A003%20-%20Memoriaalboekingen.iss)|
||[Easy2Analyse script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B6_E2A/E2A_A003.txt)|
||[Power BI](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B4_PowerBI/AnalyticsLibrary%20A001%20tm%20A005%20-%20V1%2020170630%20-%20met%20test%20audtfiles.pbix)|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/A003.txt)|


