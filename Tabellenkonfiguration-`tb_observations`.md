# Tabellenkonfiguration `tb_observations`

Spaltenname | Datentyp | Eigenschaften
------ | ------ | ------
Id      |       INTEGER |**PRIMARY KEY** AUTOINCREMENT 
date     |      TIMESTAMP
patient_id|     NVARCHAR(256)| _FOREIGN KEY REFERENCES tb_patients (id)_ 
patient_dso|    NVARCHAR(256)| _FOREIGN KEY REFERENCES tb_patients (dataset_origin)_
encounter_id|   NVARCHAR(256)| _FOREIGN KEY REFERENCES tb_encounters (id)_
encounter_dso|  NVARCHAR(256)| _FOREIGN KEY REFERENCES tb_encounters (dataset_origin)_
code          | NVARCHAR(256)
description    |NVARCHAR(256)| DEFAULT NULL
value          |NVARCHAR(256)| 
units          |NVARCHAR(256)| DEFAULT NULL
type           |NVARCHAR(256)| DEFAULT NULL
dataset_origin |NVARCHAR(256)