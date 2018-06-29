<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Controle IBAN nummers|
|Doelstelling|Vaststellen of bijzonderheden voorkomen in de netto betalingen|
|Functionele beschrijving|De controle bestaat uit twee elementen op bankrekening. Meerdere werknemers met hetzelfde IBAN nummer. Het IBAN nummer ligt vast in het veld `IbanRknr` (bij looncomponenten met code `LnCmpCd` = 52). Als het IBAN nummer bij meerdere werknemers voor komt kan dit reden zijn voor nader onderzoek. (IBAN nummer is gekoppeld aan het looncomponent_ID (en dat ID heeft weer `LnCmpCd` = 52).<br /><br /> Verder is het zo dat als het IBAN nummer leeg is, er mogelijk sprake is van contante betalingen. Dit kan ook reden voor nader onderzoek zijn. |
|Gebruikte data|`xas`|
|Randvoorwaarden|geen|
|Verwijzing||
