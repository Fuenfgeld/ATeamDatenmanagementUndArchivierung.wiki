## Identifikation von Redundanzen und Unstimmigkeiten - Data Clearing
Unter dem Label "Data Clearing" wurden mittels SQL-Abfragen der Quelldatenbank verschiedene Fragestellungen geklärt. Die bearbeiteten Issues sind [hier](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues?q=label%3A%22Data+clearing) abrufbar.
Im einzelnen wurden folgende Fragestellungen bearbeitet:
- Is PATIENT_ID unique in tb_patients? (Issue [#12](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/12))
- Is sum of tb_encounters.TOTAL_CLAIM grouped by patient equal to tb_patients.HEALTHCARE_EXPENSES? (Issue [#13](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/13))
- Is sum of tb_encounters.PAYER_COVERAGE grouped by patient equal to tb_patients.HEALTHCARE_COVERAGE? (Issue [#14](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/14))
- How is tb_encounters.TOTAL_CLAIM calculated? (Issue [#15](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/15))
- Is Id UNIQUE in tb_payers over different datasets? (Issue [#30](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/30))

Um die Nachvollziehbarkeit der getroffenen Entscheidungen in ausführbarem Code zu gewährleisten, wurde eine Funktion definiert, um sich die Ergebnisse der Abfrage, die zur Bearbeitung der entsprechenden Issues genutzt wurde, in das [Colabbook Masterfile](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) eingefügt. Die Implementierung dieser Dokumentationsfunktion ist in einer separaten .py-Datei abgelegt und [hier](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/data_clearing_SQL_queries.py) zu finden.

## Identifikation von Fehlern und Ausreißern in der Datenbasis - Preliminary Data Analysis
Während der explorativen Datenanalyse wurden auch Ausreißer in den Forschungsdaten identifiziert. Zum Teil wurden entsprechende Datensätze vollständig aus der Datenbasis entfernt, zu einem anderen Teil erfolgt die Bearbeitung der Forschungsfragen lediglich für bestimmte Subgruppen, bei denen eine wünschenswerte Verteilung der zu untersuchenden Merkmale vorliegt. Im folgenden werden solche Ausreißer kurz benannt. Bei der Analyse von Subgruppen findet sich immer auch eine ausführliche Kommentierung im [Colabbook Masterfile](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb).
### COV_EXP_RATIO
**Ausreißeridentifikation**

Bei dem während des ETL-Prozess kalkulierten Parameters COV_EXP_RATIO fiel für einen Patienten ein Wert von 3,5 auf.
![](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/COV_EXP_outlier.png)

Da der berechnete Score bei korrekten Daten allerdings nur zwischen null und eins liegen kann, handelt es sich hier um einen Fehler in der Datenbasis. Die falschen Angaben zu dem Patienten sind bereits in den Rohdaten der Tabelle [tb_patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_patients%60) enthalten, deswegen kann ein Fehler im [ETL-Prozess](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenbereinigung-im-ETL-Prozess) selbst ausgeschlossen werden.
Da unklar ist, ob für diesen Patienten auch in anderen Angaben Fehler enthalten sind, werden aus Überlegungen der Datenqualität alle Datensätze zu dem entsprechenden Patienten aus dem Data Warehouse entfernt.
Durchführung mittels SQL-Anweisung: [`data_quality_delete_outlier.sql`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/lknegendorf-branch-consolidation/tools/data_quality_delete_outlier.sql)

**Verteilung nach Krankheitsdatenset**

![](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/COV_EXP_distribution_by_disease.png)

### ENCOUNTERCLASS

![](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/img/plots/ENCOUNTERCLASS_by_disease.png)

