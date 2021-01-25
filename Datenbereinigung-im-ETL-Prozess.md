# Einleitung
Der ETL-Prozess und damit das Design des Stern-Schemas, mithilfe dessen die Forschungsfragen beantwortet werden sollen, folgte vier Schritten:
1. Identifikation von Redundanzen und Unstimmigkeiten in den Quelldaten, die durch die Verbindung der verschiedenen Tabellen über die voneinander unabhängigen Krnakheitsdatensets entstehen würden.
2. Auf der Grundlage der Entscheidungen unter Punkt 1: Identifikation der Datenbasis, die für die Beantwortung der Forschungsfragen notwendig und relevant ist und Extraktion dieser aus der Quelldatenbank unter Zuhilfenahme von darauf definierten Views.
3. Entscheidung über notwendige oder sinnvolle Transformationsschritte und Durchführung dieser in Python.
4. Laden der tansformierten und reduzierten Datenbasis in eine neue Datenbank.

# Dokumentation der Schritte
## 1. Identifikation von Redundanzen und Unstimmigkeiten - Data Clearing
Unter dem Label "Data Clearing" wurden mittels SQL-Abfragen der Quelldatenbank verschiedene Fragestellungen geklärt. Die bearbeiteten Issues sind [hier](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues?q=label%3A%22Data+clearing) abrufbar.
Im einzelnen wurden folgende Fragestellungen bearbeitet:
- Is PATIENT_ID unique in tb_patients? (Issue [#12](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/12))
- Is sum of tb_encounters.TOTAL_CLAIM grouped by patient equal to tb_patients.HEALTHCARE_EXPENSES? (Issue [#13](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/13))
- Is sum of tb_encounters.PAYER_COVERAGE grouped by patient equal to tb_patients.HEALTHCARE_COVERAGE? (Issue [#14](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/14))
- How is tb_encounters.TOTAL_CLAIM calculated? (Issue [#15](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/15))
- Is Id UNIQUE in tb_payers over different datasets? (Issue [#30](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/30))

Um die Nachvollziehbarkeit der getroffenen Entscheidungen in ausführbarem Code zu gewährleisten, wurde eine Funktion definiert, um sich die Ergebnisse der Abfrage, die zur Bearbeitung der entsprechenden Issues genutzt wurde, in das [Colabbook Masterfile](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/branch_leo/IMECOS_master.ipynb) eingefügt. Die Implementierung dieser Dokumentationsfunktion ist in einer separaten .py-Datei abgelegt und [hier](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/branch_leo/data_clearing_SQL_queries.py) zu finden.

## 2. Identifikation und Extraktion der Datenbasis
Folgende Tabellen aus der Quelldatenbank wurden als relevant für die Forschungsfrage erachtet:
* tb_patients (als Satellitentabelle) -> Patientenstammdaten, nur demographische Daten relevant.
* tb_encounters (innerhalb der zentralen Tabelle) -> Zentrale Datenbasis zu einem der Studienendpunkte.
* tb_conditions (innerhalb der zentralen Tabelle) -> Unter Umständen für eine spezifischere Klassifikation von Aufnahmen in Notfall/Routine notwendig.
* tb_payers (als Satellitentabelle) -> Versicherungs-Stammdaten, nur Namen relevant.
* tb_payer_transitions (innerhalb der zentralen Tabelle) -> Zur eindeutigen Zuordnung, welche Versicherung welcher Aufnahme zugordnet ist.
* tb_immunizations (innerhalb der zentralen Tabelle) -> Zentrale Datenbasis zu einem der Studienendpunkte.
* tb_procedures (innerhalb der zentralen Tabelle) -> Verursacht spezifische Kosten im Zusammenhand mit einer Behandlung.
* tb_medications (innerhalb der zentralen Tabelle) -> Verursacht spezifische Kosten im Zusammenhand mit einer Behandlung.
* code_translation (als Satellitentabelle) -> In der zentralen Tabelle sollen lediglich SNOMED_CT Codes genutzt werden. Die Bedeutung dieser ist hier erfasst.
