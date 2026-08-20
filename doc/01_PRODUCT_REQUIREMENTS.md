# Product Requirements — AI Job Search & Application Agent

## 1. Product Objective

Create a system that reduces repetitive job-search work while keeping the candidate in control of important decisions.

The product should help the candidate:

- find jobs
- understand requirements
- decide which jobs are worth applying to
- prepare tailored application material
- review applications
- track applications
- learn from application outcomes

---

# 2. Candidate Profile

The system must maintain a structured candidate profile.

## Required profile areas

### Identity
- Name
- Email
- Phone
- Current location

### Professional
- Target roles
- Experience
- Notice period
- Employment preferences

### Skills
- Programming
- Data
- Machine learning
- Deep learning
- Data engineering
- BI/reporting
- Other skills

### Education
- Degrees
- Institutions
- Graduation years

### Projects
- Project name
- Description
- Technologies
- Evidence/metrics

### Certifications
- Certification name
- Issuer
- Date

### Preferences
- Target locations
- Remote/hybrid/on-site preference
- Minimum acceptable salary
- Employment type
- Excluded roles/companies if any

---

# 3. Job Discovery Requirements

The system shall:

1. Run on a schedule.
2. Query configured job sources.
3. Extract available job information.
4. Normalize different source formats.
5. Validate required fields.
6. Detect duplicates.
7. Store new jobs.
8. Record source and discovery time.

## Minimum job fields

```text
source
source_job_id
url
title
company
location
work_mode
salary
description
posted_at
discovered_at
```

---

# 4. Job Analysis Requirements

For each new job, the system should extract:

- required skills
- preferred skills
- experience requirement
- education requirement
- location
- work mode
- salary
- employment type
- responsibilities
- keywords
- industry
- application method
- possible red flags
- missing information

The output should be structured JSON.

---

# 5. Matching Requirements

Each job should receive a 0–100 match score.

Initial weighting:

| Dimension | Weight |
|---|---:|
| Technical skill match | 30% |
| Experience match | 20% |
| Role relevance | 20% |
| Education match | 10% |
| Location | 5% |
| Work mode | 5% |
| Salary | 5% |
| Other | 5% |

Weights must be configurable.

## Priority

| Score | Priority |
|---:|---|
| 90–100 | HIGH PRIORITY |
| 80–89 | STRONG MATCH |
| 70–79 | REVIEW |
| 60–69 | LOW PRIORITY |
| <60 | REJECT |

These are initial defaults, not permanent rules.

---

# 6. Match Explanation

Every score must have an explanation.

The UI/notification should show:

- matched skills
- missing skills
- experience fit
- location fit
- salary fit
- major concerns
- final recommendation

The candidate should be able to understand why a job received its score.

---

# 7. Application Preparation

For a human-approved job, the system should be able to generate:

1. Tailored resume
2. Cover letter
3. Application question answers
4. Recruiter message where useful
5. Interview preparation

Generated content must be grounded in the candidate profile.

---

# 8. Human Approval Requirements

Human approval is required before:

- final application submission
- legal declarations
- work authorization claims
- salary expectations
- relocation decisions
- sensitive personal questions
- uncertain answers
- any factual claim not supported by the candidate profile

The user must be able to:

- approve
- edit
- skip
- return to review

---

# 9. Application Tracking

Application statuses:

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

The system should store status history, not only the latest status.

---

# 10. Notifications

Notifications should be sent for:

- high-quality new matches
- application ready for review
- human approval required
- automation failure
- interview events
- important status changes

Notifications should link back to the relevant job/application record where possible.

---

# 11. Analytics Requirements

Eventually track:

- jobs discovered
- jobs analyzed
- jobs shortlisted
- applications approved
- applications submitted
- response rate
- interview rate
- offer rate
- rejection rate
- response by role
- response by company
- response by location
- response by match-score range
- response by resume version

---

# 12. Non-Functional Requirements

## Reliability
A failed job source should not stop the entire pipeline.

## Auditability
Important decisions and workflow events should be logged.

## Security
Credentials and personal data must be protected.

## Modularity
Each job source and major AI task should be replaceable.

## Maintainability
A future developer should be able to understand the system from the docs and workflow names.

---

# 13. Out of Scope for MVP

Do not implement initially:

- mass automatic submission
- CAPTCHA bypass
- anti-bot bypass
- complex autonomous agent loops
- advanced frontend
- machine-learning training for ranking
- automatic offer acceptance
- automatic salary negotiation

These may be considered later where appropriate.
