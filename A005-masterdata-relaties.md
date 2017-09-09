<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Masterdata relaties|
|Doelstelling|Inzicht krijgen in de kwaliteit van de masterdata van relaties. Daarbij wordt tevens geanalyseerd hoe vaak een relatie voorkomt in de auditfile die wordt onderzocht (vaak is de masterdata van niet gebruikte leveranciers en klanten minder relevant).|
|Functionele beschrijving|Vanuit de tabel `customersSuppliers` wordt een overzicht gegenereerd van alle relaties en bijbehorende gegevens-elementen. Welke elementen dit zijn zal afhankelijk zijn van het auditfile. Per elementen wordt een kwaliteitsindicator toegevoegd (zie hieronder). Vervolgens wordt het overzicht van relaties op basis van `custSupID`(relatienummer) gekoppeld aan de tabel `transactions`. Uit deze tabel wordt bepaald hoe vaak een relatie in het boekjaar is gebruikt. Dit aantal (eventueel met waarde) wordt toegevoegd aan het overzicht van relaties om een indicatie te geven van de relevantie van de relatie. Output bestaat uit een overzicht van relaties met kenmerken.|
|Gebruikte data|XAF: `header`, `transactions`, `customersSuppliers`|
|Randvoorwaarden|geen|
|Verwijzingen|[Easy2Analyse script](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B6_E2A/E2A_A005.txt)|
||[Power BI](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B4_PowerBI/AnalyticsLibrary%20A001%20tm%20A005%20-%20V1%2020170630%20-%20met%20test%20audtfiles.pbix)|
||[Lavastorm](https://github.com/AnalyticsLibrary/Analytics/blob/master/B_ANALYTICS/B3_Lavastorm/A005.txt)|


Voorbeelden van kwaliteitsindicatoren op masterdata zijn:
* validatie van IBAN (landcode, 11-proef, bestaande BIC code)
* overeenkomst eerste twee tekens van BTW code met landcode van adres
* email-adres: aanwezigheid van het @-teken en een punt in het gedeelte van de string na het @-teken
* dubbel voorkomende KVK nummers
* dubbel voorkomende IBAN nummers
