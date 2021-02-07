# Einleitung
Der ETL-Prozess und damit das Design des Stern-Schemas, mithilfe dessen die Forschungsfragen beantwortet werden sollen, folgte vier Schritten:
1. Identifikation von Redundanzen und Unstimmigkeiten in den Quelldaten, die durch die Verbindung der verschiedenen Tabellen über die voneinander unabhängigen Krankheitsdatensets entstehen würden. Details hierzu siehe [Abschnitt Datenqualität](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenqualit%C3%A4t)
2. Auf der Grundlage der Entscheidungen unter Punkt 1: Identifikation der Datenbasis, die für die Beantwortung der Forschungsfragen notwendig und relevant ist und Vorstrukturierung dieser unter Zuhilfenahme von auf die Quelldatenbank definierten Views.
3. Identifikation von Abhängigkeiten innerhalb der Forschungsdatenbasis.
4. Entscheidung über notwendige oder sinnvolle Transformationsschritte und Durchführung dieser in Python.

# Dokumentation der Schritte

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

Zur Vorstrukturierung dieser Daten wurde mittels SQL eine View auf die Quelldatenbank erzeugt ([ETL_create_view.sql](../tree/main/tools/ETL_create_view_central.sql)):

![](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/docs/ETL_view_on_source_data.svg)


Diese View wurde dann für die Extraktion im ETL-Prozess mitgenutzt.
Zur Übersicht aller Daten, die in die Forschungsdatenbasis inkludiert werden, siehe die einzelnen Mapping-Tabellen:

[Mappingtabelle patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Mappingtabelle_patients) <br>
[Mappingtabelle encounters](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Mappingtabelle_encounters) <br>
[Mappingtabelle payers](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Mappingtabelle_payers) <br>
[Mappingtabelle code_master](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Mappingtabelle_code_master)

Eine graphische Zusammenfassung, sowie eine Übersicht findet sich unter [Mappingtabelle - Gesamt](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Mappingtabelle_Gesamt).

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

## ER-Modell des Data Warehouse nach ETL-Prozess:

![](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/docs/ER_model_of_data_warehouse.svg)