<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/RDA_img.png"
 alt="rda logo" title="logo" align="right" width="80" />

|sectie|toelichting|
|:--------------------|:---------------------------------------------------------|
|Omschrijving|Omzetspecificaties|
|Doelstelling|Inzicht in via kassasysteem geboekte omzet naar verschillende assen|
|Functionele beschrijving|Voor deze analyse kan gedacht worden aan verschillende inzichten in de geregistreerde omzet:<br>- Omzet Totaal: `Som van CashTransaction.TransAmntEx gegroepeerd per AmntTp`<br>- Omzet per dag: `Som van CashTransaction.TransAmntEx gegroepeerd per CashTransaction.TransDate en AmntTp`<br>- Omzet per medewerker: `Som van CashTransaction.TransAmntEx gegroepeerd per CashTransaction.EmplID en AmntTp`<br>- Omzet per locatie: `Som van CashTransaction.TransAmntEx gegroepeerd per Location.Name en AmntTp`<br>- Omzet kassa: `Som van CashTransaction.TransAmntEx gegroepeerd per CashRegister.RegisterID en AmntTp`<br>- Omzet uur: `Som van CashTransaction.TransAmntEx gegroepeerd per uur uit CashTransaction.TransTime en AmntTp`<br>- Omzet weekdag: `Som van CashTransaction.TransAmntEx gegroepeerd per weekdag uit CashTransaction.TransDate en AmntTp`<br>- Omzet btw-groep: `Uit te voeren op Company/Location/Cashregister/cashtransaction/vat `<br>- 
Omzet per Artikelgroep: `Som van vat.vatBasAmnt en vat.vatAmnt gegroepeerd per vat.VatCode, vat.vatPerc en vat.vatAmntTp`<br>.|
|Gebruikte data|`xaa`|
|Randvoorwaarden|geen|
|Verwijzing||