# n8n Workflow Specification

## Naming Convention

Use:

```text
WF-001 | Job Discovery
WF-002 | Job Processing
WF-003 | Job Matching
WF-004 | Human Review
WF-005 | Application Preparation
WF-006 | Application Assistant
WF-007 | Application Tracking
WF-008 | Notifications
WF-009 | Error Handler
```

Keep workflows small enough that a human can understand them.

---

# WF-001 — Job Discovery

## Objective

Collect new jobs from configured sources.

## Flow

```text
Schedule Trigger
      ↓
Load Active Sources
      ↓
Run Source Adapter
      ↓
Normalize Job
      ↓
Validate Required Fields
      ↓
Deduplicate
      ↓
Insert New Jobs
      ↓
Trigger WF-002
```

## Required output

```json
{
  "job_id": "internal-id",
  "source": "source-name",
  "source_job_id": "external-id",
  "url": "application-or-job-url",
  "title": "Data Analyst",
  "company": "Example Company",
  "location": "Noida",
  "work_mode": "Hybrid",
  "salary": null,
  "description": "...",
  "posted_at": null,
  "discovered_at": "timestamp"
}
```

## Failure behavior

- Retry transient source failures.
- Log permanent failures.
- Continue processing other sources.
- Never silently discard failures.

---

# WF-002 — Job Processing

## Objective

Turn a raw job into structured requirements.

## Flow

```text
New Job
  ↓
Validate Description
  ↓
Clean Text
  ↓
LLM JD Analyzer
  ↓
Validate JSON
  ↓
Store Job Requirements
  ↓
Trigger WF-003
```

## Expected AI output

```json
{
  "required_skills": [],
  "preferred_skills": [],
  "experience_required": null,
  "education_required": null,
  "location": null,
  "work_mode": null,
  "salary": null,
  "employment_type": null,
  "responsibilities": [],
  "keywords": [],
  "application_method": null,
  "uncertainties": []
}
```

---

# WF-003 — Job Matching

## Objective

Calculate a configurable match score.

## Flow

```text
Analyzed Job
      ↓
Load Candidate Profile
      ↓
Hard Eligibility Checks
      ↓
Skill Comparison
      ↓
Experience Comparison
      ↓
Role Comparison
      ↓
Location/Work Mode
      ↓
Salary
      ↓
Semantic Similarity
      ↓
Optional LLM Reasoning
      ↓
Calculate Final Score
      ↓
Save Match
```

## Initial weights

```text
Technical skills 30
Experience       20
Role relevance   20
Education        10
Location          5
Work mode         5
Salary            5
Other             5
```

## Score bands

```text
90–100 HIGH PRIORITY
80–89  STRONG MATCH
70–79  REVIEW
60–69  LOW PRIORITY
<60    REJECT
```

---

# WF-004 — Human Review

## Objective

Allow the candidate to decide whether to proceed.

## Flow

```text
High/Strong Match
       ↓
Generate Review Summary
       ↓
Send Notification
       ↓
WAIT FOR HUMAN
       ↓
Approve / Edit / Skip
```

## Review summary must contain

- company
- role
- location
- salary if available
- match score
- matched skills
- missing skills
- concerns
- recommendation
- job URL

---

# WF-005 — Application Preparation

## Trigger

Human approved job.

## Flow

```text
Approved Job
      ↓
Load Candidate Profile
      ↓
Load Master Resume
      ↓
Load Job Requirements
      ↓
Select Relevant Experience
      ↓
Tailor Resume
      ↓
Generate Cover Letter
      ↓
Generate Application Answers
      ↓
Validate Against Candidate Facts
      ↓
Save Application Package
      ↓
Notify Human
```

---

# WF-006 — Application Assistant

## Objective

Assist with the application after approval.

## Flow

```text
Approved Application
      ↓
Open Permitted Application Page
      ↓
Detect Form
      ↓
Map Known Fields
      ↓
Fill Safe Fields
      ↓
Upload Approved Resume
      ↓
Prepare Uncertain Answers
      ↓
STOP FOR HUMAN REVIEW
      ↓
Human Approves
      ↓
Submit if appropriate
      ↓
Record Result
```

## Required STOP conditions

Stop and request human input when:

- information is missing
- answer is uncertain
- legal declaration appears
- work authorization is asked
- salary expectation is asked
- relocation is asked
- a sensitive question appears
- page behavior is unexpected
- anti-bot/CAPTCHA challenge appears

Do not attempt to bypass the challenge.

---

# WF-007 — Application Tracking

## Flow

```text
Application Event
      ↓
Validate
      ↓
Insert Application Event
      ↓
Update Current Status
      ↓
Notify if Important
```

Statuses:

```text
DISCOVERED
ANALYZED
SHORTLISTED
APPROVED
APPLICATION_READY
APPLIED
SCREENING
INTERVIEW
OFFER
REJECTED
WITHDRAWN
```

---

# WF-008 — Notifications

Notifications should be reusable through a sub-workflow.

Inputs:

```text
notification_type
recipient
title
message
link
priority
```

Examples:

- HIGH_MATCH
- APPROVAL_REQUIRED
- APPLICATION_READY
- AUTOMATION_ERROR
- INTERVIEW
- OFFER
- REJECTION

---

# WF-009 — Error Handler

Capture:

```text
workflow_name
execution_id
node_name
error_message
input_reference
timestamp
severity
retry_count
resolved
```

For critical failures, notify the user.

---

# n8n Development Rules

1. Use descriptive node names.
2. Keep credentials outside node text.
3. Use sub-workflows for reusable operations.
4. Avoid giant workflows.
5. Validate AI JSON before database insertion.
6. Log important decisions.
7. Make retries explicit.
8. Make human approval states explicit.
9. Do not hide business logic inside large Code nodes.
10. If a Code node becomes large, consider a reusable service/function.

---

# First n8n Build

Do only this first:

```text
Manual Trigger
   ↓
Sample Job JSON
   ↓
Normalize
   ↓
PostgreSQL Insert
   ↓
PostgreSQL Read
```

Confirm the database works.

Then replace the sample job with the first real source adapter.

Do not build all workflows at once.
