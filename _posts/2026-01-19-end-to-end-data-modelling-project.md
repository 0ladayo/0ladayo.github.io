---
layout: single
title: "End-to-End Data Modeling: Oil & Gas Case Study"
category: analytical-pipeline-engineering
tools:
  - name: "SQL"
  - name: "PostgreSQL"
  - name: "dbt"
  - name: "GCP BigQuery"
links:
  - title: "GitHub"
    url: "https://github.com/0ladayo/data-modeling-case-studies/tree/main/end-to-end%20modelling%3B%20oil%20and%20gas%20case%20study"
  - title: "Part 1: 3NF Modeling"
    url: "https://medium.com/data-engineer-things/from-flat-files-to-relational-models-architecting-oil-gas-production-data-8c9c1e684408"
  - title: "Part 2: Star Schema"
    url: "https://medium.com/@Oladayo/from-relational-models-to-dimension-models-architecting-oil-gas-production-data-26a9c780e686/"
---

Designed a normalized 3NF operational database schema and transformed it into a Kimball star schema on BigQuery using dbt.

- **3NF relational schema:** Built a normalized PostgreSQL schema (fields, reservoirs, wells, and daily volume metrics) to enforce constraints and represent the operational hierarchy.
- **SCD Type 2 history:** Used dbt snapshots to track well status changes over time (drilling → producing → shut-in) without overwriting history.
- **Point-in-time star schema:** Built `dim_wells` and `fct_production` with point-in-time joins so daily production matches the well's status on that date.