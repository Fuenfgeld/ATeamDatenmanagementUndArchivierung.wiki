# Implementation of the database

The SQL code to create the database is developed as platform-independent as possible. Therefore, datatypes are preferably chosen after the ISO/IEC 9075:2016 SQL standard where applicable and the use of simplified datatypes specific for SQLite is renounced.
Furthermore an implementation of indexes for each table is renounced in accordance with the standard (usually the database management system is creating and optimizing indexes automatically based on the contraints and data structure).

## SQL Code
The SQL script to create the tables and constraints as shown below can be found here: [`create_statements_source_db.sql`](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/create_statements_source_db.sql)

## Overview on datatypes and constraints
To ensure that all data from the .csv files of the different disease datasets can be inserted into the database, we take two measures:
1. Introduction of the attribute DATASET_ORIGIN to ensure that data can be traced back to the originating disease dataset.
2. Non-conservative primary keys including various attributes where no 'Id' attribute is specified.

### **Entity-relationship model in an UML-like notation** 
_Primary keys are printed bold, foreign keys are printed italic_

![](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/ER_model_of_source_data.svg)

## Detailed information on the database tables
Learn more about the database tables by clicking the respective link:
- careplans
- conditions
- devices
- disease
- encounters
- imaging_studies
- immunizations
- medications
- organizations
- patients
- payer_transitions
- payers
- procedures
- providers
- supplies

[Jump back to the data management plan.](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Datenmanagementplan)