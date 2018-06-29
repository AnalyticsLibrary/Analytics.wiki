<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Bijzonderheden in loon LB|
|Doelstelling|Vaststellen of er werknemers zijn met bijzonderheden in het loon LB|
|Functionele beschrijving|Controle op werknemers die wel loon voor loonheffing hebben maar geen loon SV. Dit vereist dat je eerst de totalen per werknemer per jaar berekent en vervolgens filters op alle werknemers waar het `LnLbPh` > 0 en het `LnSV` = 0.<br/><br/>Controle van negatief loon LB: alle medewerkers die in één of meerdere periodes een negatief `LnLbPh` hebben.|
|Gebruikte data|`xas`|
|Randvoorwaarden|geen|
|Verwijzing||
