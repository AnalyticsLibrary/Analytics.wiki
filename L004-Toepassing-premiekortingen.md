<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Premiekortingen/Loonkostenvoordelen|
|Doelstelling|Geeft overzicht van toegepaste en mogelijk onterecht niet toegepaste premiekortingen (LKV)|
|Functionele beschrijving|De analyse signaleert alle medewerkers die in dienst zijn gekomen gedurende het jaar en op het moment van id-treding ouder zijn dan 56 jaar. Hier kan mogelijk LKV worden toegepast. Dit ligt vast in het veld `IndAvrLkvOudrWn`. Omdat dit echter een onverplicht veld is, is het verstandig om alle in dienst-tredingen die aan de leeftijdsgrens voldoen mee te nemen. <br />Verder dient de analyse, als het veld beschikbaar is, ook te signaleren bij welke medewerkers LKV is toegepast. In dat geval is het veld `IndAvrLkvOudrWn` gevuld met ‘J’. Let op: dit veld kan ook gevuld worden met een ‘N’ voor nee of een ‘O’ voor onbekend.|
|Gebruikte data|`xas`|
|Randvoorwaarden|geen|
|Verwijzing||
