# Datenbank Implementierung

Die Entwicklung des SQL-Codes zur Implementierung der Datenbank (DB) erfolgte Plattform-unabhängig soweit möglich. Hierzu erfolgte die Auswahl nach dem   ISO/IEC 9075:2016 SQL-Standard und die Nutzung vereinfachter Datentypen, die SQLite-konform sind.
Auf eine händische Generierung von Indizierungskommandos wurde verzichtet, da in den aktuellen SQL-Standards eine automatische Indizierung innerhalb des Datenbankmanagementsystems (DMS) vorgesehen ist. Zur Projekt-internen Dokumentation und Nachvollziehbarkeit wurden die Tablenn mit dem Präfix *tb_* versehen, als Abkürzung für "Tabelle". So können während der Datenanalyse die Originalnamen der ursprünglichen Tabellen in einer weiteren DB benutzt werden, ohne widersprüchliche Bezeichnungen nutzen zu müssen.

## SQL-Code
Die SQL-Statements zur Erstellung der Tabellen und Schlüsselbeziehungen finden sind in folgender Datei: [`create_statements_source_db.sql`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/create_statements_source_db.sql)

## Overview on datatypes and constraints
To ensure that all data from the .csv files of the different disease datasets can be inserted into the database, we take several measures:
1. Introduction of the attribute DATASET_ORIGIN to ensure that data can be traced back to the originating disease dataset.
2. Non-conservative primary keys including various attributes where no 'Id' attribute is specified.
3. Introduction of an Id column for the observations and supplies data using an AUTO_INCREMENT function while inserting the data. This measure is needed, because the tables contain duplicate rows over all attributes in the allergy and the COVID-19 datasets and therefore interfere with the PRIMARY KEY constraint.

### **Entity-relationship model in an UML-like notation** 
Primary keys are printed **bold**, foreign keys are printed _italic_

![](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/ER_model_of_source_data.svg)

## Detailed information on the database tables
Learn more about the database tables by clicking the respective link:
- [tb_careplans](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_careplans)
- [tb_conditions](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_conditions)
- [tb_devices](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_devices)
- [tb_disease](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_disease)
- [tb_encounters](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_encounters)
- [tb_imaging_studies](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_imaging_studies)
- [tb_immunizations](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_immunizations)
- [tb_medications](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_medications)
- [tb_organizations](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_organizations)
- [tb_patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_patients)
- [tb_payer_transitions](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_payer_transitions)
- [tb_payers](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_payers)
- [tb_procedures](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_procedures)
- [tb_providers](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_providers)
- [tb_supplies](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_careplans)


***

Weitere Details unter [Quelldatenmodell I](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell--I) und [Quelldatenmodell III](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell---II)