<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Controle code aard arbeidsverhouding en indicatie verzekeringen|
|Doelstelling|Vaststellen of er een logisch verband is tussen de indicatie verzekering in combinatie met de aard arbeidsverhouding|
|Functionele beschrijving|**Signalering van inconsistenties** De gehanteerde tabel wordt vastgelegd in de velden `xml tag: IndWIA`, `xml tag: IndZW`, `xml tag: IndWW`, `xml tag: IndZvw`, `xml tag: IndWAO`, `xml tag: CdZvw` en `xml tag: SrtInkCd`. De meest voorkomende soort arbeidsverhouding (15) heeft meestal de combinatie: `xml tag: IndWIA`, `code list: Logische eenheid (subset selected)` en `J Ja`. Indien bij deze arbeidsverhouding afwijkende waardes worden aangetroffen, dient dit te worden gecontroleerd op juistheid.|
|Gebruikte data|`xas`|
|Randvoorwaarden|geen|
|Verwijzing||