# PostgreSQL Database Schema

## Design Principles

1. PostgreSQL is the source of truth.
2. IDs should be stable.
3. Keep raw source data separate from normalized data where useful.
4. Store application history as events.
5. Never overwrite important historical decisions without an audit trail.
6. Avoid premature complexity.

---

# Core Tables

```text
candidate_profiles
resumes
skills
candidate_skills
projects
companies
jobs
job_requirements
job_matches
applications
application_documents
application_answers
application_events
notifications
workflow_runs
```

---

# 1. candidate_profiles

Purpose: structured candidate information.

Suggested fields:

```text
id
name
email
phone
location
target_roles
preferred_locations
preferred_work_modes
minimum_salary
notice_period
experience_years
profile_json
created_at
updated_at
```

`profile_json` can hold flexible profile details while the schema evolves.

---

# 2. resumes

```text
id
candidate_id
name
version
file_reference
resume_text
is_master
created_at
updated_at
```

Never overwrite a historical resume version used for an application.

---

# 3. skills

```text
id
name
category
normalized_name
created_at
```

---

# 4. candidate_skills

```text
candidate_id
skill_id
proficiency
years_experience
source
```

---

# 5. projects

```text
id
candidate_id
name
description
technologies
metrics
source_text
created_at
updated_at
```

---

# 6. companies

```text
id
name
normalized_name
website
industry
created_at
updated_at
```

---

# 7. jobs

Minimum structure:

```text
id
source
source_job_id
url
title
company_id
location
work_mode
employment_type
salary_min
salary_max
currency
description
posted_at
discovered_at
status
raw_data_json
created_at
updated_at
```

Recommended unique logic:

```text
(source, source_job_id)
```

When source IDs are unavailable, use a controlled deduplication strategy based on URL and normalized job identity.

---

# 8. job_requirements

```text
id
job_id
required_skills
preferred_skills
experience_required
education_required
responsibilities
keywords
application_method
uncertainties
analysis_version
created_at
updated_at
```

---

# 9. job_matches

```text
id
job_id
candidate_id

technical_score
experience_score
role_score
education_score
location_score
work_mode_score
salary_score
other_score

semantic_score
llm_score
final_score

priority
matched_skills
missing_skills
concerns
reasoning

created_at
updated_at
```

---

# 10. applications

```text
id
job_id
candidate_id
status

approved_at
application_ready_at
applied_at

current_resume_id
cover_letter_document_id

source_application_url
external_application_id

rejection_reason
notes

created_at
updated_at
```

---

# 11. application_documents

```text
id
application_id
document_type
version
file_reference
content_hash
created_at
```

Document types:

```text
RESUME
COVER_LETTER
RECRUITER_MESSAGE
OTHER
```

---

# 12. application_answers

```text
id
application_id
question
answer
answer_type
confidence
requires_human_review
approved_by_human
created_at
updated_at
```

---

# 13. application_events

Use an append-only event history.

```text
id
application_id
event_type
old_status
new_status
details_json
created_at
```

Examples:

```text
SHORTLISTED
APPROVED
APPLICATION_READY
SUBMITTED
SCREENING
INTERVIEW
REJECTED
OFFER
WITHDRAWN
```

---

# 14. notifications

```text
id
candidate_id
notification_type
title
message
link
priority
sent_at
read_at
created_at
```

---

# 15. workflow_runs

```text
id
workflow_name
n8n_execution_id
status
started_at
finished_at
error_message
metadata_json
```

---

# Relationships

```text
candidate_profiles
        │
        ├──── resumes
        ├──── projects
        └──── candidate_skills
                    │
                    └──── skills

companies
    │
    └──── jobs
             │
             ├──── job_requirements
             ├──── job_matches
             └──── applications
                        │
                        ├──── application_documents
                        ├──── application_answers
                        └──── application_events
```

---

# Initial Database Milestone

Do not implement every table immediately.

### Milestone 1

Create only:

```text
candidate_profiles
companies
jobs
job_requirements
job_matches
applications
application_events
```

Add document and notification tables when the relevant workflow is implemented.

---

# Migration Rule

Every schema change must be:

1. documented
2. reproducible
3. tested
4. recorded in CHANGELOG.md

Never make undocumented production-only schema changes.
