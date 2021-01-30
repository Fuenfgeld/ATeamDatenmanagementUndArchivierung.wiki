## Tabellen name (Stern Schemas)
| Spalten Name| Typ | Beschreibung| QuellDatenbank | Quelltabelle| QuellSpalte|
|-------------- |-----|--------------|-----------------|-------------|------------|
| Id| NVARCHAR| eindeutige Nummer|  SourceDB| encounters| Id|
| DATASET_ORIGIN| | |  SourceDB| | |
| START| TIMESTAMP| Aufnahmezeitpunkt|  SourceDB| encounters| START|
| STOP| TIMESTAMP| Entlassung|  SourceDB| encounters| STOP|
| PATIENT_ID | NVARCHAR| eindeutige Nummer, die einem Patienten zugeordnet werden kann|  SourceDB| encounters| PATIENT_ID|