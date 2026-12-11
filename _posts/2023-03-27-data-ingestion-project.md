---
layout: single
title: "Data Ingestion Pipeline (Full, Incremental & CDC)"
category: data-pipeline-engineering
tools:
  - name: "Python"
  - name: "MySQL"
  - name: "Docker"
  - name: "GCP BigQuery"
links:
  - title: "GitHub"
    url: "https://github.com/0ladayo/data-ingestion"
  - title: "Write-up"
    url: "https://medium.com/codex/data-ingestion-full-data-ingestion-78f0dad296e9"
---

Implemented three data ingestion strategies for moving data from a MySQL OLTP database to GCP BigQuery: Full Load, Timestamp-based Incremental Load, and Change Data Capture (CDC).