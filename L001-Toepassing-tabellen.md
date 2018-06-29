<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Controle op juiste toepassing LB tabellen|
|Doelstelling|Vaststellen of sprake is van inhouding volgens afwijkende tabellen (groen) of witte tabellen bij werknemers die de pensioengerechtigde leeftijd hebben bereikt.|
|Functionele beschrijving|**Signalering van werknemers waarbij afwijkende tabellen worden gehanteerd**. De tabel wordt vastgelegd in het veld `LbTab`. In deze analyse wordt verondersteld alleen de witte tabel gebruikelijk is. Het veld `LbTab` heeft 3 posities. De tweede positie bepaalt wit (1) of groen (2). <br/><br/>Verder analyseert het script **welke werknemers een afwijkende periode** hebben (wat komt het meest voor = gebruikelijk, afwijkingen zijn niet gebruikelijk). De derde positie is bedoeld voor de frequentie: maand (1), kwartaal (2), week (3) 4-weken (4) en dag (5).<br/><br/>**Toepassing van witte tabel bij werknemers die de pensioengerechtigde leeftijd hebben bereikt.** De analyse berekent de leeftijd van een werknemer aan het begin van de periode en als dit boven de 66 jaar en 3 maanden komt in combinatie met de witte tabel, wordt de werknemer als bijzonder gekwalificeerd.|
|Gebruikte data|`xas`|
|Randvoorwaarden|geen|
|Verwijzing||
