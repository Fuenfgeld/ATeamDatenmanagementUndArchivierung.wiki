# Tabellenkonfiguration `tb_imaging_studies`

Spaltenname | Datentyp | Eigenschaften
------ | ------ | ------
id      |             NVARCHAR(256)| **PRIMARY KEY**
date     |            DATE |DEFAULT NULL, 
patient_id|           NVARCHAR(256)| _FOREIGN KEY REFERENCES [tb_patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_patients%60) (id)_
patient_dso|          NVARCHAR(256)| _FOREIGN KEY REFERENCES [tb_patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_patients%60) (dataset_origin)_
encounter_id|         NVARCHAR(256)| _FOREIGN KEY REFERENCES [tb_encounters](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_encounters%60) (id)_ 
encounter_dso|        NVARCHAR(256)| _FOREIGN KEY REFERENCES [tb_encounters](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_encounters%60) (dataset_origin)_
bodysite_code |       NVARCHAR(256) |DEFAULT NULL, 
bodysite_description| NVARCHAR(256)| DEFAULT NULL, 
modality_code        |CHAR(2)| DEFAULT NULL, 
modality_description |NVARCHAR(256)| DEFAULT NULL, 
sop_code             |NVARCHAR(256) |DEFAULT NULL, 
sop_description      |NVARCHAR(256) |DEFAULT NULL, 
dataset_origin       |NVARCHAR(256)| **PRIMARY KEY**