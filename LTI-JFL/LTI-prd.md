# LTI — AI-Agent-Optimized Product Requirements Document

---

## 1. Document purpose

This document is an **AI-agent-optimized PRD** derived from [`LTI-design.md`](./LTI-design.md). It is intended to support both human alignment and AI-assisted incremental implementation.

**Key facts:**

- The original `LTI-design.md` remains the **canonical source of truth** for product strategy, scope, data model, and architecture.
- This document is an **execution-oriented derivative**. It does not redefine strategy, ICP, business model, or MVP scope.
- It is designed so that coding agents (GitHub Copilot, Cursor, Claude Code, Codex, and similar) can implement the product **incrementally, safely, and verifiably** — one bounded phase at a time.
- When this document and `LTI-design.md` conflict, `LTI-design.md` wins.

---

## 2. Source-of-truth and interpretation rules

| Priority | Source | Role |
|---|---|---|
| 1 (highest) | `LTI-design.md` section 4 — PRD | Canonical product-definition source |
| 2 | `LTI-design.md` section 5 — MVP-aligned use cases | Validates end-to-end workflow coverage |
| 3 | `LTI-design.md` section 6 — Logical data model | Defines entity inventory, attributes, and relationships |
| 4 | `LTI-design.md` section 7 — High-level system design | Defines approved architecture and runtime shape |
| 5 | `LTI-design.md` section 8 — Component-level C4 views | Defines internal component decomposition |

**Interpretation rules:**

- Where ambiguity exists, the PRD interpretation must remain **within the MVP boundaries already defined in section 4**.
- Sections 5–8 may refine implementation interpretation only if they do **not** contradict section 4.
- Architecture and data modeling are referenced only to support implementation sequencing and consistency — not to expand product scope.
- If a requirement is not explicitly stated in the source, it must **not** be inferred or invented.

---

## 3. Product summary

| Attribute | Definition |
|---|---|
| **Product** | LTI — a collaboration-first, automation-heavy, AI-assisted full-cycle Applicant Tracking System (ATS) |
| **Target users** | Recruiters, hiring managers, interviewers, recruiting coordinators, talent acquisition leaders |
| **Target buyers** | Head of Talent, VP People, CHRO, HR Director |
| **ICP** | Employer-side mid-market knowledge-work companies (100–1,000 employees) |
| **Product wedge** | Make hiring teams work better together, reduce manual coordination, and improve decision quality with structured workflows and practical AI |
| **Differentiation** | (1) Collaboration-first design, (2) workflow automation across the full recruiter–manager loop, (3) recruiting operations intelligence as a core layer, (4) trustworthy AI assistance embedded in workflows, (5) signal-rich low-friction candidate intake |
| **Business objective** | Win mid-market replacement demand by being visibly better at recruiter–manager collaboration, workflow automation, recruiting ops intelligence, and trustworthy AI assistance |
| **MVP intent** | Deliver the full hiring loop from requisition through onboarding handoff with differentiated collaboration, automation, ops visibility, and basic AI assistance |

---

## 4. MVP scope, non-goals, and boundaries

### 4.1 In-scope MVP capabilities

1. Requisition creation, approval routing, and lifecycle management
2. Structured hiring plan: role brief, success profile, pipeline stages, scorecards, interview kits, team assignment
3. Job posting publication (basic — one posting per requisition is sufficient)
4. Candidate intake: CV upload, extract-first/confirm-second flow, role-specific questions, save/resume, submission
5. Structured candidate profile (logical composite of `Candidate`, `CandidateDocument`, `Application`, `ApplicationResponse`, `AIArtifact`)
6. Candidate duplicate detection and merge support
7. Recruiter triage with AI-assisted candidate summaries
8. Hiring-manager collaboration workspace (task-oriented inbox, pending reviews, approvals, feedback tasks, debrief participation, decision history)
9. Interview coordination: loop planning, interviewer assignment, scheduling state, interview kits
10. Structured interview feedback with criterion-level ratings
11. AI-assisted interview briefs and debrief summaries
12. Collaborative debrief and documented hiring decision with criterion-level rationale
13. Workflow automation: reminders, escalations, approval routing, stage-based candidate communications, handoff triggers
14. Core real-time recruiting ops dashboard: time-in-stage, overdue actions, manager responsiveness, feedback completion, application completion/abandonment, offer status, open alerts
15. Offer creation, approval routing, candidate response tracking
16. Onboarding handoff basics: transfer package, checklist, handoff status
17. Role-based access control with tenant and workflow-assignment scoping
18. Audit logging for sensitive actions
19. AI artifact traceability and human review state

### 4.2 Explicit non-goals

- Full HRIS/HCM platform
- Staffing agency CRM
- Frontline/hourly hiring specialist tool
- Enterprise-global governance-heavy suite
- Fully autonomous AI screening or rejection
- General workflow/BPM engine
- Analytics data warehouse or BI tool
- Talent-pool CRM or nurture campaigns
- Advanced compensation planning or payroll modeling

### 4.3 Deferred capabilities (deliberately later)

- Broad job-board marketplace/syndication depth
- Extensive integration ecosystem
- Deep compliance module by geography
- Advanced workforce planning connections
- Enterprise multi-entity administration
- Advanced AI recommendations and autonomous next-best-action execution
- Verticalized industry templates
- Advanced benchmarking
- Deeper CRM / talent pooling
- Candidate portal beyond application submission
- Full HRIS onboarding execution

### 4.4 Scope boundaries

- The **hiring-manager workspace** is a derived task view over pending approvals, reviews, feedback, offers, and handoff items — not a separate entity or subsystem.
- The **recruiting ops dashboard** is derived from transactional workflow data and `OperationalAlert` — not a separate analytics warehouse.
- **Workflow automation** is bounded to: reminders, escalations, communications, approval routing, alert creation, and handoff triggers. It is not a general-purpose workflow platform.
- **AI assistance** is assistive, labeled, reviewable, and auditable. It never directly mutates workflow state without explicit user action.
- **Onboarding handoff** ends at transfer-package preparation, checklist tracking, and status. Downstream HRIS execution is out of scope.
- **External integrations** in v1: SSO/IdP, email/notification delivery, calendar service, one AI/parsing provider, shallow downstream handoff. No other integrations are required for core workflow completion.

---

## 5. Core actors and workflow overview

### 5.1 Actors

| Actor | System role | Key workflow participation |
|---|---|---|
| **Recruiter** | Primary operator | Creates requisitions, configures hiring plans, triages candidates, coordinates interviews, manages offers, configures automation rules, monitors ops dashboard |
| **Hiring Manager** | Collaborative decision-maker | Reviews/approves requisitions, reviews candidates in task inbox, participates in debrief, records decisions |
| **Interviewer** | Evaluator | Receives interview briefs, conducts interviews, submits structured feedback |
| **Talent Acquisition Leader** | Operations overseer | Monitors recruiting ops dashboard, drills into bottlenecks, triggers corrective actions |
| **Recruiting Coordinator** | Logistics operator | Coordinates interview scheduling, manages logistics |
| **Approver** | Gate-keeper | Approves requisitions and offers |
| **People Operations** | Handoff stakeholder | Completes onboarding handoff checklist items |
| **Candidate** | External applicant | Discovers jobs, uploads CV, confirms extracted data, answers questions, submits application |

### 5.2 End-to-end workflow summary

```
Requisition → Approval → Publication → Candidate Intake → Recruiter Triage → Manager Review → Interview Planning → Interview Execution → Feedback Collection → Debrief → Hiring Decision → Offer Creation → Offer Approval → Offer Sent → Candidate Response → Onboarding Handoff → Ops Visibility (continuous)
```

**Mapped to MVP use cases from `LTI-design.md` section 5:**

| Stage | Use Case |
|---|---|
| Requisition → Publication | UC-1: Create, approve, and publish a structured requisition |
| Candidate Intake | UC-2: Submit an application and create a structured candidate profile |
| Triage → Manager Review | UC-3: Review candidates in the recruiter and hiring-manager workspace |
| Interviews → Decision | UC-4: Coordinate interviews, collect structured feedback, and record a decision |
| Offer → Handoff | UC-5: Generate, approve, and resolve an offer; initiate onboarding handoff |
| Ops Visibility | UC-6: Monitor recruiting operations and act on bottlenecks |

---

## 6. Product requirements normalized for implementation

### RG-1: Requisition and hiring plan management

**Objective:** Establish the role, align recruiter and manager on success criteria, configure the structured evaluation framework, and make the role publishable.

**Business rationale:** Structured hiring is the operating backbone. Without this, the product cannot credibly improve consistency or decision quality.

**In-scope behavior:**
- Requisition creation with title, department, location, employment type, workplace type, headcount, business need, target start date
- Approval routing with ordered steps, due dates, and decision tracking
- Role brief and success profile definition
- Must-have and nice-to-have requirements (structured JSON)
- Pipeline stage configuration with stage types, sequence, SLA targets, and terminal indicators
- Scorecard/evaluation criterion definition per hiring plan and optionally per stage
- Interview kit creation per stage with guidance and prompts
- Hiring team assignment with typed roles
- Job posting creation and publication with visibility control, application dates, and public URL
- Role-specific application question definition per posting

**Explicit out-of-scope behavior:**
- Broad board syndication
- Careers page builder
- Multi-entity administration
- Template marketplace

**Main actors:** Recruiter, Hiring Manager, Approver

**Key dependencies:** Organization and User entities must exist. Permission model must be in place.

**Acceptance conditions:**
- A recruiter can create a requisition, assign a hiring manager, configure a hiring plan, and publish a job posting without leaving the main workflow.
- A hiring manager can review and approve a requisition with visible role requirements and interview plan context.
- Scorecards and interview kits can be attached before candidates advance to interview stages.
- The approval trail is recorded with timestamps.
- Overdue approvals trigger reminders (depends on RG-7 automation).

**Risks/guardrails:**
- Requisition status must follow defined lifecycle: `draft → pending_approval → approved → published → closed → cancelled`.
- Approval steps must support serial ordering.

---

### RG-2: Candidate intake and profile generation

**Objective:** Let candidates apply with low friction while producing a structured candidate and application record for downstream review.

**Business rationale:** Reduces candidate drop-off and improves recruiter signal simultaneously.

**In-scope behavior:**
- CV upload with document storage
- Extraction of structured candidate fields from uploaded CV
- Extract-first / confirm-second flow: candidate sees extracted data and confirms or edits
- Role-specific application questions with typed responses
- Application save/resume with token-based recovery
- Final submission creates or merges candidate record, stores documents and responses, and places application at initial stage
- Submission confirmation to candidate
- Application lifecycle timestamps: `started_at`, `last_saved_at`, `submitted_at`, `abandoned_at`
- Duplicate-candidate detection with merge-into support
- Source attribution tracking

**Explicit out-of-scope behavior:**
- Candidate portal beyond application submission
- Candidate login/account management
- CRM or nurture campaign features
- Advanced parsing beyond basic structured extraction

**Main actors:** Candidate

**Key dependencies:** Published job posting (from RG-1). Object storage for documents. AI/parsing provider for CV extraction.

**Acceptance conditions:**
- A candidate can upload a CV and receive extracted fields for confirmation instead of re-entering all information manually.
- Role-specific questions are presented based on posting configuration.
- Save and resume works without data loss below 1% failure rate for product-side issues.
- Duplicate candidates are detected before creating new records.
- Application friction signals (start, save, submit, abandon) are recorded for analytics.

**Risks/guardrails:**
- Candidate PII must be encrypted at rest and in transit.
- File uploads should use signed-upload paths to avoid burdening the core request path.
- Application submission must not fail silently.

---

### RG-3: Candidate review and collaboration

**Objective:** Support recruiter triage and hiring-manager collaboration using structured evidence, AI summaries, and task-oriented review workflows.

**Business rationale:** This is the strongest differentiator. If LTI becomes the ATS that hiring managers actually like using, that creates real preference and retention.

**In-scope behavior:**
- Recruiter opens application and views AI-assisted candidate summary with requirement-linked evidence
- Recruiter records structured review: recommendation (`advance`, `hold`, `reject`, `request_interview`, `request_more_info`), summary text, linked AI artifact
- Manager inbox item creation with due date when manager review is required
- Manager views concise, decision-ready candidate evidence (not raw application overload)
- Manager records recommendation with rationale
- Candidate stage advancement, hold, or rejection based on evaluation state
- Stage transition recording with timestamps and actor attribution
- Configured communications sent on stage change
- SLA visibility for delayed reviews

**Explicit out-of-scope behavior:**
- Fully autonomous AI-based candidate rejection
- Hidden ranking logic as final decision basis
- CRM-style candidate relationship management

**Main actors:** Recruiter, Hiring Manager

**Key dependencies:** Candidate profile and application data (RG-2). AI artifact generation (RG-9). Pipeline stages and evaluation criteria (RG-1). Notification delivery (RG-7).

**Acceptance conditions:**
- A hiring manager sees all pending candidate reviews, feedback tasks, and approvals in a single task-oriented view.
- The workspace clearly shows overdue actions and required next steps.
- Recruiters and managers can access a shared decision log tied to explicit evaluation criteria.
- AI summaries are clearly labeled as AI-generated and linked to source data.

**Risks/guardrails:**
- AI summaries must never be presented as final hiring decisions.
- Review records must include reviewer identity and timestamp for audit.

---

### RG-4: Interview coordination and structured feedback

**Objective:** Move progressed candidates through interviews with structured feedback, debrief, and documented decision-making.

**Business rationale:** Consistent, structured interview feedback directly improves hiring quality and debrief efficiency.

**In-scope behavior:**
- Interview loop planning per application with stage reference
- Interviewer assignment with participant roles (`interviewer`, `observer`, `coordinator`, `note_taker`)
- Interview kit linkage for interviewer guidance
- Scheduling state tracking (planned → scheduling → scheduled → completed → cancelled)
- AI-generated interview briefs using role and candidate context
- Structured feedback submission: overall recommendation, strengths, concerns, notes, criterion-level ratings with evidence
- Feedback due dates with reminder triggers
- Feedback status tracking: `pending`, `submitted`, `waived`, `late`
- Debrief preparation: consolidated feedback view and AI-assisted debrief summary
- Calendar event reference storage (external calendar sync is integration-dependent)

**Explicit out-of-scope behavior:**
- Full calendar integration implementation (reference and status fields only in MVP)
- Automated interviewer availability matching
- Video interview hosting

**Main actors:** Recruiter, Interviewer, Hiring Manager, Recruiting Coordinator

**Key dependencies:** Application at interview stage (RG-3). Evaluation criteria and interview kits (RG-1). AI artifact generation (RG-9). Notification system (RG-7).

**Acceptance conditions:**
- Recruiters can assign interviewers and collect structured feedback for each stage.
- Interviewers receive role-specific context before interviews.
- Debrief preparation includes consolidated feedback and candidate evidence.
- Overdue feedback is flagged.
- Feedback completion rate is measurable.

**Risks/guardrails:**
- Interview feedback must be stored permanently for audit.
- AI interview briefs must be labeled and traceable to input data.

---

### RG-5: Decision logging

**Objective:** Record the final hiring decision with explicit rationale, participant contributions, and criterion-level assessment.

**Business rationale:** Documented decision-making improves consistency, accountability, and legal defensibility.

**In-scope behavior:**
- Hiring decision recording: type (`hire`, `reject`, `hold`, `no_hire`), outcome status, rationale text, decision timestamp, deciding user
- Decision participant records: stakeholder role, individual recommendation, rationale
- Criterion-level decision assessment: rating and rationale per criterion
- AI debrief summary linkage
- Decision stage reference
- Pipeline and application status update after decision
- Next-step communication trigger

**Explicit out-of-scope behavior:**
- Autonomous AI-driven decisions
- Complex decision-tree logic
- Decision reversal workflows beyond basic `outcome_status` tracking (`proposed`, `confirmed`, `reversed`)

**Main actors:** Recruiter, Hiring Manager

**Key dependencies:** Interview feedback (RG-4). Evaluation criteria (RG-1). AI debrief summary (RG-9).

**Acceptance conditions:**
- A documented hiring decision exists for every completed pipeline run.
- Decisions include participant-level recommendations and criterion-level rationale.
- The decision log is accessible from the application view.

**Risks/guardrails:**
- Decisions must be auditable with actor, timestamp, and rationale.

---

### RG-6: Offer and onboarding handoff

**Objective:** Convert a hire decision into an approved offer, track candidate response, and launch onboarding handoff without re-entering data.

**Business rationale:** Reinforces the full-cycle promise and improves operational continuity.

**In-scope behavior:**
- Offer creation from application/decision context with compensation summary, terms, proposed start date, expiration
- Offer versioning for revised offers
- Offer approval routing with ordered steps, due dates, and decision tracking
- Offer lifecycle: `draft → pending_approval → approved → sent → accepted → declined → withdrawn → expired`
- Candidate response tracking with timestamps
- Onboarding handoff record creation upon offer acceptance
- Handoff target system designation
- Transfer package (JSON metadata)
- Handoff checklist items with assignee, due date, and status
- Handoff lifecycle: `pending → in_progress → sent → acknowledged → completed → failed`

**Explicit out-of-scope behavior:**
- Full HRIS onboarding execution
- Compensation planning depth
- Contract generation or e-signature integration
- Payroll system integration

**Main actors:** Recruiter, Approver, Candidate, People Operations

**Key dependencies:** Hiring decision (RG-5). Approval routing pattern (shared with RG-1). Notification system (RG-7).

**Acceptance conditions:**
- Recruiters can generate and route offers for approval in-product.
- Accepted candidates can be moved into a defined onboarding handoff workflow without re-entering core information.
- Offer approval trail is recorded.
- Handoff checklist items are trackable by assignee.

**Risks/guardrails:**
- Offer data contains sensitive compensation information — access must be scoped.
- Overdue offer approvals must trigger reminders.

---

### RG-7: Workflow automation

**Objective:** Reduce manual coordination by automating reminders, escalations, communications, approval routing, and handoff triggers.

**Business rationale:** Direct efficiency lever that produces visible ROI by reducing administrative work and time-to-hire.

**In-scope behavior:**
- `WorkflowAutomationRule` configuration: name, scope (organization/requisition/posting), trigger type, conditions (JSON), action type, template key, active flag
- Supported trigger types: `due_date_missed`, `stage_changed`, `status_changed`, `offer_accepted`
- Supported action types: `send_reminder`, `send_candidate_message`, `escalate`, `create_alert`, `route_approval`, `start_handoff`
- Notification creation and delivery: internal (user-targeted) and candidate-facing
- Notification channels: `email`, `in_app`, `sms` (SMS optional in MVP)
- Notification delivery state tracking: `queued → sent → delivered → failed → read`
- Rule evaluation triggered by internal domain events (async)
- Admins or recruiters can configure rules without engineering support

**Explicit out-of-scope behavior:**
- General-purpose workflow/BPM engine
- Complex conditional branching or scripting
- Custom code execution in rules
- Multi-step orchestration flows

**Main actors:** Recruiter (configuration), System (execution)

**Key dependencies:** Domain events from all workflow modules. Notification delivery provider.

**Acceptance conditions:**
- Automated reminders are sent when configured deadlines are missed.
- Offer and handoff workflows can trigger downstream tasks after candidate acceptance.
- Rules can be created, enabled, and disabled without code changes.
- Notification delivery state is tracked.

**Risks/guardrails:**
- Rules must remain bounded — no general-purpose workflow expansion.
- Rule changes must be audit-logged.
- Notification failures must be visible.

---

### RG-8: Recruiting ops visibility

**Objective:** Give recruiters and talent leaders real-time visibility into funnel health, overdue actions, and stalled workflows.

**Business rationale:** Turns LTI from a workflow system into a decision-support system.

**In-scope behavior:**
- Time-in-stage by role and team (derived from `ApplicationStageTransition`)
- Hiring-manager responsiveness (derived from review/feedback due dates and completion timestamps)
- Feedback completion rate and delay alerts
- Overdue approvals, reviews, and feedback items
- Application completion and abandonment analytics (derived from application lifecycle timestamps)
- Offer status visibility
- Stuck-role diagnostics (roles exceeding configurable stage-SLA thresholds)
- `OperationalAlert` persistence: type, severity, status, metric value, threshold value, detection/resolution timestamps
- Alert types: `stage_delay`, `overdue_review`, `overdue_feedback`, `slow_manager_response`, `application_drop_off`, `offer_stalled`
- Drill-down into stuck requisition, application, interview loop, or offer
- Corrective action entry points (trigger follow-up, adjust rule)
- Alert lifecycle: `open → acknowledged → resolved`

**Explicit out-of-scope behavior:**
- Separate analytics data warehouse
- Source-to-hire funnel analysis beyond basic source attribution
- Advanced benchmarking across companies
- Custom report builder

**Main actors:** Talent Acquisition Leader, Recruiter

**Key dependencies:** Stage transitions, due dates, lifecycle timestamps from all workflow entities. `WorkflowAutomationRule` evaluation (RG-7). Projection/read-model infrastructure.

**Acceptance conditions:**
- Recruiters and talent leaders can view current time-in-stage, overdue feedback, and manager responsiveness in-product.
- Roles exceeding configurable delay thresholds are surfaced as stuck or at risk.
- Application completion and abandonment data is visible for each role.
- Alerts can be acknowledged and resolved.

**Risks/guardrails:**
- Dashboard data must be reconcilable to underlying workflow state.
- Projection freshness must be near-real-time (event-driven, not batch).

---

### RG-9: AI assistance

**Objective:** Accelerate recruiter and manager tasks with assistive AI while preserving human judgment and auditability.

**Business rationale:** Reduces reading, writing, and coordination work without becoming a black-box gatekeeper.

**In-scope behavior:**
- `AIArtifact` entity with traceability: related entity type/ID, artifact type, generator label, input reference JSON, output text, review status, reviewer
- Artifact types: `candidate_summary`, `evidence_map`, `interview_brief`, `debrief_summary`, `message_draft`
- Review statuses: `draft`, `reviewed`, `edited`, `accepted`, `rejected`
- CV parsing and structured field extraction (used in candidate intake)
- Candidate summary generation tied to job requirements
- Interview brief generation per interviewer using role and candidate context
- Debrief summary generation from consolidated feedback
- Draft candidate communications
- All AI outputs labeled as AI-generated
- All AI outputs reviewable and editable before use in sensitive actions
- Input traceability (what data was used to generate the output)

**Explicit out-of-scope behavior:**
- Hidden ranking logic as final decision basis
- Fully autonomous rejection logic
- Unsupported claims about candidate suitability
- Next-best-action execution without human confirmation
- Advanced AI recommendations beyond basic summaries and drafts
- Model training or fine-tuning
- Multiple AI provider orchestration

**Main actors:** Recruiter (primary consumer), Hiring Manager (secondary consumer)

**Key dependencies:** Candidate data, application data, role requirements, interview feedback. External AI/parsing provider.

**Acceptance conditions:**
- AI summaries are clearly labeled and presented as assistive output, not final decisions.
- Users can review and edit AI-generated drafts before sending or saving sensitive outputs.
- AI-generated content is traceable to relevant candidate inputs, role requirements, or workflow context.
- AI artifacts are stored with generation metadata and human review state.

**Risks/guardrails:**
- Employment-related AI is high-risk under EU AI Act — auditability is mandatory.
- No unreviewed high-stakes autonomous decisioning.
- Human review on sensitive communications.

---

### RG-10: Security, auditability, and governance

**Objective:** Ensure the system is secure, auditable, and compliant with basic governance requirements.

**Business rationale:** Necessary for enterprise trust, legal defensibility, and regulatory readiness.

**In-scope behavior:**
- Role-based access control: `user_type` (recruiter, hiring_manager, interviewer, coordinator, talent_leader, admin) combined with tenant scope, requisition team membership, and workflow assignment
- SSO/OIDC authentication for internal users
- Public/token-based access for candidate flows
- Tenant isolation through application logic, authorization, and data scoping (`organization_id` on all tenant-owned entities)
- Audit logging for: approvals, stage changes, feedback submission, decisions, offer actions, handoff actions, rule changes, AI review actions
- Candidate PII encryption at rest and in transit
- Short-lived signed access for candidate files in object storage
- Rate-limiting and bot protection on public application endpoints
- Configurable data retention and deletion policies
- Correlation IDs on all sync requests and async events

**Explicit out-of-scope behavior:**
- Per-tenant runtime isolation (physical separation)
- Advanced compliance modules by geography
- GDPR-specific tooling beyond basic retention/deletion
- Enterprise SSO federation beyond standard OIDC

**Main actors:** All (system-wide concern)

**Key dependencies:** SSO/IdP provider.

**Acceptance conditions:**
- Authorization prevents cross-tenant data access.
- Sensitive actions are logged with actor, timestamp, and action type.
- Candidate PII is not exposed in logs or unprotected storage.
- AI-generated content is traceable and review-state is recorded.

**Risks/guardrails:**
- Authorization must be enforced in the backend, not only in the UI.
- Audit log gaps on sensitive actions are blockers.

---

## 7. Cross-cutting constraints and guardrails

Coding agents must respect the following constraints at all times during implementation.

### 7.1 Tenant awareness

- Every tenant-scoped entity must carry `organization_id`.
- All queries, commands, and projections must filter by the authenticated tenant.
- Cross-tenant data access is never permitted.

### 7.2 Role-based access and workflow-scoped permissions

- Access decisions combine: tenant context, `user_type`, requisition team membership, and specific workflow assignment (approver, reviewer, interviewer, decision participant).
- Backend authorization is mandatory — UI-only access control is insufficient.
- Hiring-manager access is scoped to requisitions where they are assigned.

### 7.3 Auditability

- Audit records must exist for: approvals, stage transitions, feedback submission, hiring decisions, offer actions, handoff actions, automation rule changes, and AI review actions.
- Every audit record must include actor identity, timestamp, and action description.
- Audit records are append-only.

### 7.4 AI human-in-the-loop

- AI-generated outputs are always assistive — never autonomous final decisions.
- Sensitive AI outputs (candidate communications, rejection rationale) require human review before send/save.
- AI artifacts must be clearly labeled as AI-generated in the UI.

### 7.5 Explainability and traceability

- Every `AIArtifact` must store `input_reference_json` documenting what data was used.
- Every `AIArtifact` must store `generator_label` identifying the model/service.
- Review status (`draft`, `reviewed`, `edited`, `accepted`, `rejected`) must be tracked.

### 7.6 Data privacy and PII handling

- Candidate PII must be encrypted at rest and in transit.
- Candidate files must use signed URLs with short expiration.
- PII must not appear in application logs.
- Retention and deletion policies must be configurable per tenant.

### 7.7 Reliability

- Core workflow commands (create requisition, submit application, record decision, submit offer) must be synchronous and transactional.
- Candidate application submission must not fail silently.
- Async processing must use an outbox pattern for reliable event publication.
- Workers must be idempotent.

### 7.8 Reporting consistency

- Recruiting ops dashboard data must be reconcilable to the underlying transactional state.
- Projection updates must be event-driven, not batch.
- `OperationalAlert` must reflect current state, not stale snapshots.

### 7.9 Integration boundary rules

- MVP integrations are limited to: SSO/IdP, email/notification delivery, calendar service, AI/parsing provider, shallow downstream handoff.
- Core in-product workflow must function without external integrations where avoidable.
- Calendar integration is represented by reference fields and status — not full bidirectional sync.
- Downstream HRIS handoff is shallow: transfer package and status tracking only.

### 7.10 Anti-scope-creep rules

- Do not implement features marked as "deliberately later" in section 4.3.
- Do not build a general-purpose workflow engine.
- Do not build a separate analytics warehouse.
- Do not build a candidate portal beyond application submission.
- Do not build CRM or talent-pool features.
- Do not implement autonomous AI decisioning.
- Do not add integrations beyond the approved v1 set.
- Do not introduce new entities not present in the logical data model (section 6 of `LTI-design.md`) without explicit approval.

---

## 8. Execution phases for AI coding agents

### Phase 1 — Foundation: tenant model, identity, and core domain skeleton

**Goal**  
Establish the multi-tenant foundation, user identity, authorization framework, and core domain entity skeletons that every subsequent phase depends on.

**Why this phase exists now**  
Every workflow entity is scoped by `Organization`. Every command requires authenticated user context and authorization. Nothing else can be built safely without this foundation.

**Depends on**  
- None (first phase)

**Unlocks**  
- All subsequent phases

**In scope**  
- `Organization` entity: create, read, status management
- `User` entity: create, read, update status, associate with organization
- SSO/OIDC authentication stub or integration for internal users
- Tenant resolution middleware (resolve `organization_id` from auth context)
- Authorization framework: role-based (`user_type`) + tenant-scoped checks
- API adapter skeleton: Internal ATS API adapter, Candidate API adapter
- Database setup: PostgreSQL with multi-tenant schema conventions (`organization_id` on all tenant-owned tables)
- Outbox table skeleton for domain event publishing
- Audit log table and basic audit-write service
- Health check and basic observability (correlation ID propagation)
- Project structure following hexagonal modular monolith conventions

**Out of scope**  
- Workflow-specific entities (requisitions, applications, etc.)
- UI implementation
- External integrations beyond SSO stub
- AI features
- Notification delivery
- Candidate-facing flows

**Primary actors affected**  
Admin (for setup)

**Main requirements covered**  
RG-10 (security, auditability, governance)

**Relevant source anchors**  
- `LTI-design.md` §6.3: Organization, User entities
- `LTI-design.md` §7.1.2: Architectural defaults (tenancy, security)
- `LTI-design.md` §7.4: Authentication, authorization, security
- `LTI-design.md` §8.3: ATS Core Backend components (Identity & Authorization)

**Expected deliverables**  
- Database schema: `Organization`, `User`, outbox, audit_log tables
- Domain models: Organization, User
- API: user CRUD, organization management, auth endpoints
- Middleware: tenant resolution, authorization, correlation ID
- Audit service: append-only audit writes
- Integration tests for tenant isolation and auth

**Verification / definition of done**  
- A user can authenticate and receive a session scoped to their organization.
- API requests without valid auth are rejected.
- Queries are filtered by tenant — cross-tenant access returns empty/forbidden.
- Audit records are written for user creation and organization changes.
- Outbox table exists and can accept event records.
- Correlation IDs propagate through request/response.

**Change limits**  
- Must not implement any workflow-specific logic.
- Must not add UI.
- Must not connect to AI or notification providers.
- Must not implement candidate-facing routes beyond API adapter skeleton.

---

### Phase 2 — Requisition and hiring plan management

**Goal**  
Implement the full requisition lifecycle, approval routing, structured hiring plan, pipeline stages, evaluation criteria, interview kits, team assignment, and job posting.

**Why this phase exists now**  
Requisitions and hiring plans define the upstream context that every other workflow entity references: applications belong to requisitions, reviews use criteria from hiring plans, interviews use kits from stages.

**Depends on**  
Phase 1 (Organization, User, auth, tenant scoping, audit)

**Unlocks**  
Phase 3 (candidate intake requires a published job posting), Phase 4 (review requires criteria), Phase 5 (interviews require kits and stages)

**In scope**  
- `Requisition` entity: full CRUD, lifecycle states, recruiter/manager assignment
- `RequisitionApproval` entity: ordered approval steps with due dates and decisions
- `HiringPlan` entity: role summary, success profile, requirements (JSON), versioning
- `PipelineStage` entity: ordered stages with types, SLA targets, terminal indicators
- `EvaluationCriterion` entity: criteria per plan and optionally per stage, rating scales
- `InterviewKit` entity: per-stage guidance and prompts
- `RequisitionTeamMember` entity: team role assignments
- `JobPosting` entity: publication, visibility, status, application dates, URL, posting-level application questions
- `ApplicationQuestion` entity: role-specific questions per posting
- Internal ATS API endpoints for all above entities
- Internal ATS UI: requisition creation flow, approval management, hiring plan configuration, posting management
- Authorization: only assigned team members and appropriate roles can access requisition data
- Audit logging for approvals, requisition status changes
- Domain events: `RequisitionSubmitted`, `RequisitionApproved`, `RequisitionPublished`

**Out of scope**  
- Candidate-facing application flow
- Candidate data
- AI features
- Workflow automation execution (rules can be defined but not yet evaluated)
- Ops dashboard
- Offer/handoff

**Primary actors affected**  
Recruiter, Hiring Manager, Approver

**Main requirements covered**  
RG-1 (requisition and hiring plan management)

**Relevant source anchors**  
- `LTI-design.md` §4.10 FR-1, FR-2
- `LTI-design.md` §4.13 AC-1
- `LTI-design.md` §5.2 UC-1
- `LTI-design.md` §6.3: Requisition, RequisitionApproval, HiringPlan, PipelineStage, EvaluationCriterion, InterviewKit, RequisitionTeamMember, JobPosting, ApplicationQuestion

**Expected deliverables**  
- Database schema: all entities listed above
- Domain models with lifecycle validation
- Internal API endpoints: requisition CRUD, approval actions, hiring plan CRUD, stage/criteria/kit management, posting management, question management
- UI pages: requisition list, requisition detail/edit, approval actions, hiring plan editor, posting management
- Integration tests: requisition lifecycle, approval flow, hiring plan configuration
- Unit tests: domain validation rules, authorization checks

**Verification / definition of done**  
- Recruiter can create a requisition, configure a full hiring plan, assign a team, and publish a job posting.
- Approval routing works with serial step ordering and due dates.
- Requisition status transitions follow the defined lifecycle.
- Hiring plan with stages, criteria, and kits is persisted and retrievable.
- Job posting is accessible via public URL (read-only for now — candidate submission comes in Phase 3).
- All operations are tenant-scoped and authorized.
- Audit records exist for approval decisions and status changes.

**Change limits**  
- Must not implement candidate-facing submission flow.
- Must not implement AI features.
- Must not implement notification delivery.
- Must not implement ops dashboard.

---

### Phase 3 — Candidate intake and profile generation

**Goal**  
Implement the candidate-facing application flow and create structured candidate profiles.

**Why this phase exists now**  
Candidate data is the input to all downstream review, interview, and decision workflows. Without structured candidate records, nothing downstream can function.

**Depends on**  
Phase 2 (published job posting with application questions must exist)

**Unlocks**  
Phase 4 (candidate review requires applications and candidate data)

**In scope**  
- `Candidate` entity: master profile with PII, consent, duplicate-merge support
- `CandidateDocument` entity: CV/resume storage with parsed text and extraction JSON
- `Application` entity: full lifecycle, stage reference, source attribution, all timestamps (started, saved, submitted, abandoned, withdrawn, rejected)
- `ApplicationResponse` entity: answers to posting questions
- `ApplicationStageTransition` entity: stage movement history
- Candidate API endpoints: load posting, start application, upload document, get extraction results, confirm/edit profile, save progress, submit application
- Object storage integration for document upload (signed-upload path recommended)
- CV parsing integration: send document to AI/parsing provider, receive structured extraction, store as `CandidateDocument.extraction_json`
- Duplicate-candidate detection (email-based matching at minimum)
- Save/resume with token-based recovery
- Submission confirmation (in-product acknowledgement)
- Candidate Application Web App UI: job posting view, upload flow, extraction confirmation, question form, save/resume, submission confirmation
- Application friction signal capture (timestamps for analytics)

**Out of scope**  
- AI candidate summaries (those are generated on-demand during review in Phase 4)
- Recruiter or manager review UI
- Interview coordination
- Notification delivery to candidate (beyond in-app confirmation)
- Candidate portal or login

**Primary actors affected**  
Candidate

**Main requirements covered**  
RG-2 (candidate intake and profile generation)

**Relevant source anchors**  
- `LTI-design.md` §4.10 FR-4
- `LTI-design.md` §4.13 AC-4
- `LTI-design.md` §5.2 UC-2
- `LTI-design.md` §6.3: Candidate, CandidateDocument, Application, ApplicationQuestion, ApplicationResponse, ApplicationStageTransition
- `LTI-design.md` §7.2: Candidate Application Web App, object storage
- `LTI-design.md` §8.5: Candidate Application Web App components

**Expected deliverables**  
- Database schema: Candidate, CandidateDocument, Application, ApplicationResponse, ApplicationStageTransition
- Domain models with lifecycle validation
- Candidate API endpoints: posting read, application start, document upload, extraction polling, profile confirmation, question responses, save/resume, submit
- Object storage adapter for document upload
- AI/parsing adapter for CV extraction
- Candidate Web App UI: posting page, upload step, confirmation step, questions step, review/submit step
- Duplicate detection service
- Domain events: `ApplicationSubmitted`
- Integration tests: full application flow, save/resume, duplicate detection
- Unit tests: application lifecycle, extraction handling

**Verification / definition of done**  
- Candidate can upload a CV and see extracted fields for confirmation.
- Candidate can answer role-specific questions.
- Save and resume works correctly with token recovery.
- Submission creates a complete application record at the initial pipeline stage.
- Documents are stored in object storage with signed access.
- Duplicate candidates are flagged on matching email.
- Application timestamps are recorded for analytics.
- Candidate PII is encrypted at rest.

**Change limits**  
- Must not implement recruiter/manager review features.
- Must not implement AI candidate summaries (extraction only).
- Must not implement notification delivery to candidates.
- Must not modify requisition or hiring plan schema.

---

### Phase 4 — Candidate review and hiring-manager collaboration

**Goal**  
Implement recruiter triage, AI-assisted candidate summaries, the hiring-manager task inbox, and structured review workflows.

**Why this phase exists now**  
Candidate review is the core collaboration differentiator. It requires candidate data (Phase 3) and evaluation criteria (Phase 2).

**Depends on**  
Phase 2 (evaluation criteria, pipeline stages), Phase 3 (candidate and application data)

**Unlocks**  
Phase 5 (interview coordination requires reviewed/advanced candidates)

**In scope**  
- `CandidateReview` entity: recruiter and manager reviews with recommendation, summary, AI artifact link, due date, completion timestamp
- `AIArtifact` entity: candidate summary generation, storage, traceability, review state
- AI candidate summary generation: call AI provider with candidate data + role requirements, store result as `AIArtifact`
- Recruiter review UI: application detail with AI summary, requirement-linked evidence, structured review form
- Manager workspace UI: task-oriented inbox showing pending reviews/approvals/feedback, overdue indicators, candidate evidence view
- Stage advancement: recruiter advances, holds, or rejects candidate; `ApplicationStageTransition` recorded
- Stage-based internal communication triggers (domain events for later automation)
- Shared decision log view (reviews by stage, reviewer, recommendation)
- AIArtifact registry component: store, retrieve, track review status

**Out of scope**  
- Interview coordination and feedback
- Hiring decisions (final debrief decision)
- Offer workflow
- Full notification delivery (domain events emitted but notification dispatch is Phase 7)
- Ops dashboard projections

**Primary actors affected**  
Recruiter, Hiring Manager

**Main requirements covered**  
RG-3 (candidate review and collaboration), RG-9 (AI assistance — candidate summaries only)

**Relevant source anchors**  
- `LTI-design.md` §4.10 FR-3, FR-5, FR-9
- `LTI-design.md` §4.13 AC-2, AC-4, AC-7
- `LTI-design.md` §5.2 UC-3
- `LTI-design.md` §6.3: CandidateReview, AIArtifact
- `LTI-design.md` §7.3: AI-assisted features
- `LTI-design.md` §8.3: Candidate Review & Signal Extraction Component, AIArtifact Registry Component

**Expected deliverables**  
- Database schema: CandidateReview, AIArtifact
- Domain models with review lifecycle validation
- AI provider adapter for candidate summary generation
- Internal API endpoints: request review, submit review, get candidate evidence, get AI summary, stage transitions
- Manager workspace UI: inbox, candidate review, evidence view, review form
- Recruiter UI: triage view, AI summary display, review form, stage actions
- Domain events: `CandidateReviewRequested`, `CandidateReviewCompleted`
- Integration tests: review workflow, AI summary generation, stage transitions
- Unit tests: review validation, AI artifact storage

**Verification / definition of done**  
- Recruiter can view an AI-assisted candidate summary linked to role requirements.
- Recruiter can record a structured review with recommendation.
- Manager inbox shows all pending reviews with due dates and overdue indicators.
- Manager can view candidate evidence and record a recommendation.
- Stage transitions are recorded with timestamps and actor.
- AI summaries are labeled as AI-generated and traceable to inputs.
- All operations are tenant-scoped and authorized.

**Change limits**  
- Must not implement interview feedback or scheduling.
- Must not implement hiring decisions.
- Must not implement notification dispatch (events only).
- Must not modify candidate intake flow.
- Must not add new entity types beyond CandidateReview and AIArtifact.

---

### Phase 5 — Interview coordination and structured feedback

**Goal**  
Implement interview loop planning, interviewer assignment, scheduling state, AI interview briefs, structured feedback collection, and debrief preparation.

**Why this phase exists now**  
Interview coordination depends on reviewed candidates at interview stages (Phase 4) and on interview kits and criteria (Phase 2).

**Depends on**  
Phase 2 (interview kits, evaluation criteria, pipeline stages), Phase 4 (candidates at interview stage, AI artifact infrastructure)

**Unlocks**  
Phase 6 (hiring decisions require consolidated interview feedback)

**In scope**  
- `Interview` entity: full CRUD, scheduling state, stage/kit/coordinator references, calendar event reference
- `InterviewParticipant` entity: interviewer assignment with roles and attendance status
- `InterviewFeedback` entity: structured feedback with overall recommendation, strengths, concerns, notes, due date, status
- `FeedbackCriterionRating` entity: criterion-level scores and evidence
- AI interview brief generation: `AIArtifact` of type `interview_brief` using role/candidate context
- Debrief preparation view: consolidated feedback, AI debrief summary generation
- Internal API endpoints: plan interview loop, assign interviewers, update scheduling state, submit feedback, get debrief package
- Interview coordination UI: loop planner, interviewer assignment, scheduling state tracker
- Interviewer UI: interview brief view, feedback form with criterion ratings
- Debrief UI: consolidated feedback view, AI debrief summary
- Domain events: `InterviewScheduled`, `InterviewFeedbackSubmitted`

**Out of scope**  
- Full calendar integration (reference fields and status only)
- Video interview hosting
- Automated interviewer availability matching
- Final hiring decision recording (Phase 6)
- Notification dispatch (events only)

**Primary actors affected**  
Recruiter, Interviewer, Hiring Manager, Recruiting Coordinator

**Main requirements covered**  
RG-4 (interview coordination and structured feedback), RG-9 (AI assistance — interview briefs and debrief summaries)

**Relevant source anchors**  
- `LTI-design.md` §4.10 FR-7, FR-9
- `LTI-design.md` §4.13 AC-5, AC-7
- `LTI-design.md` §5.2 UC-4
- `LTI-design.md` §6.3: Interview, InterviewParticipant, InterviewFeedback, FeedbackCriterionRating
- `LTI-design.md` §8.3: Interview Coordination & Structured Feedback Component

**Expected deliverables**  
- Database schema: Interview, InterviewParticipant, InterviewFeedback, FeedbackCriterionRating
- Domain models with scheduling and feedback lifecycle validation
- AI provider calls for interview brief and debrief summary generation
- Internal API endpoints: all interview coordination, feedback, and debrief endpoints
- UI: interview loop planner, feedback form, debrief view
- Domain events for interview lifecycle
- Integration tests: interview flow, feedback submission, debrief package
- Unit tests: scheduling state transitions, feedback validation

**Verification / definition of done**  
- Recruiter can plan an interview loop and assign interviewers.
- Interviewers receive role-specific interview briefs (AI-generated, labeled, traceable).
- Interviewers can submit structured feedback with criterion-level ratings.
- Overdue feedback is identifiable by status and due date.
- Debrief view shows consolidated feedback and AI debrief summary.
- All feedback is stored permanently for audit.

**Change limits**  
- Must not implement hiring decision recording.
- Must not implement offer workflow.
- Must not implement full calendar sync.
- Must not modify review or intake workflows.

---

### Phase 6 — Hiring decision, offer, and onboarding handoff

**Goal**  
Implement documented hiring decisions, offer workflow with approval routing, candidate response tracking, and onboarding handoff basics.

**Why this phase exists now**  
Decisions depend on consolidated interview feedback (Phase 5). Offers depend on decisions. Handoff depends on accepted offers. This completes the end-to-end hiring workflow.

**Depends on**  
Phase 5 (interview feedback for debrief/decision), Phase 2 (evaluation criteria for decision assessment), Phase 4 (AI artifact infrastructure)

**Unlocks**  
Phase 7 (workflow automation can now operate across the full lifecycle), Phase 8 (ops dashboard has full lifecycle data)

**In scope**  
- `HiringDecision` entity: decision type, outcome status, rationale, AI artifact link, decision stage, deciding user
- `DecisionParticipant` entity: stakeholder role, recommendation, rationale
- `DecisionCriterionAssessment` entity: criterion-level rating and rationale
- `Offer` entity: full lifecycle, versioning, compensation summary, terms, dates, approval routing
- `OfferApproval` entity: ordered approval steps with due dates and decisions
- `OnboardingHandoff` entity: handoff lifecycle, target system, transfer package JSON
- `OnboardingHandoffItem` entity: checklist items with assignee, status, due date
- Internal API endpoints: record decision, manage offers, approve offers, track candidate response, initiate handoff, manage handoff items
- Decision UI: structured debrief, decision form with participant inputs and criterion assessments
- Offer UI: offer creation, approval routing, candidate response tracking
- Handoff UI: checklist management, status tracking
- Domain events: `HiringDecisionRecorded`, `OfferSubmittedForApproval`, `OfferAccepted`, `HandoffStarted`, `HandoffCompleted`

**Out of scope**  
- Full HRIS integration
- Contract/e-signature generation
- Compensation planning
- Candidate communication delivery (events only — notification dispatch in Phase 7)

**Primary actors affected**  
Recruiter, Hiring Manager, Approver, Candidate (offer response), People Operations (handoff)

**Main requirements covered**  
RG-5 (decision logging), RG-6 (offer and onboarding handoff)

**Relevant source anchors**  
- `LTI-design.md` §4.10 FR-10
- `LTI-design.md` §4.13 AC-8
- `LTI-design.md` §5.2 UC-5
- `LTI-design.md` §6.3: HiringDecision, DecisionParticipant, DecisionCriterionAssessment, Offer, OfferApproval, OnboardingHandoff, OnboardingHandoffItem

**Expected deliverables**  
- Database schema: HiringDecision, DecisionParticipant, DecisionCriterionAssessment, Offer, OfferApproval, OnboardingHandoff, OnboardingHandoffItem
- Domain models with lifecycle validation
- Internal API endpoints: decision recording, offer CRUD, offer approvals, handoff management
- UI: decision form, offer management, handoff tracking
- Domain events for decision, offer, and handoff lifecycle
- Integration tests: decision-to-offer-to-handoff flow
- Unit tests: offer lifecycle, approval routing, handoff state transitions

**Verification / definition of done**  
- A documented hiring decision with participant recommendations and criterion-level rationale can be recorded.
- Offers can be drafted, routed for approval, and sent.
- Candidate response (accept/decline) is tracked with timestamps.
- Accepted offers trigger onboarding handoff creation.
- Handoff checklist items can be assigned and completed.
- The full workflow from decision through handoff is functional.

**Change limits**  
- Must not implement full HRIS integration.
- Must not implement notification dispatch.
- Must not modify interview or review workflows.
- Must not add new entity types beyond those listed.

---

### Phase 7 — Workflow automation and notification delivery

**Goal**  
Implement the async worker runtime, workflow automation rule evaluation, notification delivery, and basic projection infrastructure.

**Why this phase exists now**  
The full workflow lifecycle is now in place (Phases 1–6). Automation, reminders, escalations, and notifications can now be evaluated against real domain events across the complete hiring loop.

**Depends on**  
Phases 1–6 (all domain events must be emittable), domain event outbox (Phase 1 skeleton)

**Unlocks**  
Phase 8 (ops dashboard requires projections and alerts)

**In scope**  
- `WorkflowAutomationRule` entity: full CRUD with scope, triggers, conditions, actions, active flag
- `Notification` entity: creation, delivery state tracking, channel support (email, in_app)
- Outbox relay: publish committed domain events to durable internal messaging layer
- Async worker runtime setup: event intake, idempotency, routing
- Rule evaluator worker: evaluate rules against domain events, trigger actions
- Notification dispatcher worker: create notification records, send via email/in-app provider, track delivery state
- Workspace projection updater worker: build/update pending-task read models for manager workspace and recruiter task views
- Email/notification provider integration
- Automation configuration UI: create, edit, enable/disable rules
- Notification history UI: view sent notifications and delivery status
- Retry and failure handling for async workers

**Out of scope**  
- Ops dashboard projections and alerts (Phase 8)
- Calendar sync worker (Phase 9)
- Handoff adapter worker (Phase 9)
- AI processing worker (already handled inline in Phases 4–5; async optimization is Phase 9)
- SMS notification channel (optional, not required in MVP)

**Primary actors affected**  
Recruiter (configuration), all internal users (receive notifications), Candidate (receive communications)

**Main requirements covered**  
RG-7 (workflow automation)

**Relevant source anchors**  
- `LTI-design.md` §4.10 FR-6
- `LTI-design.md` §4.13 AC-3
- `LTI-design.md` §7.2–7.3: Async Worker Runtime, outbox, domain events
- `LTI-design.md` §8.2: Async Worker Runtime components (Event Intake, Router, Rule Evaluator, Notification Dispatcher, Workspace Projection Updater, Retry/Failure Handler)
- `LTI-design.md` §6.3: WorkflowAutomationRule, Notification

**Expected deliverables**  
- Database schema: WorkflowAutomationRule, Notification
- Outbox relay implementation
- Durable messaging layer setup (queue/broker)
- Async worker runtime: event intake, router, rule evaluator, notification dispatcher, workspace projector, retry handler
- Email/notification provider adapter
- Internal API endpoints: rule CRUD, notification history
- UI: automation rule configuration, notification log
- Workspace projection tables and read-model queries
- Integration tests: rule triggers notification, projection updates on events
- Unit tests: rule evaluation logic, notification state machine

**Verification / definition of done**  
- Automated reminders are sent when configured deadlines are missed.
- Rules can be created, enabled, and disabled without code changes.
- Notifications are delivered via email and tracked in delivery-state records.
- Manager workspace reflects current pending tasks within near-real-time.
- Failed notification deliveries are retried and failures are visible.
- Outbox events are reliably published.

**Change limits**  
- Must not modify core workflow entity schemas.
- Must not implement ops dashboard projections or alerts.
- Must not implement calendar or HRIS integration workers.
- Rule engine must remain bounded — no general-purpose workflow expansion.

---

### Phase 8 — Recruiting ops dashboard and operational alerts

**Goal**  
Implement the real-time recruiting ops dashboard, operational alerts, and drill-down capabilities.

**Why this phase exists now**  
All workflow data and lifecycle timestamps are now captured (Phases 1–6). The async worker infrastructure exists (Phase 7). Projections can now be built for operational visibility.

**Depends on**  
Phase 7 (async worker runtime, projection infrastructure), Phases 1–6 (workflow data)

**Unlocks**  
Phase 9 (integration hardening can use ops visibility for monitoring)

**In scope**  
- `OperationalAlert` entity: full CRUD, alert types, severity, metric/threshold values, lifecycle
- Ops projection updater worker: time-in-stage calculations, overdue detection, manager responsiveness, feedback completion, application completion/abandonment metrics
- Ops dashboard UI: funnel metrics, overdue items, stuck roles, alert list, drill-down views
- Alert creation from rule evaluation and projection analysis
- Alert lifecycle management (open → acknowledged → resolved)
- Drill-down: stuck requisition, application, interview loop, or offer
- Corrective action entry points: trigger follow-up, adjust rules
- Dashboard data reconciliation with transactional state

**Out of scope**  
- Separate analytics warehouse
- Custom report builder
- Advanced benchmarking
- Source-to-hire analysis beyond basic source attribution

**Primary actors affected**  
Talent Acquisition Leader, Recruiter

**Main requirements covered**  
RG-8 (recruiting ops visibility)

**Relevant source anchors**  
- `LTI-design.md` §4.10 FR-8
- `LTI-design.md` §4.13 AC-6
- `LTI-design.md` §5.2 UC-6
- `LTI-design.md` §6.3: OperationalAlert
- `LTI-design.md` §8.2: Ops Projection & Alert Updater

**Expected deliverables**  
- Database schema: OperationalAlert
- Ops projection worker: calculate and persist dashboard metrics
- Ops projection tables/read models
- Alert creation and resolution logic
- Internal API endpoints: dashboard queries, alert management, drill-down
- UI: ops dashboard, alert list, drill-down views, corrective action entry points
- Integration tests: alert creation on threshold breach, dashboard data accuracy
- Unit tests: metric calculations, alert lifecycle

**Verification / definition of done**  
- Time-in-stage, overdue feedback, and manager responsiveness are visible in-product.
- Roles exceeding SLA thresholds are flagged as stuck.
- Application completion and abandonment data is visible per role.
- Alerts can be created, acknowledged, and resolved.
- Dashboard data is reconcilable to underlying transactional state.
- Drill-down navigates to the relevant entity detail.

**Change limits**  
- Must not build a separate analytics warehouse.
- Must not modify core workflow schemas.
- Must not implement custom report builder.

---

### Phase 9 — Integration hardening and async optimization

**Goal**  
Harden external integrations, implement remaining async workers (calendar adapter, handoff adapter), and optimize AI processing for async execution.

**Why this phase exists now**  
The core product is functionally complete (Phases 1–8). This phase hardens reliability and completes the integration surface defined in the architecture.

**Depends on**  
Phases 1–8 (complete product functionality)

**Unlocks**  
Production readiness

**In scope**  
- Calendar adapter worker: synchronize interview scheduling state with external calendar service
- Handoff adapter worker: create and push onboarding handoff package to downstream HRIS/onboarding tool
- AI processing worker: move AI artifact generation to async execution where it improves response times
- Integration error handling, retry policies, and failure visibility
- Rate limiting and bot protection on public candidate endpoints
- Candidate file access hardening: signed URL expiration, access logging
- End-to-end smoke tests across the full hiring workflow
- Performance validation under expected load

**Out of scope**  
- New feature development
- Additional integrations beyond v1 set
- Full bidirectional calendar sync
- Full HRIS onboarding execution

**Primary actors affected**  
All (reliability improvement)

**Main requirements covered**  
RG-10 (security hardening), RG-4 (calendar reference), RG-6 (handoff delivery), RG-9 (AI async optimization)

**Relevant source anchors**  
- `LTI-design.md` §7.2: External systems, v1 integrations
- `LTI-design.md` §7.5: Deployment/runtime implications
- `LTI-design.md` §8.2: Calendar Adapter, Handoff Adapter, AIArtifact Processor

**Expected deliverables**  
- Calendar adapter worker implementation
- Handoff adapter worker implementation
- Async AI processing worker (if not already async)
- Integration retry policies and dead-letter handling
- Public endpoint rate limiting
- End-to-end integration tests
- Load/performance smoke tests
- Documentation updates

**Verification / definition of done**  
- Calendar references are synchronized when scheduling state changes.
- Handoff packages are delivered to the downstream target.
- AI artifact generation does not block user-facing requests.
- Integration failures are retried and terminal failures are logged.
- Public endpoints are rate-limited and bot-protected.
- End-to-end workflow completes from requisition through handoff.

**Change limits**  
- Must not add new features.
- Must not add new integrations.
- Must not modify core domain models.
- Must not change the architecture.

---

## 9. Recommended phase sequence

```
Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5 → Phase 6 → Phase 7 → Phase 8 → Phase 9
```

### Why this order

1. **Phase 1 (Foundation)** is mandatory first — every entity, query, and command depends on tenant context and authentication.
2. **Phase 2 (Requisition)** must precede candidate intake because applications require a published posting with configured stages and criteria.
3. **Phase 3 (Intake)** must precede review because reviews operate on candidate and application data.
4. **Phase 4 (Review)** must precede interviews because candidates must be advanced to interview stages.
5. **Phase 5 (Interviews)** must precede decisions because decisions consolidate interview feedback.
6. **Phase 6 (Decision/Offer/Handoff)** completes the end-to-end workflow before automation and visibility layers are built.
7. **Phase 7 (Automation)** requires the complete domain event surface to be useful — building it earlier would mean constant rework as events are added.
8. **Phase 8 (Ops Dashboard)** requires both workflow data and the async worker infrastructure from Phase 7.
9. **Phase 9 (Integration Hardening)** is a production-readiness phase that does not add product scope.

### Major dependency chain

Foundation → Requisition → Intake → Review → Interviews → Decision/Offer/Handoff → Automation → Ops Dashboard → Integration Hardening

### Highest-risk areas

- **Phase 4 (Review + Manager Workspace)**: Core differentiator — UX quality directly determines product viability.
- **Phase 7 (Automation)**: Async worker reliability is architecturally critical.
- **Phase 9 (Integration Hardening)**: External systems introduce unpredictable failure modes.

### Areas to implement later despite being attractive

- Advanced AI recommendations: attractive but governance-complex — basic summaries/briefs are sufficient for MVP.
- Broad job-board syndication: expected by buyers but not a differentiator — basic posting is sufficient.
- Deep analytics/benchmarking: attractive for talent leaders but requires a separate data strategy.

---

## 10. Traceability matrix

| Requirement group | MVP use case(s) | Main entities | Execution phase(s) |
|---|---|---|---|
| RG-1: Requisition & hiring plan | UC-1 | Organization, User, Requisition, RequisitionApproval, HiringPlan, PipelineStage, EvaluationCriterion, InterviewKit, RequisitionTeamMember, JobPosting, ApplicationQuestion | Phase 1 (foundation), Phase 2 |
| RG-2: Candidate intake | UC-2 | Candidate, CandidateDocument, Application, ApplicationResponse, ApplicationStageTransition | Phase 3 |
| RG-3: Candidate review & collaboration | UC-3 | CandidateReview, AIArtifact | Phase 4 |
| RG-4: Interview coordination & feedback | UC-4 | Interview, InterviewParticipant, InterviewFeedback, FeedbackCriterionRating, AIArtifact | Phase 5 |
| RG-5: Decision logging | UC-4 | HiringDecision, DecisionParticipant, DecisionCriterionAssessment | Phase 6 |
| RG-6: Offer & onboarding handoff | UC-5 | Offer, OfferApproval, OnboardingHandoff, OnboardingHandoffItem | Phase 6 |
| RG-7: Workflow automation | UC-1 through UC-6 | WorkflowAutomationRule, Notification | Phase 7 |
| RG-8: Recruiting ops visibility | UC-6 | OperationalAlert | Phase 8 |
| RG-9: AI assistance | UC-3, UC-4 | AIArtifact | Phase 4, Phase 5, Phase 9 |
| RG-10: Security & governance | All | Organization, User, audit tables | Phase 1 (foundation), all phases (incremental) |

---

## 11. Acceptance and verification framework

### 11.1 Feature-level acceptance

Each requirement group (RG-1 through RG-10) includes acceptance conditions in section 6. Those conditions define the minimum bar for feature completion.

### 11.2 Workflow-level acceptance

The following end-to-end workflows must be demonstrable after all phases are complete:

1. **Requisition-to-publication**: Recruiter creates requisition → configures hiring plan → submits for approval → approver approves → recruiter publishes posting.
2. **Application-to-profile**: Candidate opens posting → uploads CV → confirms extracted data → answers questions → submits → structured profile exists.
3. **Triage-to-review**: Recruiter views AI summary → records review → manager receives inbox item → manager reviews → candidate is advanced or rejected.
4. **Interview-to-decision**: Recruiter plans loop → assigns interviewers → interviewers receive briefs → submit feedback → debrief with AI summary → decision recorded.
5. **Offer-to-handoff**: Recruiter drafts offer → routes for approval → sends to candidate → candidate accepts → handoff initiated → checklist items completed.
6. **Ops visibility**: Talent leader opens dashboard → sees time-in-stage → identifies stuck role → drills down → triggers follow-up action.

### 11.3 Non-functional validation

- **Tenant isolation**: No cross-tenant data access in any API or query.
- **Authorization**: Unauthorized users cannot access resources outside their role and assignment scope.
- **Audit coverage**: All sensitive actions produce audit records.
- **Reliability**: Application submission does not fail silently. Outbox events are published reliably. Workers are idempotent.
- **Data integrity**: Dashboard metrics are reconcilable to transactional data.
- **PII protection**: Candidate data encrypted at rest, not in logs, signed-URL access for files.

### 11.4 AI-governance validation

- All AI artifacts are labeled as AI-generated.
- All AI artifacts store traceability metadata (`input_reference_json`, `generator_label`).
- All AI artifacts have review status tracking.
- No AI output directly mutates workflow state without user action.
- Sensitive AI-generated communications require human review before send.

### 11.5 Regression-risk checkpoints

After each phase, verify:
- Previous phase functionality still works.
- Tenant isolation is maintained.
- Authorization rules are not weakened.
- Audit logging covers new actions.
- Existing API contracts are not broken.

### 11.6 Minimum test categories

| Category | Purpose |
|---|---|
| Unit tests | Domain model validation, lifecycle state machines, authorization logic |
| Integration tests | API endpoint behavior, database operations, tenant isolation |
| End-to-end tests | Full workflow from requisition through handoff |
| Security tests | Cross-tenant access prevention, authorization enforcement |
| AI governance tests | Artifact traceability, review state tracking, labeling |

---

## 12. Open questions and implementation assumptions

### 12.1 Open questions (inherited from source)

1. Should LTI begin with one functional-industry focus inside knowledge-work (e.g., B2B SaaS)?
2. How much configurability should the initial workflow engine expose versus guided defaults?
3. Which candidate-facing feedback features should be enabled by default versus optional?
4. What is the best pricing packaging for encouraging hiring-manager participation?
5. Which integrations are truly required for first-wave adoption versus nice-to-have?

### 12.2 Implementation assumptions

1. **Single PostgreSQL cluster** is sufficient for v1 — no separate analytics database.
2. **Projection tables live in the same PostgreSQL cluster** as transactional data.
3. **One AI/parsing provider** is sufficient — no multi-provider orchestration.
4. **Email is the primary notification channel** — SMS is optional.
5. **Calendar integration is reference-based** — LTI stores calendar event references but does not own calendar state.
6. **Handoff is shallow** — transfer package and status, not full downstream execution.
7. **The structured candidate profile** is a logical view, not a separate denormalized entity.
8. **The hiring-manager workspace** is a derived query over pending tasks, not a separate entity.
9. **Department and location** are simple text fields in MVP, not separate lookup entities.
10. **Requisition-to-HiringPlan** is 1:1 active in MVP (one active plan per requisition).

### 12.3 Decisions requiring human confirmation

If a coding agent encounters any of the following during implementation, it should escalate rather than improvise:

- Need to add a new entity not in the logical data model
- Need to change a lifecycle state machine not defined in the source
- Need to add an external integration not in the v1 approved set
- Need to implement autonomous AI behavior
- Need to change the tenancy model
- Need to add a new user type
- Ambiguity about authorization rules for a specific action
- Ambiguity about what constitutes a "sensitive action" for audit logging
- Need to store candidate PII in a new location
- Conflicting requirements between PRD and data model interpretation

---

## 13. Final execution guidance for coding agents

1. **Implement one phase at a time.** Complete and verify a phase before starting the next.
2. **Do not exceed phase scope.** Each phase explicitly lists what is in scope and out of scope.
3. **Do not infer missing business rules.** If a rule is not stated in this document or `LTI-design.md`, do not invent it.
4. **Preserve backward compatibility.** Each new phase must not break functionality from previous phases.
5. **Validate each phase before moving forward.** Run all relevant tests and verify the definition-of-done conditions.
6. **Escalate ambiguities.** If you encounter an unclear requirement, flag it rather than making a product decision.
7. **Follow the data model.** Use entities, attributes, and relationships as defined in `LTI-design.md` section 6.
8. **Follow the architecture.** Use the hexagonal modular monolith structure defined in `LTI-design.md` sections 7–8.
9. **Respect anti-scope-creep rules.** Do not add features, entities, or integrations not defined in the source material.
10. **Maintain tenant isolation in every query, command, and projection.** This is non-negotiable.
11. **Write tests.** Every phase must include unit and integration tests as specified in its deliverables.
12. **Audit sensitive actions.** Every phase that introduces sensitive actions must include audit logging.
13. **Label AI outputs.** Every AI-generated artifact must be clearly marked and traceable.
14. **Use this document as the execution reference.** Use `LTI-design.md` as the source of truth for product intent and detailed entity definitions.
