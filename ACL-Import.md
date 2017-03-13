<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/ACL_Software_and_Consulting_logo.jpg"
 alt="rda logo" title="logo" align="right" width="100" />
In deze folder worden batch bestanden opgeslagen die door ACL gebruikt worden om auditfiles te importeren. 

### Doelstelling

De batchbestanden worden in de werkdirectory geplaatst en kunnen vanuit ACL uitgevoerd worden via: 
`DO SCRIPT "naam van het batch bestand".bat`
Het uitvoeren van de gehele routine leidt ertoe dat 1 of meerdere auditfiles zijn geïmporteerd, omgezet naar de naamgevingsconventies volgens de auditfile standaard en bruikbaar voor het uitvoeren van analyses. 

### Opzet

De scriptstructuur gaat uit van:
- elk onderdeel van een auditfile wordt als separaat acl-tabel ingelezen.
- de gedachte dat een gebruiker soms auditfiles van meerdere jaren heeft. De inleesroutine leest de auditfiles in en append de respectievelijke tabellen. 
- sommige auditfiles wijken af van de standaard. Mogelijk moet per bronsysteem een aparte inleesroutine worden gedefinieerd. 

Hieronder volgt toelichting op de bestanden die in import [directory](https://github.com/JorisJoppe/RDA/tree/master/B_SCRIPTS/B1_ACL/B1_ACL_IMPORT) te vinden zijn:

| Naam          							| Doelstelling                      |
| ----------------------------------------- | ------------------------------------------------------------------------ |
| [import_list.bat](https://github.com/JorisJoppe/RDA/blob/master/B_SCRIPTS/B1_ACL/B1_ACL_IMPORT/import_list.bat)| Dit script bepaalt hoeveel XAF bestanden in de werk director voorkomen en zal per XAF de import routine opstarten met script import_header.bat|
| import_header.bat| Dit script leest de header van het auditfile in om te bepalen wat het bronsysteem is en welk daadwerkelijk importscript opgestart moet worden.|
| import_"naam_versie_bron".bat| Dit is het daadwerkelijke importscript (hiervan zijn dus meerdere versies)| 
| wsp_"naam_versie_tabel".wsp| Dit zijn een workspaces per tabel waarin de als `CHARACTER` geïmporteerde velden worden omgezet naar de formaten en namen zoals gedefiniëerd in de auditfile standaard. Workspaces dienen beschikbaar te zijn voor alle in de XAF opgenomen tabellen. |
|wsp_master_"tabel".wsp| De bestand in de folder `wsp_master` kunnen bij het opstellen van andere workspaces gebruikt worden als basis.|

De scripts `import_list.bat`, `import_header.bat`, `import_"naam_versie_bron".bat` en de bijbehorende `wsp_"naam_versie_bron".wsp` verwijzen (in die volgorde) naar elkaar. Dit resulteert er in dat als het script `import_list.bat` wordt opgestart, het eind resultaat is dat alle beschikbare auditfiles zijn ingelezen, geharmoniseerd en ge-append (per in de xml opgenomen audit file). 

Voorgaande structuur geldt vooralsnog voor de XAF en kan worden uitgebreid voor andere type gestandaardiseerde datasets (zoals auditfile salaris e.d.).
