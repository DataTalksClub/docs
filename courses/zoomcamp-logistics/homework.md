---
title: "Homework"
layout: default
nav_order: 2
parent: Course Work
grand_parent: Zoomcamp Logistics
---

# Homework

When homework opens, when it closes, how to submit it on datatalks.club, and what to do with it.

## Optional, but recommended

In every DataTalks.Club zoomcamp, homework is optional for certification. Only the project (or projects) is required.

Homework is still worth doing:

- Checks your understanding of the module.
- Earns leaderboard points.
- Builds material for your portfolio.
- Good preparation for the project.

## Release

The course team adds homework when it opens each module. You find it in the course's GitHub repo at `cohorts/<year>/<module>/homework.md` (path varies slightly per course).

The submission form on the course's cohort page on [datatalks.club](https://datatalks.club/courses) opens when the homework is officially released. Until then, even if you can read the questions in the repo, the form is not yet active.

## Deadlines

Deadlines work like this:

- Strict deadlines, announced on the cohort page, Slack, and Telegram.
- Typically one week to ten days after release.
- The exact deadline is on the cohort page, shown in your local time zone.

## After the deadline

After the deadline:

- The submission form closes automatically 12 hours after the published deadline. Until it closes, you can submit or update your answers.
- Once the form closes, you can no longer submit for leaderboard points.
- Existing submissions stay.
- You can still do the homework on your own and push it to your repo.

There are no individual extensions. In rare cases, the cohort lead may extend the deadline for everyone. This can happen after a server outage or a bug in the questions. The extension is announced in Slack.

## How to submit

Log in to datatalks.club and open the cohort page of your course from the [course list](https://datatalks.club/courses). The Homework list shows every assignment of the cohort with its deadline in your timezone.

<img src="{{ '/assets/images/zoomcamp-logistics/cohort-page.png' | relative_url }}" alt="Cohort page on datatalks.club with the homework list" width="80%">

Cohort pages, for example:

- [ML Zoomcamp 2025](https://datatalks.club/courses/ml-zoomcamp-2025)
- [Data Engineering Zoomcamp 2026](https://datatalks.club/courses/de-zoomcamp-2026)
- [MLOps Zoomcamp 2025](https://datatalks.club/courses/mlops-zoomcamp-2025)

Open a homework to see its questions and the submission form, for example [Data Engineering Zoomcamp 2026 Homework 1](https://datatalks.club/courses/de-zoomcamp-2026/homework/hw1). The form asks for:

- Your answer to each question (multiple choice, numbers, or short answers).
- Homework URL - a link to your public GitHub repository for the homework code.
- Time spent on lectures and on homework, in hours (optional).
- Learning in public links - links to your social media posts, up to 7 per homework (see [Learning in Public]({{ '/courses/zoomcamp-logistics/learning-in-public/' | relative_url }})).
- FAQ contribution - a link to your pull request or issue for the [Course FAQ]({{ '/courses/faq/' | relative_url }}) (optional).
- Problems or comments (optional).

You can change your submission until the form closes. Only your last submission counts.

After the form closes, the homework is scored. The homework page then shows the correct answers and your score, and the points appear on the [leaderboard]({{ '/courses/zoomcamp-logistics/leaderboard/' | relative_url }}).

## Repository contents

The form mostly checks your answers, not your code.

Your repo should:

- Be public so peer reviewers and graders can see it.
- Contain the code or queries you used to arrive at your answers.
- Have a README that explains how to run it.
- Use meaningful file names (`week_3_data_warehouse/` rather than `hw3/`).

Whether to include screenshots, SQL queries, or notebooks depends on the question. Generally include enough that someone can follow what you did.

You can use a single repository for all homework (one folder per module) or one repository per module. Either works.

## Answer mismatch

If your numerical answer is close to one of the options, pick the closest.

Small differences usually come from:

- Slightly different filtering (inclusive vs exclusive date boundaries).
- Different versions of the dataset.
- Floating-point or rounding differences.

If your answer is far from any option, double-check the question and the dataset version. Homework questions often specify a precise filter. Ask in the course Slack thread if you are stuck. Other students often have the same issue, and the cohort lead may clarify.

## Solutions

Solutions are usually published in the course repository after the submission form closes, under `cohorts/<year>/<module>/`. If you do not see them, ask in Slack. They may not be published yet, or community contributions to the FAQ may have the breakdown.

## Quizzes vs free-form answers

Homework format varies:

- Multiple-choice quizzes in some courses.
- Free-form answers in others.
- Some mix the two.

The format is described in each module's homework page in the repo. All formats use the same submission form on datatalks.club.

## Homework code location

Create a separate personal repo for your homework code. Do not work directly inside the course repository.

- Browse course materials on GitHub (the web UI lets you read each file or download just the ones you need).
- Keep your homework solutions in your own public repo so peer reviewers and graders can see them.
