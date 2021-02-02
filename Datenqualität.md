## Identifikation von Redundanzen und Unstimmigkeiten - Data Clearing
Unter dem Label "Data Clearing" wurden mittels SQL-Abfragen der Quelldatenbank verschiedene Fragestellungen geklärt. Die bearbeiteten Issues sind [hier](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues?q=label%3A%22Data+clearing) abrufbar.
Im einzelnen wurden folgende Fragestellungen bearbeitet:
- Is PATIENT_ID unique in tb_patients? (Issue [#12](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/12))
- Is sum of tb_encounters.TOTAL_CLAIM grouped by patient equal to tb_patients.HEALTHCARE_EXPENSES? (Issue [#13](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/13))
- Is sum of tb_encounters.PAYER_COVERAGE grouped by patient equal to tb_patients.HEALTHCARE_COVERAGE? (Issue [#14](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/14))
- How is tb_encounters.TOTAL_CLAIM calculated? (Issue [#15](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/15))
- Is Id UNIQUE in tb_payers over different datasets? (Issue [#30](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/30))

Um die Nachvollziehbarkeit der getroffenen Entscheidungen in ausführbarem Code zu gewährleisten, wurde eine Funktion definiert, um sich die Ergebnisse der Abfrage, die zur Bearbeitung der entsprechenden Issues genutzt wurde, in das [Colabbook Masterfile](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) eingefügt. Die Implementierung dieser Dokumentationsfunktion ist in einer separaten .py-Datei abgelegt und [hier](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/data_clearing_SQL_queries.py) zu finden.