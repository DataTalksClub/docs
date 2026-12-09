---
title: "Peer Review"
layout: default
nav_order: 2
parent: Project and Certificate
grand_parent: Zoomcamp Logistics
---

# Peer Review

Project scoring is done by peer review. Every participant who submits a project also reviews other participants' projects.

## Reasons for peer review

Peer review serves several purposes:

- It scales. Cohorts have hundreds of participants. The cohort lead alone cannot grade all projects.
- It is a learning experience. Reading other projects' code teaches you patterns you would not see otherwise.
- It mirrors real work. Code review is a core engineering skill.

## How it works

After the project submission deadline:

1. Each project is randomly assigned to several reviewers (typically 3 reviewers per project).
2. Each participant who submitted is assigned several projects to review (typically 3).
3. Reviewers score each project against the course's rubric.
4. The final project score is aggregated from the reviewer scores.
5. Reviewers earn points for completing reviews on time.

## Number of reviews

Typically 3 projects per submission attempt. The exact number is shown on the project's evaluation page when you are assigned reviews.

If you submit in attempt 1 and again in attempt 2, you get a fresh set of projects to review.

## Assignment timing

Assignments do not appear automatically after the submission form closes. The cohort lead opens peer review separately. Once it is open, the announcement goes to Slack and Telegram. After the announcement, your assigned projects appear on the project's evaluation page (see [How to review](#how-to-review)).

If the announcement has already gone out and you do not see assignments, post in the course Slack channel.

## Deadline for reviews

Typically one week from when reviews are assigned. The exact deadline is on the project page on datatalks.club.

If you do not complete your reviews by the deadline:

- You lose the points for those reviews.
- Your project still receives scores from the reviewers it was assigned to, but it fails the project regardless of those scores.
- A failed project means no certificate.

Skipping peer reviews is the most common reason participants who submitted a passing-quality project still do not receive a certificate.

## How to review

Log in to datatalks.club, open the cohort page of your course, and open the project attempt. When peer review is open, the project's evaluation page shows your review progress and the projects selected for you to review.

Open a project from your list to see its evaluation form. The form shows the repository and the commit ID the author submitted, the course-specific review criteria, a field for review comments, and an optional field for the time you spent reviewing. Score each criterion and add comments for your peer. You can add up to 2 learning-in-public links per review.

## Reviewing at the submitted commit

The author submitted a specific commit ID. Review the project as it was at that commit, not the latest version of the repo.

GitHub URL pattern to view a specific commit:

```text
https://github.com/user/repo/tree/COMMIT_ID
```

You can browse the project on GitHub at this URL without downloading anything. If you want to run the code locally, check out the project at the submitted commit ID before running.

## Reproducing the project

Reproducing projects you review (running them locally, deploying them) is good learning when you have time.

Sometimes full reproduction is not possible. You may need cloud credentials you do not have, or the setup may take longer than the review window allows. Use your judgment. You can evaluate all the criteria from reading the code and the README without running it.

## Missing project repo

Some submitted repos go private or get deleted between submission and review.

If a repo you are assigned is unavailable:

- Wait a day. Sometimes it is a temporary issue.
- If still unavailable, mark the project with a zero score and note in the review that the repo was unreachable.
- Do not skip the review. You still need to submit it for credit.

The cohort lead handles repeat issues. If you see a pattern (multiple bad repos), flag it in Slack.

## Unfamiliar tech stack

Some students use stacks the course did not teach.

Examples include AWS instead of GCP, or Airflow instead of Mage.

When reviewing such a project:

- Read the README carefully. The participant should explain their choices.
- Use the rubric criteria, which are mostly stack-agnostic ("is there a documented pipeline?", "is the data warehouse used correctly?").
- If something is genuinely unclear, give partial credit and note it in the comments rather than zero.

If you cannot evaluate something, that is fair feedback. The participant did not document well enough.

## Writing a good review

Good reviews follow these rules:

- Be honest. Inflated scores devalue the certificate.
- Be constructive. Point out what could be improved, not just what is missing.
- Be specific. "The README is unclear" is less useful than "the README does not explain how to set the GCP credentials."
- Be reasonable. Most projects have rough edges. Do not penalize a good project for cosmetic issues.

## Plagiarism

If you notice plagiarism while reviewing, give the project zero points for everything and note it in the comments. The cohort lead investigates flagged cases.

Self-plagiarism rules:

- You cannot reuse a project from another course without changes.
- If you passed attempt one, you cannot submit the same project for attempt two (you would get double the points).
- If you failed attempt one, you can improve and resubmit for attempt two.

## Beyond your assignment

You can voluntarily review additional projects. This usually does not earn extra points, but it is useful learning and helps the community.

## Fairness

Peer-review scores are aggregated across multiple reviewers. This smooths out individual harshness or generosity. If one reviewer gave a low score with no justification, post in Slack.

## AI-generated reviews

Using LLMs to draft reviews is fine. But do not let the LLM do the whole thing without looking at the project. Reading other people's code is a major learning opportunity.

## Score timing

After the peer-review window closes, the cohort lead aggregates scores. Final scores typically appear on the project page and the leaderboard 1 to 2 weeks after the review deadline.

If you do not see your score after that window, post in Slack.
