<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Credit nota's verkopen|
|Doelstelling|Inzicht krijgen in het aantal en de omvang van credit-nota's in het verkoopboek|
|Functionele beschrijving|Om grootboekrekeningen met omschrijving te kunnen tonen, moeten eerst de tabellen `transactions` en `generalLedger` aan elkaar gekoppeld worden op basis van de sleutel `accID` (rekeningnummer). Credit-nota's worden geïdentificeerd als transacties in het verkoopboek (op basis van het grootboektype zoals vastgelegd in `jrnTp`) waarvan het effect op de rekening debiteuren per saldo credit is. Om dit te bepalen wordt van alle credit boekingen op de grootboekrekening debiteuren (RGS-label BVorDebHad, veld `leadReference`) bepaald of deze afkomstig zijn uit het verkoop. De boekingen behorende bij die transactieregels (geïdentificeerd op basis van `nr`) hebben betrekking op credit-nota's. Als extra output (naast de boekingen), kan nog een overzicht gegenereerd worden van het aantal en de waarde van credit-nota's per relatie (boekingen op rekening debiteuren per `custSupID`).|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`|
|Randvoorwaarden|RGS|
|Overige opmerkingen|De waardes van het veld `jrnTp` kunnen per systeem verschillen. Zorg dat het script aangepast is aan de waardes die in het betreffende audit file worden gebruikt.|
|Verwijzingen||
||[Easy2Analyse script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B6_E2A/E2A_B006.txt)|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/B006.txt)|