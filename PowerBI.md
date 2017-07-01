<img src="https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/logo_powerBI.jpg" alt="Power BI logo" title="Power BI logo" align="right" width="100" />

Power BI is een hulpmiddel om gegevens te verzamelen, hier rapporten op samen te stellen en ze te verspreiden. Met Power BI kun je zowel gegevens uit databases, bestanden als online platformen verzamelen. Power BI is uitbreidbaar met eigen formules en connectoren in de taal M, die het deelt met Power Query voor Excel.

Voor XML Auditfiles zijn er aanvullende connectoren te koop (momenteel alleen nog van Invantive), maar je schijnt ook XML bestanden zelf te kunnen opknippen op basis van XSD (voorbeeld gezocht).

## Configuratie met Invantive Bridge

Voer de volgende stappen uit:

- Zorg er voor dat je Power BI Desktop versie van mei 2017 of nieuwer gebruikt.
- Installeer de [Invantive Bridge ADO.NET provider](http://download.invantive.com/release/msi/Invantive%20Bridge-current.msi); hiermee installeer je drivers die ook op XML Auditfiles werken.
- Installeer de [Invantive Bridge Power BI connectoren](http://download.invantive.com/release/msi/Invantive%20Bridge%20Connectors%20for%20Power%20BI-current.msi); hiermee voeg je een gebruikersschil toe aan de drivers.
- Start Power BI.
- Kies "Get data" (1).

![Kies "Get data"](https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/power-bi-stap-1.png?raw=true)

- Vul bij het filter "xml audit" in (2).
- Kies de juiste versie (3).

![Kies "Get data"](https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/power-bi-stap-2.png?raw=true)

- Kies "Connect".
- Kies de tabellen zoals "GeneralLedgerAccounts" door een vinkje te zetten (4).
- Laad de gegevens in Power BI (5).

![Kies "Get data"](https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/power-bi-stap-3.png?raw=true)

- Voeg eventueel natuurlijke sleutels toe om in een kolom een uniek veld te hebben, bijvoorbeeld `NK = GeneralLedgerAccounts[INTERFACE_URL] & "." & GeneralLedgerAccounts[ACCID]` (Power BI ondersteunt nog geen relaties op meerdere kolommen).
- Breng eventuele relaties aan.
- Verwijder eventueel kolommen die op basis van relaties opgehaald kunnen worden.
- Bouw rapport/analyse.