tb_encounters 
  ( 
     id                   NVARCHAR(256), 
     start                TIMESTAMP DEFAULT NULL, 
     stop                 TIMESTAMP DEFAULT NULL, 
     patient_id           NVARCHAR(256), 
     patient_dso          NVARCHAR(256), 
     organization_id      NVARCHAR(256), 
     organization_dso     NVARCHAR(256), 
     provider_id          NVARCHAR(256), 
     provider_dso         NVARCHAR(256), 
     payer_id             NVARCHAR(256), 
     payer_dso            NVARCHAR(256), 
     encounterclass       NVARCHAR(256) DEFAULT NULL, 
     code                 NVARCHAR(256) DEFAULT NULL, 
     description          NVARCHAR(256) DEFAULT NULL, 
     base_encounter_cost  NUMERIC(10, 2) DEFAULT NULL, 
     total_claim_cost     NUMERIC(10, 2) DEFAULT NULL, 
     payer_coverage       NUMERIC(10, 2) DEFAULT NULL, 
     reasoncode           NVARCHAR(256) DEFAULT NULL, 
     reasondescription    NVARCHAR(256) DEFAULT NULL, 
     dataset_origin       NVARCHAR(256), 
     PRIMARY KEY (id, dataset_origin), 
     FOREIGN KEY (patient_id, patient_dso) REFERENCES tb_patients(id, dataset_origin), 
     FOREIGN KEY (organization_id, organization_dso) REFERENCES tb_organizations(id, dataset_origin), 
     FOREIGN KEY (provider_id, provider_dso) REFERENCES tb_providers(id, dataset_origin) 
     FOREIGN KEY (payer_id, payer_dso) REFERENCES tb_payers(id, dataset_origin) 
  );