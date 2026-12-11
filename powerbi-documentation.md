<img width="4032" height="1053" alt="image" src="https://github.com/user-attachments/assets/2d487bb2-a891-43ac-b587-fe35e60ad153" /># Power BI Solution Documentation
Last updated: 2026-12-08 | Owner: Nexer

## Table of Contents
1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [BrainChild data - semantic model <BrainChild data>](#3-semantic-model-1-name)
4. [BrainChild open layer data -semantic model <BrainChild open layer data>](#4-semantic-model-2-name)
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
```mermaid
flowchart LR
    A["IH_gold Lakehouse<br/>Gold Delta tables<br/>Patient-level data"] --> B["BrainChild Internal<br/>BrainChild data<br/>Direct Lake"]
    C["IH_open_cube<br/>Aggregated data layer<br/>n > 5"] --> D["BrainChild Open<br/>Aggregated data<br/>Direct Lake"]
    B --> E["Power BI Report<br/>Cohort Explorer"]
    D --> F["Power BI Report<br/>Open Report"]

    classDef node fill:#ffffff,stroke:#333333,color:#000000,stroke-width:1.5px
    class A,B,C,D,E,F node
    linkStyle default stroke:#666666,stroke-width:1.5px
```
    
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
|---|---|---|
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
|---|---|
| Cohort Explorer |BrainChild data | 
| Open aggregated report | BrainChild open layer data | 

### 5.2 Cohort Explorer
**Purpose:** [1-2 sentences]

### 5.2.1 Overview (start page)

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

### 5.2.2 Cohort Explorer
**Purpose:** Overview of the patient cohort, including demographics, clinical characteristics, diagnosis, treatment patterns and follow-up outcomes.

**KPI cards**

| Card | Measure | Notes |
|---|---|---|
| Patients | Number of patients | |
| Hospitals | Number of hospitals | |
| Median age | Median age (years) | IQR shown via Age spread text IQR |
| Median followup time | Median followup time (months) | IQR shown via Follow-up spread text IQR |

**Visuals**

| Visual | Type | Content | Key measures / columns |
|---|---|---|---|
| Number of Patients by Patient Age Group | Column chart with interval selector | Age at diagnosis grouped by the interval the user chooses | Age band, Band Label, Number of patients in each Band, How many interval Value |
| Number of Patients by Center | Bar chart | Center where patients were treated | gold_episode[treating_hospital], Number of patients |
| Number of Patients by Diagnosis Group | Bar chart with drill down | Patient distribution across diagnosis groups | Diagnosis category, Number of patients |
| Overall survival analysis | Line chart with confidence band | Estimated survival probability over time since diagnosis, shaded area is the 95% confidence interval | KM_Survival, KM_CI_Lower, KM_CI_Upper, KM_Times[Time_Months] |
| Survival type selector | Buttons | Switches between Overall survival and Progression-free survival | KM_* and PFS_* measures |
| Numbers at risk | Table / chart below the survival curve | Patients at risk over time | KM_AtRisk, PFS_N_at_risk |
| Number of Patients by Gene Symbol | Bar chart with Top N selector | Most frequently mutated genes | gold_genomic_marker[gene_symbol], Rank mutation, Show Top N mutation |
| Number of Patients by COSMIC signature | Bar chart | Top 6 most frequently mutated signatures | gold_orange_patient_signature[signature], Number of patients |
| Number of patients per DNA methylation class | Column chart | Distribution of DNA methylation classes | gold_condition[methylation_comment_text], Number of patients |
| Treatment response | Donut chart | Treatment response (partly cut off in screenshot) | gold_measurement[value_code] |
| TMB (tumour mutational burden) | Column chart | Patient distribution by TMB  | gold_orange_patient[tumor_mutational_burden_status] |
| Patient view | Table | List of patients in the current selection with patient key, gender, age at diagnosis, diagnosis category, diagnosis date, latest follow-up status and latest follow-up date | bi_patient[patient_key], gold_patient_cohort[gender_code], bi_patient[age_at_diagnosis], Diagnosis category, bi_patient[diagnosis_date], Latest followup status, bi_patient[latest_followup_date] |
| View patient | Button | Opens the patient detail page for the selected patient. Instruction above the table: "1. Select one patient in the table. 2. Click View patient." | Selected patient |
| Exclude individual patients from the cohort | Slicer (list with search) | Lets users remove individual patients from the cohort. Includes search, Select all and a (Blank) option | bi_patient[patient_key] |

# Progression-Free Survival (PFS): Measures and Time Axes
 
## What They Measure
 
Progression-free survival is the probability that a patient is alive and free from relapse or progression at time *t* after diagnosis. The event is the **first** of relapse/progression or death. Patients with neither event are censored at their last follow-up.
 
- `gold_followup_event` holds the events per patient. Only `Death` and `Progression/relapse` count. `SMN`, `Other` and empty values are ignored.
- `bi_patient` holds one row per patient, with `diagnosis_date` and `latest_followup_date`.
- A relationship is required: `bi_patient[patient_key]` to `gold_followup_event[patient_key]` (one to many).
 
## Step by Step
 
### 1. `time_axis` and `risk_axis` (the axes)
These are tables from the lakehouse, not measures. They are created in a notebook.
 
| Table | Column | Content | Used for |
|---|---|---|---|
| `time_axis` | `t` | 0, 0.5, 1.0, 1.5 ... up to the longest PFS time, rounded up to a multiple of 6 | X axis of the curve |
| `risk_axis` | `r` | 0, 6, 12, 18 ... up to the same maximum | Columns of the at-risk table |
 
```python
max_months = pfs.agg(F.max("pfs_months")).first()[0]
max_axis = int(-(-max_months // 6) * 6)          # e.g. 167.3 -> 168
 
t = spark.range(0, max_axis * 2 + 1).select((F.col("id") * 0.5).cast("double").alias("t"))
r = spark.range(0, max_axis + 1, 6).select(F.col("id").cast("double").alias("r"))
```
 
- The data decides only how long the axes are. The step sizes (0.5 and 6) are a design choice.
- Both tables are disconnected (no relationships). Measures read the current value with `MAX(...)`.
- Rerun the notebook whenever `bi_patient` is updated.
 
### 2. `PFS_Event`
```dax
PFS_Event =
IF (
    CALCULATE ( COUNTROWS ( gold_followup_event ),
                gold_followup_event[event_type] IN { "Death", "Progression/relapse" } ) > 0,
    1, 0
)
```
- Returns 1 if the patient has at least one row of type `Death` or `Progression/relapse`, otherwise 0.
- Evaluated once per patient, using the relationship to `gold_followup_event`.
 
### 3. `PFS_Months`
```dax
PFS_Months =
VAR firstEvent =
    CALCULATE ( MIN ( gold_followup_event[event_date] ),
                gold_followup_event[event_type] IN { "Death", "Progression/relapse" } )
VAR endDate =
    IF ( ISBLANK ( firstEvent ), MAX ( bi_patient[latest_followup_date] ), firstEvent )
RETURN
    ROUND ( DATEDIFF ( MAX ( bi_patient[diagnosis_date] ), endDate, DAY ) / 30.4375, 4 )
```
 
- `firstEvent` is the earliest date among the patient's Death and Progression/relapse rows. It is blank if there are none.
- The end date is `firstEvent` if it exists, otherwise `latest_followup_date` (censored).
- Time = days from `diagnosis_date` to the end date, divided by 30.4375, rounded to 4 decimals.
- Only the first event counts. A relapse at month 8 followed by death at month 20 gives an event at month 8.
- No rounding down, so event times are exact.
 
### 4. `PFS_Survival` 
```dax
PFS_Survival =
VAR tNow = MAX ( time_axis[t] )
VAR P =
    CALCULATETABLE (
        ADDCOLUMNS ( DISTINCT ( bi_patient[patient_key] ), "@t", [PFS_Months], "@e", [PFS_Event] ),
        REMOVEFILTERS ( bi_patient[patient_key] )
    )
VAR maxT    = MAXX ( P, [@t] )
VAR EvTimes = DISTINCT ( SELECTCOLUMNS ( FILTER ( P, [@e] = 1 && [@t] <= tNow ), "@x", [@t] ) )
RETURN
    IF (
        tNow <= maxT,
        EXP (
            SUMX (
                EvTimes,
                VAR ti = [@x]
                VAR n  = COUNTROWS ( FILTER ( P, [@t] >= ti ) )
                VAR d  = COUNTROWS ( FILTER ( P, [@t] = ti && [@e] = 1 ) )
                RETURN LN ( MAX ( 1 - DIVIDE ( d, n ), 1E-9 ) )
            )
        )
    )
```
 
- `tNow = MAX(time_axis[t])` is the time currently being plotted.
- `P` is a table with one row per patient in the current selection, with columns `@t` (PFS time) and `@e` (event flag).
  - `REMOVEFILTERS(patient_key)` keeps every selected patient in view at every axis point. Slicers (diagnosis, year, cancer type) still apply.
  - `DISTINCT` is used instead of `VALUES`, because `VALUES` can add a blank row from a relationship (128 instead of 127 patients).
- `maxT` is the longest time in the selection.
- `EvTimes` is the distinct event times up to `tNow`.
- For each event time, `n` is the number of patients with `@t >= time` (at risk) and `d` is the number of events at that time.
- The measure sums `LN(1 - d/n)` and takes `EXP` of the sum. This equals the product of (1 - d/n), which is the Kaplan-Meier formula.
- `MAX(1 - d/n, 1E-9)` prevents `LN(0)` when everyone at risk has the event.
- Returns blank when `tNow > maxT`, so the curve ends where the data ends.
 
### 5. `PFS_Greenwood` 
```dax
PFS_Greenwood =
VAR tNow = MAX ( time_axis[t] )
VAR P =
    CALCULATETABLE (
        ADDCOLUMNS ( DISTINCT ( bi_patient[patient_key] ), "@t", [PFS_Months], "@e", [PFS_Event] ),
        REMOVEFILTERS ( bi_patient[patient_key] )
    )
VAR EvTimes = DISTINCT ( SELECTCOLUMNS ( FILTER ( P, [@e] = 1 && [@t] <= tNow ), "@x", [@t] ) )
RETURN
    SUMX (
        EvTimes,
        VAR ti = [@x]
        VAR n  = COUNTROWS ( FILTER ( P, [@t] >= ti ) )
        VAR d  = COUNTROWS ( FILTER ( P, [@t] = ti && [@e] = 1 ) )
        RETURN DIVIDE ( d, n * ( n - d ) )
    )
```
 
- Uses the same `P` and event times as `PFS_Survival`.
- Sums `d / (n * (n - d))` across event times up to `tNow`. This measures the uncertainty of the survival estimate.
- `DIVIDE` returns blank when `n = d`, which counts as 0.
 
### 6. `PFS_CI_Lower` and `PFS_CI_Upper` 
```dax
PFS_CI_Lower =
VAR S = [PFS_Survival]
VAR g = [PFS_Greenwood]
RETURN IF ( S = 1, 1, IF ( S > 0 && g > 0, POWER ( S, EXP (  1.96 * SQRT ( g ) / ABS ( LN ( S ) ) ) ) ) )
 
PFS_CI_Upper =
VAR S = [PFS_Survival]
VAR g = [PFS_Greenwood]
RETURN IF ( S = 1, 1, IF ( S > 0 && g > 0, POWER ( S, EXP ( -1.96 * SQRT ( g ) / ABS ( LN ( S ) ) ) ) ) )
```
 
- Both use the **log-log** method: `S ^ exp(+/- 1.96 * sqrt(g) / |ln S|)`.
- 1.96 is the z-value for a 95% confidence interval.
- The result always stays between 0 and 1, with no clamping needed.
- `S = 1` returns 1, which avoids division by `LN(1) = 0`.
- Blank if `S <= 0` or `g = 0`.
 
### 7. `PFS_N_at_risk`
```dax
PFS_N_at_risk =
VAR r = MAX ( risk_axis[r] )
VAR P =
    CALCULATETABLE (
        ADDCOLUMNS ( DISTINCT ( bi_patient[patient_key] ), "@t", [PFS_Months] ),
        REMOVEFILTERS ( bi_patient[patient_key] )
    )
VAR maxT = MAXX ( P, [@t] )
RETURN
    IF ( r <= maxT, COUNTROWS ( FILTER ( P, [@t] >= r ) ) )
```
 
- `r` is the current value from `risk_axis` (0, 6, 12 ...).
- Counts patients in the selection with PFS time `>= r`: those still followed and event-free.
- Blank when `r > maxT`.
- A patient with an event exactly at time `r` is still counted at `r`. That is the standard convention.
 
## Dependencies
```
PFS_Event  ----+
PFS_Months ----+--> PFS_Survival  --+--> PFS_CI_Lower / PFS_CI_Upper
time_axis -----+--> PFS_Greenwood --+
risk_axis ----------> PFS_N_at_risk
```
 
## Notation in the DAX
 
| Name | Meaning |
|---|---|
| `t` / `tNow` | Current point on `time_axis` |
| `r` | Current point on `risk_axis` |
| `@t` | A patient's own PFS time (`PFS_Months`) |
| `@e` | A patient's event flag (1 = event, 0 = censored) |
| `ti` | One event time inside the loop |
| `n`, `d` | Number at risk and number of events at `ti` |
 
# Overall Survival (OS): Measures and Time Axis
 
## What They Measure 
Overall survival is the probability that a patient is alive at time *t* after diagnosis. The event is death (regardless of cause). Patients who are still alive are censored at their last follow-up.
 
- `time_days` is the number of days from diagnosis to the date of death, or to the date of the last follow-up for patients who are still alive.
- `Event` is TRUE if the patient has died.
- `bi_patient` holds one row per patient.
 
## Step by Step
 
### 1. `KM_Times` (the axis) 
This is a table from the lakehouse, not a measure. It contains month 0 and the months in which at least one death occurred.
 
```sparksql
CREATE OR REPLACE TABLE KM_Times AS
SELECT DISTINCT CAST(FLOOR(time_days / 30.4375) AS INT) AS Time_Months
FROM bi_patient
WHERE Event = TRUE
UNION
SELECT 0 AS Time_Months
```
 
- The survival curve is calculated only at these time points. The curve changes only when a death occurs, so these months are enough.
- Month 0 makes the curve start at 100% and the at-risk table start at all patients.
- `UNION` removes duplicates, so month 0 appears once.
- The table is disconnected (no relationships). Measures read the current value with `MAX(KM_Times[Time_Months])`.
- Rerun the notebook whenever `bi_patient` is updated, then refresh the table in the semantic model.
 
### 2. `KM_Survival`
```dax
KM_Survival =
VAR CurrentTime = MAX ( KM_Times[Time_Months] )
VAR AllPatients =
    ADDCOLUMNS (
        CALCULATETABLE ( bi_patient, ALLSELECTED ( bi_patient ) ),
        "M", INT ( bi_patient[time_days] / 30.4375 )
    )
VAR UniqueTimes = DISTINCT ( SELECTCOLUMNS ( AllPatients, "M", [M] ) )
VAR LiveBase =
    ADDCOLUMNS (
        UniqueTimes,
        "d", VAR t = [M] RETURN COUNTROWS ( FILTER ( AllPatients, [M] = t && bi_patient[Event] = TRUE () ) ),
        "n", VAR t = [M] RETURN COUNTROWS ( FILTER ( AllPatients, [M] >= t ) )
    )
VAR Result =
    PRODUCTX (
        FILTER ( LiveBase, [M] <= CurrentTime && [d] > 0 ),
        1 - DIVIDE ( [d], [n] )
    )
RETURN
    COALESCE ( Result, 1 )
```
 
- `CurrentTime = MAX(KM_Times[Time_Months])` is the month currently being plotted on the chart.
- `AllPatients` includes all patients in the current selection. `ALLSELECTED` preserves your slicers (diagnosis, year, cancer type) but removes the filter from the axis. Each patient is assigned a month column `M = INT(time_days / 30.4375)`.
- `UniqueTimes` contains the distinct months that occur.
- `LiveBase` calculates, for each month, `d` (number of deaths during that month) and `n` (number of patients at risk, i.e. those with time >= that month).
- `PRODUCTX` multiplies (1 - d/n) across all months with deaths up to `CurrentTime`. This is the Kaplan-Meier formula.
- `COALESCE(Result, 1)` returns 1.0 before the first death.
 
### 3. `KM_Greenwood`
```dax
KM_Greenwood =
VAR CurrentTime = MAX ( KM_Times[Time_Months] )
VAR AllPatients =
    ADDCOLUMNS (
        CALCULATETABLE ( bi_patient, ALLSELECTED ( bi_patient ) ),
        "M", INT ( bi_patient[time_days] / 30.4375 )
    )
VAR UniqueTimes = DISTINCT ( SELECTCOLUMNS ( AllPatients, "M", [M] ) )
VAR LiveBase =
    ADDCOLUMNS (
        UniqueTimes,
        "d", VAR t = [M] RETURN COUNTROWS ( FILTER ( AllPatients, [M] = t && bi_patient[Event] = TRUE () ) ),
        "n", VAR t = [M] RETURN COUNTROWS ( FILTER ( AllPatients, [M] >= t ) )
    )
RETURN
    SUMX (
        FILTER ( LiveBase, [M] <= CurrentTime && [d] > 0 && [n] > [d] ),
        DIVIDE ( [d], [n] * ( [n] - [d] ) )
    )
```
 
- Uses the same `LiveBase` as `KM_Survival`.
- Sums `d / (n * (n - d))` across death months up to `CurrentTime`. This measures the uncertainty of the survival estimate.
- The condition `n > d` prevents division by zero.
- The value grows over time, because fewer patients remain at risk.
 
### 4. `KM_CI_Lower` and `KM_CI_Upper`
```dax
KM_CI_Lower =
VAR S  = [KM_Survival]
VAR SE = IF ( [KM_Greenwood] > 0, SQRT ( [KM_Greenwood] ), 0 )
RETURN IF ( ISBLANK ( S ) || S = 0, BLANK (), MAX ( 0, S - 1.96 * S * SE ) )
 
KM_CI_Upper =
VAR S  = [KM_Survival]
VAR SE = IF ( [KM_Greenwood] > 0, SQRT ( [KM_Greenwood] ), 0 )
RETURN IF ( ISBLANK ( S ) || S = 0, BLANK (), MIN ( 1, S + 1.96 * S * SE ) )
```
 
- `SE = sqrt(Greenwood)`.
- Lower bound: `S - 1.96 * S * SE`, with a minimum of 0.
- Upper bound: `S + 1.96 * S * SE`, with a maximum of 1.
- The value 1.96 is used to calculate the 95% confidence interval.
- Blank if `S` is blank or 0.
- This is the simple (linear) interval. Near 0% and 100% it can differ slightly from R or SAS. The log-log method used in the PFS measures can replace it.
 
### 5. `KM_AtRisk` 
```dax
KM_AtRisk =
VAR CurrentTime = MAX ( KM_Times[Time_Months] )
RETURN
    COUNTROWS (
        FILTER (
            CALCULATETABLE ( bi_patient, ALLSELECTED ( bi_patient ) ),
            INT ( bi_patient[time_days] / 30.4375 ) >= CurrentTime
        )
    )
```
 
- Counts the patients in the selected population for whom `INT(time_days / 30.4375) >= CurrentTime`.
- This gives the number of patients at risk at each month.
- A patient who dies in month *t* is still counted at *t*. That is why month 0 and the first death month can show the same number (for example 127 and 127). The patient leaves the count in the next column.
 
## Dependencies
```
KM_Times --> KM_Survival  --+--> KM_CI_Lower / KM_CI_Upper
KM_Times --> KM_Greenwood --+
KM_Times --> KM_AtRisk
```
 
## Notation in the DAX
| Name | Meaning |
|---|---|
| `CurrentTime` | Current month on the axis (`KM_Times[Time_Months]`) |
| `M` | A patient's own month (`INT(time_days / 30.4375)`) |
| `t` | One month inside the loop |
| `d` | Number of deaths in that month |
| `n` | Number at risk in that month (time >= that month) |
| `S` | Survival probability at `CurrentTime` |
| `SE` | Standard error, the square root of the Greenwood value |

### 5.2.3 Patient filters (Users can navigate to this page from the Cohort Explorer page using the Filter button.)

**Purpose:** Filter page where users refine the patient population before returning to the Cohort Explorer. Opened from the Cohort Explorer and returns via "Back to Cohort Explorer".

**KPI cards**

| Card | Measure | Notes |
|---|---|---|
| Matching patients | Number of patients | Patients matching the selected criteria |
| Active filters | Active filters | Number of filter fields currently filtered |

**Buttons**

| Button | Function |
|---|---|
| Back to Cohort Explorer | Returns to the Cohort Explorer page |
| Apply filters | Applies the selected filters  |
| Clear all filters | Resets all filters on the page |

**Filters (grouped by section)**

| Section | Filter | Field |
|---|---|---|
| Demographics | Age at diagnosis (range slider) | bi_patient[age_at_diagnosis] |
| Demographics | Gender | gold_patient_cohort[gender_code] |
| Demographics | Center | gold_episode[treating_hospital] |
| Diagnosis | Diagnosis date (date range slider) | bi_patient[diagnosis_date] |
| Diagnosis | Primary diagnosis | bi_patient[Diagnosis category]|
| Diagnosis | Stage | gold_tumor_stage[stage_value] |
| Diagnosis | Primary/Relapse | gold_condition[condition_role] |
| Diagnosis | Anatomical location | gold_condition[laterality] |
| Clinical information | Symptom | gold_clinical_finding[finding]|
| Clinical information | Syndrom | gold_family_predisposition[category] |
| Clinical information | Latest follow-up status | Latest followup status |
| Treatment | Treatment type | bi_patient[treatment_group] |
| Treatment | Treatment response | gold_measurement[value_code] |
| Treatment | Drug | gold_drug_administration[drug_source_value] |
| Treatment | Targeted therapy | bi_patient[targeted_therapy_primary] |
| Treatment | Protocol | gold_episode[trial_protocol_access] |
| Molecular | Morphology | gold_condition[icd_o3_morphology] |
| Molecular | Topography | gold_condition[icd10_topography] |
| Molecular | Marker name | gold_genomic_marker[marker_name] |
| Molecular | Marker result | gold_genomic_marker[result] |
| Molecular | MSI-status | gold_orange_patient[microsatellite_status] |
| Molecular | COSMIC-signatur | gold_orange_patient_signature[signature] |
| Molecular | SNV_indel | gold_orange_gene_event[event_family]|
| Molecular | TMB status | gold_orange_patient[tumor_mutational_burden_status] |
| Molecular | DNA-methylation class | gold_condition[methylation_comment_text] |
| Molecular | Variant type | gold_orange_variant[type] |
| Molecular | Variant gene | gold_orange_variant[gene] |

### 5.2.4 Cohort Comparison

**Purpose:** Filter page where users refine the patient population before returning to the Cohort Explorer. Opened from the Cohort Explorer and returns via "Back to Cohort Explorer".
Same as Cohort explorer - This page will be used to compare cohorts. Its development should therefore take place once the cohort exploration functionality is ready.

### 5.2.5 Single patient view (drillthrough page)

**Purpose:** Detail page showing the full clinical profile of one selected patient, including demographics, diagnosis, treatment, follow-up and molecular findings. Opened from the Patient view table on the Cohort Explorer page by selecting one patient and clicking "View patient".

This page needs to be developed, as it was out of scope during the initial report development. A mock-up has been created to demonstrate how the drill-through functionality will work, providing a detailed view of an individual patient.


## 6. Security and Governance

### 6.1 Access and authentication
| Item | Value |
|---|---|
| Delivery | Report embedded in a web portal |
| User authentication | BankID, handled by the web portal |
| Workspace access | End users have no access to the Fabric workspace |
| Embedding model | [App owns data (service principal / embed token) / other] |


### 6.2 Row-level and object-level security
Row-level security (RLS) and object-level security (OLS) are not used. All users who can open the report see the same data. Access control is enforced by the web portal (BankID login and portal authorization), not by the semantic model.

### 6.3 Data protection
- Patient keys are hashed (pseudonymised) identifiers.
- The Patient view table shows gender as "RESTRICTED". [State how this is done: masking in the Lakehouse, or a visual setting.]
- Spread measures return "Too few patients" when fewer than 2 patients are selected. [Add any other minimum group size rules.]
- Individual patient records are visible on the Single patient view. [State which portal users are authorized to reach the report.]

### 6.4 Governance
| Item | Value |
|---|---|
| Data lineage | Lakehouse Delta tables → semantic models → reports (see backend docs) |
| Data owner |  |
| Portal owner | |
| Sensitivity label | |
| Compliance |  |

### 6.5 Risks and responsibilities
- Because the model has no RLS, security depends entirely on the portal: anyone who can load the embedded report sees all patients in the model.
- The portal must not expose the embed token or report URL to unauthorized users, and must limit token lifetime.
- Service principal permissions on the workspace and the model should be limited to what embedding needs.

> **Status:** Testing phase. Security settings will be finalised before go-live.


## 7. Deployment

### 7.3.1 Refresh and framing
- Direct Lake models read Delta tables from OneLake and are updated by refresh (framing).
- Calculated columns (`Age group`, `Age Group Sort`, `Diagnosis subcategory`, `Diagnosis category`, `Latest followup status`) and calculated tables are recomputed at refresh.

> **Status:** Testing phase. Environments and release process will be finalised before go-live.

## 8. Known Issues and Limitations
- **Bidirectional relationships** on most relationships can cause ambiguous filter paths and slower queries. Fallback: single direction with a base measure using `CROSSFILTER`.
  
> **Status:** Testing phase with synthetic data. This section will be reviewed when real data is available.

## 9. Changelog

| Date | Version | Change | Author |
|---|---|---|---|
| 2026-12-08 | 0.1 | Initial documentation of the Power BI solution (testing phase, synthetic data): overview, architecture, semantic model 1, reports, security, deployment and known issues. | [name] |
| YYYY-MM-DD | | | |

**How to use**
- Add one row per change to the model, reports or documentation, newest at the bottom (or top, as long as you stay consistent).
- Record what changed (for example "Added `Age group` calculated column", "Changed Top N default to 10"), not just that something changed.
- Update the date and version at the top of the document each time.

