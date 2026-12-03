# Hospital-Patient-Flow-Billing-Analytics

**An End-to-End Healthcare Data Engineering Project using Databricks, PySpark, Delta Lake, Lakeflow Spark Declarative Pipelines, and Databricks AI/BI Dashboards.**

![Databricks](https://img.shields.io/badge/Platform-Databricks-orange)
![PySpark](https://img.shields.io/badge/Processing-PySpark-blue)
![Delta Lake](https://img.shields.io/badge/Storage-Delta%20Lake-4B8BBE)
![Medallion Architecture](https://img.shields.io/badge/Architecture-Medallion-purple)
![Healthcare](https://img.shields.io/badge/Domain-Healthcare-green)

## 1. Project Overview

Hospital Patient Flow & Billing Analytics is an end-to-end data engineering project designed to transform raw hospital operational data into reliable, structured, and business-ready insights.

The project uses four synthetic CSV datasets covering patients, appointments, admissions, and billing information from a multi-branch hospital group operating in Pune, Mumbai, and Bengaluru.

Using the Databricks Lakehouse platform, the solution ingests raw data, performs data cleansing and validation, separates valid and rejected records, builds analytical Gold tables, orchestrates pipeline execution, and presents business insights through Databricks AI/BI Dashboards.

**Project Domain:** Healthcare Analytics  
**Project Type:** End-to-End Data Engineering  
**Data Period:** January – June 2026

## 2. Business Problem

Hospitals maintain patient, appointment, admission, and billing information in separate files. Managing these datasets independently makes it difficult for hospital administrators to monitor operational performance and financial activities.

The major challenges addressed in this project are:

- Identifying appointment delays and patient waiting times.
- Monitoring appointment completion and no-show rates.
- Understanding doctor workload and consultation duration.
- Tracking hospital admissions and bed utilization.
- Monitoring total billing, insurance coverage, patient payments, and outstanding amounts.
- Identifying data-quality issues that affect reporting accuracy.

## 3. Project Objectives

- Ingest multiple CSV datasets into Databricks.
- Implement Medallion Architecture (Bronze, Silver, and Gold).
- Perform data cleansing, transformation, and validation using PySpark.
- Identify duplicate, missing, and invalid records.
- Maintain separate tables for valid and rejected records.
- Create business-level analytical tables.
- Automate pipeline execution using Databricks Workflows.
- Develop interactive dashboards for hospital performance monitoring.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Lakehouse platform |
| Python | Programming language |
| PySpark | Data processing and transformation |
| Delta Lake | Data storage |
| Auto Loader | Automated file ingestion |
| Lakeflow Spark Declarative Pipelines | Data pipeline development |
| Medallion Architecture | Layered data architecture |
| Databricks Workflows | Pipeline orchestration |
| Databricks AI/BI Dashboard | Data visualization and reporting |

## 5. Source Datasets

The project uses four synthetic CSV datasets.

| Dataset | Records | Description |
|---|---:|---|
| Patients | 606 | Patient master information |
| Appointments | 3,008 | Appointment and consultation details |
| Admissions | 704 | Inpatient admission and bed information |
| Billing | 2,800 | Hospital billing and payment details |

The datasets are connected using patient, appointment, and admission identifiers to support integrated analysis.

## 6. Solution Architecture

The project follows the Medallion Architecture, where data passes through three layers.

### Bronze Layer – Raw Data Ingestion

The Bronze layer stores raw source data.

- Ingested four CSV files using Databricks Auto Loader (`cloudFiles`).
- Preserved original source values.
- Maintained source columns as strings.
- Added ingestion timestamp and source file metadata.
- Stored the ingested records as Delta tables.

**Bronze Tables:**
- `bronze_patients`
- `bronze_appointments`
- `bronze_admissions`
- `bronze_billing`

### Silver Layer – Data Cleaning and Validation

The Silver layer prepares clean and reliable data for analytics.

Major transformations include:

- Handling missing and blank values.
- Standardizing text formats.
- Converting columns into appropriate data types.
- Validating dates and timestamps.
- Identifying duplicate records.
- Checking required identifiers and business rules.
- Separating valid and rejected records.
- Maintaining validation reasons for rejected records.

**Valid Tables:**
- `silver_patients`
- `silver_appointments`
- `silver_admissions`
- `silver_billing`

**Rejected Tables:**
- `silver_patients_rejected`
- `silver_appointments_rejected`
- `silver_admissions_rejected`
- `silver_billing_rejected`

### Gold Layer – Business Analytics

The Gold layer contains aggregated and business-ready data for dashboard development.

Four analytical tables were created:

| Gold Table | Purpose |
|---|---|
| `gold_appointment_performance` | Appointment trends, waiting time, delays, and no-show analysis |
| `gold_doctor_workload` | Doctor workload and consultation performance |
| `gold_bed_utilization` | Admissions, distinct beds used, and length of stay |
| `gold_billing_summary` | Billing, insurance coverage, collections, and outstanding amounts |

## 7. Data Pipeline and Orchestration

### Lakeflow Spark Declarative Pipelines

Implemented a Lakeflow Spark Declarative Pipeline to manage Bronze, Silver, and Gold data transformations.

The pipeline uses declarative dataset definitions to manage dependencies and execute the required transformations.

### Databricks Workflows

Created a Databricks Workflow named:

`healthcare_analytics_workflow`

It is used to orchestrate pipeline execution. An optional validation notebook can be configured as a dependent task to verify the pipeline output after successful execution.

## 8. Dashboard Development

Developed a Databricks AI/BI Dashboard with three major analytical sections.

### Dashboard 1 – Appointment Experience

Focuses on patient appointment performance and waiting experience.

**Key KPIs:**
- Total Appointments
- Completed Appointments
- No-Show Rate
- Average Waiting Time

**Visualizations:**
- Daily Appointment Trends
- Appointment Status Distribution
- No-Show Rate by Department
- Average Waiting Time by Branch

### Dashboard 2 – Doctors and Bed Utilization

Focuses on doctor workload and inpatient operational performance.

**Key KPIs:**
- Total Doctors
- Average Consultation Duration
- Total Admissions
- Average Length of Stay

**Visualizations:**
- Doctor Workload Analysis
- Completion Rate by Department
- Admissions by Ward Type
- Average Length of Stay by Ward Type

### Dashboard 3 – Billing and Collections

Focuses on hospital revenue and payment performance.

**Key KPIs:**
- Total Billed Amount
- Insurance Covered Amount
- Patient Paid Amount
- Outstanding Amount
- Collection Rate

**Visualizations:**
- Billing Trends
- Billing by Bill Type
- Outstanding Amount by Branch
- Collection Rate by Insurance Type

## 9. Data Quality and Validation

Implemented validation rules to improve data reliability.

Major checks include:

- Missing mandatory identifiers.
- Duplicate business keys.
- Invalid dates and timestamps.
- Incorrect consultation time sequences.
- Invalid admission and discharge dates.
- Negative billing and payment amounts.
- Insurance and patient payment exceeding the total bill.
- Invalid status values.

Rejected records are stored separately with validation reasons to support data-quality monitoring and investigation.

## 10. Project Validation Results

The following results are documented for the supplied datasets.

| Dataset | Bronze Records | Valid Records | Rejected Records |
|---|---:|---:|---:|
| Patients | 606 | 583 | 23 |
| Appointments | 3,008 | 2,958 | 50 |
| Admissions | 704 | 676 | 28 |
| Billing | 2,800 | 2,757 | 43 |

**Gold Layer Validation:**

- 2,958 appointments represented in appointment performance analytics.
- 36 doctors represented in doctor workload analytics.
- 676 admissions represented in bed utilization analytics.
- Total billed amount reconciled to 42,389,839.91.

## 11. Key Business Insights

The dashboard provides insights into:

- Appointment waiting time and delays across hospital branches.
- Departments with higher appointment no-show rates.
- Distribution of workload among doctors.
- Hospital admissions and patient length of stay.
- Billing performance across different bill types.
- Outstanding payments and collection performance.
- Insurance-wise collection efficiency.

These insights help hospital management understand operational performance and identify areas requiring attention.

## 12. Repository Structure

```text
hospital-patient-flow-billing-analytics/
│
├── README.md
│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── source_data_profiling.py
│   └── healthcare_validation.py
│
├── pipeline/
│   └── hospital_analytics_pipeline.py
│
├── screenshots/
│   ├── appointment-experience.png
│   ├── doctors-and-bed-use.png
│   └── billing-and-collections.png
│
└── docs/
    └── project-documentation.pdf
```

*Note: Update the folder and file names according to the actual files uploaded to your GitHub repository.*

## 13. How to Run the Project

1. Clone or download the repository.
2. Prepare the four source CSV datasets.
3. Open your Databricks workspace.
4. Create the `healthcare` catalog.
5. Create the required schemas and landing Volume.
6. Upload the four CSV files into the landing Volume.
7. Create a Lakeflow Spark Declarative Pipeline using the Python source file.
8. Configure the target catalog as `healthcare` and schema as `default`.
9. Execute the pipeline in triggered mode.
10. Validate the Bronze, Silver, rejected, and Gold tables.
11. Configure and execute the Databricks Workflow.
12. Connect the Gold tables to the Databricks AI/BI Dashboard.

## 14. Assumptions and Limitations

- The project uses synthetic hospital data for demonstration purposes.
- The source datasets cover January to June 2026.
- Bed capacity information is not available; therefore, the project measures distinct beds used and length of stay rather than actual bed occupancy percentage.
- The ingestion process assumes files are appended to the landing location.
- Real patient data would require appropriate data masking, access controls, and governance.
- Predictive analytics and real-time streaming are outside the current project scope.

## 15. Future Enhancements

- Implement actual bed occupancy analysis using bed capacity information.
- Introduce automated data-quality monitoring.
- Extend dashboard filtering and drill-down capabilities.
- Implement appointment no-show prediction.
- Explore predictive analytics for hospital resource planning.
- Integrate real-time hospital operational data.

**Project: Hospital Patient Flow & Billing Analytics**

*Transforming hospital operational data into meaningful business insights through data engineering and analytics.*
