# Tabellekonfiguration ´tb_patients`

Spaltenname | Datentyp | Eigenschaften
------ | ------ | ------
id | NVARCHAR(256) |**PRIMARY KEY**
birthdate  |         DATE| DEFAULT NULL|
deathdate   |        DATE |DEFAULT NULL, 
ssn            |     NVARCHAR(256) |DEFAULT NULL
drivers   |          NVARCHAR(256)| DEFAULT NULL
passport    |        NVARCHAR(10)| DEFAULT NULL
prefix     |         NVARCHAR(4)| DEFAULT NULL
first   |            NVARCHAR(256) |DEFAULT NULL
last  |              NVARCHAR(256)| DEFAULT NULL
suffix   |           NVARCHAR(10)| DEFAULT NULL
maiden   |           NVARCHAR(256)| DEFAULT NULL
marital  |           CHAR(1) |DEFAULT NULL
race     |           NVARCHAR(256) |DEFAULT NULL
ethnicity    |       NVARCHAR(256)| DEFAULT NULL
gender     |         CHAR(1) |DEFAULT NULL
birthplace  |        NVARCHAR(256) |DEFAULT NULL 
address      |       NVARCHAR(256)| DEFAULT NULL 
city          |      NVARCHAR(256) |DEFAULT NULL 
state          |     NVARCHAR(256) |DEFAULT NULL 
county          |    NVARCHAR(256) |DEFAULT NULL 
zip              |   NVARCHAR(256) |DEFAULT NULL 
lat               |  NUMERIC(8, 6)| DEFAULT NULL 
lon                | NUMERIC(8, 6) |DEFAULT NULL
healthcare_expenses | NUMERIC(10, 2)| DEFAULT NULL 
healthcare_coverage  | NUMERIC(10, 2)| DEFAULT NULL
dataset_origin  |    NVARCHAR(256)|**PRIMARY KEY**

## # Tabelleninhalte ´tb_patients`
 <to do>