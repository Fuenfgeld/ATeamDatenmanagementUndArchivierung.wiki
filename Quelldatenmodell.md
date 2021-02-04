# Einleitung

Die Datenquelle des IMECOS Projektes besteht aus mehreren Datenätzen synthetischer Patientendaten mit folgenden Erkrankungen (hinterlegte Links zur Quell-CSV):

- [Allergie](https://drive.google.com/drive/folders/1pLTU0Hz1CEvwfMKW1xFXCtbcSEPsKguc?usp=sharing)
- [Asthma](https://drive.google.com/drive/folders/1eaym_gYOWVY5zs7k3DVT7YQ8HXpxLfsG?usp=sharing)
- [Mammakarzinom](https://drive.google.com/drive/folders/1RPACmsnQY_axEGPijp6Djktlm6xzkhQM?usp=sharing)
- [Kolonkarzinom](https://drive.google.com/drive/folders/1Y-M_tr6HLq0Pf0df5mSdWtrI12EQA7ag?usp=sharing)
- [COVID-19](https://drive.google.com/drive/folders/1TmDv5-4Ya_bf3rK35C9Ck5ZBtlFl7Wxl?usp=sharing)
- [Dermatitis](https://drive.google.com/drive/folders/1td_65N2w9G-oj_WVuAMp4EzF8qEL65Ie?usp=sharing)
- [Lunkenkarzinom](https://drive.google.com/drive/folders/12dMLKp3jttG1A2QXBIhi-J2Yj1_FAHF-?usp=sharing)
- [Metabolisches Syndrom](https://drive.google.com/drive/folders/1D3_wL7hXpysDL043-uBnT7Yvx4eLR-Lx?usp=sharing)

Die Datenquelle wurde durch "[Synthea Patient Generator](https://github.com/synthetichealth/synthea)" erstellt.

***

# Architektur der 'Synthea' *.csv files

Grundlage des IMECOS Prjektes sind die synthetischen Patientendaten, die in den [Quell-CSV Dateien](https://drive.google.com/drive/folders/18ORGCmcBb2KDfpRzGVuBupcFR3Sm6LWw?usp=sharing) vorliegen. Zu jedem der [hier](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell-I) beschriebenen Erkrankungscluster liegende folgende *.csv- Dateien vor (modifiziert nach [Synthea Wiki](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary)):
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

***

Alle diese Datentabellen existieren für alle aufgeführten Krankheiten genau je einmal, sind jedoch für einzelne Krankheiten leer. Für **sämtliche** Erkrankung existieren die folgenden *.csv Dateien: 
- `conditions.csv`
- `devices.csv`
- `encouters.csv`
- `immunizations.csv`
- `medications.csv`
- `observations.csv`
- `organizations.csv`
- `patients.csv`
- `payer_transitions.csv`
- `payers.csv`
- `procedures.csv`
- `providers.csv`

***

Die Datei `careplans.csv` enthält nur für die folgenden Erkrankungen tatsächlich Daten:
- [Allergie](https://drive.google.com/file/d/1xi-NAEPK_77Kkk21yXNUfPQOKxJld7cQ/view?usp=sharing)
- [Asthma](https://drive.google.com/file/d/1-ahdWYTeWvtdZVD701dOyCfx4raP1rdW/view?usp=sharing)
- [Kolonkarzinom](https://drive.google.com/file/d/1M9Gu-YKb2qDgHmA9JU1kWRQzfsGMJNll/view?usp=sharing)
- [COVID-19](https://drive.google.com/file/d/1zPhZPIz5nZJgOr8RqkGFizg4MP0lZCdj/view?usp=sharing)
- [Dermatitis](https://drive.google.com/file/d/1Fi5RO-KVEVmkhjMHETYNl78Soa53YxAt/view?usp=sharing)

Die Datei `disease.csv` enthält nur im Kontext der folgenden Erkrankung Daten:
- [Allergie](https://drive.google.com/file/d/1KBBr3G6olOc9g5E0g07aMXmTcyB627NQ/view?usp=sharing)

Die Datei `imaging_studies.csv` enthält nur im Kontext der folgenden Erkrankung Daten:
- [Allergie](https://drive.google.com/file/d/1v0qYrC7bgZr34FmIBuETPnF5lM_RCSBX/view?usp=sharing)

Die Datei `supplies.csv` enthält nur im Kontext der folgenden Erkrankung Daten:
- [Allergie](https://drive.google.com/file/d/1I1WGqSr-1_bLN8Mh4dW1sZx64Pw76Ziu/view?usp=sharing)
- [COVID-19](https://drive.google.com/file/d/1MAU6b9HZAfIjU6mSWN0Md6rW905iV2t8/view?usp=sharing)

Zur Analyse und Manipulation der Daten erfolgte der Import der CSV-Dateien in eine [SQLite-Datenbank](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/tools/create_statements_source_db.sql) über ein [Python Script](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/commit/4f592fab5a5063774586af92154db53d11a24bcb).

***

# Datenbank Implementierung

Die Entwicklung des SQL-Codes zur Implementierung der Datenbank (DB) erfolgte Plattform-unabhängig soweit möglich. Hierzu erfolgte die Auswahl nach dem   ISO/IEC 9075:2016 SQL-Standard und die Nutzung vereinfachter Datentypen, die SQLite-konform sind.
Auf eine händische Generierung von Indizierungskommandos wurde verzichtet, da in den aktuellen SQL-Standards eine automatische Indizierung innerhalb des Datenbankmanagementsystems (DMS) vorgesehen ist. Zur Projekt-internen Dokumentation und Nachvollziehbarkeit wurden die Tablenn mit dem Präfix 'tb_' versehen, als Abkürzung für "Tabelle". So können während der Datenanalyse die Originalnamen der ursprünglichen Tabellen in einer weiteren DB benutzt werden, ohne widersprüchliche Bezeichnungen nutzen zu müssen.

## SQL-Code
Die SQL-Statements zur Erstellung der Tabellen und Schlüsselbeziehungen finden sind in folgender Datei: [`create_statements_source_db.sql`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/create_statements_source_db.sql)

## Überblick Datentypen und Schlüsselbeziehungen
Verschiedene Maßnahmen sollen sicherstellen, dass alle Daten der *.csv Dateien innerhalb der einzelnen Erkrankungs-Datencluster in die Datenbank eingetragen werden können: 
1. In jede Tabelle wurde das Attribut 'DATASET_ORIGIN' eingefügt, um die Nachvollziehbarkeit und Zuordnung zur Quell-Semantik zu ermöglichen.
2. Die Primärschlüssel wurden nicht-konservativ gewählt und enthalten viele Attribute, wenn kein 'Id'-Attribut existiert.
3. Beim Import der Daten in die 'Id'-Spalte der Tabellen 'observations' und 'supplies' wurde eine AUTOINCREMENT-Funktion benutzt. Dies war notwendig, da in den Datensets 'allergy' und 'COVID-19' bei diesen Tabellen Zeilen als Duplikate vorlagen, die entsprechend gegen 'UNIQUE/PRIMARY KEY constraints' verstoßen hätten.

### **Entity-relationship Modell angelehnt an die UML-Notation** 
Die Primärschlüssel sind in **Fettschrift**, die Fremdschlüssel in _kursiv_ dargestellt.

![](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/docs/ER_model_of_source_data.svg)

## Detaillierte Information über die einzelnen Tabellen
Weitere Informationen über die einzelnen Tabellen der Datenbank insbesondere die Umsetzung der Datentypen, sowie Primär- und Fremdschlüsselbeziehungen finden sich unter den jeweiligen Links weiter unten. Da wir für das betrachtete Forschungsthema eine große Anzahl von Attributen nicht beachten, wird an dieser Stelle auf eine Beschreibung der einzelnen Spalten verzichtet, hierzu sei auf das [Synthea Wiki](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary) verwiesen. Eine Beschreibung der einzelnen Spalten, die für unser Projekt als relevant erachtet werden können, findet sich in der [Mapping Tabelle](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Mapping-Tabelle) des Data Warehouse.
- [tb_careplans](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_careplans%60)
- [tb_conditions](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_conditions`)
- [tb_devices](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_devices`)
- [tb_disease](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_disease`)
- [tb_encounters](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_encounters`)
- [tb_imaging_studies](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_imaging_studies`)
- [tb_immunizations](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_immunizations`)
- [tb_medications](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_medications`)
- [tb_observations](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_observations`)
- [tb_organizations](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_organizations`)
- [tb_patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_patients`)
- [tb_payer_transitions](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_payer_transitions`)
- [tb_payers](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_payers`)
- [tb_procedures](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_procedures`)
- [tb_providers](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_providers`)
- [tb_supplies](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-`tb_supplies`)
