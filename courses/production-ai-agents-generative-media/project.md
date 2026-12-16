---
title: "Project"
layout: default
nav_order: 7
parent: Production AI Agents for Generative Media
has_children: false
---

# Capstone Project

For the shared project rules, see [Final Project (Zoomcamp Logistics)]({{ '/courses/zoomcamp-logistics/project/' | relative_url }}). The course-specific requirements and tracks are in the [projects folder](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/projects/README.md) of the repository.

## Goal

Build a project that generates media and publish the source code. You can run your capstone on Nebius Serverless AI, your own GPU hardware, or another provider. The same review criteria apply to a project regardless of where it runs. Standard projects follow the requirements below. Research projects are built around an experiment. See the [track descriptions](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/projects/README.md#two-tracks). The first submission deadline is January 15, 2027.

## Standard requirements

- A multimodal agent that uses at least 2 GPU media models (any combination of image, video, and audio), with an agent that has 2 or more tools.
- An async workload: the agent orchestrates long-running GPU jobs with job IDs, state persistence, and resume, not blocking calls.
- Assets stored in object storage.
- A batch run: 100 records for image and audio assets, 10 records for video assets.
- Evaluation: a golden set plus a regression gate, at the system, agent, and media layers.
- Observability: a trace per request that answers why this cost and why this long, plus metrics, logs, and a dashboard.
- An SLO and a cost report.
- Proof that a killed run resumes without redoing finished work.
- The code is open source (MIT), OpenAI- and S3-compatible.

Bring your own records: a CSV or JSONL file with an id column. Records go in, generated media comes out.

Explore [project ideas for both tracks](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/projects/ideas.md).

## Timeline

- Module 1 (November 16 to December 6): pick your records, get the first GPU generation working, and, if it helps, use the capstone proposal template to plan your idea.
- Modules 2 to 4 (December 7 to 27): teaching, with the capstone brief in Module 4.
- Attempt 1: submit by January 15, 2027, and complete peer reviews by January 22, 2027.
- Attempt 2: submit by January 29, 2027, and complete the final peer reviews by February 5, 2027.
- Submission and peer-review deadlines are 23:59:59 UTC on these dates.

## Do I have to submit a proposal?

No. A separate capstone proposal is not required, and there is nothing to hand in before the final submission. The [proposal template](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/projects/proposal-template.md) is optional: use it to plan your idea if it helps. You can also discuss your idea in the course Slack if you want feedback, but you don't have to. The final project submission is a separate step with its own deadlines, described above.

## Peer review

The Standard rubric has 11 criteria worth up to 2 points each, for a maximum of 22:

- Problem description: who needs the media, what each run produces and what it helps them do.
- System: a working end-to-end system with the required batch.
- Agent: at least two tools, orchestrating long-running GPU jobs with job IDs and persisted state.
- Image generation, audio generation and video generation each have their own score. For each medium, show the GPU model's outputs in object storage.
- Cost: a cost report that explains the cost per asset or per request.
- Reliability: a killed run resumes without redoing finished work.
- Observability: a trace per request, plus metrics, logs, and a dashboard.
- Reproducibility: the run is reproducible from public MIT code, with pinned versions and inputs.
- Presentation: the work is shared publicly with a clear write-up of what was built, how to run it, and the results.

You can pass with fewer than three media types if you earn a sufficient total score. To pass, submit your project, review three peers and share your work publicly. See the [2026 cohort rubric](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/cohorts/2026/review_criteria/mediagen-capstone.yaml) for the score descriptions used in the two submission attempts.

## Certificate

To earn the course certificate, pass the capstone and complete peer review in the live cohort. Projects run on your own GPU or with another provider are eligible under the same rules. See the [course certificate requirements](https://datatalks.club/courses/production-ai-agents-generative-media#certificate-heading).
