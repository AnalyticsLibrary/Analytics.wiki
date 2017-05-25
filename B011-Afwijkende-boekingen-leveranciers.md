<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Afwijkende boekingen leveranciers|
|Doelstelling|Inzicht krijgen de consistentie van codering van inkoopfacturen.|
|Functionele beschrijving|Om crediteuren met namen te kunnen tonen, moeten eerst de tabellen `transactions` en `customerSuppliers` aan elkaar gekoppeld worden op basis van de sleutel `custSupID` (relatienummer). Per crediteur wordt vervolgens een overzicht gemaakt van de rekeningen (`accID`) gebruikt bij het boeken van inkoopfacturen. Dit kan het eenvoudigst door een kruistabel te genereren waarin relaties (`custSupID`) zijn afgezet tegen grootboekrekeningen (`accID`) en een optelling van geboekte bedragen (`amnt`) voor alle boekingen in het inkoopboek (op basis van `jrnTp`). Dit overzicht geeft inzicht in codering en daar waar facturen van 1 leverancier op meerdere plekken in het grootboek terecht komen.|
|Gebruikte data|XAF: `header`, `transactions`, `generalLedeger`|
|Randvoorwaarden||
|Overige opmerkingen|* het is mogelijk dat het `custSupID` veld niet op elke regel in het inkoopboek wordt vermeld. Afhankelijk van het auditfile dienen hier aanpassingen voor te worden gemaakt.|
|Verwijzingen|nog aan te vullen|