# Tabellenkonfiguration `tb_payer_transitions`

Spaltenname | Datentyp | Eigenschaften
------ | ------ | ------
patient_id|     NVARCHAR(256)|**PRIMARY KEY**, _FOREIGN KEY REFERENCES tb_patients (id)_
patient_dso|    NVARCHAR(256)| **PRIMARY KEY**, _FOREIGN KEY REFERENCES tb_patients (dataset_origin)_
start_year  |   INT|**PRIMARY KEY**
end_year     |  INT| **PRIMARY KEY**
payer_id      | NVARCHAR(256)| _FOREIGN KEY REFERENCES tb_payers (id)_
payer_dso      |NVARCHAR(256)| _FOREIGN KEY REFERENCES tb_payers (dataset_origin)_
ownership      |NVARCHAR(256)| DEFAULT NULL, 
dataset_origin |NVARCHAR(256)| **PRIMARY KEY**