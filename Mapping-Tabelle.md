## Tabellen name (Stern Schemas)
| Spalten Name| Typ | Beschreibung| QuellDatenbank | Quelltabelle| QuellSpalte|
|-------------- |-----|--------------|-----------------|-------------|------------|
| Id| NVARCHAR| eindeutige Nummer|  SourceDB| encounters| Id|
| DATASET_ORIGIN| NVARCHAR| |  SourceDB| encounters und procedures| *|
| START| TIMESTAMP| Aufnahmezeitpunkt*|  SourceDB| encounters| START|
| STOP| TIMESTAMP| Entlassung*|  SourceDB| encounters| STOP|
| PATIENT_ID | NVARCHAR| eindeutige Nummer, die einem Patienten zugeordnet werden kann|  SourceDB| encounters| PATIENT_ID|
| PAYER_ID| NVARCHAR| eindeutige Nummer, die den Kostenträger zugeordnet werden kann|  SourceDB| encounters| PAYER_ID|
| START_YEAR| TIMESTAMP| Aufnahmezeitpunkt (Jahr)*|  SourceDB| encounters| neu*|
| END_YEAR| TIMESTAMP| Entlasszeitpunkt (Jahr)*|  SourceDB| encounters| neu*|
| OWNERSHIP| NVARCHAR| Verantwortung für den Patienten|  SourceDB| payer_transitions| OWNERSHIP|
| ENCOUNTERCLASS| NVARCHAR| Besuchskategorie|  SourceDB| encounters| ENCOUNTERCLASS|
| CODE| NVARCHAR| Code des Aufnahmegrundes|  SourceDB| encounters| CODE|
| DESCRIPTION| NVARCHAR| Aufnahmegrund|  SourceDB| encounters| DESCRIPTION|
| REASONCODE| NVARCHAR| Code der Ursache|  SourceDB| encounters| REASONCODE|
| REASONDESCRIPTION| NVARCHAR| Ursache|  SourceDB| encounters| Code|