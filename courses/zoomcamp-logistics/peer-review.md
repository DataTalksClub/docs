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

A project attempt moves through four steps. The project page on datatalks.club always shows the step you are in, what comes next and the date.

1. You submit your project by the submission deadline. From the first day the project page shows both the submission deadline and the peer-review deadline.
2. Submissions close shortly after the deadline. The platform then assigns each project to several reviewers and gives each participant who submitted several projects to review (typically 3).
3. You score each assigned project against the course's rubric by the peer-review deadline.
4. After peer review closes, the platform aggregates the reviewer scores into the final project score and emails you the result.

Reviewers earn points for completing reviews on time.

## Number of reviews

Typically 3 projects per submission attempt. The exact number is shown on the project's evaluation page when you are assigned reviews.

If you submit in attempt 1 and again in attempt 2, you get a fresh set of projects to review.

## Assignment timing

The platform assigns reviews itself after submissions close. Nobody opens peer review by hand, and you do not need to wait for an announcement in Slack or Telegram.

- Before the deadline, the project page says when peer review starts ("Peer review starts after ...") and by when the reviews are due.
- After submissions close, the project page says "Reviews are not assigned yet" until the assignment is done.
- When your reviews are assigned, you get an email with the subject "Peer review is open" and links to the projects you review. If you turned submission emails off in your profile, you do not get this email.
- The same list appears on the project's peer-reviews page (see [How to review](#how-to-review)). The project page shows how many of your reviews are done and a "Review your peers" button.

If a day has passed since the time shown as "Peer review starts after ..." and the page still says reviews are not assigned, post in the course Slack channel.

Only participants who submitted the project get assigned reviews. If you did not submit, you can still open the peer-reviews page and volunteer to review projects, but these reviews do not count toward passing.

## Deadline for reviews

Typically one week after the submission deadline. You can find the exact date in four places:

- on the project page, from the first day
- on the cohort page, next to the project ("Peer review by")
- in the submission confirmation email
- in the "Peer review is open" email

If you do not complete your reviews by the deadline:

- You lose the points for those reviews.
- Your project still receives scores from the reviewers it was assigned to, but it fails the project regardless of those scores.
- A failed project means no certificate.

Skipping peer reviews is the most common reason participants who submitted a passing-quality project still do not receive a certificate.

## How to review

Log in to datatalks.club, open the cohort page of your course, and open the project attempt. During peer review the project page shows how many of your reviews are done, the deadline and a "Review your peers" button. The button and the link in the "Peer review is open" email lead to the same peer-reviews page.

The peer-reviews page lists the projects assigned to you and the state of each review. Before reviews are assigned, it shows when peer review starts and by when the reviews are due.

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

The platform scores the project itself after peer review closes. The project page shows the time ("Scoring runs after ..."). You then get an email with the subject "Scores available", and your score appears on the project's results page and on the leaderboard.

If two days have passed since that time and you do not see your score, post in Slack.
