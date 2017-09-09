<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Terug gedraaide of dubbele boekingsregels|
|Doelstelling|Inzicht in boekingen die mogelijk rond periode-einde zijn gemaakt en weer terug zijn geboekt of transacties die mogelijk ten onrechte dubbel zijn geboekt. De analyse laat ruimte om te bepalen wanneer sprake is van een dubbele of terug gedraaide boeking (zie functionele beschrijving voor meer toelichting)|
|Functionele beschrijving|Om grootboekrekeningen met omschrijving te kunnen tonen, moeten eerst de tabellen `transactions` en `generalLedger` aan elkaar gekoppeld worden op basis van de sleutel `accID` (rekeningnummer). Allereerst worden de regels met identieke kenmerken bepaald (minimaal op basis `accID` en `amnt` maar andere kenmerken zijn ook mogelijk) door in te tellen deze criteria. Alle regels die meer dan 1 keer voorkomen, worden als dubbel beschouwd. Het resultaat van de analyse bestaat uit boekingen die 1 of meerdere van deze regels bevatten. Voor terug gedraaide boekingsregels wordt dezelfde analyse uitgevoerd maar dan met de absolute waarde van het veld `amnt`zodat de analyse negatieve en positieve bedragen als hetzelfde zal beoordelen.|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`|
|Randvoorwaarden|Geen|
|Overige opmerkingen|De analyse ziet op boekingsregels - een alternatief kan zijn om te kijken naar hele boekingen. In dat geval dient per boeking een controletotaal opgebouwd te worden bijvoorbeeld van de som van de gebruikte rekeningnummers (`accID`) en absolute bedragen (`amnt`).|
|Verwijzingen||
||[Easy2Analyse script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B6_E2A/E2A_B001.txt)|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/B001.txt)|


