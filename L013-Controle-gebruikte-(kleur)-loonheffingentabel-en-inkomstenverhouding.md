<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Controle gebruikte (kleur) loonheffingentabel en inkomstenverhouding|
|Doelstelling|Vaststellen of (kleur) loonheffingentabel in combinatie met de indicatie verzekering een logisch verband hebben|
|Functionele beschrijving|Signalering van afwijkingen. De tabel wordt vastgelegd in de velden `xml tag: IndWIA`, `xml tag: IndZW`, `xml tag: IndWW`, `xml tag: IndZvw`, `xml tag: IndWAO`, `xml tag: CdZvw` en `xml tag: LbTab`.<br>De meestvoorkomende combinatie voor de *witte* tabel is `xml tag: IndWIA (en overige werknemersverzekeringen)`, `code list: Logische eenheid (subset selected)` en `J Ja`. De meestvoorkomende combinatie voor de *groene* tabel is `xml tag: IndWIA (en overige werknemersverzekeringe)`, `code list: Logische eenheid (subset selected)` en `J Nee`. Indien bij instellingen hiervan afwijken  moet een controle uitgevoerd worden op de juistheid.|
|Gebruikte data|`xas`|
|Randvoorwaarden|geen|
|Verwijzing||