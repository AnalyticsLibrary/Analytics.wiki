<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Controle berekende premie ZvW bij uitkering transitievergoeding|
|Doelstelling|Vaststellen of er ZvW premie berekend is bij de uitkering van een transitievergoeding als het maximum bijdrageloon nog niet bereikt is in voorgaande loontijdvakken|
|Functionele beschrijving|Signalering van juistheid berekening ZvW. De tabel wordt vastgelegd in de velden`xml tag: LnLbPh`, `xml tag: LnSV`, `xml tag: PrWAOAof`, `xml tag: PrWAOAok`, `xml tag: PrAWF`, `xml tag: PrWgf`, `xml tag: PrUFO`, `xml tag: SrtInkCd = 62` en `xml tag: SofiNr = Dubbel`.<br>Indien een transitievergoeding wordt betaald, moeten er ZvW berekend worden indien het maximum bijdrageloon nog niet is bereikt. |
|Gebruikte data|`xas`|
|Randvoorwaarden|geen|
|Verwijzing||