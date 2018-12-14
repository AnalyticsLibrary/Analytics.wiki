<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Laat dagboektotalen debet en credit zien en het totaalaantal mutaties per dagboek|
|Doelstelling|Snel inzicht krijgen in de omvang van de mutaties per dagboek. En daarnaast snel inzicht krijgen of een auditfile in de basis volledig is.|
|Functionele beschrijving|Voor deze analyse koppelen we de transactions tabel en de journal tabel op basis van sleutel jrnID (dagboeknummer). Vervolgens dient de data in een tabel te worden getoond met de volgende velden: jrnID, journal.desc, jrnTp, LinesCount (tellen ‘count’ amnt in transactions), Debet (som amnt indien amntTp=’D’), Credit (som amnt indien amntTp=’C’) en Saldo (amnt optellen indien amntTp = ‘D’ en aftrekken indien amntTp = ‘C’).|
|Gebruikte data|XAF: `transactions`, `journals`|
|Randvoorwaarden|geen|
|Verwijzingen||
||[IDEA script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B7_IDEA/A006%20-%20Inzicht%20in%20totalen%20per%20dagboek.iss)|
||[SQLlite](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B5_SQL/A006%20SQL(ite)%20dagboektotalen.txt)|