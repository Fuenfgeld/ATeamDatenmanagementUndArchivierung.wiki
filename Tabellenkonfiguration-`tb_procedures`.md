tb_procedures 
  ( 
     date              TIMESTAMP, 
     patient_id        NVARCHAR(256), 
     patient_dso       NVARCHAR(256), 
     encounter_id      NVARCHAR(256), 
     encounter_dso     NVARCHAR(256), 
     code              NVARCHAR(256), 
     description       NVARCHAR(256) DEFAULT NULL, 
     base_cost         NUMERIC(10, 2) DEFAULT NULL, 
     reasoncode        NVARCHAR(256) DEFAULT NULL, 
     reasondescription NVARCHAR(256) DEFAULT NULL, 
     dataset_origin    NVARCHAR(256), 
     PRIMARY KEY (date, patient_id, patient_dso, encounter_id, encounter_dso, code, dataset_origin), 
     FOREIGN KEY (patient_id, patient_dso) REFERENCES tb_patients(id, dataset_origin), 
     FOREIGN KEY (encounter_id, encounter_dso) REFERENCES tb_encounters (id, dataset_origin) 
  );