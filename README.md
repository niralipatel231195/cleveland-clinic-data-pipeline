# Cleveland Clinic Healthcare Data Engineering Project

## Project Context

### Internship Project

This project was completed as part of my Data Engineering internship, where I worked on building an end-to-end healthcare data pipeline and automated reporting workflow using PySpark, PostgreSQL, and AWS services. The project was divided into two main tasks:

### Task 1: ETL Pipeline Development

Healthcare datasets in CSV format were extracted, validated, transformed, and loaded into PostgreSQL tables using PySpark.

### Task 2: Automated Healthcare Report Generation

AWS services were used to automate report generation for healthcare analytics including patient visits, revenue, and common diagnoses.

---

## Project Components

### Task 1 – ETL Pipeline using PySpark and PostgreSQL

**Pipeline Flow:**

CSV Files → PySpark Extraction → Data Validation → Data Transformation → PostgreSQL Loading → Analysis

### Activities Performed

* Data extraction from healthcare CSV files
* Data cleaning and preprocessing
* Schema standardization
* Datatype corrections
* Null value validation
* Reusable ETL functions
* PostgreSQL integration
* Healthcare data analysis

### Datasets Used

* Branch Data
* Patient Data
* Doctor Data
* Appointment Data
* Billing Data
* Surgeries Data
* Prescription Data
* Lab Report Data

### Technologies Used

**Programming Language**

* Python

**Framework**

* PySpark

**Database**

* PostgreSQL

**Libraries**

* pyspark.sql
* pyspark.sql.functions

**Tools**

* Jupyter Notebook
* pgAdmin
* JDBC Driver

---

## Task 2 – Automated Report Generation using AWS

### AWS Pipeline Flow

Raw Data (S3) → AWS Glue → Processed Data (S3) → Athena → EventBridge → Lambda → Reports

### AWS Services Used

* Amazon S3
* AWS Glue
* Amazon Athena
* AWS Lambda
* Amazon EventBridge

### Report Features

Generated healthcare reports include:

* Total Patient Visits
* Total Revenue
* Top Diagnoses
* Report Generation Timestamp

### Automation Process

1. Healthcare datasets stored in Amazon S3
2. AWS Glue processes and transforms datasets
3. Athena performs analytical queries
4. Lambda generates reports
5. EventBridge triggers scheduled execution
6. Reports stored in S3

---

## Project Structure

```text
Task1_ETL_PostgreSQL.docx
Task2_AWS_Report_Automation.docx

ETL_Files/
│── healthcare_etl_pipeline.ipynb
│── aws_healthcare_etl_pipeline.ipynb

Report_Automation/
│── lambda_function.py
│── sample_daily_report.txt

Screenshots/
│── Architecture
│── S3
│── Glue
│── Athena
│── Lambda
│── EventBridge
│── IAM
```

---

## Project Outcomes

* Built ETL pipeline using PySpark
* Loaded transformed data into PostgreSQL
* Implemented healthcare analytics
* Processed cloud datasets using AWS services
* Generated automated reports
* Configured serverless scheduling workflow
* Implemented end-to-end healthcare reporting pipeline

---

## Author

Project developed as part of the Cleveland Clinic Healthcare Data Engineering Project.
