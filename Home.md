# Über das Projekt
Dieses Projekt wurde im Rahmen einer Semesterarbeit gestartet. Das ursprüngliche Ziel war es, die Möglichkeiten der automatischen Zeiterfassung der ärztlichen Behandlungen in einem Spital mit Hilfe von BLE-Beacons zu untersuchen (branch: _master_).

Im rahmen einer Bachelorarbeit wird nun darauf aufbauend die Genauigkeit der Positionsberechnung anhand Trilateration von BLE-Beacon Signalen untersucht und zu Verbessern versucht. Für dieses Projekt wurde ein separater, auf _master _basierender branch erstellt (_BA-Fork_).
**Dieses Projekt ist aktuell noch in Entwicklung und soll ende Mai 2022 fertiggestellt werden.** -> Weitere Dokumentation der API-Schnitstellen und Auswertung der Beacon-Signale folgt.

Dieses Repository (_BA-Fork_-branch) besteht aus folgenden Bestandteilen:
* **backend**-Ordner: Java Spring-Boot-Server mit REST-Schnitstellen. Dieser Server wird zur Verwaltung und Auswertung die Bluetooth Signale verwendet.
* **TrackingApp**-Ordner: Java Android-Applikation. Dieser Android-Client wird zum Scannen von Bluetooth Signalen verwendet und sendet diese and den Server zur Auswertung.
* **x_documents**-Ordner: Beinhaltet während der Entwicklung und des Testings verwendete csv-Dateien.
* **x_postgres_queries**-Ordner: Beinhaltet Sammlung einiger während der Entwicklung, des Testings und der Datenanalyse verwendeten DB-Queries
* **Beacons-Project.postman_collection.json**: Ist eine Postman-collection und beinhaltet REST-Request Beispiele für implementierte backend-schnittstellen.
* **[Doc.docx](https://github.com/pekalmat/beacons-project/blob/BA-Fork/Doc.docx) -> beinhaltet eine umfassendere Dokumentation der Implementierung

# Setup-Steps
1. Repository Clonen und branch _BA-Fork_ auschecken.
2. Server-Projekt aufsetzen:
> * Als Entwicklungsumgebung wurde Intellij-Idea verwendet, dieses Projekt lässt sich jedoch auch als Maven-Projekt in Eclipse oder anderen Entwicklungsumgebungen Importieren.
> * Als Datenbank wird in diesem Projekt PostrgreSQL verwendet. Eine PostgreSQL-Datenbank muss erstellt werden und die Verbindung in _application.properties_ Konfiguriert werden. Beispiel:
>> * spring.datasource.url=jdbc:postgresql://localhost:5432/beacons
>> * spring.datasource.username=postgres
>> * spring.datasource.password=admin
> * Die Datenbankstruktur wird automatisch beim Starten des Applikation mittels Liquibase initialisiert.
> * Die Kommunikation zwischen dem Android-Client und dem Server geschieht durch REST-APIs. Die REST-APIs sind in öffentliche (_/public/_) und private (_/internal/_) Schnittstellen unterteilt. Alle Schnitstellen welche auf irgendeine weise die Daten manipulieren sind privat und die Authorizierung mittels eines Bearer-Tokens überprüft. Der Bearer-Token wird dem Client nach dem Login (public-api) mitgeteilt und muss bei allen anderen Requests (internal-apis) als Request-Header mitgeschickt werden. Beim ersten start der Applikation wird ein Test-User für den Login automatisch erstellt.
> * Beim ersten Start der Applikation werden auch alle Beacon-Daten des SBB Hauptbahnhoffs Zürich automatisch in die Datenbank importiert. 
3. TrackingApp-Projekt aufsetzen:
> * Als entwicklungsumgebung wurde Android-Studio verwendet und lässt sich einfach importieren.
> * Damit die App lokal getestet werden kann, muss sichergestellt werden dass sich das Smartphone und der Server im gleichen Netzwerk befinden. In cmd-console kann mit _ipconfig_ die IP-Adresse des Server abgerufen werden. Diese IP-Adresse muss dann im TrackingApp-Projekt in der Classe _Constants.java_ und in der Konstante _HOST_ angepasst werden. Ohne weitere Konfiguration sollte es möglich sein, die App auf einem Smartphone zu installieren und zu starten.
> * Beim Starten der App wird automatisch ein Mock-Login ausgeführt, was POST-Requests zum Senden und Speichern von Bluetooth-Signalen ermöglichen soll.

# Test-Daten Erhebung & Import
Testdaten von Beacon-Signalen werden am SBB Hauptbahnhof in zürich erhoben. Es wurden bereits 4 Testläufe durchgeführt am 08.04.2022, 13.04.2022, 16.04.2022 & 17.04.2022. Für Signaldaten-Analys sollte der datensatz von 4 tetlauf beforzugt werden, da einige App-Anpassungen nach den Testlaufen 1-3 gemacht wurden um die Datenerhebung zu verbessern.
Für die Datenerhebung wurde der Server inkl. PostrgreSQL auf Heroku-Deployed. Die Daten der testäufe wurden anschliessen im csv-format exportiert und als Backup-Files im server-ressources ordner abgespeichert. Zusätlich wurden auch die Device-Daten als csv exportiert und im ressources ordner abgespeichert, da Signale jeweils mit einem Device verbunden sind.
Diese Testdaten können zur auswertung importiert werden. Dafür stehen zwei separate APIs zur Verfügung
* **Device-Data-Import-API**:
>>  * @url:           http://_server-host-ip_:_8081_/beacons/api/internal/devices/import_backup
>>  * @method:        POST
>>  * @body-param:    resourceFilePath: String (point to file in resources eg.: backup/2_testlauf/xxx.csv
>>  * @returns:       HttpStatus = 200, JSON-Array of imported devices
* **Signal-Data-Import-API**: (Devices müssen zuerst Importiert werden)
>>  * @url:           http://_server-host-ip_:_8081_/beacons/api/internal/signals/import_backup
>>  * @method:        POST
>>  * @body-param:    resourceFilePath: String (point to file in resources eg.: backup/2_testlauf/xxx.csv
>>  * @returns:       HttpStatus = 200, JSON-Array of imported signals

Zu beachten ist, dass diese APIs aktuell die Daten importieren, die Signale jedoch nicht mit entsprechenden Beacons verbinden (DB-Relation, notig für spätere auswertung). Um die Importierten Signale mit den existierenden Beacons zu verbinden muss eine separater Request gemacht werden.
* **Signal-Beacon-Matching-API**: (Verbindet alle Signale mit den existierenden Beacons, falls signal von einem der Beacons stammt)
>>  * @url:           http://_server-host-ip_:_8081_/beacons/api/internal/signals/match_beacons
>>  * @method:        POST
>>  * @body-param:    none
>>  * @returns:       HttpStatus = 200, JSON-Array of matched

Nach diesem Schritt sind die Daten Bereit für die Auswertung.

# Datenauswertung
* CSV-Files mit gefundenen Beacons generieren: Generiert beacons-output-csv files (ein file pro Stock) im out-Ordner
>>  * @url:           http://_server-host-ip_:_8081_/beacons/api/internal/beacons/matched
>>  * @method:        GET
>>  * @query-param:   outFileName: String
>>  * @returns:       HttpStatus = 200, JSON-Array of matched beacons

* Route berechnen und CSV-File mit den Positionen der Route generiere. Analyse der Signal-Daten für gegebenen Zeitraum und berechnung der Positionen. Die Route wird mit mehreren methoden (ohne signal-smoothing, mit sliding-window, _mit kalmann filter[in entwicklung]_, und _slidingw-window-kalmann-filter-kombination[in entwicklung]_ und jeweils separate out-files generiert. 
>>  * @url:           http://_server-host-ip_:_8081_/beacons/api/internal/routes/calculate
>>  * @method:        POST
>>  * @query-param:   routeStart: Date-String (format: "yyyy-MM-dd HH:mm:ss")
>>  * @query-param:   routeEnd: Date-String (format: "yyyy-MM-dd HH:mm:ss")
>>  * @query-param:   type: String (point/line -> bestimmt das out-file format: point = geopunkte der positionen werden generiert, line = geopounkte der positionen verbunden mit linien)
>>  * @returns:       HttpStatus = 200, JSON-Array of calculated routes

## Analyse / Validierung
Die CSV-out-files der APIs sind so strukturiert, dass sie in https://www.opendatasoft.com/ hochgeladen und als Geo-Daten auf einer Karte dargestellt werden können. 
