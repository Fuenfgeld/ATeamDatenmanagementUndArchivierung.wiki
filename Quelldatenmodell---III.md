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
Weitere Informationen über die einzelnen Tabellen der Datenbank:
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

Weitere Details unter [Quelldatenmodell I](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell-I) und [Quelldatenmodell II](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Quelldatenmodell--II)