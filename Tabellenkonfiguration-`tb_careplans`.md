# Tabellenkonfiguration `tb_careplans`

Spaltenname | Datentyp | Eigenschaften
------ | ------ | ------
id   |             NVARCHAR(256)| **PRIMARY KEY**
start   |          DATE |DEFAULT NULL
stop     |         DATE| DEFAULT NULL
patient_id|        NVARCHAR(256)| _FOREIGN KEY REFERENCES tb_patients (id)_
patient_dso|       NVARCHAR(256)|_FOREIGN KEY REFERENCES tb_encounters (dataset_origin)_
encounter_id|      NVARCHAR(256) |_FOREIGN KEY REFERENCES tb_encounters (id)_
encounter_dso|     NVARCHAR(256)| _FOREIGN KEY REFERENCES [tb_patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_patients) (dataset_origin)_
code          |    NVARCHAR(256)| DEFAULT NULL
description    |   NVARCHAR(256) |DEFAULT NULL 
reasoncode      |  NVARCHAR(256) |DEFAULT NULL 
reasondescription| NVARCHAR(256) |DEFAULT NULL 
dataset_origin    |NVARCHAR(256) |**PRIMARY KEY**  