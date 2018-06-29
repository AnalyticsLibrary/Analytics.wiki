<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Netto vergoedingen|
|Doelstelling|Genereert een overzicht van netto vergoedingen|
|Functionele beschrijving|Deze analyse genereert een overzicht van netto uitbetaalde vergoedingen per medewerker per maand per component zodat beoordeeld kan worden of deze terecht onbelast zijn uitgekeerd.<br />De looncomponentcode `LnCmpCd` bepaalt wat het type looncomponent. In alle gevallen waar `LnCmpCd` = 50 is sprake van een netto uitbetaling. Meeerdere looncomponenten kunnen deze code hebben, het is dus relevant om de omschrijving van de looncode in de output te nemen (veld `OmsLncmp`). Tevens kan het zinvol zijn om ook de componenten met `LnCmpCd` = 51 mee te nemen (dit zijn de netto inhoudingen).|
|Gebruikte data|`xas`|
|Randvoorwaarden|geen|
|Verwijzing||
