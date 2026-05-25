University Student Performance & Attendance Analytics System using Informatica IICS

Project Overview
The project is an end-to-end ETL and analytics solution built using Informatica Intelligent 
Cloud Services (IICS), Oracle Database, and Power BI.
The system extracts student-related data from the source Oracle schema , performs ETL 
transformations using Informatica IICS, loads transformed data into the target Oracle schema 
(`STAGE`), and visualizes analytics through Power BI dashboards.

Architecture
Oracle (Source)
 ↓
Informatica IICS ETL
 ↓
Mappings + Mapping Tasks
 ↓
Taskflow Automation
 ↓
Oracle STAGE (Target)
 ↓
Power BI Dashboard

Technologies Used
- Informatica Intelligent Cloud Services (IICS)
- Oracle Database
- Power BI
- SQL
  
Core Domain Tables

Source Tables
- STUDENT
- ATTENDANCE
- EXAMINATION
- COURSE
- ACADEMIC_ALERT
- 
Target Tables
- STUDENT
- ATTENDANCE
- EXAMINATION
- COURSE
- ACADEMIC_ALERT
- STUDENT_PERFORMANCE
- STUDENT_ALL_DATA

Informatica Mappings

Mapping Name :
M_STUDENT_LOAD 
M_ATTENDANCE_LOAD 
M_EXAMINATION_LOAD 
M_COURSE_LOAD 
M_ACADEMIC_ALERT_LOAD 
M_AGG_STUDENT_PERFORMANCE 
M_UNION_STUDENT_DATA

Transformations Used

Expression Transformation
Used for:
- Uppercase conversion
- Status derivation
- Calculated fields
  
Filter Transformation
Used for:
- Attendance validation
- Marks validation
- Invalid record rejection
  
Lookup Transformation
Used for:
- Student reference validation
- Referential integrity checking
  
Aggregator Transformation
Used for:
- Average marks calculation
  
Union Transformation
Used for:
- Combining attendance and examination analytics
  
Incremental Loading
Implemented using parameterized source filtering: sql
STUDENT_ID > $$LAST_STUDENT_ID
