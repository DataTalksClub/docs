---
title: "Project"
layout: default
nav_order: 6
parent: Data Engineering Zoomcamp
has_children: false
---

# Final Project

For the cross-course logistics, see [Final Project (Zoomcamp Logistics)]({{ '/courses/zoomcamp-logistics/project/' | relative_url }}). That page covers attempts, deadlines, peer review, and certification mechanics.

This page covers what is specific to the Data Engineering Zoomcamp project.

## Project scope

Build an end-to-end data pipeline with a dashboard using any dataset, tools, and cloud provider you choose.

Over two to three weeks, create a pipeline that:

- Ingests data from your chosen source.
- Processes and stores it in a data lake.
- Moves it to a data warehouse.
- Transforms it for analysis.
- Visualizes results in a dashboard.

## Your choices

You decide:

- Dataset (any source you are interested in - see [project datasets](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/projects/datasets.md) on GitHub for suggestions).
- Processing approach (batch or stream).
- Cloud provider (AWS, GCP, Azure, or even local with DuckDB).
- Tools (Terraform, Airflow, Kestra, Spark, Kafka, dbt, etc.).

You are not restricted to the technologies covered in the course. If the course used GCP and you want to use AWS, that is fine. Document everything in detail so peer reviewers can understand your choices.

## Datasets you cannot use

The NYC taxi dataset is used throughout the course modules and homework. You cannot use it for your project. Pick any other dataset.

## Dashboard

Create a dashboard with at least two visualizations using any BI tool. Common choices include Looker Studio, Streamlit, Metabase, and Superset.

If your dashboard is private, include a screenshot in the README. A live link is preferred where possible.

## Evaluation criteria

Your project will be assessed on:

- Problem description and clarity.
- Cloud and infrastructure-as-code usage.
- Data ingestion pipeline (batch or stream).
- Data warehouse optimization.
- Data transformations.
- Dashboard quality.
- Code reproducibility and documentation.

The full rubric (with point values per criterion) is in the [project README on GitHub](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/projects/README.md).

## Certification

Submit the project and complete peer reviews. That is the only requirement to graduate.

<img src="{{ '/assets/images/data-engineering-zoomcamp/certificate.png' | relative_url }}" alt="Data Engineering Zoomcamp Certificate" width="60%">

What is not required:

- Homework scores. Homework is for learning, not grading.
- Live session attendance.
- Leaderboard points.

For when the certificate is issued and how to add it to LinkedIn, see [Certification (Zoomcamp Logistics)]({{ '/courses/zoomcamp-logistics/certification/' | relative_url }}).

## Past projects for inspiration

Use these examples to calibrate scope:

- [2025 cohort projects](https://datatalks.club/courses/projects?course=de-zoomcamp&cohort=2025)
- [2024 cohort projects](https://datatalks.club/courses/projects?course=de-zoomcamp&cohort=2024)
- [All cohorts in the project gallery](https://datatalks.club/courses/projects?course=de-zoomcamp)
- [Community projects gallery](https://datatalksclub-projects.streamlit.app/)
- [2023 examples](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2023/project.md)
- [2022 examples](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2022/project.md)

## Resources on GitHub

Project resources:

- [Project guidelines](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/projects)
- [Full README and rubric](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/projects/README.md)
- [Curated dataset suggestions](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/projects/datasets.md)
