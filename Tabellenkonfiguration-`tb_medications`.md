tb_medications 
  ( 
     start             TIMESTAMP, 
     stop              TIMESTAMP, 
     patient_id        NVARCHAR(256), 
     patient_dso       NVARCHAR(256), 
     payer_id          NVARCHAR(256), 
     payer_dso         NVARCHAR(256), 
     encounter_id      NVARCHAR(256), 
     encounter_dso     NVARCHAR(256), 
     code              NVARCHAR(256), 
     description       VARCHAR(256) DEFAULT NULL, 
     base_cost         NUMERIC(10, 2) DEFAULT NULL, 
     payer_coverage    NUMERIC(10, 2) DEFAULT NULL, 
     dispenses         INT DEFAULT NULL, 
     totalcost         NUMERIC(10, 2) DEFAULT NULL, 
     reasoncode        NVARCHAR(256) DEFAULT NULL, 
     reasondescription NVARCHAR(256) DEFAULT NULL, 
     dataset_origin    NVARCHAR(256), 
     PRIMARY KEY (start, stop, patient_id, patient_dso, encounter_id, encounter_dso, code, dataset_origin), 
     FOREIGN KEY (patient_id, patient_dso) REFERENCES tb_patients(id, dataset_origin), 
     FOREIGN KEY (payer_id, payer_dso) REFERENCES tb_payers(id, dataset_origin), 
     FOREIGN KEY (encounter_id, encounter_dso) REFERENCES tb_encounters (id, dataset_origin) 
  );