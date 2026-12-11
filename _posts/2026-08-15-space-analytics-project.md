---
layout: single
title: "Space Launch Analytics Platform"
tools:
  - name: "Python"
  - name: "Terraform"
  - name: "dbt"
  - name: "GCP BigQuery"
  - name: "Cloud Run"
  - name: "Eventarc"
  - name: "Docker"
  - name: "Evidence.dev"
links:
  - title: "Live Dashboard"
    url: "https://dashboard-service-5ttp5ofdwq-ew.a.run.app/"
  - title: "GitHub"
    url: "https://github.com/0ladayo/space-analytics-project"
---

Built an end-to-end GCP data pipeline and public dashboard that tracks global space launches, launchpad activity, and provider market share from The Space Devs API.

- **Batch ingestion & event-triggered runs:** Scheduled Cloud Run jobs ingest API data into GCS and update `state.json`, triggering single-concurrency BigQuery `MERGE` loads via Eventarc and dbt runs when rows change.
- **Tested analytics models:** Built 4 partitioned and clustered BigQuery tables in dbt, checked by 75 schema, singular, and unit tests.
- **Infrastructure & CI/CD:** Provisioned the GCP stack with Terraform, set up path-filtered Cloud Build deploys, and served an Evidence.dev dashboard using a read-only service account.
