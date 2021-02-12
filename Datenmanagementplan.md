## Inhaltsverzeichnis
1.    [Administrative Daten](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenmanagementplan#1-administrative-daten)
2.    [Verantwortlichkeiten (Kontaktdaten)](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenmanagementplan#2-verantwortlichkeiten-kontaktdaten)
3.    [Datenmanagement](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenmanagementplan#3datenmanagement)<br>
3.1    [Datenerhebung (Daten generieren und bearbeiten)](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenmanagementplan#31-datenerhebung-daten-generieren-und-bearbeiten) <br>
3.2    [Datenspeicherung und Datenzugriff](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenmanagementplan#32-datenspeicherung-und-datenzugriff) <br>
3.3    [Datendokumentation und Metadaten erstellen](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenmanagementplan#33-datendokumentation-und-metadaten-erstellen)<br>
3.4    [Data Sharing](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenmanagementplan#34-data-sharing)<br>

***

## 1. Administrative Daten
Administrative Daten &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| Beschreibung
----- | -----
Projekt ID | [WS20-21-Ateam](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung)
Projektname | [IMECOS](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/projects)
Projekttitel | Immunization impact on emergency visits and health care costs


### Projektbeschreibung mit Datensatzbeschreibung

Innerhalb des IMECOS-Projektes erfolgen  retrospektive Analysen synthetischer Patientendaten. Eine genuine Neuerhebung von Daten erfolgt nicht. Durch die Natur der Datengrundlage sind weder eine Einwilligung von Patient*innen zur Studienteilnahme noch ein Ethikvotum erforderlich. Die vorliegenden Behandlungsdaten sollen auf folgende Hypothesen geprüft werden:
> **1. Die Anzahl der Impfungen von Patienten korreliert negativ mit der Anzahl von notfallmäßigen Vorstellungen in einem Krankenhaus.**<br>
> **2. Die kosten für Impfungen werden durch eingesparte Behandlungskosten im Notfallkontext aufgewogen (Impfkosten v.s. Kosten der Notfallbehandlung).**<br>
> **3. Geimpfte Patienten zeichnen sich durch eine höhere Absicherung der insgesamt anfallenden Gesundheitskosten aus.**<br>

Die Ergebnisse von IMECOS können Grundlage fiktiver Impfempfehlungen und Aufklärungskampagnen sein. Motivation für Patient*innen soll hierbei eine neben der besseren primär-präventiven Wirkung von Impfungen auch die geringere Selbstbehaltquote von Gesundheitsausgaben sein. Die Überprüfung unserer Hypothesen hat so möglicherweise Nutzen für die breite Allgemeinbevölkerung. Beachte hierzu auch die [Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenschutz-Folgeabsch%C3%A4tzung#risiken).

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
Datum der Erstellung/Änderung DMP | Version Version 1.6, 12.02.2021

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

#### Beschreibung der zu erhebenden Forschungsdaten

Es erfolgt die Analyse retrospektiver synthetischer Versorgungsdaten. Grundsätzlich fällt die Datenverarbeitung von Gesundheitsdaten unter DSGVO Art. 9 (Verarbeitung besonderer Kategorien personenbezogener Daten) bzw. §22 BDSG. Die Rechtmäßigkeit der Datenverarbeitung von Daten, die nicht zur besonderen Kategorie personenbezogener Daten gehören, ist über DSGVO Art. 6 (1) lit.e. begründet.
> _„Die Verarbeitung ist für die Wahrnehmung einer Aufgabe erforderlich, die im öffentlichen Interesse liegt oder in Ausübung öffentlicher Gewalt erfolgt, die dem Verantwortlichen übertragen wurde“ (DSGVO Art. 6 (1) lit.e )._

Eine vorherige Einwilligung zur Studienteilnahme erfolgt demnach nicht, da Verarbeitung in anonymisierter Form erfolgt und die Auswertungen einem höheren öffentlichen Interesse dienen.

#### Folgende Variablen werden erhoben

Die erhoben Daten können unter den [Tabellen-Informationen des Quelldatenmodells](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell#detaillierte-information-%C3%BCber-die-einzelnen-tabellen) eingesehen werden. Die Forschungsdaten werden nicht während der tatsächlichen Patientenversorgung erfasst sondern synthetisch generiert. Eine Genaue Dokumentation hierzu findet sich auf den Seiten des [Datenanbieters](https://github.com/synthetichealth/synthea/wiki) und innerhalb dieses [Wiki/Quelldatenmodell](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell#einleitung).

#### Maßnahmen zur Datenbereinigung und Qualitätssicherung
Eine umfassende Datenbereinigung ist nicht notwendig, das es sich um synthetische Daten handelt. Die Qualität der Daten wird überprüft mittels Prüfung auf mehrfach vorliegende Datensätze, sowie Beschreibung leerer Datensätze. Außerdem erfolgt eine Dokumentation und ein Ausschluss von unplausiblen Datensätzen (Ausreißer-Daten). Siehe hierzu auch [Datenqualität](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenqualit%C3%A4t).

#### Datenverarbeitung
Eine grafische Zusammenfassung der Datenverarbeitungsschritte ist in der "Daten"-Lane der [visuellen Projektzusammenfassung](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung#visuelle-zusammenfassung-des-projektes) ersichtlich (siehe unten).
Die einzelnen Verarbeitungsschritte sind ausführlich im Wiki dokumentiert. Diese beinhalten:
* Laden der .csv-Quelldaten in eine SQLite3 Quelldatenbank (siehe [Quelldatenmodell/Datenbank-Implementierung](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell#datenbank-implementierung)
* Extraktion der Forschungsdaten aus der Datenbank (siehe [ETL_Prozess/Forschungsdatenbasis](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenbereinigung-im-ETL-Prozess#2-identifikation-der-forschungsdatenbasis)), damit einhergehend:
* Anonymisierung der Daten (Details siehe [Datenschutzfolgeabschätzung/Personenbezogene Daten](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenschutz-Folgeabsch%C3%A4tzung#gibt-es-eine-anonymisierung-pseudonymisierung-verschl%C3%BCsselung-der-daten))
* Transformation der Forschungsdaten (Details siehe [ETL_Prozess/Durchgeführte Transformationsschritte](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenbereinigung-im-ETL-Prozess#4-durchgef%C3%BChrte-transformationsschritte)), damit einhergehend:
* Pseudonymisierung (Details zur Umsetzung siehe [Datenschutzfolgeabschätzung/Personenbezogene Daten](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenschutz-Folgeabsch%C3%A4tzung#gibt-es-eine-anonymisierung-pseudonymisierung-verschl%C3%BCsselung-der-daten))
* Laden der Forschungsdaten in ein SQLite3-basiertes Data Warehouse (Details zum Mapping siehe [ETL_Prozess/Mapping-Tabelle](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Mappingtabelle_Gesamt))
* Datenauswertung:
  * Deskriptive Analysen
  * Forschungsfragen:

    Die Beantwortung der Forschungsfragen folgt folgendem Schema:
    1. SQL-Abfrage des Data Warehouse und Speicherung der Rückgabe in einem DataFrame (Pandas, SQLite3)
    2. ggf. Preprocessing Schritte, Umwandeln von kategorialen Variablen in numerische Werte, Diskretisierung von kontinuierlichen Variablen (Sci-Kit Learn)
    3. ggf. Machine Learning Algorithmen, statistische Auswertungen (Sci-Kit Learn)
    4. Darstellung der Ergebnisse (Seaborn, Matplotlib)

  Für die Datenauswertung eigens entwickelte Code-Abschnitte sind im [Google-Colabbook Masterfile](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) hinterlegt. Für die Auswertung genutzte Pakete sind unter [System-Umgebung/Versionsinformation](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/System-Umgebung#versionsinformation-zum-zeitpunkt-der-projekterstellung) aufgeführt.


### 3.2. Datenspeicherung und Datenzugriff

Die Speicherung der Daten erfolgt zunächst als einzelne *.CSV Tabellen, die innerhalb des Google-Drive in einem geteilten Ordner abgelegt werden (Zugriff nur für Administratoren). Ein in [Google-Colab](https://colab.research.google.com/) erzeugter [SQL-Code](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/tools/create_statements_source_db.sql) generiert aus diesen *.CSV Dateien eine Datenbank mit einzelnen Dataframes/Tabellen, die per eingebetteten SQL-Operatoren manipuliert werden.  Zugriff auf die Shared-Drive Funktionen erhalten die o.g. Mitglieder dieser Arbeitsgruppe sowie der Dozent. Nach Durchführung der [ETL-Strecke](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenbereinigung-im-ETL-Prozess) über [Python](https://www.python.org/)-[Anweisungen](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/tools/ETL_process.py) erfolgt die Ablage der entstandenen Data-Warehouse (DWH) Datenbank in einem öffentlich zugänglichen [Google-Drive-Ordner](https://drive.google.com/file/d/1cnzmvXIE7CDIULh8hIHPCZJKEI4RKTiX/view?usp=sharing).<br>

Die Datenorganisation inklusive der Versionierung ist anhand des [Master-Codes](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) und der [System-Umgebung](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/System-Umgebung#f%C3%BCr-das-hier-vorgestellte-projekt-wird-ein-cloud-basiertes-multisystem-konzept-benutzt) dokumentiert. Die Ordnerstruktur ist hierarchisch klar organisiert.
Dateien sind eindeutig identifiziebar und versioniert. Die Daten werden aus dem Formaten '*.csv' über '*.ipynb', '*.py' und '*.sql' generiert und als '*.db' im [Öffentlichen Ordner](https://drive.google.com/file/d/1cnzmvXIE7CDIULh8hIHPCZJKEI4RKTiX/view?usp=sharing) aufbewahrt und verfügbar gemacht.

Datenerhaltung (inkl. Speicherung und Backup)
Speicherung und Backup werden während der Projektlaufzeit durch den Studienleiter/Projektleiter in Kooperation mit dem HLZ sichergestellt. Das Backup erfolgt täglich ab 21:00 Uhr (oder einmal wöchentlich).

Zugriffssicherheit
Die [Quelldaten](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell) sind nur für Teilnehmende des berufsbegleitenden Masterprogramms [_Biomedizinische Informatik und Data Science_](https://www.master-bids.hs-mannheim.de/) der [Hochschule Mannheim](https://www.hs-mannheim.de/) auf einem Google-Drive zugänglich. Weitere technische und organisatorische Schutzmaßnahmen der Daten erfolgen nicht. Die Verarbeitung der Daten erfolgt innerhalb der Systemlandschaft von Google ([Colab](https://colab.research.google.com/)) und werden nicht tansferriert. Eine Verschlüsselung erfolgt nicht.

### 3.3. Datendokumentation und Metadaten erstellen
Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die DWH-Datensätze, die Transformationen sowie der Ergebnisse wird angefertigt und in einem [GitHub Repository](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung) zur Verfügung gestellt. Alle Codes werden außerdem als Archiv in Google-Drive gespeichert. Die angefertigten Auswertungen und Berechnungen auf Grundlage der Daten bleiben als Ausgabe im Google [Colab-Book]([Google-Colab](https://colab.research.google.com/)) einsehbar.
Alle erzeugten Plots und Grafiken sind im Google-Drive des Projektes gespeichert.
Eine zusätzliche Dokumentation der Forschungsdaten erfolgt im Wiki des GitHub Repository unter Nutzung von Schlagwörtern nach fachspezifischen Thesauri.

Eine Übersicht über die Dokumentation bietet das [Inhaltsverzeichnis des Wiki](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Inhaltsverzeichnis)

Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:
* [`COV_EXP_distribution_by_disease.png`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/COV_EXP_distribution_by_disease.png)
* [`COV_EXP_distribution_stacked.png`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/COV_EXP_distribution_stacked.png)
* [`COV_EXP_outlier.png`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/COV_EXP_outlier.png)
* [`ENCOUNTERCLASS_by_disease.png`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/ENCOUNTERCLASS_by_disease.png)
* [`immunizations_x_COV_EXP_RATIO_binned.png`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/immunizations_x_COV_EXP_RATIO_binned.png)

#### Auflistung aller generierten relevanten DWH-Datensätze
- [patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Mappingtabelle_patients)
- [encounters](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Mappingtabelle_encounters)
- [payers](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Mappingtabelle_payers)
- [code_master](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Mappingtabelle_code_master)
 
#### Auflistung aller relevanten Programme
- [Colaboratory](https://colab.research.google.com/drive/1IDVyVTazrVZkc43le15Df46h3f5zV-_V)
- [GitHub](https://github.com/)

#### Auflistung aller relevanten Methoden
- [Übersicht GitHub-Repository](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/%C3%9Cbersicht-GitHub-Repository)

#### Auflistung aller relevanten log-files
- GitHub Metadaten (Issues, Versionsverlauf)
- Ausgaben von ausgeführten Zellen im Google Colabbook

#### Synopsis über den [Datenfluss](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/visual_project_abstract.svg):
![](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/visual_project_abstract.svg)

### 3.4. Data Sharing

#### Publikation, Verfügbarmachung der Daten
Alle Daten, die in diesem Projekt verarbeitet werden, werden verfügbar gemacht. Die Daten lassen sich in Quelldaten, die noch patientenspezifische Merkmale enthalten und damit als sensitiv einzustufen sind, sowie in Öffentliche Daten, die pseudonymisiert wurden, einteilen. Die Öffentlichen Daten sind als Datenbankdatei ([imecos_public.db](https://drive.google.com/file/d/1cnzmvXIE7CDIULh8hIHPCZJKEI4RKTiX/view?usp=sharing)) in einem öffentlichen Google Drive Ordner abgelegt. Die Quelldaten sind ausschließlich für die Projektbeteiligten zugänglich. Zugang kann beantragt werden beim Projektteam.

Die Verfügbarmachung und Bereitstellung der Daten erfolgt über das öffentliche GitHub-Repositorium [Fuenfgeld/ATeamDatenmanagementUndArchivierung](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung).

Lizenztyp: MIT License.

Die Daten sind im GitHub-Repositorium gemäß den FAIR-Kriterien organisiert und somit:
* **Findable:** Durch die GitHub immanente Versionverwaltung ist eine eindeutige Zuordnung der Datensätze möglich. Durch die Dokumentation im Wiki werden umfassende Metadaten und Erläuterungen zu den Daten verfügbar gemacht. In der Dokumentation selbst findet eine umfassende Verlinkung des Dokumentationstextes zu Code-Abschnitten statt, sowie eine Verlinkung auf die Dokumentation im Code, damit eine eindeutige Zuordnung der Metadaten zu entsprechenden Datensätzen gewährleistet ist.
Zusätzlich wurde bei der Erstellung von erläuternden Texten im Wiki darauf geachtet, spezifische Schlagworte wie beispielsweise `SNOMED CT`, `Machine Learning`, `Data Warehouse` zu verwenden, die nicht nur der präzisen Dokumentation von Datenfluss und -manipulation genügen, sondern auch den Anspruch einer Suchmaschinenoptimierung (SEO) erfüllen, sodass eine gute Indizierung durch Suchmaschinen die Auffindbarkeit der Daten für die Öffentlichkeit zusätzlich steigert.
* **Accessible:** Das GitHub-Repositorium nutzt https als Kommunikationsprotokoll und bietet eine umfangreiche grafische Benutzeroberfläche, sodass einfach und sicher auf die Datendokumentation und Datenauswertung zugegriffen werden kann. Die Schritte der Datenverarbeitung im einzelnen können hier auch ohne Konto bei GitHub und/oder Google nachvollzogen werden. Lediglich für eine eigene Ausführung der durchgeführten Analysen oder weitergehende Analysen durch die Öffentlichkeit ist ein Google-Konto Voraussetzung (siehe [System-Umgebung](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/System-Umgebung)).
* **Interoperable:** Die Architektur des Repositoriums ist so gewählt, dass das [Google Colabbook Masterfile](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) lediglich als Umgebung für die Ausführung einzelner Code-Bausteine dient, die in Python und oder SQL abgefasst sind. Somit sind entsprechende Abschnitte auch in anderen Umgebungen ausführbar. Eine Übersicht über die interoperablen Code-Bausteine findet sich in der Übersicht des [GitHub-Repository](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/%C3%9Cbersicht-GitHub-Repository). Für das Data Warehouse wurden Codes verwendet, die durch den SNOMED CT Standard ihrerseits den FAIR Kriterien entsprechen. Auf eine weitere Kodierung von kategorialen Variablen im Data Warehouse selbst wurde verzichtet, um die Interoperabilität zu gewährleisten und nicht eine eigens gewählte standardlose Kodierung von Variablen zu nutzen.  
* **Reusable:** Durch die eingerichtete Datenbankinitialisierung für die Öffentlichkeit wurde die Möglichkeit geschaffen in derselben System-Umgebung wie die Projektbeteiligten eigene Datenanalysen durchführen zu können. Der Aufbau des Data Warehouse, also der enthaltenen Tabellen und Attribute, wird in der Dokumentation ausführlich für die Öffentlichkeit erklärt, sodass die Dokumentation die Nutzung der Möglichkeiten für die Öffentlichkeit unterstützt.
Langzeitarchivierung:
Die Dokumentation der Versionen genutzter Pakete sowie von Hash-Summen in der genannten System-Umgebung ermöglicht es, die Daten auf diese Weise für einen Zeitraum von mindestens zehn Jahren zu nutzen, da die genaue Konfiguration der Pakete wiederhergestellt werden kann, falls die Hash-Summen beim Zugang für die Öffentlichkeit in der Zukunft nicht mehr übereinstimmen sollten. 
Zusätzlich werden alle Quelldaten sowie die erstellten Plots intern abgelegt in [Google Drive](https://drive.google.com/drive/u/1/shared-drives/IMECOS).