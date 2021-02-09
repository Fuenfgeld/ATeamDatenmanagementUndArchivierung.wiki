## Inhaltsverzeichnis
1.    Administrative Daten
2.    Verantwortlichkeiten (Kontaktdaten)
3.    Datenmanagement    
3.1    Datenerhebung (Daten generieren und bearbeiten)    
3.2    Datenspeicherung und Datenzugriff <br>
3.3    Datendokumentation und Metadaten erstellen<br>
3.4    Data Sharing<br>
3.5    Übersicht GitHub Repository 

***

## 1. Administrative Daten
Administrative Daten | Beschreibung
----- | -----
Projekt ID | [WS20-21-Ateam](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung)
Projektname | [IMECOS](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/projects)
Projekttitel | Immunization impact on emergency visits and health care costs


### Projektbeschreibung mit Datensatzbeschreibung

Innerhalb des IMECOS-Projektes erfolgen  retrospektive Analysen synthetischer Patientendaten. Eine genuine Neuerhebung von Daten erfolgt nicht. Durch die Natur der Datengrundlage sind weder eine Einwilligung von Patient*innen zur Studienteilnahme noch ein Ethikvotum erforderlich. Die vorliegenden Behandlungsdaten sollen auf folgende Hypothesen geprüft werden:
> **1. Die Anzahl der Impfungen von Patienten korreliert negativ mit der Anzahl von notfallmäßigen Vorstellungen in einem Krankenhaus.**<br>
> **2. Die kosten für Impfungen werden durch eingesparte Behandlungskosten im Notfallkontext aufgewogen (Impfkosten v.s. Kosten der Notfallbehandlung).**<br>
> **3. Geimpfte Patienten zeichnen sich durch eine höhere Absicherung der insgesamt anfallenden Gesundheitskosten aus.**<br>

Die Ergebnisse von IMECOS können Grundlage fiktiver Impfempfehlungen und Aufklärungskampagnen sein. Motivation für Patient*innen soll hierbei eine neben der besseren primär-präventiven Wirkung von Impfungen auch die geringere Selbstbehaltquote von Gesundheitsausgaben sein. Die Überprüfung unserer Hypothesen hat so möglicherweise Nutzen für die breite Allgemeinbevölkerung.

Projektlaufzeit (1/2021-2/2021)


### Forschungsförderer und –programm bzw. Eigenfinanzierung & Zusändigkeiten
Name | Beschreibung
--- | ---
Förderung | Die Forschung erfolgt in Eigenfinanzierung.
Projektleiter | Die Leitung des [Studienmoduls](https://www.master-bids.hs-mannheim.de/studienangebot/datenmanagement-und-archivierung-im-umfeld-der-forschung.html) erfolgt durch Maximilian Fünfgeld
Studienleiter | n.a.
Zuständige Ethikkommission| n.a.
Relevante Policies| n.a.
Research Data Policy | n.a.

### Richtlinien für das Management von Forschungsdaten
Richtlinie | Beschreibung
--- | ---
DIZ Geschäftsordnung/Nutzungsordnung | n.a.
Zu beachtende Vorgaben von Dritten | n.a.
Geplantes Publikationsdatum / Zeitraum der Datenpublikation | 15.02.2021 
Geplante Kosten (z.B. für Datenmanagement (FAIRe Daten), Archivierung) | keine
Datum der Erstellung/Änderung DMP | Version Version 1.5, 06.02.2021
<23-01-2021, Version 1.0>

***

## 2. Verantwortlichkeiten (Kontaktdaten)

Name | Rolle | Kontaktdaten
------ | ------ | ------
Leonard Knegendorf  | Arzt | Medizinische Hochschule Hannover <br> Institut für Medizinische Mikrobiologie und Krankenhaushygiene OE5210 <br> Carl-Neuberg-Straße 1 <br> 30625 Hannover<br>[leonard.knegendorf@master-bids.de](leonard.knegendorf@master-bids.de)
Carmen Haubold | Dokumentarin |Klinikum Stuttgart <br> Diagnostische Systeme / PDMS <br> Sattlerstraße 25 <br> 70174 Stuttgart <br>[carmen.haubold@master-bids.de](carmen.haubold@master-bids.de)
Felix Hans | Arzt | Universitäts-Notfallzentrum <br> Sir-Hans-A-Krebs-Strasse <br> 79111 Freiburg<br> [felix.hans@master-bids.de](felix.hans@master-bids.de)
n.a | Datenmanager
n.a. |Organisation des Datenmanagements und der sicheren Speicherung und Langzeitarchivierung der generierten digitalen Forschungsdaten
n.a. | Externe Partner 


## 3.Datenmanagement

### 3.1. Datenerhebung (Daten generieren und bearbeiten)
 Die Datengrundlage dieses Projektes wird durch synthetische Patientendaten gestellt. Der Aufbau der synthetischen Daten ist [hier](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell#architektur-der-synthea-csv-files) beschrieben. 
Beschreibung der zu erhebenden Forschungsdaten
Voraussetzung: Einverständniserklärungen…
Folgende Variablen werden erhoben:
Die Forschungsdaten werden erfasst über …
Oder: Eine Sekundäranalyse erfolgt auf existierenden Datenbeständen …

Die Rohdaten wurden untersucht auf doppelt vorkommende Patienten.
Nachdem die drei Hypothesen gestellt werden, wurde der Teil der Daten zur Datenanalyse verwendet,<br>
der für die Hypothesen benötigt wird.
Die statistische Analyse erfolgt mit seaborn.

Verarbeitungsschritte der Rohdaten und Datenanalyse
Transkription, Bereinigung, Anonymisierung
Die statistische Analyse erfolgt mit …


### Maßnahmen zur Qualitätssicherung
Die Qualität der Daten wird überprüft auf … mittels …
Siehe auch [Datenqualität](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenqualit%C3%A4t).

### 3.2. Datenspeicherung und Datenzugriff

Die Speicherung der Daten erfolgt zunächst als einzelne *.CSV Tabellen, die innerhalb des Google-Drive-Systems in einem geteilten Ordner abgelegt werden. Ein in Google-Colab erzeugter Code generiert aus diesen *.CSV Dateien eine Datenbank mit einzelnen Dataframes/Tabellen, die per eingebetteten SQL-Operatoren manipuliert werden.  Zugriff auf die Shared-Drive Funktionen erhalten die o.g. Mitglieder dieser Arbeitsgruppe sowie der Dozent.

Datenorganisation inklusive Versionierung
Die Ordnerstruktur ist hierarchisch klar organisiert.
Dateien sind eindeutig identifiziebar und versioniert gemäß der Namenskonvention:
<Projektname>_<Datensatzname>_ID_Version

Die Daten werden mit den Formaten xy,generiert, xy aufbewahrt und xy verfügbar gemacht.

Datenerhaltung (inkl. Speicherung und Backup)
Speicherung und Backup werden während der Projektlaufzeit durch den Studienleiter/Projektleiter in Kooperation mit dem HLZ sichergestellt.
Das Backup erfolgt täglich ab 21:00 Uhr (oder einmal wöchentlich).


Zugriffssicherheit
Technische und organisatorische Schutzmaßnahmen der Daten (Verschlüsselung, Passwortschutz, Firewall, …), auch während des Transfers
(Beratung IT?)

### 3.3. Datendokumentation und Metadaten erstellen
Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die (Roh-) Datensätze, die Transformationen sowie der Ergebnisse wird angefertigt und gespeichert in Google Drive in Zusammenarbeit mit …
Eine zusätzliche Dokumentation der Forschungsdaten erfolgt über Schlagwörter nach fachspezifischen Thesauri xy
Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:

Auflistung aller generierten relevanten (Roh-) Datensätze
- careplans.csv
- conditions.csv
- devices.csv
- disease.csv
- encounters.csv
- imaging_studies.csv
- immunizations.csv
- medications.csv
- observations.csv
- organizations.csv
- patients.csv
- payer_transitions.csv
- payers.csv
- procedures.csv
- providers.csv
- supplies.csv
 
Auflistung aller relevanten Methoden, Programme, log-files
- Colaboratory

Auflistung der Ergebnisdateien
Metadaten werden in einem XML Schema zur Verfügung gestellt.

### 3.4. Data Sharing

Publikation, Verfügbarmachung der Daten
Alle Daten, die in diesem Projekt verarbeitet werden, werden verfügbar gemacht.
Die Daten lassen sich in Quelldaten, die noch patientenspezifische Merkmale enthalten und damit als sensitiv einzustufen sind, sowie in Öffentliche Daten, die pseudonymisiert wurden, einteilen. Die Öffentlichen Daten sind als Datenbankdatei (imecos_public.db) in einem öffentlichen Google Drive Ordner abgelegt. Die Quelldaten sind aufgrund des Datenschutzgesetzes ausschließlich für die Projektbeteiligten zugänglich. Zugang kann beantragt werden beim Projektteam.

Die Verfügbarmachung und Bereitstellung der Daten erfolgt über das öffentliche GitHub-Repositorium [Fuenfgeld/ATeamDatenmanagementUndArchivierung](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung).

Lizenztyp: MIT License.

Die Daten sind im GitHub-Repositorium gemäß den FAIR-Kriterien organisiert und somit:
* **Findable:** Durch die GitHub immanente Versionverwaltung ist eine eindeutige Zuordnung der Datensätze möglich. Durch die Dokumentation im Wiki werden umfassende Metadaten und Erläuterungen zu den Daten verfügbar gemacht. In der Dokumentation selbst findet eine umfassende Verlinkung des Dokumentationstextes zu Code-Abschnitten statt, sowie eine Verlinkung auf die Dokumentation im Code, damit eine eindeutige Zuordnung der Metadaten zu entsprechenden Datensätzen gewährleistet ist.
Zusätzlich wurde bei der Erstellung von erläuternden Texten im Wiki darauf geachtet, spezifische Schlagworte wie beispielsweise `SNOMED CT`, `Machine Learning`, `Data Warehouse` zu verwenden, die nicht nur der präzisen Dokumentation von Datenfluss und -manipulation genügen, sondern auch den Anspruch einer Suchmaschinenoptimierung (SEO) erfüllen, sodass eine gute Indizierung durch Suchmaschinen die Auffindbarkeit der Daten für die Öffentlichkeit zusätzlich steigert.
* **Accessible:** Das GitHub-Repositorium nutzt https als Kommunikationsprotokoll und bietet eine umfangreiche grafische Benutzeroberfläche, sodass einfach und sicher auf die Datendokumentation und Datenauswertung zugegriffen werden kann. Die Schritte der Datenverarbeitung im einzelnen können hier auch ohne Konto bei GitHub und/oder Google nachvollzogen werden. Lediglich für eine eigene Ausführung der durchgeführten Analysen oder weitergehende Analysen durch die Öffentlichkeit ist ein Google-Konto Voraussetzung (siehe [System-Umgebung](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/System-Umgebung)).
* **Interoperable:** Die Architektur des Repositoriums ist so gewählt, dass das Google Colabbook Masterfile lediglich als Umgebung für die Ausführung einzelner Code-Bausteine dient, die in Python und oder SQL abgefasst sind. Somit sind entsprechende Abschnitte auch in anderen Umgebungen ausführbar. Für das Data Warehouse wurden Codes verwendet, die durch den SNOMED CT Standard ihrerseits den FAIR Kriterien entsprechen. Auf eine weitere Kodierung von kategorialen Variablen im Data Warehouse selbst wurde verzichtet, um die Interoperabilität zu gewährleisten und nicht eine eigens gewählte standardlose Kodierung von Variablen zu nutzen.  
* **Reusable:** Durch die eingerichtete Datenbankinitialisierung für die Öffentlichkeit wurde die Möglichkeit geschaffen in derselben System-Umgebung wie die Projektbeteiligten eigene Datenanalysen durchführen zu können. Der Aufbau des Data Warehouse, also der enthaltenen Tabellen und Attribute, wird in der Dokumentation ausführlich für die Öffentlichkeit erklärt, sodass die Dokumentation die Nutzung der Möglichkeiten für die Öffentlichkeit unterstützt.
Langzeitarchivierung:
Die Dokumentation der Versionen genutzter Pakete sowie von Hash-Summen in der genannten System-Umgebung ermöglicht es, die Daten auf diese Weise für einen Zeitraum von mindestens zehn Jahren zu nutzen, da die genaue Konfiguration der Pakete wiederhergestellt werden kann, falls die Hash-Summen beim Zugang für die Öffentlichkeit in der Zukunft nicht mehr übereinstimmen sollten. 
Zusätzlich werden alle Quelldaten sowie die erstellten Plots intern abgelegt in [Google Drive](https://drive.google.com/drive/u/1/shared-drives/IMECOS).

### 3.5 Übersicht GitHub Repository [`Fuenfgeld/ATeamDatenmanagementUndArchivierung`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung)

Pfad | Dateiname | Sprache/Dateiformat | Ausführungsumgebung | Datenzugriff | Zweck
----- | ----- | ----- | ----- | ----- | -----
. | [`IMECOS_master.ipynb`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) | Jupyter Notebook | Google Colab | Quelldaten und Öffentliche Daten möglich | Colab Book Masterfile ([System-Umgebung](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/System-Umgebung))
. | [`LICENSE`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/LICENSE) | | GitHub | | Repository Lizenz: MIT License
. | [`README.md`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/README.md) | Markdown Language | GitHub | | Repository Readme
`build/` | .gitignore | | GitHub | | GitHub Systemdatei
`docs/` | [`ER_model_of_data_warehouse.svg`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/docs/ER_model_of_data_warehouse.svg) | Scalable Vector Graphics | Einbindung in Wiki | | Graphische Dokumentation
`docs/` | [`ER_model_of_source_data.svg`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/docs/ER_model_of_source_data.svg) | Scalable Vector Graphics | Einbindung in Wiki | | Graphische Dokumentation
`docs/` | [`ETL_Mapping.svg`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/docs/ETL_Mapping.svg) | Scalable Vector Graphics | Einbindung in Wiki | | Graphische Dokumentation
`docs/` | [`ETL_view_on_source_data.svg`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/docs/ETL_view_on_source_data.svg) | Scalable Vector Graphics | Einbindung in Wiki | | Graphische Dokumentation
`img/plots/` | [`COV_EXP_distribution_by_disease.png`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/COV_EXP_distribution_by_disease.png) | Portable Network Graphics | Einbindung in Wiki | | Ergebnisse von Datenanalysen
`img/plots/` | [`COV_EXP_outlier.png`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/COV_EXP_outlier.png) | Portable Network Graphics | Einbindung in Wiki | | Ergebnisse von Datenanalysen
`img/plots/` | [`ENCOUNTERCLASS_by_disease.png`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/ENCOUNTERCLASS_by_disease.png) | Portable Network Graphics | Einbindung in Wiki | | Ergebnisse von Datenanalysen
`src/` | [`public_datawarehouse_connection.py`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/src/public_datawarehouse_connection.py) | Python | Einbindung in [Colab Book Masterfile](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) | Öffentliche Daten | Datenbankinitialisierung Öffentlichkeit ([Data Warehouse](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Mappingtabelle_Gesamt))
`src/` | [`source_database_implementation.py`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/src/source_database_implementation.py) | Python | Einbindung in [Colab Book Masterfile](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) | Quelldaten |  Datenbankinitialisierung Projektverantwortliche ([Source DB](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell#datenbank-implementierung))
`tools/` | [`ETL_create_view_central.sql`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/tools/ETL_create_view_central.sql) | SQL | Einbindung in [Colab Book Masterfile](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) | Quelldaten | Datenbankinitialisierung Projektverantwortliche ([ETL-Prozess](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenbereinigung-im-ETL-Prozess))
`tools/` | [`ETL_process.py`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/tools/ETL_process.py) | Python | Einbindung in [Colab Book Masterfile](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) | Quelldaten (Öffentliche Daten werden erzeugt) | Datenbankinitialisierung Projektverantwortliche ([ETL-Prozess](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenbereinigung-im-ETL-Prozess))
`tools/` | [`create_statements_source_db.sql`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/tools/create_statements_source_db.sql) | SQL | Einbindung in [`source_database_implementation.py`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/src/source_database_implementation.py) | Quelldaten | Datenbankinitialisierung Projektverantwortliche ([Source DB](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell#datenbank-implementierung))
`tools/` | [`data_clearing_SQL_queries.py`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/tools/data_clearing_SQL_queries.py) | Python | Einbindung in [Colab Book Masterfile](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) | Quelldaten | Dokumentation [Datenqualität](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenqualit%C3%A4t#identifikation-von-redundanzen-und-unstimmigkeiten---data-clearing)
`tools/` | [`data_quality_delete_outlier.sql`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/tools/data_quality_delete_outlier.sql) | SQL | Einbindung in [Colab Book Masterfile](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) | Öffentliche Daten | [Datenqualität](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenqualit%C3%A4t#identifikation-von-fehlern-und-ausrei%C3%9Fern-in-der-datenbasis---preliminary-data-analysis)