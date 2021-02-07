## Graphische Mapping Übersicht

![](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/docs/ETL_Mapping.svg)


## patients (Stern-Schema)
| Spaltenname| Datentyp | Beschreibung| Quelldatenbank | Quelltabelle| Quellspalte|
|-------------- |-----|--------------|-----------------|-------------|------------|
| Id| object| eindeutige Nummer|  SourceDB| tb_patients| Id|
| BIRTHDATE| object| Geburtsdatum des Patienten|  SourceDB| tb_patients| BIRTHDATE|
| DEATHDATE| object| Sterbedatum des Patienten|  SourceDB| tb_patients| DEATHDATE|
| MARITAL| object| Familienstand des Patienten|  SourceDB| tb_patients| MARITAL|
| RACE| object| Hautfarbe des Patienten|  SourceDB| tb_patients| RACE|
| ETHNICITY| object| ethnische Zugehörigkeit des Patienten|  SourceDB| tb_patients| BIRTHDATE|
| GENDER| object| Geschlecht des Patienten|  SourceDB| tb_patients| BIRTHDATE|
| BIRTHPLACE| object| Geburtsort des Patienten|  SourceDB| tb_patients| BIRTHDATE|
| COV_EXP_RATIO| float64| Score zwischen null und eins, der den Anteil der versicherten Gesundheitskosten eines Patienten ausgibt|  SourceDB| tb_patients| Quotient aus den Spalten HEALTHCARE_COVERAGE und HEALTHCARE_EXPENSES|

## encounters (Stern-Schema)
| Spaltenname| Datentyp | Beschreibung| Quelldatenbank | Quelltabelle| Quellspalte|
|-------------- |-----|--------------|-----------------|-------------|------------|
| Id| object| eindeutige Nummer|  SourceDB| tb_encounters| Id|
| DATASET_ORIGIN| object| Referenz zu dem Datenset|  SourceDB| Metadaten| DATASET_ORIGIN|
| encounter_START| object| Aufnahmezeitpunkt|  SourceDB| tb_encounters| START|
| encounter_STOP| object| Entlassung|  SourceDB| tb_encounters| STOP|
| PATIENT_Id | object| eindeutige Nummer, die einem Patienten zugeordnet werden kann|  SourceDB| tb_encounters| PATIENT_ID|
| PAYER_ID| object| eindeutige Nummer, die den Kostenträger zugeordnet werden kann|  SourceDB| tb_encounters| PAYER_ID|
| payer_START_YEAR| float64| Aufnahmezeitpunkt (Jahr)|  SourceDB| tb_encounters| START_YEAR|
| payer_END_YEAR| float64| Entlasszeitpunkt (Jahr)|  SourceDB| tb_encounters| END_YEAR|
| payer_OWNERSHIP| object| Verantwortung für den Patienten|  SourceDB| tb_payer_transitions| OWNERSHIP|
| ENCOUNTERCLASS| object| Besuchskategorie|  SourceDB| tb_encounters| ENCOUNTERCLASS|
| encounter_CODE| object| Code des Aufnahmegrundes|  SourceDB| tb_encounters| CODE|
| encounter_REASONCODE| object| Code der Ursache|  SourceDB| tb_encounters| REASONCODE|
| condition_START| object| Beginn der Konditionenen|  SourceDB| tb_encounters| START|
| condition_STOP| object| Ende der Konditionen|  SourceDB| tb_conditions| START|
| condition_CODE| object| Code der Hauptdiagnose|  SourceDB| tb_conditions| CODE|
| immunization_DATE| object| Datum der Gabe der Impfung|  SourceDB| tb_immunizations| DATE|
| immunization_CODE| object| Code der Impfung|  SourceDB| tb_immunizations| CODE|
| procedure_DATE| object| Zeitpunkt der Behandlung|  SourceDB| tb_procedures| DATE|
| procedure_CODE| object| Prozedurencode|  SourceDB| tb_procedures| CODE|
| procedure_REASONCODE| object| Erkrankungscode|  SourceDB| tb_procedures| REASONCODE|
| medication_START| object| Beginn der Medikamentenapplikation|  SourceDB| tb_medications| START|
| medication_STOP| object| Beendigung der Medikamentenapplikation|  SourceDB| tb_medications| STOP|
| medication_CODE| object| Beschreibung der Erkrankung|  SourceDB| tb_medications| CODE|
| medication_REASONCODE| object| Code zum Grund der Medikamentengabe|  SourceDB| tb_medications| REASONCODE|
| BASE_ENCOUNTER_COST| float64| Grundkosten der Behandlung|  SourceDB| tb_encounters| BASE_ENCOUNTER_COST|
| BASE_IMMUNIZATION_COST| float64| Grundkosten der Impfungen|  SourceDB| tb_immunizations| BASE_COST|
| BASE_PROCEDURE_COST| float64| Grundkosten der Prozeduren|  SourceDB| tb_procedures| BASE_COST|
| BASE_MEDICATION_COST| float64| Grundkosten der Medikamente|  SourceDB| tb_medications| BASE_COST|
| medication_PAYER_COVERAGE| float64| Zahlungsdeckung|  SourceDB| tb_medications| PAYER_COVERAGE|
| medication_DISPENSES| float64| Dosierung der Medikamente|  SourceDB| tb_medications| DISPENSES|
| medications_TOTALCOST| float64| Gesamtkosten der Medikamente|  SourceDB| tb_immunizations| TOTALCOST|

## payers (Stern-Schema)
| Spaltenname| Datentyp | Beschreibung| Quelldatenbank | Quelltabelle| Quellspalte|
|-------------- |-----|--------------|-----------------|-------------|------------|
| Id| object| eindeutige Nummer des Zahlers|  SourceDB| tb_patients| Id|
| Name| object| Name des Zahlers|  SourceDB| tb_patients| NAME|

## code_master (Stern-Schema)
| Spaltenname| Datentyp | Beschreibung| Quelldatenbank | Quelltabelle| Quellspalte|
|-------------- |-----|--------------|-----------------|-------------|------------|
| CODE| object| Code|  SourceDB| tb_code_master| CODE|
| DESCRIPTION| object| Beschreibung des Codes|  SourceDB| tb_code_master| DESCRIPTION|