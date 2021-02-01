tb_imaging_studies 
  ( 
     id                   NVARCHAR(256), 
     date                 DATE DEFAULT NULL, 
     patient_id           NVARCHAR(256), 
     patient_dso          NVARCHAR(256), 
     encounter_id         NVARCHAR(256), 
     encounter_dso        NVARCHAR(256), 
     bodysite_code        NVARCHAR(256) DEFAULT NULL, 
     bodysite_description NVARCHAR(256) DEFAULT NULL, 
     modality_code        CHAR(2) DEFAULT NULL, 
     modality_description NVARCHAR(256) DEFAULT NULL, 
     sop_code             NVARCHAR(256) DEFAULT NULL, 
     sop_description      NVARCHAR(256) DEFAULT NULL, 
     dataset_origin       NVARCHAR(256), 
     PRIMARY KEY (id, dataset_origin), 
     FOREIGN KEY (patient_id, patient_dso) REFERENCES tb_patients(id, dataset_origin), 
     FOREIGN KEY (encounter_id, encounter_dso) REFERENCES tb_encounters (id, dataset_origin) 