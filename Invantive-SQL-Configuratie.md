Om Invantive SQL te gebruiken met de voorbeeldbestanden kun je de volgende stappen doorlopen:

- Maak een map met daarin alle auditfiles die je wilt gebruiken.
- Installeer een product met Invantive SQL, bijvoorbeeld [Invantive Control for Excel](http://download.invantive.com).
- Start Excel of de applicatie waar het product bij hoort.
- Bij de eerste start worden een aantal standaard platformen als database opgevoerd.
- Vouw de map "Divers" of "Various" open:

![Kies groep Divers](https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/invantive-sql-various-group.png?raw=true)
- Kies het gewenste XML auditfile formaat bij (1), voer de naam van de map(pen) in bij (2), kies de bestandsextensie indien afwijkend (3) en druk op 'Aanmelden' (4):

![Stappen aanmelden](https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/invantive-sql-choose-database.png?raw=true)
- In Excel kies je bij het lint 'Modeller' voor Invantive Query Tool:

![Open Query Tool](https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/invantive-sql-open-query-tool.png?raw=true)
- Kopieer en plak de query:

![Query](https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/invantive-sql-copy-query.png?raw=true)
- Voer de query uit met CTRL+enter.
- De resultaten kun je onderaan nog groeperen, filteren, totaliseren, etc:

![Filteren](https://github.com/AnalyticsLibrary/Analytics/blob/master/A_GENERAL/images/invantive-sql-filter-outcome.png?raw=true)

Als je met meer dan 1 platform tegelijk wilt werken, bijvoorbeeld een combinatie van XAS plus XAA plus Salesforce, dan dien je met de hand het bestand `settings.xml` in je `Invantive` map onder `c:\users\AANMELDCODE` aan te passen. Dit is wat bewerkelijker. Voor bijvoorbeeld de combinatie XAF en Exact Online gebruik je:

    <group name="AnalyticsLibrary" sortingOrder="1060" >
      <connection name="XAF en EOL" sortingOrder="1000" authentication="Application" userLogonCodeMode="Auto" passwordMode="Auto">
        <database order="0" alias="eol" provider="ExactOnlineAll" connectionString="apiUrl=https://start.exactonline.nl" />
        <database order="0" alias="xaf" provider="Xaf31" />
      </connection>
    </group>