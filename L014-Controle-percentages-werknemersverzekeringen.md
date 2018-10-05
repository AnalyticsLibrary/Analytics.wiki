<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Controle percentages werknemersverzekeringen|
|Doelstelling|Vaststellen of de juiste percentages werknemersverzekeringen zijn gehanteerd voor de berekening van de premies werknemersverzekeringen|
|Functionele beschrijving|**CONCEPT**<br>Signalering van afwijkingen. De tabel wordt vastgelegd in de velden `xml tag: LnLbPh`, `xml tag: LnSV`, `xml tag: PrWAOAof`, `xml tag: PrWAOAok`, `xml tag: PrAWF`, `xml tag: PrWgf` en `xml tag: PrUFO`. In principe moet een rondrekening van alle werknemersverzekeringen gemaakt worden.<br>Echter, doordat de WhK percentages per werkgever verschillen kan niet volledige rondrekening gemaakt worden. Er moet nog nagedacht worden of er een bron is waar de Whk premie uit gehaald kan worden voor een volledige rondrekening.|
|Gebruikte data|`xas`|
|Randvoorwaarden|geen|
|Verwijzing||