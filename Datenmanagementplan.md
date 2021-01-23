### Inhaltsverzeichnis
1.    Administrative Daten :keine
2.    Verantwortlichkeiten (Kontaktdaten):

Name | Kontaktdaten
------ | ------
Leonard Knegendorf   | [leonarad.knegendorf@master-bids.de](leonarad.knegendorf@master-bids.de)
Carmen Haubold | [carmen.haubold@master-bids.de](carmen.haubold@master-bids.de)
Felix Hans | Universitäts-Notfallzentrum <br> Sir-Hans-A-Krebs-Strasse <br> 79111 Freiburg<br> [felix.hans@master-bids.de](felix.hans@master-bids.de)

3.    Datenmanagement    
3.1    Datenerhebung (Daten generieren und bearbeiten)<br>
3.1.1.  Die Datengrundlage dieses Projektes wird durch synthetische Patientendaten gestellt.    
3.2    Datenspeicherung und Datenzugriff   
3.2.1  Die Speicherung der Daten erfolgt zunächst als einzelne *.CSV Tabellen, die innerhalb des Google-Drive-Systems in einem geteilten Ordner abgelegt werden. Ein in Google-Colab erzeugter Code generiert aus diesen *.CSV Dateien eine Datenbank mit einzelnen Dataframes/Tabellen, die per eingebetteten SQL-Operatoren manipuliert werden.  Zugriff auf die Shared-Drive Funktionen erhalten die o.g. Mitglieder dieser Arbeitsgruppe sowie der Dozent.
3.3    Datendokumentation und Metadaten erstellen
3.4    Data Sharing

***

### 1.Administrative Daten
* Projekt ID: WS20-21-Ateam
* Projektname:IMECOS
* Projekttitel:


****Projektbeschreibung mit Datensatzbeschreibung

Warum werden Daten erhoben ?: Die Daten wurden erhoben, um Behandlungen zu optimieren.
Für wen nützlich ?
Projektlaufzeit (Beginn/Ende)


Forschungsförderer und –programm bzw. Eigenfinanzierung
Die Forschung erfolgt in Eigenfinanzierung.



Projektleiter ICON


Studienleiter (Principal Investigator), falls bekannt ORCID


Zuständige Ethikkommission,
Votum


Relevante Policies (falls vorhanden)
Research Data Policy:
Richtlinien für das Management von Forschungsdaten
Z.B. DIZ Geschäftsordnung/Nutzungsordnung
Zu beachtende Vorgaben von Dritten, optional
Geplantes Publikationsdatum / Zeitraum der Datenpublikation
Geplante Kosten (falls Kosten nicht durch Dritte getragen werden, z.B. für Datenmanagement (FAIRe Daten), Archivierung)
Datum der Erstellung/Änderung DMP, Version
<dd-mmm-yyyy, Version 1.0>
### 2. Verantwortlichkeiten (Kontaktdaten)

Rolle
Name / Kontaktdaten
Kommentar
Forscher,
DIZ, optional
Datenmanager
Organisation des Datenmanagements und der sicheren Speicherung und Langzeitarchivierung der generierten digitalen Forschungsdaten
Externe Partner


### 3.Datenmanagement

### 3.1. Datenerhebung (Daten generieren und bearbeiten)
Beschreibung der zu erhebenden Forschungsdaten
Voraussetzung: Einverständniserklärungen…
Folgende Variablen werden erhoben:
Die Forschungsdaten werden erfasst über …
Oder: Eine Sekundäranalyse erfolgt auf existierenden Datenbeständen …

Verarbeitungsschritte der Rohdaten und Datenanalyse
Transkription, Bereinigung, Anonymisierung
Die statistische Analyse erfolgt mit …


Maßnahmen zur Qualitätssicherung
Die Qualität der Daten wird überprüft auf … mittels …

### 3.2. Datenspeicherung und Datenzugriff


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
Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die (Roh-) Datensätze, die Transformationen sowie der Ergebnisse wird angefertigt und gespeichert in… in Zusammenarbeit mit …
Eine zusätzliche Dokumentation der Forschungsdaten erfolgt über Schlagwörter nach fachspezifischen Thesauri xy
Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:
Auflistung aller generierten relevanten (Roh-) Datensätze 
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