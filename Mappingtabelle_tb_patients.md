## tb_patients (Stern-Schema)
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