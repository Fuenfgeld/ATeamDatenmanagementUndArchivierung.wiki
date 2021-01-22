# Implementation of the database

The SQL code to create the database is developed as platform-independent as possible. Therefore, datatypes are preferably chosen after the ISO/IEC 9075:2016 SQL standard where applicable and the use of simplified datatypes specific for SQLite is renounced.
Furthermore an implementation of indexes for each table is renounced in accordance with the standard (usually the database management system is creating and optimizing indexes automatically based on the contraints and data structure).
For documentation purposes the tables in the source database have the prefix tb_, which stands for 'table'. This allows to use the original tablenames in another database with a differnet prefix when useful while having a unique tablename in the data documentation. 

## SQL Code
The SQL script to create the tables and constraints as shown below can be found here: [`create_statements_source_db.sql`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/create_statements_source_db.sql)

## Overview on datatypes and constraints
To ensure that all data from the .csv files of the different disease datasets can be inserted into the database, we take several measures:
1. Introduction of the attribute DATASET_ORIGIN to ensure that data can be traced back to the originating disease dataset.
2. Non-conservative primary keys including various attributes where no 'Id' attribute is specified.
3. Introduction of an Id column for the observations and supplies data using an AUTO_INCREMENT function while inserting the data. This measure is needed, because the tables contain duplicate rows over all attributes in the allergy and the COVID-19 datasets and therefore interfere with the PRIMARY KEY constraint.

### **Entity-relationship model in an UML-like notation** 
Primary keys are printed **bold**, foreign keys are printed _italic_

![](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/ER_model_of_source_data.svg)

## Detailed information on the database tables
Learn more about the database tables by clicking the respective link:
- [tb_careplans](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_careplans)
- [tb_conditions](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_conditions)
- [tb_devices](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_devices)
- [tb_disease](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_disease)
- [tb_encounters](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_encounters)
- [tb_imaging_studies](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_imaging_studies)
- [tb_immunizations](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_immunizations)
- [tb_medications](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_medications)
- [tb_organizations](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_organizations)
- [tb_patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_patients)
- [tb_payer_transitions](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_payer_transitions)
- [tb_payers](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_payers)
- [tb_procedures](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_procedures)
- [tb_providers](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_providers)
- [tb_supplies](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Model-of-Source-Data---tb_careplans)

### [Jump back to the Data Management Plan.](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenmanagementplan)