# Architecture of synthea .csv files
The basis of this data science project are the synthia .csv files.
Each of the eight diseases described in the [introduction](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Modell-der-Quelldaten) has a dataset with the following .csv files (modified from the [sythea wiki](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary)):
| File | Description |
|------|-------------|
| [`careplans.csv`](#careplans) | Patient care plan data, including goals. |
| [`conditions.csv`](#conditions) | Patient conditions or diagnoses. |
| [`devices.csv`](#devices) | Patient-affixed permanent and semi-permanent devices. |
| [`encounters.csv`](#encounters) | Patient encounter data. |
| [`imaging_studies.csv`](#imaging-studies) | Patient imaging metadata. |
| [`immunizations.csv`](#immunizations) | Patient immunization data. |
| [`medications.csv`](#medications) | Patient medication data. |
| [`observations.csv`](#observations) | Patient observations including vital signs and lab reports including clinical and wellbeing scores. |
| [`organizations.csv`](#organizations) | Provider organizations including hospitals and outpatient clinics. |
| [`patients.csv`](#patients) | Patient master and demographic data. |
| [`payer_transitions.csv`](#payer-transitions) | Payer Transition data (i.e. changes in health insurance). |
| [`payers.csv`](#payers) | Payer organization data. |
| [`procedures.csv`](#procedures) | Patient procedure data including surgeries. |
| [`providers.csv`](#providers) | Clinicians that provide patient care (either in hospital or e.g. general practitioners). |
| [`supplies.csv`](#supplies) | Supplies used in the provision of care. |

 