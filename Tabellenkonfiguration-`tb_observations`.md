tb_observations 
  ( 
     Id             INTEGER PRIMARY KEY AUTOINCREMENT,        
     date           TIMESTAMP, 
     patient_id     NVARCHAR(256), 
     patient_dso    NVARCHAR(256), 
     encounter_id   NVARCHAR(256), 
     encounter_dso  NVARCHAR(256), 
     code           NVARCHAR(256), 
     description    NVARCHAR(256) DEFAULT NULL, 
     value          NVARCHAR(256), 
     units          NVARCHAR(256) DEFAULT NULL, 
     type           NVARCHAR(256) DEFAULT NULL, 
     dataset_origin NVARCHAR(256),
     FOREIGN KEY (patient_id, patient_dso) REFERENCES tb_patients(id, dataset_origin), 
     FOREIGN KEY (encounter_id, encounter_dso) REFERENCES tb_encounters (id, dataset_origin) 
  );