<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Controle totalisering kassabon|
|Doelstelling|Vaststellen van eventuele afwijkingen tussen kassabontotaal en kassabon detailregels|
|Functionele beschrijving|Som van `CashTransaction.TransAmntEx` gegroepeerd per `AmntTp` Versus Som van `CashTransactionLine.TransAmntEx` gegroepeerd per `AmntTp` en `LineType`|
|Gebruikte data|`xaa`|
|Randvoorwaarden|geen|
|Verwijzing||