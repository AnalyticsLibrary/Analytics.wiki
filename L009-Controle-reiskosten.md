<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Reiskosten bij verhuizing|
|Doelstelling|Controle van uitbetaalde netto reiskosten bij medewerkers met meer dan 1 adres|
|Functionele beschrijving|Indien medewerkers gedurende het jaar verhuizen, is het van belang dat eventueel toegekende netto reiskosten worden aangepast. Of hiervan sprake is kan worden vastgesteld door medewerkers te selecteren die gedurende het jaar meer dan 1 adres hebben. Dit kan worden gecontroleerd door te kijken naar medewerkers waarbij de ingangsdatum van het adres binnen de periode van de auditfile valt (deze datum ligt vast in het veld ingangsdatum van het adres `Ingdat` in de werknemerstabel).
<br /><br />Helaas is niet eenduidig vast te stellen of sprake is van netto uitbetaalde reiskosten. Het is derhalve aan te bevelen om voor deze medewerkers te kijken naar alle looncomponenten met waarvan de code `LnCmpCd` = 50 (netto uitbetalingen).|
|Gebruikte data|`xas`|
|Randvoorwaarden|geen|
|Verwijzing||
