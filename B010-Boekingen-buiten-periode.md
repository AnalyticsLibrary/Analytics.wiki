<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Boekingen buiten periode|
|Doelstelling|Inzicht krijgen in het aantal boekingen waarvan de boekingsdatum buiten de periode ligt waarin de transactie is geboekt. |
|Functionele beschrijving|Om grootboekrekeningen met omschrijving te kunnen tonen, moeten eerst de tabellen `transactions` en `generalLedger` aan elkaar gekoppeld worden op basis van de sleutel `accID` (rekeningnummer). Tevens dient de tabel `transcations` te worden gekoppeld aan de tabel `periods`. Vervolgens wordt van elke transactieregel bepaald op de transactiedatum (`trDt`) ligt op of na de startdatum van de periode van die transactieregel (`startDatePeriod` uit `periods`) en voor of op de einddatum van de periode van die transactieregel (`endDatePeriod` uit `periods`). Output bestaat uit alle transacties waarbij aan niet voldaan wordt aan één van beide condities.|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`, `periods`|
|Randvoorwaarden|RGS|
|Overige opmerkingen|In auditfiles is de transactiedatum (`trDt`) opgenomen. Dit is niet persé ook de datum waarop de boeking is geregisteerd en valt soms per definitie binnen de periode waarin de transactie is verwerkt. In dat geval zal de output van de analyse logischerwijs leeg zijn.|
|Verwijzingen||
||[Easy2Analyse script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B6_E2A/E2A_B010.txt)|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/B010.txt)|