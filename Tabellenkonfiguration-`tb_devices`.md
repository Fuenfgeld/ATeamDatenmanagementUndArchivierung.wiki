# Tabellenkonfiguration `tb_devices`

Spaltenname | Datentyp | Eigenschaften
------ | ------ | ------
start    |      TIMESTAMP| **PRIMARY KEY**
stop|           TIMESTAMP| **PRIMARY KEY**
patient_id |    NVARCHAR(256)| **PRIMARY KEY**
patient_dso |   NVARCHAR(256)| **PRIMARY KEY**
encounter_id |  NVARCHAR(256)| **PRIMARY KEY**
encounter_dso | NVARCHAR(256)| **PRIMARY KEY**
code           |NVARCHAR(256)| **PRIMARY KEY**
description    |NVARCHAR(256) |DEFAULT NULL
udi            |NVARCHAR(256) |DEFAULT NULL 
dataset_origin |NVARCHAR(256) | **PRIMARY KEY**
     
     FOREIGN KEY (patient_id, patient_dso) REFERENCES tb_patients(id, dataset_origin), 
     FOREIGN KEY (encounter_id, encounter_dso) REFERENCES tb_encounters (id, dataset_origin) 