## Inhaltsverzeichnis
1.    Administrative Daten
2.    Verantwortlichkeiten (Kontaktdaten)
3.    Datenmanagement    
3.1    Datenerhebung (Daten generieren und bearbeiten)    
3.2    Datenspeicherung und Datenzugriff <br>
3.3    Datendokumentation und Metadaten erstellen<br>
3.4    Data Sharing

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
 Die Datengrundlage dieses Projektes wird durch synthetische Patientendaten gestellt.
Beschreibung der zu erhebenden Forschungsdaten
Voraussetzung: Einverständniserklärungen…
Folgende Variablen werden erhoben:
Die Forschungsdaten werden erfasst über …
Oder: Eine Sekundäranalyse erfolgt auf existierenden Datenbeständen …

Die Rohdaten wurden untersucht auf doppelt vorkommende Patienten.
Nachdem die drei Hypothesen gestellt werden, wurde der Teil der Daten zur Datenanalyse verwendet,<br>
der für die Hypothesen benötigt wird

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
Einem Benutzer wird einer Benutzergruppen zugeordnet. Der Benutzergruppe werden Rollen zugewiesen. Und in den Rollen werden die Rechte der jeweiligen Benutzergruppe vergeben.
Es gibt die Benutzergruppen "Administrator", "Forschungsteilnehmer", "Arzt", "Study_Nurse" und "lesend".
Den Administratoren werden alle Rollen zugeteilt. Sie können Rechte vergeben, Daten wieder herstellen, Daten anlegen, bearbeiten und löschen und Auswertungen auf der Datenbank durchführen.
Die Benutzergruppe Forschungsteilnehmer darf alle Formulare anlegen, bearbeiten und löschen und programmierte Auswertungen durchführen.
Die Benutzergruppe Arzt darf auf alle Formulare lesen.
Die Benutzergruppe Study_Nurse darf nur die Formulare ... anlegen, bearbeiten, löschen und lesen.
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
Auflistung der Ergebnisdateien
Metadaten werden in einem XML Schema zur Verfügung gestellt.

### 3.4. Data Sharing

Publikation, Verfügbarmachung der Daten
Alle Daten werden verfügbar gemacht. Aber es wird verschiedene Zugriffslevel geben. Anonymisierte Daten sind offen verfügbar. Sensitive Daten sind nicht öffentlich zugänglich aufgrund des Datenschutzgesetzes. Zugang kann beantragt werden über den Projektleiter Herrn A-Team.

Die Verfügbarmachung und Bereitstellung der Daten erfolgt über das Repositorium xx.
Lizenztyp: Creative Commons CC BY Lizenz.
Urheberrechte: ?


Langzeitarchivierung
Wie in den Regeln zur guten wissenschaftlichen Praxis der DFG vorgesehen, werden die Forschungsdaten für mind. 10 Jahre archiviert. Die Langzeitarchivierung erfolgt über das HLU in der heiCloud der Universität Heidelberg. Zusätzlich werden die Projektergebnisse und alle relevanten Forschungsdaten für 10 Jahre auf einem externen Server abgelegt.
Die zu erwartende Gesamtgröße beträgt maximal xx GB.
Zusätzlich werden alle Daten intern abgelegt unter ….