tb_payer_transitions 
  ( 
     patient_id     NVARCHAR(256), 
     patient_dso    NVARCHAR(256), 
     start_year     INT, 
     end_year       INT, 
     payer_id       NVARCHAR(256), 
     payer_dso      NVARCHAR(256), 
     ownership      NVARCHAR(256) DEFAULT NULL, 
     dataset_origin NVARCHAR(256), 
     PRIMARY KEY (patient_id, patient_dso, start_year, end_year, dataset_origin), 
     FOREIGN KEY (patient_id, patient_dso) REFERENCES tb_patients(id, dataset_origin), 
     FOREIGN KEY (payer_id, payer_dso) REFERENCES tb_payers(id, dataset_origin) 
  );