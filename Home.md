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