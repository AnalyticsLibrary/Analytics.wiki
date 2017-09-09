<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Cijferbeoordeling op ingehouden loonheffing in relatie tot bruto loonsom|
|Doelstelling|Vaststellen of de geboekte ingehouden loonheffing per periode zich redelijk verhoudt tot de bruto loonsom en signalering van uitzonderlijk hoge of lage ratio's.|
|Functionele beschrijving|Deze analyse berekent de ratio per periode tussen de opgeboekte schuld voor loonbelastingen ten opzichte van de bruto vergoedingen die onderhevig zijn aan loonbelasting. Deze delen worden als volgt bepaald: *loonheffingsschuld*: alle credit geboekte bedragen op rekeningen met RGS label BSchLheAfb met uitzondering van bedragen geboekt uit hoofde van de beginbalans. *loonsom*: geboekte kosten per periode op rekeningen met RGS labels WPerLesTep, WPerLesLon, WPerLesOwe, WPerLesOnr, WPerLesGra, WPerLesLin, WPerLesOnu, WPerLesOlr. De ratio's wordt berekend als de loonheffingsschuld gedeeld door de loonsom per periode in 2 decimalen nauwkeurig.|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`|
|Randvoorwaarden|RGS|
|Verwijzingen||
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/G001.txt)|