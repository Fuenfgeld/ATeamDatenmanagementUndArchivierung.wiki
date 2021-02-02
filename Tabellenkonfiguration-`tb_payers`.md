# Tabellenkonfiguration `tb_payers`

Spaltenname | Datentyp | Eigenschaften
------ | ------ | ------ 
id      |                NVARCHAR(256)|**PRIMARY KEY**
name     |               NVARCHAR(256) |DEFAULT NULL 
address   |              NVARCHAR(256) |DEFAULT NULL 
city       |             NVARCHAR(256) |DEFAULT NULL 
state_headquartered|     NVARCHAR(2) |DEFAULT NULL
zip                 |    NVARCHAR(256)| DEFAULT NULL 
phone                |   NVARCHAR(256)| DEFAULT NULL 
amount_covered        |  NUMERIC(10, 2)| DEFAULT NULL 
amount_uncovered      |  NUMERIC(10, 2)| DEFAULT NULL 
revenue                | INT |DEFAULT NULL 
covered_encounters     | INT |DEFAULT NULL 
uncovered_encounters   | INT |DEFAULT NULL 
covered_medications    | INT |DEFAULT NULL 
uncovered_medications  | INT |DEFAULT NULL 
covered_procedures      |INT |DEFAULT NULL 
uncovered_procedures    |INT |DEFAULT NULL 
covered_immunizations   |INT |DEFAULT NULL 
uncovered_immunizations |INT |DEFAULT NULL 
unique_customers        |INT |DEFAULT NULL
qols_avg                |NUMERIC(12, 10)| DEFAULT NULL 
member_months           |INT |DEFAULT NULL 
dataset_origin          |NVARCHAR(256)|**PRIMARY KEY**