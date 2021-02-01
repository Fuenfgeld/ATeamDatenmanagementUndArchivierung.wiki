# Tabellenkonfiguration `tb_devices`

Spaltenname | Datentyp | Eigenschaften
------ | ------ | ------
start    |      TIMESTAMP| **PRIMARY KEY**
stop|           TIMESTAMP| **PRIMARY KEY**
patient_id |    NVARCHAR(256)| **PRIMARY KEY**, _FOREIGN KEY REFERENCES tb_patients (id)_
patient_dso |   NVARCHAR(256)| **PRIMARY KEY**, _FOREIGN KEY REFERENCES tb_patients (dataset_origin)_
encounter_id |  NVARCHAR(256)| **PRIMARY KEY**, _FOREIGN KEY REFERENCES tb_encounters (id)_ 
encounter_dso | NVARCHAR(256)| **PRIMARY KEY**, _FOREIGN KEY REFERENCES tb_encounters (dataset_origin)_
code           |NVARCHAR(256)| **PRIMARY KEY**
description    |NVARCHAR(256) |DEFAULT NULL
udi            |NVARCHAR(256) |DEFAULT NULL 
dataset_origin |NVARCHAR(256) | **PRIMARY KEY**