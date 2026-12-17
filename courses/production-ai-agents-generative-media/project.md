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

Build a project that generates media on Nebius Serverless AI and publish the source code. Choose the Standard track to build a media generation system or the Research track to test an idea about media generation. Attempt 0 in both tracks has the earliest submission deadline, January 7, 2027. [Track descriptions](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/projects/README.md#choose-a-track)

## Standard requirements

Run the agent on one record first, then use the same workflow for the batch.

- A multimodal agent with at least two tools and at least two GPU media models for image, video or audio.
- An async workload: the agent orchestrates long-running GPU jobs with job IDs, state persistence, and resume, not blocking calls.
- Assets stored in object storage.
- A batch run: 100 records for image and audio assets, 10 records for video assets.
- Evaluation: a golden set plus a regression gate, at the system, agent, and media layers.
- Observability: a trace per request that answers why this cost and why this long, plus metrics, logs, and a dashboard.
- An SLO and a cost report.
- Proof that a killed run resumes without redoing finished work.
- Runs on Nebius Serverless AI (Jobs, Endpoints) as the reference execution layer.
- Release the code under the MIT license and explain how to connect to the model API and object storage. The course examples use an OpenAI-compatible API for LLM calls and an S3-compatible API for object storage.

Bring a CSV or JSONL file with an `id` field. For a product ad generator, each record could contain a product ID, product name, photo URL and short campaign brief. Include a small sample that a reviewer can run.

## Research requirements

Run an experiment that answers a question about media generation.

This is our first time running the Research track. The evaluation criteria are a draft. Share what you want to test, how you would measure it, and which criteria are unclear or hard to apply in [#course-ai-mediagen](https://app.slack.com/client/T01ATQK62F8/C0CEG1BUDKL). We will use your feedback to adjust the criteria to fit the kinds of experiments you want to run.

- State a hypothesis about media generation. For example, can a smaller image model produce acceptable product photos at a lower cost?
- Run a baseline and the approach you want to test on the same inputs. Generate real media on Nebius Serverless AI and show examples from both runs. Explain how you chose the sample.
- Check the quality of the outputs and record a measure that fits your hypothesis, such as cost per accepted result, generation time or peak GPU memory.
- Publish your code, inputs or instructions for obtaining them, model versions, run commands and results so a reviewer can repeat the comparison.

Choose the architecture, number of models and sample size that fit your experiment.

Explore [project ideas for both tracks](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/projects/ideas.md).

## Timeline

Choose an attempt for your track and finish the assigned reviews by its review deadline.

- Module 1 (November 16 to December 6): pick your records, get the first GPU generation working, and, if it helps, use the capstone proposal template to plan your idea.
- Modules 2 to 4 (December 7 to 27) cover the remaining lessons. The course platform lists the project guide, evaluation criteria and attempts in Projects. [Project guide](https://datatalks.club/courses/production-ai-agents-generative-media/2026/project-guide)
- [Capstone Project (Attempt 0)](https://datatalks.club/courses/production-ai-agents-generative-media/2026/project/capstone0): submit by January 7, 2027, and complete peer reviews by January 12, 2027.
- [Capstone Project (Attempt 1)](https://datatalks.club/courses/production-ai-agents-generative-media/2026/project/project-attempt-1): submit by January 15, 2027, and complete peer reviews by January 22, 2027.
- [Capstone Project (Attempt 2)](https://datatalks.club/courses/production-ai-agents-generative-media/2026/project/project-attempt-2): submit by January 29, 2027, and complete peer reviews by February 5, 2027.
- [Research Project (Attempt 0)](https://datatalks.club/courses/production-ai-agents-generative-media/2026/project/research-attempt-0): submit by January 7, 2027, and complete peer reviews by January 12, 2027. [Evaluation criteria](https://datatalks.club/courses/production-ai-agents-generative-media/2026/project/research-attempt-0/criteria)
- [Research Project (Attempt 1)](https://datatalks.club/courses/production-ai-agents-generative-media/2026/project/research-attempt-1): submit by January 15, 2027, and complete peer reviews by January 22, 2027. [Evaluation criteria](https://datatalks.club/courses/production-ai-agents-generative-media/2026/project/research-attempt-1/criteria)
- [Research Project (Attempt 2)](https://datatalks.club/courses/production-ai-agents-generative-media/2026/project/research-attempt-2): submit by January 29, 2027, and complete peer reviews by February 5, 2027. [Evaluation criteria](https://datatalks.club/courses/production-ai-agents-generative-media/2026/project/research-attempt-2/criteria)
- Submission and peer-review deadlines are 23:59:59 UTC on these dates.

## Do I have to submit a proposal?

No. A separate capstone proposal is not required, and there is nothing to hand in before the final submission. The [proposal template](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/projects/proposal-template.md) is optional: use it to plan your idea if it helps. You can also discuss your idea in the course Slack if you want feedback, but you don't have to. The final project submission is a separate step with its own deadlines, described above.

## Project evaluation criteria

Each attempt uses the evaluation criteria for its track. Standard has 11 criteria worth up to 2 points each, for a maximum of 22.

- Problem description: who needs the media, what each run produces and what it helps them do.
- System: a working end-to-end system on Nebius Serverless AI with the required batch.
- Agent: at least two tools, orchestrating long-running GPU jobs with job IDs and persisted state.
- Image generation, audio generation and video generation each have their own score. For each medium, show the GPU model's outputs in object storage.
- Cost: a cost report that explains the cost per asset or per request.
- Reliability: a killed run resumes without redoing finished work.
- Observability: a trace per request, plus metrics, logs, and a dashboard.
- Reproducibility: the run is reproducible from public MIT code, with pinned versions and inputs.
- <a name="presentation"></a>Sharing your project.
  - 0 points. The participant has not published a post or write-up about the project.
  - 1 point. The participant published a post about the project on social media.
  - 2 points. The participant published a detailed blog post about the project and shared a link to it on social media.

Research projects can earn up to 24 points under the draft criteria. The five experiment criteria use scores of 0, 2 or 4. A media generation run for the experiment on Nebius Serverless AI earns 2 points if the submission identifies the Job or Endpoint used. Sharing your project uses the same 0 to 2 scale as Standard. [Research evaluation criteria](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/projects/README.md#research-evaluation-criteria)

If you share your project publicly, include the links in your submission. Explain what you made, how you built or tested it and what you learned.

## Peer review and certificate

Submit the finished project and complete three peer reviews on the course platform. State your track in your repository README. Use the evaluation criteria for the track of each project you review.

Each criterion contributes to the total. Focus on the criteria that fit your project. The course team will announce the minimum score for a certificate after reviewing how the peer review scores are distributed. We expect a well-executed, interesting project to pass.
