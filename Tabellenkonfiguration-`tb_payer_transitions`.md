# Tabellenkonfiguration `tb_payer_transitions`

Spaltenname | Datentyp | Eigenschaften
------ | ------ | ------
patient_id|     NVARCHAR(256)|**PRIMARY KEY**, _FOREIGN KEY REFERENCES [tb_patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_patients%60) (id)_
patient_dso|    NVARCHAR(256)| **PRIMARY KEY**, _FOREIGN KEY REFERENCES [tb_patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_patients%60) (dataset_origin)_
start_year  |   INT|**PRIMARY KEY**
end_year     |  INT| **PRIMARY KEY**
payer_id      | NVARCHAR(256)| _FOREIGN KEY REFERENCES [tb_payers](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_payers%60) (id)_
payer_dso      |NVARCHAR(256)| _FOREIGN KEY REFERENCES [tb_payers](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_payers%60) (dataset_origin)_
ownership      |NVARCHAR(256)| DEFAULT NULL, 
dataset_origin |NVARCHAR(256)| **PRIMARY KEY**