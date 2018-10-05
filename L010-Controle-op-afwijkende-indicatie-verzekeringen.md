<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Controle op afwijkende indicatie verzekeringen|
|Doelstelling|Vaststellen of sprake is van afwijkende indicatie verzekeringen|
|Functionele beschrijving|Signalering van werknemers waarbij een afwijkende indicatie verzekering worden gehanteerd. De code wordt vastgelegd in de velden `xml tag: IndWIA`, `xml tag: IndZW`, `xml tag: IndWW`, `xml tag: IndZvw`, `xml tag: IndWAO` en `xml tag: CdZvw`.<br>In deze analyse wordt verondersteld in principe iedereen (standaard) verzekerd is. Het script analyseert welke werknemers een afwijkende indicatie verzekering hebben (wat niet gelijk is aan ja). Bij code nee zit eventueel een financieel risico. Voor code ZvW geld als de code ongelijk is aan `k`.|
|Gebruikte data|`xas`|
|Randvoorwaarden|geen|
|Verwijzing||