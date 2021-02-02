# Einleitung
Der ETL-Prozess und damit das Design des Stern-Schemas, mithilfe dessen die Forschungsfragen beantwortet werden sollen, folgte vier Schritten:
1. Identifikation von Redundanzen und Unstimmigkeiten in den Quelldaten, die durch die Verbindung der verschiedenen Tabellen über die voneinander unabhängigen Krankheitsdatensets entstehen würden.
2. Auf der Grundlage der Entscheidungen unter Punkt 1: Identifikation der Datenbasis, die für die Beantwortung der Forschungsfragen notwendig und relevant ist und Vorstrukturierung dieser unter Zuhilfenahme von auf die Quelldatenbank definierten Views.
3. Identifikation von Abhängigkeiten innerhalb der Forschungsdatenbasis.
4. Entscheidung über notwendige oder sinnvolle Transformationsschritte und Durchführung dieser in Python.

# Dokumentation der Schritte
## 1. Identifikation von Redundanzen und Unstimmigkeiten - Data Clearing
Unter dem Label "Data Clearing" wurden mittels SQL-Abfragen der Quelldatenbank verschiedene Fragestellungen geklärt. Die bearbeiteten Issues sind [hier](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues?q=label%3A%22Data+clearing) abrufbar.
Im einzelnen wurden folgende Fragestellungen bearbeitet:
- Is PATIENT_ID unique in tb_patients? (Issue [#12](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/12))
- Is sum of tb_encounters.TOTAL_CLAIM grouped by patient equal to tb_patients.HEALTHCARE_EXPENSES? (Issue [#13](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/13))
- Is sum of tb_encounters.PAYER_COVERAGE grouped by patient equal to tb_patients.HEALTHCARE_COVERAGE? (Issue [#14](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/14))
- How is tb_encounters.TOTAL_CLAIM calculated? (Issue [#15](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/15))
- Is Id UNIQUE in tb_payers over different datasets? (Issue [#30](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/issues/30))

Um die Nachvollziehbarkeit der getroffenen Entscheidungen in ausführbarem Code zu gewährleisten, wurde eine Funktion definiert, um sich die Ergebnisse der Abfrage, die zur Bearbeitung der entsprechenden Issues genutzt wurde, in das [Colabbook Masterfile](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) eingefügt. Die Implementierung dieser Dokumentationsfunktion ist in einer separaten .py-Datei abgelegt und [hier](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/data_clearing_SQL_queries.py) zu finden.

## 2. Identifikation der Forschungsdatenbasis
Folgende Tabellen aus der Quelldatenbank wurden als relevant für die Forschungsfrage erachtet:
* tb_patients (als Satellitentabelle) -> Patientenstammdaten, nur demographische Daten relevant.
* tb_encounters (innerhalb der zentralen Tabelle) -> Zentrale Datenbasis zu einem der Studienendpunkte.
* tb_conditions (innerhalb der zentralen Tabelle) -> Unter Umständen für eine spezifischere Klassifikation von Aufnahmen in Notfall/Routine notwendig.
* tb_payers (als Satellitentabelle) -> Versicherungs-Stammdaten, nur Namen relevant.
* tb_payer_transitions (innerhalb der zentralen Tabelle) -> Zur eindeutigen Zuordnung, welcher Patient welcher Versicherung zugordnet ist, unabhängig vn einer konkreten Aufnahme.
* tb_immunizations (innerhalb der zentralen Tabelle) -> Zentrale Datenbasis zu einem der Studienendpunkte.
* tb_procedures (innerhalb der zentralen Tabelle) -> Verursacht spezifische Kosten im Zusammenhand mit einer Behandlung.
* tb_medications (innerhalb der zentralen Tabelle) -> Verursacht spezifische Kosten im Zusammenhand mit einer Behandlung.
* code_translation (als Satellitentabelle) -> In der zentralen Tabelle sollen lediglich SNOMED_CT Codes genutzt werden. Die Bedeutung dieser ist hier erfasst.

## 3. Abhängigkeiten innerhalb der Forschungsdatenbasis
Folgende (mögliche) Abhängigkeiten konnten identifiziert werden:
* In jeder Tabelle werden SNOMED_CT Codes verwendet, diese bedingen die jeweilige zugehörige Beschreibung (CODE -> DESCRIPTION).
* Die Versicherung, welche eine Aufnahme zahlt, ist direkt als Fremdschlüssel in der Tabelle Encounters enthalten. Die jeweils für einen Patienten gültige Versicherung ist in Abhängigkeit vom Jahr in der Tabelle tb_payer_transitions definiert. Die Coverage durch die Versicherung ist hier von den einzelnen Versicherungsdaten abhängig, nicht jedoch vom Patienten. Unter Umständen bestehen Unterschiede, ob der Versicherung des Ownership "Self" oder "Resident" zugeordnet ist.
* Die Attribute HEALTHCARE_EXPENSES und HEALTHCARE_COVERAGE in tb_patients sind allgemeine dem Patienten zugeordnete Werte, die nicht direkt von der Mitgliedschaft innerhalb einer Versicherung zu einem bestimmten Zeitpunkt abhängen.
* Der Status eines Encounters in Bezug auf die Klassifikation von Aufnahmen in Notfall/Routine erfolgt über das Attribut ENCOUNTERCLASS. Unter Umständen wird, falls für die Beantwortung der Forschungsfragen als sinnvoll erachtet, eine eigene Klassifikation unter Definition von bestimmten CONDITINOS vorgenommen. Hier würden die SNOMED_CT Codes innerhalb von tb_conditions die Klassifikation des Encounters bedingen.

## 4. Durchgeführte Transformationsschritte
Innerhalb der ausgewählten Daten existieren drei verschiedene Datentypen zu Zeitangaben. Da die Abhängigkeit der Versicherung lediglich über das Jahr besteht und weitere zeitliche Zusammenhänge innerhalb der klinischen Verläufe nicht Gegenstand der Studie sind, werden alle Zeitangaben lediglich auf die Angabe des Jahres reduziert. Eine genaue Zuordnung von Impfungen oder Conditions ist weiterhin über die Fremdschlüsselbeziehungen zu tb_patients / tb_encounters möglich.
Da die Geldwerte HEALTHCARE_EXPENSES und HEALTHCARE_COVERAGE in tb_patients nicht von anderen Daten innerhalb des Forschunsdatensets abhängen (siehe 3), werden diese zu einer COVERAGE-EXPENSES-RATIO, also als Wert zwischen 0 und 1 transformiert, sodass während der weiteren Datenanalyse keine Berechnung erfolgen muss. Die Krankheitskosten von einzelnen Aufenthalten werden in der Folge aus den Tabellen tb_encounters, tb_immunizations, tb_procedures und tb_medications berechnet, hierfür ist ein Zugriff aus die Rohdaten aus der tb_patients-Tabelle also nicht notwendig. 

## ETL-Codes:
[ETL_create_view.sql](../tree/main/tools/ETL_create_view_central.sql) <br>
[ETL_process.py](../tree/main/tools/ETL_process.py)