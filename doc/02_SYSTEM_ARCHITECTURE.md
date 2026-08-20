# System Architecture — AI Job Search & Application Agent

## 1. Architecture Principle

Use n8n as the orchestration layer.

Use PostgreSQL as the source of structured application/job data.

Use AI for interpretation and generation.

Use deterministic code/rules for validation, scoring calculations, deduplication, and workflow control where practical.

Use browser automation only after the intelligence and human approval layers are stable.

---

# 2. Logical Architecture

```text
                    ┌──────────────────────┐
                    │   Candidate Profile  │
                    │ Resume / Skills /    │
                    │ Preferences / Rules  │
                    └───────────┬──────────┘
                                │
                                ▼
                      ┌───────────────────┐
                      │       n8n         │
                      │  Orchestration    │
                      └─────────┬─────────┘
                                │
       ┌────────────────────────┼────────────────────────┐
       │                        │                        │
       ▼                        ▼                        ▼
 Job Source Adapters       AI Services             Notifications
       │                        │                        │
       └────────────────────────┼────────────────────────┘
                                ▼
                         ┌──────────────┐
                         │ PostgreSQL   │
                         └──────┬───────┘
                                │
                                ▼
                         Matching Engine
                                │
                                ▼
                         Human Review
                                │
                                ▼
                    Application Preparation
                                │
                                ▼
                         Human Approval
                                │
                                ▼
                    Browser-assisted Flow
                                │
                                ▼
                       Application Tracking
                                │
                                ▼
                          Analytics
```

---

# 3. Component Responsibilities

## n8n

Responsible for:

- scheduling
- orchestration
- calling APIs
- transforming data
- invoking AI
- database operations
- notifications
- waiting for approval
- invoking external services
- workflow logging

n8n should not become a single enormous workflow.

---

## PostgreSQL

Responsible for:

- candidate data
- jobs
- companies
- job analysis
- match scores
- applications
- documents metadata
- application events
- workflow events

PostgreSQL is the durable source of truth.

---

## AI Layer

Responsible for:

- job description extraction
- semantic interpretation
- candidate/job reasoning
- resume tailoring
- cover letter generation
- application answer generation
- interview preparation

AI should return structured outputs where possible.

---

## Matching Layer

Responsible for:

- deterministic eligibility checks
- weighted scoring
- semantic similarity
- configurable thresholds
- match explanations

---

## Browser Automation

Responsible for:

- opening permitted application pages
- detecting forms
- filling safe fields
- uploading approved documents
- stopping at human checkpoints
- recording success/failure

Do not use it to bypass anti-bot mechanisms.

---

# 4. Workflow Boundaries

Create separate n8n workflows:

```text
WF-001_JOB_DISCOVERY
WF-002_JOB_PROCESSING
WF-003_JOB_MATCHING
WF-004_HUMAN_REVIEW
WF-005_APPLICATION_PREPARATION
WF-006_APPLICATION_ASSISTANT
WF-007_APPLICATION_TRACKING
WF-008_NOTIFICATIONS
WF-009_ERROR_HANDLER
```

Use n8n sub-workflows for reusable logic.

---

# 5. Data Flow

```text
SOURCE
  ↓
RAW JOB
  ↓
NORMALIZED JOB
  ↓
VALIDATED JOB
  ↓
DEDUPLICATED JOB
  ↓
ANALYZED JOB
  ↓
MATCHED JOB
  ↓
SHORTLISTED JOB
  ↓
APPROVED JOB
  ↓
APPLICATION PACKAGE
  ↓
APPLICATION
  ↓
APPLICATION EVENTS
```

---

# 6. AI Boundaries

AI should not be trusted for:

- exact database calculations
- authorization decisions
- credential handling
- secret management
- inventing candidate facts

AI may recommend or interpret.

Deterministic workflow logic should enforce final rules.

---

# 7. Error Strategy

Every major workflow should have:

- input validation
- retry strategy
- timeout handling
- error logging
- failure notification where important
- ability to resume or manually retry

A failure in one source should not stop other sources.

---

# 8. Security

Use:

- n8n credentials
- environment variables
- database least-privilege credentials
- HTTPS where applicable
- restricted access to candidate data
- no secrets in Git

---

# 9. Scalability Direction

MVP:

```text
n8n
PostgreSQL
LLM
Notifications
```

Later:

```text
n8n
  +
FastAPI
  +
PostgreSQL
  +
Redis
  +
specialized workers
  +
frontend
```

Do not introduce the second architecture until the MVP demonstrates a real need.
