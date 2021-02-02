# Tabellenkonfiguration `tb_organizations`

Spaltenname | Datentyp | Eigenschaften
------ | ------ | ------
id     |        NVARCHAR (256)|**PRIMARY KEY**
name    |       NVARCHAR (256)| DEFAULT NULL
address  |      NVARCHAR (256) |DEFAULT NULL 
city      |     NVARCHAR (256) |DEFAULT NULL 
state      |    NVARCHAR (256) |DEFAULT NULL 
zip         |   NVARCHAR (256) |DEFAULT NULL 
lat          |  NUMERIC (8, 6) |DEFAULT NULL
lon           | NUMERIC (8, 6) |DEFAULT NULL 
phone          |NVARCHAR (256) |DEFAULT NULL 
revenue       | NUMERIC (10, 2)| DEFAULT NULL 
utilization   | INT |DEFAULT NULL
dataset_origin |NVARCHAR (256)|**PRIMARY KEY** 