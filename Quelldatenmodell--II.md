# Architekture der synthetischen Patientendaten in den 'Synthea' *.csv files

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
| `organizations.csv` | Provider organizations including hospitals and outpatient clinics. |
| `patients.csv` | Patient master and demographic data. |
| `payer_transitions.csv` | Payer Transition data (i.e. changes in health insurance). |
| `payers.csv` | Payer organization data. |
| `procedures.csv` | Patient procedure data including surgeries. |
| `providers.csv` | Clinicians that provide patient care (either in hospital or e.g. general practitioners). |
| `supplies.csv` | Supplies used in the provision of care. |

All files exist in every disease dataset but for some datasets specific files do not contain any data. Files containing data in every disease dataset are the following:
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

The file careplans.csv contains data in the following disease datasets:
- Allergy
- Asthma
- Colorectal Cancer
- COVID-19
- Dermatitis

The file disease.csv contains data in the following disease dataset:
- Allergy

The file imaging_studies.csv contains data in the following disease dataset:
- Allergy

The file supplies.csv contains data in the following disease datasets:
- Allergy
- COVID-19


To work with the source data provided as .csv files, these are loaded into a SQLite database using Python.
### [Learn about the background of the database implementation, chosen datatypes and constraints.](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---III)