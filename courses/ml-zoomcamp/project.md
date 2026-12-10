---
title: "Project"
layout: default
nav_order: 6
parent: Machine Learning Zoomcamp
has_children: false
---

# Project

For the cross-course logistics, see [Final Project (Zoomcamp Logistics)]({{ '/courses/zoomcamp-logistics/project/' | relative_url }}). That page covers attempts, deadlines, peer review, and certification mechanics.

This page covers what is specific to the Machine Learning Zoomcamp.

## Project structure

The ML Zoomcamp has three project slots:

- Midterm
- Capstone
- Second capstone

To earn the certificate, complete two of three:

- Midterm + capstone, or
- Capstone + second capstone.

Each project follows a structured timeline:

- 2 weeks for development.
- 1 week for peer reviews.

You complete 3 peer reviews per project you submit.

## Required: deployed model

Every ML Zoomcamp project must include a working deployed model. You cannot just train a model in a notebook. Make it accessible through deployment to demonstrate real-world ML engineering skills.

Options for deployment:

- FastAPI in a Docker container (the course pattern).
- AWS Lambda with ONNX runtime.
- Streamlit, Gradio, or similar interactive demos that wrap your model.
- Kubernetes (EKS, kind, or minikube).

Document the deployment in your README. Peer reviewers should be able to run it themselves or evaluate the deployment from screenshots and code.

## Tech stack flexibility

You are not restricted to the technologies covered in the course. Use any framework, model architecture, or cloud provider.

Make sure to:

- Document your choices clearly. Your reviewers need full context to evaluate technologies they may not know.
- Make the project reproducible. If a reviewer cannot run it (or at least understand how it would run), you will lose reproducibility points.

## Dataset

You choose the dataset.

It should:

- Have at least 100 rows for meaningful model development.
- Be public (so peer reviewers can verify).
- Reflect a problem worth solving.

Avoid datasets that are too clean, such as Titanic or Iris. They do not let you demonstrate the data engineering and feature engineering skills the rubric looks for.

## Datasets you cannot use

You cannot use any dataset that the course uses in lectures or homework. Choose something new so the project shows your own work.

Datasets used in the course include:

- Car price prediction (Module 2 / Linear Regression).
- Customer churn / Telco (Module 3 / Binary Classification).
- Loan default (Module 6 / Tree-Based Models).
- Datasets used in the deep learning, serverless, and Kubernetes modules.

For the canonical list, see the project rubric in the course repo.

## Evaluation criteria

Each course defines its own rubric. The project page on datatalks.club shows the exact criteria (Evaluation criteria) when you submit, review, or are reviewed.

Common criteria:

- Problem description and motivation.
- Data preparation and exploratory analysis.
- Model training, validation, and selection.
- Final model deployment.
- Reproducibility (can the reviewer run your code).
- Documentation quality.

The full rubric for the current cohort is on the project page on datatalks.club, under Evaluation criteria.

## Certification

Submit two of three projects on time, complete peer reviews for each, and reach the passing scores. That is the only requirement to graduate.

What is not required:

- Homework scores. Homework is for learning.
- Live session attendance.
- Leaderboard points.

The earliest you can receive your certificate is after the final project's peer-review deadline. For when the certificate is issued and how to add it to LinkedIn, see [Certification (Zoomcamp Logistics)]({{ '/courses/zoomcamp-logistics/certification/' | relative_url }}).

## Past projects for inspiration

Use these examples to calibrate scope:

- [ML Zoomcamp 2025 projects](https://datatalks.club/courses/projects?course=ml-zoomcamp&cohort=2025)
- Browse all cohorts in the [ML Zoomcamp project gallery](https://datatalks.club/courses/projects?course=ml-zoomcamp).

## Portfolio focus

Treat every project as a portfolio piece with a meaningful repository name such as `telecom-churn-prediction-xgboost`, not `homework3`. Include comprehensive setup instructions. Past graduates have used these projects to land roles at companies like Meta and to secure ML internships.
