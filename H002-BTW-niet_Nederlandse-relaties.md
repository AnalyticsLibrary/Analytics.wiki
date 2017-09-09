|Onderwerp|Beschrijving|
|:-------------------|:-------------------------------------------------------------------------------------|
|Omschrijving|Overzicht van niet Nederlandse afnemers en leveranciers van transacties met btw.|
|Doelstelling|Beoordelen of sprake is een buitenlandse btw die abusievelijk in aftrek wordt gebracht op Nederlandse aangifte of niet in buitenland wordt geclaimd.|
|Functionele beschrijving|De analyse genereert een matrix waarin per bedrijf `company`, boekjaar `fiscalYear`, per periode `periodNumber`, per type dagboek -inkopen of verkopen- (jrnTp), per leverancier/afnemer `custSupID`, `custSupName`, per btw code `vatID` het totaal aan grondslag `amnt`, btw `vatAmnt` en berekend btw% wordt getoond. De btw is berekend op transactieregelniveau. Alleen de regels waarbij het `taxRegistrationCountry` in `custSupp` niet gelijk is NL.|
|Gebruikte data|XAF: `header`, `company`, `customerSupplier`, `journal`, `trLine` en `vat`|
|Randvoorwaarden|geen|
|Verwijzingen||
||[Easy2Analyse script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B6_E2A/E2A_H002.txt)|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/H002.txt)|