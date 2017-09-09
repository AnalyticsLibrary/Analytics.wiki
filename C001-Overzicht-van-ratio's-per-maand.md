<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Ratio analyse per maand|
|Doelstelling|Inzicht in balansverhoudingen, rentabiliteit en liquiditeitspositie gedurende het jaar.|
|Functionele beschrijving|Om transacties te kunnen koppelen aan RGS codes, moeten eerst de tabellen `transactions` en `generalLedger` aan elkaar gekoppeld worden op basis van de sleutel `accID` (rekeningnummer). Vervolgens worden de transacties op RGS hoofdrubriek (de eerste 4 tekens van het veld `leadReference` ingeteld. De totalen per hoofdrubriek dienen voor de berekening van de ratio's zoals hieronder weer gegeven.|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`|
|Randvoorwaarden|RGS|
|Verwijzingen|nog aan te vullen|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/C001.txt)|

Definities van ratio's voor deze analyse:

|Ratio|formule|
|:-----------------------------|:---------------------------------------------------------|
|Current Ratio|vlottende activa `Blim` `BEff` `BVor` `BPro` `BVrd` / kort vreemd vermogen `BSch`|
|Quick Ratio|vlottende activa `Blim` `BEff` `BVor` / kort vreemd vermogen `BSch`|
|Solvabiliteit|eigen vermogen `BEiv` / totaal vermogen `BEiv` `BAad` `BVrz` `BLas` `BSch`|
|Rendement eigen vermogen |netto winst `W` / eigen vermogen `BEiv`|



