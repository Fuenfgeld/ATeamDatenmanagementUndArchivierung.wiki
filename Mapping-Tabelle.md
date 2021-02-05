## Tabellenname (Stern-Schema)
| Spaltenname| Datentyp | Beschreibung| Quelldatenbank | Quelltabelle| Quellspalte|
|-------------- |-----|--------------|-----------------|-------------|------------|
| Id| NVARCHAR| eindeutige Nummer|  SourceDB| encounters| Id|
| DATASET_ORIGIN| NVARCHAR| Referenz zu dem Datenset|  SourceDB| Metadaten| DATASET_ORIGIN|
| START| TIMESTAMP| Aufnahmezeitpunkt|  SourceDB| encounters| START|
| STOP| TIMESTAMP| Entlassung|  SourceDB| encounters| STOP|
| PATIENT_ID | NVARCHAR| eindeutige Nummer, die einem Patienten zugeordnet werden kann|  SourceDB| encounters| PATIENT_ID|
| PAYER_ID| NVARCHAR| eindeutige Nummer, die den Kostenträger zugeordnet werden kann|  SourceDB| encounters| PAYER_ID|
| START_YEAR| TIMESTAMP| Aufnahmezeitpunkt (Jahr)*|  SourceDB| encounters| neu*|
| END_YEAR| TIMESTAMP| Entlasszeitpunkt (Jahr)*|  SourceDB| encounters| neu*|
| OWNERSHIP| NVARCHAR| Verantwortung für den Patienten|  SourceDB| payer_transitions| OWNERSHIP|
| ENCOUNTERCLASS| NVARCHAR| Besuchskategorie|  SourceDB| encounters| ENCOUNTERCLASS|
| CODE| NVARCHAR| Code des Aufnahmegrundes|  SourceDB| encounters| CODE|
| DESCRIPTION| NVARCHAR| Aufnahmegrund|  SourceDB| encounters| DESCRIPTION|
| REASONCODE| NVARCHAR| Code der Ursache|  SourceDB| encounters| REASONCODE|
| REASONDESCRIPTION| NVARCHAR| Ursache|  SourceDB| encounters| REASONDESCRIPTIONCODE|
| START| DATE| Beginn|  SourceDB| conditions| START|
| STOP| DATE| Stopp|  SourceDB| conditions| STOP|
| CODE| NVARCHAR| Code der Hauptdiagnose|  SourceDB| conditions| CODE|
| DESCRIPTION| NVARCHAR| Hauptdiagnose|  SourceDB| conditions| DESCRIPTION|
| DATE| TIMESTAMP| Datum der Gabe der Impfung|  SourceDB| immunizations| DATE|
| CODE| NVARCHAR| Code der Impfung|  SourceDB| immunizations| CODE|
| DESCRIPTION| NVARCHAR| Impfung|  SourceDB| immunizations| DESCRIPTION|
| DATE| TIMESTAMP| Zeitpunkt der Behandlung|  SourceDB| procedures| DATE|
| CODE| NVARCHAR| Prozedurencode|  SourceDB| procedures| CODE|
| DESCRIPTION| NVARCHAR| Beschreibung der Prozedur|  SourceDB| procedures| DESCRIPTION|
| REASONCODE| NVARCHAR| Erkrankungscode|  SourceDB| procedures| REASONCODE|
| REASONDESCRIPTION| NVARCHAR| Beschreibung der Erkrankung|  SourceDB| procedures| REASONDESCRIPTION|
| medication_START| TIMESTAMP| Beginn der Medikamentenapplikation|  SourceDB| medications| START|
| medication_STOP| TIMESTAMP| Beendigung der Medikamentenapplikation|  SourceDB| medications| STOP|
| medication_CODE| NVARCHAR| Beschreibung der Erkrankung|  SourceDB| medications| CODE|
| medication_REASONCODE| NVARCHAR| Code zum Grund der Medikamentengabe|  SourceDB| medications| REASONCODE|
| medication_REASONDESCRIPTION| NVARCHAR| Grund der Medikamentengabe|  SourceDB| medications| REASONDESCRIPTION|
| BASE_ENCOUNTER_COST| NUMERIC| Grundkosten der Behandlung|  SourceDB| encounters| BASE_ENCOUNTER_COST|
| BASE_IMMUNIZATION_COST| NUMERIC| Grundkosten der Impfungen|  SourceDB| immunizations| BASE_COST|
| BASE_PROCEDURE_COST| NUMERIC| Grundkosten der Prozeduren|  SourceDB| procedures| BASE_COST|
| BASE_MEDICATION_COST| NUMERIC| Grundkosten der Medikamente|  SourceDB| medications| BASE_COST|
| medication_PAYER_COVERAGE| NUMERIC| Zahlungsdeckung|  SourceDB| medications| PAYER_COVERAGE|
| medication_DISPENSES| INTEGER| Dosierung der Medikamente|  SourceDB| medications| DISPENSES|
| medications_TOTALCOST| NUMERIC| Gesamtkosten der Medikamente|  SourceDB| immunizations| TOTALCOST|
| Id| NVARCHAR| eindeutige ID der Impfungen|  SourceDB| immunizations| neu*|
| DATASET_ORIGIN| NVARCHAR| *|  SourceDB| immunizations| DATASET_ORIGIN|
| encounter_DATE| DATE| Datum der Gabe der Impfung|  SourceDB| immunizations| DATE|
| encounter_STOP| TIMESTAMP| Enddatum des Aufenthalts |  SourceDB| immunizations| STOP|
| PATIENT_Id| NVARCHAR| eindeutige Nummer zur Identifizierung eines Patienten|  SourceDB| immunizations| PATIENT_ID|
| PAYER_Id| NVARCHAR| eindeutige ID zur Identifizierung eines Zahlers|  SourceDB| encounters| PAYER_ID|
| payer_START_YEAR| INTEGER| Beginn eines Zahlungsüberganges|  SourceDB| payer_transitions| START_YEAR|
| payer_END_YEAR| INTEGER| Ende eines Zahlungsüberganges|  SourceDB| payer_transitions| END_YEAR|
| payer_OWNERSHIP| NVARCHAR| Verantwortung für den Patienten|  SourceDB| payer_transitions| OWNERSHIP|
| encounter_CODE| NVARCHAR| Code des Aufnahmegrundes|  SourceDB| immunizations| CODE|
| encounter_DESCRIPTION| NVARCHAR| Aufnahmegrund|  SourceDB| immunizations| DESCRIPTION|
| encounter_REASONCODE| NVARCHAR| Code der Ursache|  SourceDB| encounters| REASONCODE|
| encounter_REASONDESCRIPTION| NVARCHAR| Ursache|  SourceDB| encounters| REASONDESCRIPTION|
| condition_START| DATE| Beginn der Konditionenen|  SourceDB| conditions| START|
| condition_STOP| DATE| Ende der Konditionen|  SourceDB| conditions| STOP|
| condition_CODE| NVARCHAR| Code der Hauptdiagnose|  SourceDB| conditions| CODE|
| condition_DESCRIPTION| NVARCHAR| Beschreibung der Hauptediagnose|  SourceDB| conditions| DESCRIPTION|
| immunization_DATE| TIMESTAMP| |  SourceDB| immunizations| DATE|
| immunization_CODE| NVARCHAR| |  SourceDB| immunizations| CODE|
| immunization_DESCRIPTION| NVARCHAR| |  SourceDB| immunizations| DESCRIPTION|
| procedure_DATE| TIMESTAMP| |  SourceDB| procedures| DATE|
| procedure_CODE| NVARCHAR| |  SourceDB| procedures| CODE|
| procedure_DESCRIPTION| NVARCHAR| |  SourceDB| procedures| DESCRIPTION|
| procedure_REASONCODE| NVARCHAR| |  SourceDB| procedures| REASONCODE|
| procedure_REASONDESCRIPTION| NVARCHAR| |  SourceDB| procedures| REASONDESCRIPTION|
| BASE_ENCOUNTER_COST| NUMERIC| |  SourceDB| encounters| BASE_ENCOUNTER_COST|
| BASE_IMMUNIZATION_COST| NUMERIC| |  SourceDB| immunizations| BASE_COST|
| BASE_PROCEDURE_COST| NUMERIC| |  SourceDB| procedures| BASE_COST|
| Id| NVARCHAR| |  SourceDB| encounters| Id|
| DATASET_ORIGIN| NVARCHAR| |  SourceDB| conditions| DATASET_ORIGIN|
| encounter_START| TIMESTAMP| |  SourceDB| encounters| START|
| encounter_STOP| TIMESTAMP| |  SourceDB| encounters| STOP|
| PATIENT_Id| NVARCHAR| |  SourceDB| conditions| PATIENT_ID|
| PAYER_Id| NVARCHAR| |  SourceDB| encounters| PAYER_ID|
| payer_START_YEAR| INTEGER| |  SourceDB| payer_transitions| START|
| payer_END_YEAR| INTEGER| |  SourceDB| payer_transitions| END_YEAR|
| payer_OWNERSHIP| NVARCHAR| |  SourceDB| payer_transitions| OWNERSHIP|
| ENCOUNTERCLASS| NVARCHAR| |  SourceDB| encounters| ENCOUNTERCLASS|
| encounter_CODE| NVARCHAR| |  SourceDB| encounters| CODE|
| encounter_DESCRIPTION| NVARCHAR| |  SourceDB| encounters| DESCRIPTION|
| encounter_REASONCODE| NVARCHAR| |  SourceDB| encounters| REASONCODE|
| encounter_REASONDESCRIPTION| NVARCHAR| |  SourceDB| encounters| REASONDESCRIPTION|
| condition_START| DATE| |  SourceDB| conditions| START|
| condition_STOP| DATE| |  SourceDB| conditions| STOP|
| condition_CODE| NVARCHAR| |  SourceDB| conditions| CODE|
| condition_DESCRIPTION| NVARCHAR| |  SourceDB| conditions| DESCRIPTION|
| immunization_DATE| TIMESTAMP| |  SourceDB| immunizations| DATE|
| immunization_CODE| NVARCHAR| |  SourceDB| immunizations| CODE|
| immunizations_DESCRIPTION| NVARCHAR| |  SourceDB| immunizations| DESCRIPTION|
| prozedures_DATE| TIMESTAMP| |  SourceDB| procedures| DATE|
| procedures_CODE| NVARCHAR| |  SourceDB| procedures| CODE|
| procedures_DESCRIPTION| NVARCHAR| |  SourceDB| procedures| DESCRIPTION|
| procedures_REASONCODE| NVARCHAR| |  SourceDB| procedures| REASONCODE|
| procedure_REASONDESCRIPTION| NVARCHAR| |  SourceDB| procedures| REASONDESCRIPTION|
| BASE_ENCOUNTER_COST| NUMERIC| |  SourceDB| encounters| BASE_ENCOUNTER_COST|
| BASE_IMMUNIZATION_COST| NUMERIC| |  SourceDB| immunizations| BASE_COST|
| BASE_PROCEDURE_COST| NUMERIC| |  SourceDB| procedures| BASE_COST|
| Id| NVARCHAR| |  SourceDB| encounters| Id|
| DATASET_ORIGIN| NVARCHAR| |  SourceDB| conditions| DATASET_ORIGIN|
| encounter_START| TIMESTAMP| |  SourceDB| encounters| START|
| encounter_STOP| TIMESTAMP| |  SourceDB| encounters| STOP|
| PATIENT_Id| NVARCHAR| |  SourceDB| conditions| PATIENT_ID|
| PAYER_Id| NVARCHAR| |  SourceDB| encounters| PAYER_ID|
| payer_START_YEAR| INTEGER| |  SourceDB| payer_transitions| START_YEAR|
| payer_END_YEAR| INTEGER| |  SourceDB| payer_transitions| END_YEAR|
| payer_OWNERSHIP| NVARCHAR| |  SourceDB| payer_transitions| OWNERSHIP|
| ENCOUNTERCLASS| NVARCHAR| |  SourceDB| encounters| ENCOUNTERCLASS|
| encounter_CODE| NVARCHAR| |  SourceDB| encounters| CODE|
| encounter_DESCRIPTION| NVARCHAR| |  SourceDB| encounters| DESCRIPTION|
| encounter_REASONCODE| NVARCHAR| |  SourceDB| encounters| REASONCODE|
| encounter_REASONDESCRIPTION| NVARCHAR| |  SourceDB| encounters| REASONDESCRIPTION|
| condition_START| DATE| |  SourceDB| conditions| START|
| condition_STOP| DATE| |  SourceDB| conditions| STOP|
| condition_CODE| NVARCHAR| |  SourceDB| conditions| CODE|
| condition_DESCRIPTION| NVARCHAR| |  SourceDB| conditions| DESCRIPTION|
| immunization_DATE| TIMESTAMP| |  SourceDB| immunizations| DATE|
| immunization_CODE| NVARCHAR| |  SourceDB| immunizations| CODE|
| immunizations_DESCRIPTION| NVARCHAR| |  SourceDB| immunizations| DESCRIPTION|
| BASE_ENCOUNTER_COST| NUMERIC| |  SourceDB| encounters| BASE_ENCOUNTERS_COST|
| BASE_IMMUNIZATION_COST| NUMERIC| |  SourceDB| immunizations| BASE_COST|
| Id| NVARCHAR| |  SourceDB| payers| Id|
| DATASET_ORIGIN| NVARCHAR| |  SourceDB| payers| DATASET_ORIGIN|
| encounter_START| TIMESTAMP| |  SourceDB| encounters| START|
| encounter_STOP| TIMESTAMP| |  SourceDB| payers| DATASET_ORIGIN|