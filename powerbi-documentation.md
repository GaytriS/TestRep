# Power BI Solution Documentation
Last updated: 2026-12-08 | Owner: Nexer

## Table of Contents
1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Semantic Model 1: <BrainChild data>](#3-semantic-model-1-name)
4. [Semantic Model 2: <BrainChild open layer data>](#4-semantic-model-2-name)
5. [Reports](#5-reports)
6. [Security and Governance](#6-security-and-governance)
7. [Deployment and Operations](#7-deployment-and-operations)
8. [Known Issues and Limitations](#8-known-issues-and-limitations)
9. [Changelog](#9-changelog)


## 1. Overview

### 1.1 Purpose
Researchers in pediatric cancer currently work with fragmented data sources (BTB, SBCR, and GMS) and lack tools to combine molecular markers with clinical variables through flexible, combinatorial filtering. BrainChild project aims to address this challenge by providing a harmonized semantic layer that enables researchers to explore, combine, and analyze data across these sources more efficiently. It serves researchers assessing BrainChild cohort data, patient families, journalists, policymakers, students, and the general public interested in childhood cancer in Sweden.

### 1.2 Scope
The project will deliver two semantic models and two Power BI reports:
- **Internal semantic model** – Cohort Explorer: Provides patient-level data for authorized research users, enabling flexible cohort exploration, filtering, saving, and comparison through Power BI slicers.
- **Open aggregated semantic model** – Open Report: Provides restricted, aggregated data for public access, with no patient-level information exposed. The open layer is secured in the Microsoft Fabric backend. Only aggregated statistics for groups with n > 5 are displayed. Patient-level data never reaches Power BI in the open reporting layer.

## 2. Architecture
### 2.1 Overview
Both semantic models are built in the **BrainChild-Orange workspace** using the Direct Lake storage mode and currently contain synthetic data.
- **BrainChild data**: Built on the **1h_gold** Lakehouse gold layer, providing patient-level data from all sources for Cohort Explorer.
- **BrainChild Open layer data**: Built on **1h_open_cube**, an aggregated data layer, providing restricted, non-patient-level data for the public Power BI report.
The open layer ensures that only aggregated statistics for groups with n > 5 are available, with restrictions enforced in the Microsoft Fabric backend.

### 2.2 Data flow
flowchart LR
    A["IH_gold Lakehouse<br/>Gold Delta tables<br/>Patient-level data"] --> B["BrainChild Internal<br/>BrainChild data<br/>Direct Lake"]
    C["IH_open_cube<br/>Aggregated data layer<br/>n > 5"] --> D["BrainChild Open<br/>Aggregated data<br/>Direct Lake"]
    B --> E["Power BI Report<br/>Cohort Explorer"]
    D --> F["Power BI Report<br/>Open Report"]

    classDef node fill:#ffffff,stroke:#333333,color:#000000,stroke-width:1.5px
    class A,B,C,D,E,F node
    linkStyle default stroke:#666666,stroke-width:1.5px

    
### 2.3 Why Direct Lake
No data import or scheduled refresh copy of the data; the model reads Delta tables in OneLake.
- Good performance on large data volumes.
- Data changes appear after the model is refreshed (framing), which is much faster than a full import.

### 2.4 Related documentation
- End-to-end architecture: [link to existing backend architecture doc]

## 3. Semantic Model: BrainChild data
  ### 3.1 Purpose and consumers
Provide a harmonized semantic layer with patient-level clinical and molecular data, enabling flexible cohort exploration, filtering, saving, and comparison in Cohort Explorer. The consumers are authorized pediatric cancer researchers and doctors evaluating BrainChild cohort data for research purposes.

### 3.2 Source and storage mode
| Item | Value |
|---|---|
| Workspace | Brainchild-Orange|
| Source Lakehouse/Warehouse | 1h_gold (see backend docs) |
| Storage mode | Direct Lake on lakehouse |

### 3.3 Tables
| Table | Type (fact/dimension) | Description |
|---|---|---|---|
| bi_aptient| Dimension | Patient Dimension: One row per patient record in the Gold layer, containing the question-related variables and their corresponding statuses. |
| bi_date | Dimension | Date Dimension: One row per calendar day. The diagnosis date is used as the active relationship for filtering. |
| bi_release | Dimension | Gold Build Metadata: One row identifying the Gold build used by the report, including build ID, build timestamp, layout, profile, digest, labels, and the timestamp of the BI step. |
| gold_clinical_finding | fact | Clinical Findings: One row per included current record in Silver clinical_finding, filtered by bi_patient. Covers pre- or postoperative status, complications, and techniques. |
| gold_condition | fact | Diagnoses and Tumour Events: One row per included current record in Silver condition, filtered by bi_patient. |
| gold_drug_administration | fact | Chemotherapy: Represented either by individual drug records or as a yes/no indicator, depending on the registry. One row per included current record in Silver drug_administration, filtered by bi_patient. |
| gold_episode | fact | Treatment Episodes: One row per included current record in Silver episode, filtered by bi_patient. Enables analysis of treatment episodes within selected patient cohorts. |
| gold_family_predisposition | fact | Family History and Genetic Predisposition: One row per included current record in Silver family_predisposition, filtered by bi_patient. Captures reported family history and hereditary predisposition information. |
| gold_followup_event | fact | Reported Follow-up Events: One row per included current record in Silver followup_event, filtered by bi_patient. Enables analysis of reported follow-up events within selected patient cohorts. |
| gold_genomic_marker | fact | Tested Genomic Markers: One row per included current record in Silver genomic_marker, filtered by bi_patient. Includes tested molecular markers such as MYCN and ALK, enabling exploration of genomic profiles across selected patient cohorts. |
| gold_measurement | fact | Measurements: One row per included current record in Silver measurement, filtered by bi_patient. Includes numerical or coded measurements such as height, weight, treatment response, and tumour markers. Enables analysis of patient measurements across selected cohorts. |
| gold_orange_gene_event | fact | ORANGE Genomic Variants and Events: Genomic findings and events at the analysis level, including SNVs and indels, copy-number alterations, and gene fusions. Covers both somatic and germline findings, with their corresponding origin recorded. |
| gold_orange_gene_expression | fact | ORANGE Gene Expression (Analysis Level): Gold representation of the Silver orange_gene_expression table, retaining all source columns, the patient linked to each analysis, and the is_patient_analysis indicator. |
| gold_orange_patient | fact | ORANGE patient level: One row per linked patient, containing values from the patient's selected analysis. |
| gold_orange_patient_signature | fact | ORANGE COSMIC Signatures (Patient Level): COSMIC signatures for each patient based on their selected analysis, including signature, etiology, and contribution proportion. Selecting a signature filters the central patient dimension. |
| gold_orange_variant | fact | ORANGE Variants (Analysis Level): Gold representation of the Silver orange_variant table, retaining all source columns, the patient linked to each analysis, and the is_patient_analysis indicator. |
| gold_orange_variant | fact | ORANGE Variants (Analysis Level): Gold representation of the Silver orange_variant table, retaining all source columns, the patient linked to each analysis, and the is_patient_analysis indicator. |
| gold_patient_cohort | fact | Patient Cohort: One row per included current patient record in Silver patient, including registry, primary diagnosis, diagnosis date, and age. |
| gold_tumor_stage | fact | Stages, Grades and Risk Groups: One row per included current record in Silver tumor_stage, filtered by bi_patient. Enables exploration of tumour stages, grades, and risk classifications across selected patient cohorts. |

### 3.4 Relationships

| # | From (many) | To (one) | Cardinality | Filter direction |
|---|---|---|---|---|
| 1 | bi_patient[diagnosis_date] | bi_date[date] | Many-to-one | Single |
| 2 | gold_drug_administration[patient_key] | bi_patient[patient_key] | Many-to-one | Both |
| 3 | gold_episode[patient_key] | bi_patient[patient_key] | Many-to-one | Both |
| 4 | gold_genomic_marker[patient_key] | bi_patient[patient_key] | Many-to-one | Both |
| 5 | gold_tumor_stage[patient_key] | bi_patient[patient_key] | Many-to-one | Both |
| 6 | gold_clinical_finding[patient_key] | bi_patient[patient_key] | Many-to-one | Both |
| 7 | gold_condition[patient_key] | bi_patient[patient_key] | Many-to-one | Both |
| 8 | gold_family_predisposition[patient_key] | bi_patient[patient_key] | Many-to-one | Both |
| 9 | gold_measurement[patient_key] | bi_patient[patient_key] | Many-to-one | Both |
| 10 | bi_patient[patient_key] | gold_patient_cohort[patient_key] | One-to-one | Both |
| 11 | gold_orange_gene_event[patient_key] | bi_patient[patient_key] | Many-to-one | Both |
| 12 | gold_orange_gene_expression[patient_key] | bi_patient[patient_key] | Many-to-one | Single |
| 13 | gold_orange_patient_signature[patient_key] | bi_patient[patient_key] | Many-to-one | Both |
| 14 | gold_orange_variant[patient_key] | bi_patient[patient_key] | Many-to-one | Both |
| 15 | bi_patient[age_at_diagnosis] | 'Age band'[Age band] | Many-to-one | Single |
| 16 | gold_orange_patient[patient_key] | bi_patient[patient_key] | Many-to-one | Both |
| 17 | gold_followup_event[patient_key] | bi_patient[patient_key] | Many-to-one | Both |

### 3.4.1 Why bidirectional filtering is used

Patient count measures are calculated on `bi_patient`, but users filter using
attributes in the fact tables (for example tumour stage, drug administration,
genomic markers). Bidirectional filtering lets a selection on a fact table
reduce the set of patients in `bi_patient`, so the patient count reflects the
filtered population.

### 3.5 Measures
| Measure | Description |
|---|---|
| Number of patients | Distinct count of `bi_patient[patient_key]`. The main patient count used in visuals. |
| % totalt patients | Rows in `bi_patient` under the current filters divided by all patients (`ALL`). Shows the share of the total population. |
| Number of hospitals | Distinct count of `gold_episode[treating_hospital]`, blanks ignored. |
| Age Q1 (years) | 25th percentile of age at diagnosis, rounded to whole years. |
| Age Q3 (years) | 75th percentile of age at diagnosis. |
| Age spread text IQR | Text such as "IQR 55–72". Shows "Too few patients" if fewer than 2 patients. |
| Median age (years) | Median age at diagnosis, formatted as text, e.g. "64 years". |
| Min Age| Lowest age at diagnosis across all patients (`REMOVEFILTERS`, so unaffected by slicers). Used for age band calculation. |
| Max Age| Highest age at diagnosis across all patients (`REMOVEFILTERS`, so unaffected by slicers). Used for age band calculation. |
| Follow-up days | Days from earliest diagnosis date to latest follow-up date in the current selection. |
| Follow-up time | Follow-up days shown as text, e.g. "3 y 4 m". |
| Median followup time (months) | Median months between diagnosis and latest follow-up per patient, shown as text. |
| Follow-up Q1 | 25th of `time_days` converted to years (÷ 365.25). |
| Follow-up Q3 | 75th percentile of `time_days` converted to years (÷ 365.75). |
| Follow-up spread text IQR | Text versions of the above ("IQR x–y"), with "Too few patients" when fewer than 2. |
| KM_Survival | Kaplan-Meier survival probability at the selected month: product of (1 − events/at risk) for all event months up to that time. Returns 100% if there are no events yet. |
| KM_Greenwood | Greenwood variance sum of d / (n × (n − d)), used for confidence intervals. |
| KM_CI_Lower  | 95% confidence interval: survival - 1.96 × survival × standard error, capped between 0 and 1. |
| KM_CI_Upper | 95% confidence interval: survival + 1.96 × survival × standard error, capped between 0 and 1. |
| KM_AtRisk | Number of patients still at risk (follow-up ≥ current month). Used for the risk table. |
| PFS_Event | 1 if the patient has a Death or Progression/relapse event, otherwise 0. |
| PFS_Months | Months from diagnosis to first event, or to latest follow-up if no event (censored). |
| PFS_Survival | Kaplan-Meier PFS probability at the selected time, calculated as exp(sum of ln(1 − d/n)). Blank beyond the longest follow-up. |
| PFS_Greenwood | Greenwood variance for PFS. |
| PFS_CI_Lower / PFS_CI_Upper | 95% confidence interval using the log-log transformation, which keeps the interval between 0 and 1. |
| PFS_N_at_risk | Patients with PFS time ≥ the selected risk time point. Used for the risk table. |
| How many interval Value | Band size selected in the `How many interval` parameter (default 1). |
| Parameter Value | Selected value of the `How many interval` parameter. |
| Age band Value | Start age of the selected row in the `Age band` table. |
| Band Label | Label such as "40-44". Only returned for rows that start a band (start minus Min Age is a multiple of the band size) and do not exceed Max Age. |
| Number of patients in each Band | Number of patients with age in [band start, band start + size). Uses `REMOVEFILTERS('Age band')` so the band table does not filter the count. Default band size is 5. |
| Category Rank stage | Dense rank of tumour stage by patient count, ignoring the diagnosis category filter. |
| Show Top Categories stage | Returns 1 if the category's rank is within the Top N selected (default 5), otherwise 0. Used as a visual-level filter. |
| Rank mutation | Rank of gene symbol by number of patients (`ALL` on gene_symbol). |
| Top N mutation  Value | Selected value in the `Top N mutation` parameter. |
| Show Top N mutation | Number of patients, but only for genes ranked within Top N (default 10). |
| Selected patient | patient_key when exactly one patient is selected (patient detail view). |
| Selected diagnosis date / Selected follow up date | Date for the selected patient, formatted yyyy-mm-dd. |
| Latest status | Latest follow-up status of the selected patient. |
| Last updated | Latest `gold_processed_at` from `bi_release`. Shows when gold data was last processed. |
| Active filters | Counts how many of about 25 filter fields are currently filtered. Used to show or hide "filters applied" indicators. |

### 3.3.1 Helper and parameter tables

These tables are not read from Delta tables in the Lakehouse. They are created in the model (calculated tables or manually entered parameter tables) and only support measures and visuals.

| Table | Type | Definition | Used by | Purpose |
|---|---|---|---|---|
| Age band | Calculated table | `GENERATESERIES(0, 20, 1)` | Band Label, Number of patients in each Band | Candidate band start values for the dynamic age band chart. Linked to `bi_patient[age_at_diagnosis]`. |
| How many interval | Parameter | GENERATESERIES(1, 5, 1) | How many interval Value, Parameter Value, band measures | Lets users choose the age band size. Default 1 (the band measure itself defaults to 5 if nothing is selected). |
| Top N stage | Parameter | GENERATESERIES(5, 20, 1) | Show Top Categories stage | Number of tumour stage categories to show. Default 5. |
| Top N mutation | Parameter |GENERATESERIES(1, 50, 1) | Top N mutation Value, Show Top N mutation | Number of genes to show. Default 10. |
| KM_Times | Delta table (Lakehouse, Spark SQL) | `SELECT DISTINCT FLOOR(time_days / 30.4375) AS Time_Months FROM bi_patient WHERE Event = TRUE UNION SELECT 0` | KM_Survival, KM_Greenwood, KM_CI_*, KM_AtRisk | X-axis for the Kaplan-Meier curve: month 0 plus every month with at least one event. Rebuilt by the notebook/script that runs the SQL. |
| time_axis | Delta table (Lakehouse, PySpark) | Column `t`: 0 to max PFS time (rounded up to a multiple of 6 months) in 0.5-month steps | PFS_Survival, PFS_Greenwood | X-axis for the PFS curve. |
| risk_axis | Delta table (Lakehouse, PySpark) | Column `r`: 0 to max PFS time in 6-month steps | PFS_N_at_risk | Time points for the PFS risk table. |

**Notes**
- Calculated tables and parameter tables are defined in the model, not in OneLake, so they are not part of Direct Lake storage and are not covered by the backend docs. Keep their definitions here.
- Parameter tables are not related to other tables. They are read with `SELECTEDVALUE` in measures.
- If the end value of `Age band` (20) is too low for the band sizes used, older patients will be missing from the age band chart. Check this and record the outcome here.

### 3.3.2 Derived columns
**Calculated columns in the semantic model**

| Table | Column | Type | Logic | Notes |
|---|---|---|---|---|
| bi_patient | Age group | Calculated column (DAX) | Fixed 3-year age groups from `age_at_diagnosis`: "Under 1", "1-3 years", "4-6 years" and so on. "Unknown" if blank. | Text column, needs a sort-by column. Fixed groups, unlike the dynamic `Age band` table. |
| bi_patient | Age Group Sort | Calculated column (DAX) | Numeric sort key for `Age group`: 0 for "Under 1", the group start age (1, 4, 7, ...) for other groups, 9999 for blank. | Hidden. Set as the "Sort by column" for `Age group`. |
| bi_patient | Diagnosis category | Calculated column (DAX) | Groups `Diagnosis subcategory` into a higher-level diagnosis category. The five CNS subcategories (ependymal and choroid plexus, gliomas, CNS embryonal, other specified CNS, unspecified CNS) are merged into "CNS tumors". Neuroblastoma, soft tissue sarcomas, retinoblastoma, renal tumors, malignant bone tumors, germ cell tumors and other malignant epithelial neoplasms/melanomas keep their own name. Any other value returns blank. | Non-breaking spaces (char 160) are replaced with normal spaces and the value is trimmed before matching. Subcategories not in the list (for example leukemias, lymphomas) are blank, so new subcategories must be added to the DAX. Used by `Category Rank diagnosis` and `Active filters`. |
| bi_patient | Diagnosis subcategory | Calculated column (DAX) | Maps `primary_diagnosis_label` (trimmed) to a diagnosis subcategory using an explicit list of labels: ependymal and choroid plexus tumors, gliomas, CNS embryonal tumors, other specified CNS tumors, unspecified CNS tumors, neuroblastoma and other peripheral nervous cell tumors, soft tissue and other extraosseous sarcomas, retinoblastoma, renal tumors, malignant bone tumors, germ cell/trophoblastic/gonadal neoplasms, and other malignant epithelial neoplasms and melanomas. Any label not in the list returns blank. | Labels follow the diagnostic group numbering in the source data (e.g. "IIIa1", "IVa", "XIa"). Hardcoded: new or renamed diagnosis labels must be added to the DAX, otherwise they are blank. Feeds `Diagnosis category`. |
| bi_patient | Latest followup status | Calculated column (DAX) | Groups `latest_followup_status` (trimmed) into four categories: "Alive, no evidence of disease" (Alive CR-1, Alive in CR-2, Alive UNS relapse not reported, Alive), "Alive, with disease" (Alive under treatment for relapse, Alive with primary tumor), "Deceased" (Deceased, Dead after relapse(s)), and "Lost to follow up" (blank or "Lost to FU"). Any other value returns "Other / Unclassified". | Hardcoded list: new status values fall into "Other / Unclassified" until added to the DAX. Used by `Latest status` and `Category Rank last status`. |


## 5. Reports
### 5.1 Report overview
| Report | Semantic model |
|---|---|---|---|---|
| Cohort Explorer |BrainChild data | 
| Open aggregated report | BrainChild open layer data | 

### 5.2 [Cohort Explorer]
**Purpose:** [1-2 sentences]
| Page | Description |
|---|---|---|
| Start page | | |
|Cohort Explorer |  |
| Cohort Comparison|  |
| Filter page |  |
|Single patient view |  |

### 5.2 Overview (start page)

**Purpose:** Start page giving a comprehensive summary of patient demographics, diagnosis characteristics, treatment patterns, follow-up status and survival outcomes for the selected patient population.

**KPI cards**

| Card | Measure | Notes |
|---|---|---|
| Patients | Number of patients | |
| Hospitals | Number of hospitals | |
| Median age | Median age (years) | Shows IQR via Age spread text IQR |
| Median followup time | Median followup time (months) | Shows IQR via Follow-up spread text IQR |

**Visuals**

| Visual | Type | Content | Key measures / columns |
|---|---|---|---|
| Number of Patients by Patient Age Group | Column chart | Age at diagnosis in 3-year intervals | Age group, Number of patients |
| Number of Patients by Center | Bar chart | Center where patients were treated | gold_episode[treating_hospital], Number of patients |
| Number of Patients by Gender | Column chart | Gender distribution | gold_patient_cohort[gender_code], Number of patients |
| Number of Patients by Diagnosis Group | Bar chart | Number and proportion of patients per diagnosis category | Diagnosis category, Number of patients, % totalt patients |
| Number of Patients by Cancer stage | Bar chart with Top N selector | Number and proportion of patients per disease stage | gold_tumor_stage[stage_value], Show Top Categories stage |
| Number of Patients by Treatment type | Donut chart | Number and proportion of patients per treatment group | bi_patient[treatment_group], Number of patients |
| Number of Patients by Diagnosis year | Area/line chart | Patients diagnosed per calendar year | bi_date, Number of patients |
| Number of Patients by Latest follow-up status | Bar chart | Breakdown by latest follow-up status | Latest followup status, Show Top Categories status |


