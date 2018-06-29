<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Bijtelling privé gebruik|
|Doelstelling|Signaleren van afwijkingen in bijtelling die mogelijk aanvullende controle vereisen|
|Functionele beschrijving|Eerst dient te worden vastgesteld er medewerkers zijn aan wie een auto ter beschikking is gesteld. Van deze werknemers dient te worden vastgesteld of sprake is van privé gebruik. Indien geen sprake is van privé gebruik moet de reden vastgelegd zijn. Deze reden ligt vast in veld `CdRdnGnBijt` (dit veld kan waarde 1 tot en met 7 hebben) en is per definitie interessant. Deze waardes worden [dit document]([hier](https://download.belastingdienst.nl/belastingdienst/docs/gegevens_aangifte_loonheffing_2017_lh9861t71fd.pdf)) op bladzijde 81 toegelicht. Het verdient aanbeveling om alle werknemers te selecteren waarbij het veld `CdRdnGnBijt` niet leeg is omdat er ook afwijkende waardes in dit veld worden vastgelegd. <br /><br />Als er wel sprake is van bijtelling, kun je deze ook signaleren als mogelijkheid om te controleren (aansluiting cataloguswaarde en hoogte van het bijtellingspercentage).|
|Gebruikte data|`xas`|
|Randvoorwaarden|geen|
|Verwijzing||
