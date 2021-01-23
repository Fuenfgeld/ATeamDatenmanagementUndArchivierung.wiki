# Architektur der 'Synthea' *.csv files

Grundlage von des IMECOS Prjektes sind die synthetischen Patientendaten ,die in den [Quell-CSV Dateien](https://drive.google.com/drive/folders/18ORGCmcBb2KDfpRzGVuBupcFR3Sm6LWw?usp=sharing) vorliegen. Zu jedem der [hier](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell-I) beschreibenen Erkrankungscluster liegende folgende *.csv- Dateien vor (modifiziert nach [sythea wiki](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary)):
| Datei | Beschreibung |
|------|-------------|
| `careplans.csv` | Patientenbezogene Pflegeplanung und - Ziele 
| `conditions.csv` | Patientenbezogener Erkrankungszustand und Diagnosen
| `devices.csv` | Patientenbezogene Medizinprodukte
| `disease.csv` | Erkrankungsspezifikationen
| `encounters.csv` | Fallbezogene Daten
| `imaging_studies.csv` | Metadaten zu bildgebender Diagnostik
| `immunizations.csv` | Patientenbezogene Impfdaten
| `medications.csv` | Patientenbezogene Medikamentendaten
| `observations.csv` | Patientenbezogene Messwerte wie Laborparameter und Vitalzeichen
| `organizations.csv` | Organisationsbezogene Daten zu Kliniken und Ambulanzen
| `patients.csv` | Patientendaten Masterdatei
| `payer_transitions.csv` | Versicherungsbezogene Patientendaten
| `payers.csv` | Zahlungsbezogene Daten.
| `procedures.csv` | Patientenbezogene Daten zu Operationen und Prozeduren
| `providers.csv` | Arzt- und Krankenhaubezogene Registerdaten
| `supplies.csv` | Verbrauchsmaterialen

Alle diese Datentabellen existieren für alle aufgeführten Krankheiten genau je einmal, sind jedoch für einzelne Krankheiten leer. Für sämtliche Erkrankung existieren die folgenden *.csv Dateien: 
- conditions.csv
- devices.csv
- encouters.csv
- immunizations.csv
- medications.csv
- observations.csv
- organizations.csv
- patients.csv
- payer_transitions.csv
- payers.csv
- procedures.csv
- providers.csv

***

Die Datein 'careplans.csv' enthält nur für die folgenden Erkrankungen tatsächlich Daten:
- [Allergie](https://drive.google.com/file/d/1xi-NAEPK_77Kkk21yXNUfPQOKxJld7cQ/view?usp=sharing)
- [Asthma](https://drive.google.com/file/d/1-ahdWYTeWvtdZVD701dOyCfx4raP1rdW/view?usp=sharing)
- [Kolonkarzinom](https://drive.google.com/file/d/1M9Gu-YKb2qDgHmA9JU1kWRQzfsGMJNll/view?usp=sharing)
- [COVID-19](https://drive.google.com/file/d/1zPhZPIz5nZJgOr8RqkGFizg4MP0lZCdj/view?usp=sharing)
- [Dermatitis](https://drive.google.com/file/d/1Fi5RO-KVEVmkhjMHETYNl78Soa53YxAt/view?usp=sharing)

Die Datei 'disease.csv' enthält nur im Kontext der folgenden Erkrankung Daten:
- [Allergie](https://drive.google.com/file/d/1KBBr3G6olOc9g5E0g07aMXmTcyB627NQ/view?usp=sharing){:target="_blank"}

Die Datei 'imaging_studies.csv' enthält nur im Kontext der folgenden Erkrankung Daten:
- [Allergie](https://drive.google.com/file/d/1v0qYrC7bgZr34FmIBuETPnF5lM_RCSBX/view?usp=sharing)

Die Datei 'supplies.csv' enthält nur im Kontext der folgenden Erkrankung Daten:
- [Allergie](https://drive.google.com/file/d/1I1WGqSr-1_bLN8Mh4dW1sZx64Pw76Ziu/view?usp=sharing)
- [COVID-19](https://drive.google.com/file/d/1MAU6b9HZAfIjU6mSWN0Md6rW905iV2t8/view?usp=sharing)

Zur Analyse und Matipulation der Daten erfolgte der Import der CSV-Dateien in eine SQLite-Datenbank über ein [Python Script](source_database_implementation.py)

***

Weitere Details unter [Quelldatenmodell I](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell--I) und [Quelldatenmodell III](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell---III)