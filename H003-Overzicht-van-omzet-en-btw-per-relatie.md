<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Overzicht van omzet en btw per afnemer|
|Doelstelling|Inzicht krijgen in de geboekte BTW op inkopen per leverancier en verkopen per klant.|
|Functionele beschrijving|Om grootboekrekeningen met omschrijving te kunnen tonen, moeten eerst de tabellen `transactions` en `customersSuppliers` aan elkaar gekoppeld worden op basis van de sleutel `custSupID`(relatienummer). De analyse gaat vervolgens uit van de factuurwaarde geboekt op debiteuren (op basis van RGS label: `leadReference` = BVorDebHad voor debiteuren e BSchCreHac voor crediteuren) waarvan de BTW wordt afgetrokken (waarde van het veld `vatAmnt`). De waarde van dit BTW veld wordt per afnemer getotaliseerd en naast het netto bedrag gepresenteerd. Vervolgens wordt het BTW percentage over de totale verkoop toegevoegd.|
|Gebruikte data|XAF: `header`, `transactions`, `customersSuppliers`|
|Randvoorwaarden|geen|
|Verwijzingen||
||[Easy2Analyse script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B6_E2A/E2A_H003.txt)|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/H003.txt)|