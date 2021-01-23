# Architecture of synthea .csv files
The basis of this data science project are the synthia .csv files.
Each of the eight diseases described in the [introduction](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Modell-der-Quelldaten) has a dataset with the following .csv files (modified from the [sythea wiki](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary)):
| File | Description |
|------|-------------|
| `careplans.csv` | Patient care plan data, including goals. |
| `conditions.csv` | Patient conditions or diagnoses. |
| `devices.csv` | Patient-affixed permanent and semi-permanent devices. |
| `disease.csv` | Spezifying data about the disease. |
| `encounters.csv` | Patient encounter data. |
| `imaging_studies.csv` | Patient imaging metadata. |
| `immunizations.csv` | Patient immunization data. |
| `medications.csv` | Patient medication data. |
| `observations.csv` | Patient observations including vital signs and lab reports including clinical and wellbeing scores. |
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