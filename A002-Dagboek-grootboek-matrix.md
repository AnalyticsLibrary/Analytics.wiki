<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Matrix met totalen van transacties per combinatie grootboekrekening/dagboek|
|Doelstelling|De matrix geeft inzicht in de wijze waarop de administratie wordt gevoerd en of sprake is van reguliere of afwijkende boekingspatronen.|
|Functionele beschrijving|Om grootboekrekeningen met omschrijving te kunnen tonen, moeten eerst de tabellen `transactions` en `generalLedger` aan elkaar gekoppeld worden op basis van de sleutel `accID` (rekeningnummer). Vervolgens wordt een matrix (crosstabulate) opgebouwd met op één as de grootboekrekeningen (`accID`), omschrijvingen (`accDesc`) en eventueel de bijbehorende RGS-code (`leadReference`). De andere as toont de dagboeken (`jrnID`). In de matrix wordt de som van de geboekte bedragen opgenomen (`amnt` eventueel gecombineerd met `amntTp` om het juiste teken te bepalen.|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`|
|Randvoorwaarden|geen|
|Verwijzingen|[ACL script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B1_ACL/A002.aclscript)|
||[IDEA script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B7_IDEA/A002%20-%20Dagboek-Grootboekmatrix%20Rev01.2.iss)|
||[Easy2Analyse script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B6_E2A/E2A_A002.txt)|
||[Power BI](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B4_PowerBI/AnalyticsLibrary%20A001%20tm%20A005%20-%20V1%2020170630%20-%20met%20test%20audtfiles.pbix)|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/A002.txt)|

