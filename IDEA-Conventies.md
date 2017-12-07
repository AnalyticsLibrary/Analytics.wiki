<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/ACL_Software_and_Consulting_logo.jpg"
 alt="rda logo" title="logo" align="right" width="100" />
De interpretatie en het efficiënt gebruik van IDEA wordt in belangrijke mate vergroot als scripts op een consistente wijze tot worden geschreven. De scripts die onderdeel uit maken van de RDA zullen daarom zoveel als mogelijk de volgende conventies hanteren:

### Voor het IDEA project
* tabellen gebruik voor de analyse worden ingelezen en in het IDEA project opgeslagen in de Bronbestanden.ILB folder
* gegenereerde output wordt in het IDEA project opgeslagen in de Exports.ILB-folder

### Voor veld- en andere namen
* waar mogelijk worden veldnamen zoals gedefinieerd in de importroutine gehanteerd. Dit zullen, zoveel als mogelijk de veldnamen uit de auditfile definitie zijn
* nieuw aangemaakte velden krijgen een duidelijke naam met een prefix a_

### Voor het opbouwen van de importscripts en workspaces:
* hanteren van velddefinities volgens auditfile standaard
* veldlengte en type is belangrijk voor het goed functioneren van analyses scripts (zoals bijvoorbeeld bij debiteuren / crediteuren, kolom “custsupid”).
* aangemaakte en script die vanuit de GIT zijn gedowload moeten worden geplaatst in de map Macro's.ILB in de projectmap. Vanuit IDEA kunnen vervolgens de scripts worden uitgevoerd in het tabblad _Macro's_ met de menuoptie _Afspelen_.