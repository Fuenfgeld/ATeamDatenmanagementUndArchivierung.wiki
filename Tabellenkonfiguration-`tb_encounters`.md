# Tabellenkonfiguration `tb_encounters`

Spaltenname | Datentyp | Eigenschaften
------ | ------ | ------
id      |             NVARCHAR(256)| **PRIMARY KEY**
start|                TIMESTAMP| DEFAULT NULL
stop  |               TIMESTAMP |DEFAULT NULL 
patient_id|           NVARCHAR(256)| _FOREIGN KEY REFERENCES [tb_patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_patients%60) (id)_ 
patient_dso |         NVARCHAR(256)| _FOREIGN KEY REFERENCES [tb_patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_patients%60) (dataset_origin)_
organization_id|      NVARCHAR(256)|_FOREIGN KEY REFERENCES [tb_organizations](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_organizations%60) (id)_
organization_dso|     NVARCHAR(256)| _FOREIGN KEY REFERENCES [tb_organizations](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_organizations%60) (dataset_origin)_
provider_id      |    NVARCHAR(256)| _FOREIGN KEY REFERENCES [tb_providers](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_providers%60) (id)_ 
provider_dso      |   NVARCHAR(256) | _FOREIGN KEY REFERENCES [tb_providers](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_providers%60) (dataset_origin)_
payer_id           |  NVARCHAR(256) | _FOREIGN KEY REFERENCES [tb_payers](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_payers%60) (id)_
payer_dso           | NVARCHAR(256) | _FOREIGN KEY REFERENCES [tb_payers](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_payers%60) (dataset_origin)_
encounterclass       |NVARCHAR(256)| DEFAULT NULL
code                 |NVARCHAR(256) |DEFAULT NULL 
description          |NVARCHAR(256) |DEFAULT NULL 
base_encounter_cost  |NUMERIC(10, 2)| DEFAULT NULL 
total_claim_cost     |NUMERIC(10, 2) |DEFAULT NULL 
payer_coverage       |NUMERIC(10, 2) |DEFAULT NULL 
reasoncode           |NVARCHAR(256) |DEFAULT NULL
reasondescription    |NVARCHAR(256) |DEFAULT NULL, 
dataset_origin       |NVARCHAR(256)| **PRIMARY KEY**