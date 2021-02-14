## Für das hier vorgestellte Projekt wird ein Cloud-basiertes Multisystem-Konzept benutzt
### Aufbewahrungsort der Daten
1. Die Aufbewahrung der Quelldaten erfolgt in [Google Drive](https://drive.google.com/drive/). Der Zugriff auf die Quelldaten ist auf die unmittelbaren Projektverantwortlichen beschränkt. 
2. Das Backup und die Sicherheit wird durch das Google-System selbst gewährleistet

### Entwicklung des Codes und Projektsteuerung
1. Die gemeinsame Entwicklung der Codes erfolgte über das [GitHub](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung)-System
    
### Ausführungsort der Codes
1. Ausführungsort des Codes bzw. der Docker Container erfolgt über Google Colab auf Google Servern. Alle Projektschritte und alle im Git Repository enthaltenen Code-Teile sind über Verlinkungen im Google Colab Masterfile [`IMECOS_master.ipynb`](https://colab.research.google.com/github/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) durchführbar.
Hierbei gibt es Code Teile, die nur durch die unmittelbar Projektverantwortlichen (mit Zugriff auf die entsprechenden Quelldaten) ausführbar sind.

2. Um dem Open Access Ansatz des Projektes gerecht zu werden, ist es für die Öffentlichkeit möglich, die Forschungsdatenbank (die keine personenbezogenen Patientendaten enthält), im Colabbook zu laden und die durchgeführten Auswertungen nachzuvollziehen, sowie eigene Auswertungen der pseudonymisierten, vorstrukturierten Daten durchzuführen.

Hierfür ist ein Zugriff auf einen Google-Account mit Google Drive notwendige Vorraussetzung.

### Versionsinformation zum Zeitpunkt der Projekterstellung
* Python 3.6.9

Folgende Pakete werden innerhalb des Codes genutzt:
Paket | Version | Zusätzliche Angaben | Zweck
----- | ----- | ----- | -----
Requests | 2.23.0 | | Importieren von Code außerhalb des Colabbook
SQLite3 | 2.6.0 | SQLite-Version: 3.22.0 | Datenbank-Verbindung
Pandas | 1.1.5 | | Datenverarbeitung außerhalb SQLite
Numpy | 1.19.5 | | Datenverarbeitung außerhalb SQLite
Google.Colab | 0.0.1a2 || Google Drive-Verbindung
Seaborn | 0.11.1 | | Graphische Darstellung von Ergebnissen
Matplotlib | 3.2.2 | | Graphische Darstellung von Ergebnissen
Sklearn | 0.22.2.post1 | | Datenanalyse, Preprocessing, Machine Learning
Cape_Privacy | 0.3.0 | | Pseudonymisierung von Daten
Graphviz | 0.10.1 | | Darstellung von Decision Tree Learning Modellen


## Anleitung zum Laden des Data Warehouse in das Google Colabbook für die Öffentlichkeit
### Öffentlicher Link zur Datenbank: ![]()https://drive.google.com/file/d/1cnzmvXIE7CDIULh8hIHPCZJKEI4RKTiX/view?usp=sharing
1. Öffnen des [Öffentlichen Link zur Datenbank](https://drive.google.com/file/d/1cnzmvXIE7CDIULh8hIHPCZJKEI4RKTiX/view?usp=sharing).
2. In der oberen rechten Ecke "Verlinkung zum Drive hinzufügen" klicken (Google Drive Symbol).
3. "Meine Ablage" auswählen.

Hinweis: Bezeichnungen können je nach eingestellter Sprache des Google Accounts variieren. Wichtig ist, das Root-Verzeichnis des persönlichen Drives auszuwählen.

4. Auswahl durch klicken des Buttons "Verknüpfung hinzufügen" bestätigen.
5. Es erscheint eine Meldung zur Bestätigung

Nun ist das Colabbbook Masterfile ausführbar.

6. Öffnen des [`IMECOS_master.ipynb`](https://colab.research.google.com/github/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb#scrollTo=kGEjdlPnxM11)
7. Bitte zuerst die Zelle unterhalb des Textes "Initialisierung für die Öffentlichkeit" ausführen, um die Datenbank aus dem Google Drive in das Colabbook zu laden. Während dieses Prozesses muss eine Anmeldung im Google Konto, was für die Speicherung der Datenbank unter Punkten 1-5 genutzt wurde, erfolgen. Außerdem müssen Google Drive Berechtigungen zum Zugriff auf das Google Konto gewährt werden.
8. Zum Ende des Initialisierungsprozess wird für jeden Tabelle der Datenbank eine Hash-Summe ausgegeben. Folgende Hash-Summen zeigen eine korrekte Datenbank an:

Tabelle | Hash-Summe
----- | -----
encounters | 2156497301953685746
patients | -7379940451828567556
payers | 7404035236410964453
code_master | -6726061372865899500

Damit ist die Initialisierung der Forschungsdatenbank erfolgreich abgeschlossen. Alle nachfolgenden Zellen im Google Colabbook Masterfile sind ausführbar.