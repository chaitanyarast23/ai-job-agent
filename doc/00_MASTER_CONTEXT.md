# AI Job Search & Application Agent — Master Context

## 1. Project Identity

**Project name:** AI Job Search & Application Agent

**Primary goal:** Build a semi-automated job-search system that discovers relevant jobs, analyzes them against a candidate profile, ranks them, prepares personalized application material, asks the human for approval, assists with application submission, and tracks outcomes.

### Core principle

> **AI prepares → Human approves → Automation executes → System tracks → Feedback improves**

This is not intended to be a blind mass-application bot.

---

## 2. Primary User

The system is initially for one candidate.

Target roles include:
- Data Analyst
- Data Scientist
- ML Engineer
- AI Engineer
- Data Engineer
- Business/Data/AI Operations

The candidate profile must be stored as structured data rather than being hard-coded into prompts.

---

## 3. Technology Direction

### Primary orchestration
- n8n

### Database
- PostgreSQL

### AI
- LLM API with structured JSON output where possible
- Embeddings for semantic matching

### Browser automation
- Playwright or another permitted browser automation mechanism, added only after the intelligence and approval workflow is stable

### Notifications
- Email and/or Telegram initially

### Frontend
- Start simple. n8n plus database-backed views/notifications are acceptable for MVP.
- A Vue/React frontend can be added later.

### Optional code service
- Python/FastAPI only when a task is materially easier or more reliable outside n8n.

---

## 4. High-Level System

```text
Candidate Profile
       ↓
Job Discovery
       ↓
Normalize + Validate
       ↓
Deduplicate
       ↓
JD Analysis
       ↓
Candidate Matching
       ↓
Match Score + Priority
       ↓
Human Review
       ↓
Application Preparation
       ↓
Human Approval
       ↓
Application Assistance
       ↓
Application Tracking
       ↓
Analytics + Feedback
```

---

## 5. Non-Negotiable Rules

1. Never fabricate candidate experience, education, skills, certifications, employment, achievements, salary, or work authorization.
2. Never automatically submit an application without the configured human approval checkpoint.
3. Never design around CAPTCHA solving, anti-bot bypassing, or circumventing platform restrictions.
4. Keep source-specific integrations modular.
5. Keep n8n workflows modular and reusable.
6. Prefer deterministic rules for hard constraints and AI for interpretation.
7. Do not let an LLM silently override hard eligibility constraints.
8. Do not change the database schema without documenting the change.
9. Do not rewrite working components unnecessarily.
10. Every important workflow must have logging and failure handling.
11. Secrets belong in n8n credentials/environment variables, never in workflow text or Git.
12. Use the smallest implementation that satisfies the current milestone.
13. Test every milestone before moving to the next one.
14. Update the changelog after meaningful changes.

---

## 6. Current Development Strategy

Build in this order:

1. Foundation and candidate profile
2. Job discovery
3. Normalization and deduplication
4. JD analysis
5. Matching and scoring
6. Review dashboard/notifications
7. Resume/application preparation
8. Human approval
9. Browser-assisted application workflow
10. Tracking and analytics
11. Feedback optimization

Do not build browser automation first.

---

## 7. Current MVP Definition

The first useful MVP is:

> Collect jobs → store jobs → remove duplicates → analyze JD → score against candidate profile → show high-quality matches → let the human approve/skip.

The MVP does **not** require automatic application submission.

---

## 8. Development Method

Every coding session should follow:

```text
Read docs
  ↓
Confirm current state
  ↓
Identify ONE milestone
  ↓
Implement smallest change
  ↓
Test
  ↓
Report results
  ↓
Update docs/changelog
```

If a requirement is ambiguous, stop and identify the ambiguity instead of inventing a major architectural decision.

---

## 9. Source of Truth

The documentation directory is the source of truth.

Important files:

- `00_MASTER_CONTEXT.md`
- `01_PRODUCT_REQUIREMENTS.md`
- `02_SYSTEM_ARCHITECTURE.md`
- `03_N8N_WORKFLOW_SPECIFICATION.md`
- `04_DATABASE_SCHEMA.md`
- `CHANGELOG.md`

If implementation and documentation disagree, do not silently choose one. Identify the conflict and ask for a decision or update the documentation deliberately.

---

## 10. Current Status

**Phase:** Planning / Foundation

**Completed:** Documentation package

**Next milestone:** Set up repository, n8n, PostgreSQL, candidate profile, and database foundation.

---

## 11. Future Extension

The architecture should eventually support:

- multiple job sources
- configurable target roles
- configurable scoring weights
- multiple resumes
- application document versions
- application status tracking
- interview tracking
- analytics
- feedback from application outcomes

The system should remain modular enough that adding these features does not require rewriting the core workflow.
