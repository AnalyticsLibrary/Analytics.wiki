|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Overzicht van afnemers en leveranciers van transacties met btw, waarvoor het btw% niet gelijk is aan het algemene tarief of het lage tarief|
|Doelstelling|Beoordelen of mogelijk een onjuist btw percentage is toegepast waardoor te veel of te weinig btw wordt afgedragen of in aftrek wordt gebracht.|
|Functionele beschrijving| De analyse genereert een matrix waarin per bedrijf `company`, boekjaar `fiscalYear`, per periode (periodNumber), per type dagboek -inkopen of verkopen- `jrnTp`, per leverancier/afnemer `custSupID`, `custSupName`, per btw code `vatID` het totaal aan grondslag `amnt`, btw `vatAmnt` en berekend btw percentage wordt getoond. De btw is berekend op transactieregelniveau. Alleen de regels waarbij het afgeronde btw percentage niet gelijk is aan het algemene tarief of het lage tarief worden getoond. |
|Gebruikte data|XAF: `header`, `company`, `customerSupplier`, `journal`, `transactions` en `vat`|
|Randvoorwaarden|geen|
|Verwijzingen|[ACL script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B1_ACL/H001.aclscript)|
||[Easy2Analyse script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B6_E2A/E2A_H001.txt)|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/H001.txt)|