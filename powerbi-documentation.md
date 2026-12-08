# Power BI Solution Documentation
Last updated: 2026-12-08 | Owner: Nexer

## Table of Contents
1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Semantic Model 1: <name>](#3-semantic-model-1-name)
4. [Semantic Model 2: <name>](#4-semantic-model-2-name)
5. [Reports and Dashboards](#5-reports-and-dashboards)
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
    A["1h_gold Lakehouse<br/>Gold Delta tables<br/>Patient-level data"] --> B["BrainChild Internal<br/>BrainChild data<br/>Direct Lake"]
    C["1h_open_cube<br/>Aggregated data layer<br/>n > 5"] --> D["BrainChild Open<br/>BrainChild Open layer data<br/>Direct Lake"]
    B --> E["Power BI Report<br/>Cohort Explorer<br/>Explore, save and compare cohorts"]
    D --> F["Power BI Report<br/>Open aggregated Report<br/>Aggregated statistics only"]

    classDef internal fill:#ffffff,stroke:#333333,color:#000000,stroke-width:1.5px
    classDef open fill:#ffffff,stroke:#333333,color:#000000,stroke-width:1.5px

    class A,B,E internal
    class C,D,F open

    linkStyle default stroke:#666666,stroke-width:1.5px
    
### 2.3 Why Direct Lake
No data import or scheduled refresh copy of the data; the model reads Delta tables in OneLake.
- Good performance on large data volumes.
- Data changes appear after the model is refreshed (framing), which is much faster than a full import.

### 2.4 Related documentation
- End-to-end architecture: [link to existing backend architecture doc]

  ## 3. Semantic Model: BrainChild data
  
