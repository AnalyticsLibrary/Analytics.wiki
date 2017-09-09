<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Afwijkende boekingen op debiteuren en crediteuren rekeningen|
|Doelstelling|Inzicht krijgen ongebruikelijke af- of bijboekingen op de grootboekrekeningen voor debiteuren en crediteuren |
|Functionele beschrijving|Om grootboekrekeningen met omschrijving te kunnen tonen, moeten eerst de tabellen `transactions` en `generalLedger` aan elkaar gekoppeld worden op basis van de sleutel `accID` (rekeningnummer). Vervolgens wordt per grootboekrekeningen met RGS-labels (`leadReference`) BVorDebHad voor debiteuren en BSchCreHac voor handelscrediteuren gefilterd op transactieregels die niet afkomstig zijn uit dagboeken bank en inkoop voor crediteuren en bank en verkoop voor debiteuren. Hierbij wordt gekeken naar `jrnTp` wat het soort dagboek aangeeft. Van alle transactie-regels met andere dagboeken wordt de totale boeking als output gegenereerd (op basis van veld `nr` in de tabel `transactions`)|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`|
|Randvoorwaarden|RGS|
|Overige opmerkingen|De waardes van het veld `jrnTp` kunnen per systeem verschillen. Zorg dat het script aangepast is aan de waardes die in het betreffende audit file worden gebruikt.|
|Verwijzingen||
||[Easy2Analyse script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B6_E2A/E2A_B003.txt)|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/B003.txt)|