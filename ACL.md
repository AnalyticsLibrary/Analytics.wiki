<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/ACL_Software_and_Consulting_logo.jpg"
 alt="rda logo" title="logo" align="right" width="100" />

Analyse scripts helpen ACL gebruikers eenvoudig auditfile gebaseerde analyses uit te voeren. Per analyse is een wiki-pagina beschikbaar waarin een functionele beschrijving van de analyse is opgenomen (ook gelden voor andere oplossingen dan ACL).

De batchbestanden waarin de scripts voor ACL zijn beschreven kunnen, door de gebruiker in de werkdirectory geplaatst worden en om vervolgens vanuit ACL uit te voeren via:

DO SCRIPT "naam van het batch bestand".bat

De batchbestanden veronderstellen dat auditfiles zijn geïmporteerd volgens de importroutines die als onderdeel van dit project zijn gedefinieerd. Deze importroutines bepalen:

tabelnamen veldnamen velddefinities (type en veldlengte) Het is ook mogelijk om deze volledige repository (als onderdeel van het totale RDA project) te clonen naar een lokale kopie. In dat geval is het mogelijk vanuit ACL direct de batchbestanden aan te roepen in de directories van het (dan lokaal opgeslagen) RDA project.