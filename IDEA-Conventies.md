<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/logo_idea.png" alt="rda logo" title="logo" align="right" width="100" />
De interpretatie en het efficiënt gebruik van IDEA wordt in belangrijke mate vergroot als scripts op een consistente wijze tot worden geschreven. De scripts die onderdeel uit maken van de RDA zullen daarom zoveel als mogelijk de volgende conventies hanteren:

### Voor het IDEA project
* tabellen gebruikt voor de analyse worden ingelezen en in het IDEA project opgeslagen in de Bronbestanden.ILB folder
* gegenereerde output wordt in het IDEA project opgeslagen in de Exports.ILB-folder

### Voor veld- en andere namen
* waar mogelijk worden veldnamen zoals gedefinieerd in de importroutine gehanteerd. Dit zullen, zoveel als mogelijk de veldnamen uit de auditfile definitie zijn
* nieuw aangemaakte velden krijgen een duidelijke naam

### Voor het opbouwen van de importscripts en workspaces:
* hanteren van velddefinities volgens auditfile standaard
* veldlengte en type is belangrijk voor het goed functioneren van analyses scripts (zoals bijvoorbeeld bij debiteuren / crediteuren, kolom “custsupid”).
* aangemaakte en script die vanuit de GIT zijn gedownload moeten worden geplaatst in de map Macro's.ILB in de projectmap. Vanuit IDEA kunnen vervolgens de scripts worden uitgevoerd in het tabblad _Macro's_ met de menuoptie _Afspelen_.

### Selecteren database
* Voor het inlezen van een auditfile (extensie .xaf) is in IDEA een optie aanwezig, te weten _Auditfile Financieel_. Kies bij _Bestandsnaam_ de auditfile en kies _volgende_. Selecteer hierbij minimaal de volgende _imports_.: 
	- Klanten leveranciers
	- Grootboek
	- Transacties
* Kies bij _Uitvoer bestandsnaam_ voor een korte naam van ca drie tekens
* Kies _Opties_ en pas hier het decimaal scheidingsteken aan naar een __.__ en het duizend scheidingsteken naar een __,__.
* Kies _Ok_ voor het importeren van de auditfile

### Creëren werkbare database
* Voor het creëren van een werkbare database moet de macro _Convert and Export.ISS_ worden uitgevoerd. Bij het uitvoeren van deze macro wordt er gelijk een export van het grootboek gemaakt naar Excel.