# LTI Epics and User Stories

## 1. Overview

### Purpose
This document defines the product backlog for the LTI MVP, organized as epics and user stories derived from the approved product requirements, design documentation, and implementation context.

### Source documents used
1. **Primary execution source:** `/docs/LTI-prd.md`
2. **Canonical product and architecture consistency source:** `/docs/LTI-design.md`
3. **Supplementary implementation context only:** `/docs/project-implementation.md`
4. **Repository context only:** `/README.md`

### Scope boundary
- Covers only the documented MVP scope as defined in `LTI-prd.md` §4 and `LTI-design.md` §4.5.3.
- Does not include deferred capabilities, features outside the approved MVP, or scope expansions from implementation context.
- Aligned with the hexagonal modular monolith architecture, the separation between Internal ATS Web App and Candidate Application Web App, and the async worker runtime.

### Interaction and approval notes
- Requirements were extracted and confirmed before epic design.
- Epic structure was proposed and approved before story generation.
- Stories were generated and reviewed one epic at a time.
- The Candidate Application Web App is treated as a separate Blazor project per the approved architecture (§7.1, §8.5).

---

## 2. Requirements Inventory

### 2.1 Functional Requirements

- `FR1:` Requisition creation with title, department, location, employment type, workplace type, headcount, business need, and target start date
- `FR2:` Requisition approval routing with serial ordered steps, due dates, and decision tracking
- `FR3:` Role brief and success profile definition as part of the hiring plan
- `FR4:` Must-have and nice-to-have requirements definition (structured JSON)
- `FR5:` Pipeline stage configuration with stage types, sequence, SLA targets, and terminal indicators
- `FR6:` Scorecard / evaluation criterion definition per hiring plan and optionally per stage, with rating scales
- `FR7:` Interview kit creation per stage with guidance and prompts
- `FR8:` Hiring team assignment with typed roles (recruiter_owner, collaborator, hiring_manager, interviewer, approver, coordinator)
- `FR9:` Job posting creation and publication with visibility control, application dates, and public URL
- `FR10:` Role-specific application question definition per posting
- `FR11:` CV upload with document storage and structured field extraction from uploaded CV
- `FR12:` Extract-first / confirm-second candidate flow — candidate sees extracted data, confirms or edits
- `FR13:` Role-specific application questions with typed responses
- `FR14:` Application save/resume with token-based recovery
- `FR15:` Final submission creates or merges candidate record, stores documents and responses, and places application at initial stage
- `FR16:` Duplicate-candidate detection with merge-into support
- `FR17:` Source attribution tracking on applications
- `FR18:` Recruiter opens application and views AI-assisted candidate summary with requirement-linked evidence
- `FR19:` Recruiter records structured review: recommendation (advance, hold, reject, request_interview, request_more_info), summary text, linked AI artifact
- `FR20:` Manager inbox item creation with due date when manager review is required
- `FR21:` Manager views concise, decision-ready candidate evidence and records recommendation with rationale
- `FR22:` Candidate stage advancement, hold, or rejection based on evaluation state with stage transition recording (timestamps, actor attribution)
- `FR23:` SLA visibility for delayed reviews
- `FR24:` Interview loop planning per application with stage reference
- `FR25:` Interviewer assignment with participant roles (interviewer, observer, coordinator, note_taker)
- `FR26:` Interview kit linkage for interviewer guidance
- `FR27:` Scheduling state tracking (planned → scheduling → scheduled → completed → cancelled)
- `FR28:` AI-generated interview briefs using role and candidate context
- `FR29:` Structured feedback submission: overall recommendation, strengths, concerns, notes, criterion-level ratings with evidence
- `FR30:` Feedback due dates with reminder triggers; feedback status tracking (pending, submitted, waived, late)
- `FR31:` Debrief preparation: consolidated feedback view and AI-assisted debrief summary
- `FR32:` Hiring decision recording: type (hire, reject, hold, no_hire), outcome status, rationale, timestamp, deciding user
- `FR33:` Decision participant records: stakeholder role, individual recommendation, rationale
- `FR34:` Criterion-level decision assessment: rating and rationale per criterion
- `FR35:` AI debrief summary linkage to decisions
- `FR36:` Offer creation from application/decision context with compensation summary, terms, proposed start date, expiration
- `FR37:` Offer versioning for revised offers
- `FR38:` Offer approval routing with ordered steps, due dates, and decision tracking
- `FR39:` Offer lifecycle tracking (draft → pending_approval → approved → sent → accepted → declined → withdrawn → expired)
- `FR40:` Candidate response tracking with timestamps
- `FR41:` Onboarding handoff record creation upon offer acceptance with target system designation and transfer package (JSON)
- `FR42:` Handoff checklist items with assignee, due date, and status
- `FR43:` Handoff lifecycle tracking (pending → in_progress → sent → acknowledged → completed → failed)
- `FR44:` WorkflowAutomationRule configuration: name, scope, trigger type, conditions, action type, template key, active flag
- `FR45:` Supported triggers: due_date_missed, stage_changed, status_changed, offer_accepted
- `FR46:` Supported actions: send_reminder, send_candidate_message, escalate, create_alert, route_approval, start_handoff
- `FR47:` Notification creation and delivery (email, in_app); delivery state tracking (queued → sent → delivered → failed → read)
- `FR48:` Recruiters/admins can configure automation rules without engineering support
- `FR49:` Time-in-stage by role and team (derived from ApplicationStageTransition)
- `FR50:` Hiring-manager responsiveness metrics (derived from review/feedback due dates and completion timestamps)
- `FR51:` Feedback completion rate and delay alerts
- `FR52:` Overdue approvals, reviews, and feedback items visibility
- `FR53:` Application completion and abandonment analytics (derived from application lifecycle timestamps)
- `FR54:` Offer status visibility
- `FR55:` Stuck-role diagnostics (roles exceeding configurable SLA thresholds)
- `FR56:` OperationalAlert persistence with types, severity, status, metric/threshold values, detection/resolution timestamps
- `FR57:` Alert lifecycle management (open → acknowledged → resolved) with drill-down into stuck entities
- `FR58:` AIArtifact entity with traceability: related entity type/ID, artifact type, generator label, input reference JSON, output text, review status, reviewer
- `FR59:` Artifact types: candidate_summary, evidence_map, interview_brief, debrief_summary, message_draft
- `FR60:` CV parsing and structured field extraction (used in candidate intake)
- `FR61:` Candidate summary generation tied to job requirements
- `FR62:` Interview brief generation per interviewer using role and candidate context
- `FR63:` Debrief summary generation from consolidated feedback
- `FR64:` Draft candidate communications
- `FR65:` All AI outputs labeled as AI-generated, reviewable, editable, with input traceability

### 2.2 Non-Functional Requirements

- `NFR1:` Role-based access control: user_type combined with tenant scope, requisition team membership, and workflow assignment
- `NFR2:` SSO/OIDC authentication for internal users
- `NFR3:` Public/token-based access for candidate flows
- `NFR4:` Tenant isolation through organization_id on all tenant-owned entities; all queries, commands, projections must filter by authenticated tenant
- `NFR5:` Audit logging for: approvals, stage changes, feedback submission, decisions, offer actions, handoff actions, rule changes, AI review actions (append-only)
- `NFR6:` Candidate PII encryption at rest and in transit
- `NFR7:` Short-lived signed access for candidate files in object storage
- `NFR8:` Rate-limiting and bot protection on public application endpoints
- `NFR9:` Configurable data retention and deletion policies
- `NFR10:` Correlation IDs on all sync requests and async events
- `NFR11:` Core workflow commands must be synchronous and transactional
- `NFR12:` Candidate application submission must not fail silently
- `NFR13:` Async processing must use outbox pattern for reliable event publication; workers must be idempotent
- `NFR14:` AI-generated outputs are always assistive — never autonomous final decisions
- `NFR15:` Sensitive AI outputs require human review before send/save
- `NFR16:` AI artifacts must be clearly labeled as AI-generated in the UI
- `NFR17:` Every AIArtifact must store input_reference_json and generator_label
- `NFR18:` Recruiting ops dashboard data must be reconcilable to underlying transactional state; projections must be event-driven
- `NFR19:` Authorization must be enforced in the backend, not only in the UI
- `NFR20:` MVP integrations limited to: SSO/IdP, email/notification delivery, calendar service, AI/parsing provider, shallow downstream handoff

### 2.3 Additional Implementation Requirements

- `IR1:` Stack is C# 14 / .NET 10 / ASP.NET Core 10 Web API (backend) + Blazor Server interactive (frontend) + PostgreSQL 18 (Docker) + EF Core 10
- `IR2:` Clean Architecture with DDD: Api → Application → Domain ← Infrastructure layers; solution uses `.slnx` format
- `IR3:` Two app surfaces: Internal ATS web app (Blazor, port 5002) and Backend API (port 5000); candidate-facing application is a separate web app surface
- `IR4:` Test strategy: xUnit + Moq (unit/integration), Playwright NUnit (E2E)
- `IR5:` Currently at scaffold stage — 5 placeholder pages exist (Jobs, Candidates, Applications, Assessments, Interviews) with no business logic
- `IR6:` Docker Compose for PostgreSQL 18 on port 5435; EF Core migrations for schema management
- `IR7:` Hexagonal modular monolith architecture direction per LTI-design.md §7–8
- `IR8:` Async workers for automation, projections, and notifications; outbox table skeleton exists
- `IR9:` Single PostgreSQL cluster for both transactional data and projection tables in v1
- `IR10:` All development artifacts must use English per base-standards.mdc

---

## 3. Requirements Coverage Map

| FR | Epic |
|---|---|
| FR1–FR10 | Epic 1: Requisition and Hiring Plan Setup |
| FR11–FR17, FR60 | Epic 2: Candidate Intake and Profile Creation |
| FR18–FR23, FR58–FR59, FR61, FR65 | Epic 3: Candidate Review and Hiring-Manager Collaboration |
| FR24–FR31, FR58–FR59, FR62–FR63, FR65 | Epic 4: Interview Coordination and Structured Feedback |
| FR32–FR43, FR58–FR59, FR65 | Epic 5: Hiring Decision, Offer, and Onboarding Handoff |
| FR44–FR48, FR64 | Epic 6: Workflow Automation and Notifications |
| FR49–FR57 | Epic 7: Recruiting Operations Visibility |

**Cross-cutting NFRs** (NFR1–NFR2, NFR4, NFR9–NFR10, NFR19–NFR20) apply to all epics as implementation constraints.

**Cross-cutting IRs** (IR1–IR10) shape implementation approach across all epics.

---

## 4. Epic List

| Epic | Goal | Main Actors | Main FRs |
|---|---|---|---|
| **Epic 1: Requisition and Hiring Plan Setup** | Enable recruiters and hiring managers to define, approve, and publish structured hiring roles with evaluation frameworks | Recruiter, Hiring Manager, Approver | FR1–FR10 |
| **Epic 2: Candidate Intake and Profile Creation** | Allow candidates to apply to published roles with low friction while producing structured candidate records | Candidate | FR11–FR17, FR60 |
| **Epic 3: Candidate Review and Hiring-Manager Collaboration** | Support recruiter triage and hiring-manager collaboration using structured evidence, AI summaries, and task-oriented review workflows | Recruiter, Hiring Manager | FR18–FR23, FR58–FR59, FR61, FR65 |
| **Epic 4: Interview Coordination and Structured Feedback** | Move progressed candidates through structured interviews with AI-assisted preparation, criterion-level feedback, and collaborative debrief | Recruiter, Interviewer, Hiring Manager, Recruiting Coordinator | FR24–FR31, FR58–FR59, FR62–FR63, FR65 |
| **Epic 5: Hiring Decision, Offer, and Onboarding Handoff** | Record documented hiring decisions, create and approve offers, track candidate responses, and initiate onboarding handoff | Recruiter, Hiring Manager, Approver, Candidate, People Operations | FR32–FR43, FR58–FR59, FR65 |
| **Epic 6: Workflow Automation and Notifications** | Reduce manual coordination by automating reminders, escalations, communications, and handoff triggers | Recruiter (config), System (execution), all users (recipients) | FR44–FR48, FR64 |
| **Epic 7: Recruiting Operations Visibility** | Give recruiters and talent leaders real-time visibility into funnel health, overdue actions, and stalled workflows | Talent Acquisition Leader, Recruiter | FR49–FR57 |

---

## 5. Epic Details and Stories

### Epic 1: Requisition and Hiring Plan Setup

**Goal:** Enable recruiters and hiring managers to define, approve, and publish structured hiring roles with evaluation frameworks.

**Actors served:** Recruiter, Hiring Manager, Approver

**FRs covered:** FR1–FR10  
**NFRs covered:** NFR1, NFR4, NFR5, NFR11, NFR19  
**IRs covered:** IR1, IR2, IR3, IR7

---

#### Story 1.1: Create a Requisition

**User Story**  
As a recruiter, I want to create a new requisition with role details, so that the hiring need is formally captured and ready for planning.

**Acceptance Criteria**
1. Given a recruiter is authenticated and tenant-scoped, when they submit a new requisition with title, department, location, employment type, workplace type, headcount, business need, and optional target start date, then the requisition is persisted in `draft` status with the recruiter as owner and `organization_id` set from the authenticated context.
2. Given a recruiter is creating a requisition, when they assign a hiring manager from existing users in their organization, then the `hiring_manager_user_id` is stored on the requisition and the hiring manager can view the requisition.
3. Given a requisition has been created, when the recruiter views the requisition list, then the new requisition appears with its title, status, department, and assigned hiring manager.
4. Given a recruiter attempts to create a requisition without required fields (title, department, headcount), when they submit, then the system rejects the request with specific validation error messages per missing field.

**Complexity**  
M

**INVEST Check**
- **Independent:** Yes — no dependency on other stories; this is the entry point for the epic.
- **Negotiable:** Yes — field validation rules and UI layout are open to implementation discussion.
- **Valuable:** Yes — the requisition is the foundational record for the entire hiring workflow.
- **Estimable:** Yes — well-defined entity with clear attributes from the data model.
- **Small:** Yes — single entity creation with a list view.
- **Testable:** Yes — verifiable through API and UI with specific field, status, and validation checks.

**Coverage**
- FRs: FR1
- NFRs: NFR1, NFR4, NFR11, NFR19
- IRs: IR1, IR2

---

#### Story 1.2: Configure Approval Routing for a Requisition

**User Story**  
As a recruiter, I want to define an ordered approval path with approvers and due dates for a requisition, so that the role goes through the required approval gates before it can be opened.

**Acceptance Criteria**
1. Given a requisition in `draft` status, when the recruiter adds one or more approval steps with an assigned approver and due date per step, then the approval steps are persisted with correct `step_order` sequence.
2. Given a requisition with a configured approval path, when the recruiter submits the requisition for approval, then the requisition transitions to `pending_approval` status, the first approval step becomes actionable, and an audit record is created for the submission.
3. Given a requisition in `pending_approval` status, when an approver approves their step, then their step is marked `approved` with a `decided_at` timestamp, and the next step in the sequence becomes actionable; when the final step is approved, the requisition transitions to `approved` status.
4. Given a requisition in `pending_approval` status, when an approver rejects their step, then their step is marked `rejected`, the requisition transitions back to `draft` status, and an audit record is created with the rejection reason.
5. Given approval steps exist for a requisition, when any user views the requisition detail, then the approval trail is visible with each step's approver, status, due date, and decided timestamp.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Story 1.1 (requisition must exist).
- **Negotiable:** Yes — the approval UI, number of steps, and rejection flow details are open to negotiation.
- **Valuable:** Yes — approval routing is mandatory before a role can be published.
- **Estimable:** Yes — serial approval with defined state transitions.
- **Small:** Yes — focused on approval entity and requisition lifecycle transitions.
- **Testable:** Yes — verifiable through step ordering, status transitions, rejection handling, and audit records.

**Coverage**
- FRs: FR2
- NFRs: NFR5, NFR11, NFR19

---

#### Story 1.3: Define Hiring Plan with Role Brief and Success Profile

**User Story**  
As a recruiter, I want to create a hiring plan for a requisition with a role summary, success profile, and structured requirements, so that the hiring team has a shared understanding of what success looks like for the role.

**Acceptance Criteria**
1. Given an existing requisition, when the recruiter creates a hiring plan with role summary, success profile text, must-have requirements (JSON), and nice-to-have requirements (JSON), then the hiring plan is persisted in `draft` status linked to the requisition.
2. Given a requisition with a hiring plan, when the hiring manager views the requisition, then the role brief, success profile, and structured requirements are visible and clearly distinguish must-have from nice-to-have items.
3. Given a hiring plan in `draft` status, when the recruiter activates the plan, then it transitions to `active` status and becomes the current active plan for the requisition (1:1 active plan per requisition).
4. Given an active hiring plan exists for a requisition, when the recruiter attempts to activate a second plan, then the system prevents the activation and indicates only one active plan is allowed.

**Complexity**  
S

**INVEST Check**
- **Independent:** Depends on Story 1.1 (requisition must exist).
- **Negotiable:** Yes — the structure of requirement JSON and editing UX are flexible.
- **Valuable:** Yes — the hiring plan is the structured evaluation backbone.
- **Estimable:** Yes — single entity with JSON fields and lifecycle state.
- **Small:** Yes — one entity with straightforward persistence.
- **Testable:** Yes — verifiable through plan content, status, visibility, and constraint checks.

**Coverage**
- FRs: FR3, FR4
- NFRs: NFR4

---

#### Story 1.4: Configure Pipeline Stages

**User Story**  
As a recruiter, I want to define ordered pipeline stages for a hiring plan with stage types and SLA targets, so that candidates move through a structured workflow with measurable time expectations.

**Acceptance Criteria**
1. Given an active hiring plan, when the recruiter adds pipeline stages with name, type (e.g., intake, recruiter_review, manager_review, interview, decision, offer, hired, rejected), sequence number, optional SLA target hours, and terminal indicator, then the stages are persisted in the correct order linked to the hiring plan.
2. Given a hiring plan with configured stages, when the recruiter reorders or edits a stage, then the sequence is updated and the changes are persisted.
3. Given a hiring plan with at least one terminal stage marked, when the recruiter views the pipeline configuration, then all stages display in sequence order with their type, SLA target, and terminal status clearly indicated.
4. Given a hiring plan with no terminal stage defined, when the recruiter attempts to activate the plan, then the system warns that at least one terminal stage is required.

**Complexity**  
S

**INVEST Check**
- **Independent:** Depends on Story 1.3 (hiring plan must exist).
- **Negotiable:** Yes — number of default stages, SLA defaults, and stage-type set are open.
- **Valuable:** Yes — stages define the candidate progression path and SLA visibility.
- **Estimable:** Yes — ordered list entity with clear attributes.
- **Small:** Yes — focused on stage CRUD within a hiring plan.
- **Testable:** Yes — verifiable through ordering, type, SLA, and terminal-stage constraint checks.

**Coverage**
- FRs: FR5

---

#### Story 1.5: Define Evaluation Criteria and Scorecards

**User Story**  
As a recruiter, I want to define evaluation criteria for a hiring plan and optionally scope them to specific stages, so that interviewers and reviewers assess candidates consistently against the same standards.

**Acceptance Criteria**
1. Given an active hiring plan, when the recruiter creates evaluation criteria with name, description, type (competency, experience, behavior, domain, knockout), required flag, rating scale (JSON), and display order, then each criterion is persisted linked to the hiring plan.
2. Given an evaluation criterion, when the recruiter optionally assigns it to a specific pipeline stage, then the criterion is scoped to that stage for stage-specific evaluation.
3. Given a hiring plan with defined criteria, when the hiring manager views the hiring plan, then all criteria are visible with their names, types, required status, and any stage-specific scoping.

**Complexity**  
S

**INVEST Check**
- **Independent:** Depends on Stories 1.3 and 1.4 (plan and stages must exist).
- **Negotiable:** Yes — rating scale structure and default criteria are flexible.
- **Valuable:** Yes — scorecards directly enable structured evaluation downstream.
- **Estimable:** Yes — well-defined entity with clear attribute set.
- **Small:** Yes — focused on criterion CRUD.
- **Testable:** Yes — verifiable through criterion list, stage scoping, and visibility.

**Coverage**
- FRs: FR6

---

#### Story 1.6: Create Interview Kits

**User Story**  
As a recruiter, I want to create interview kits for specific pipeline stages with guidance and question prompts, so that interviewers have structured preparation material for each stage.

**Acceptance Criteria**
1. Given a pipeline stage of interview type, when the recruiter creates an interview kit with title, guidance text, and optional prompts (JSON), then the kit is persisted in `draft` status linked to that stage.
2. Given a draft interview kit, when the recruiter activates it, then the kit transitions to `active` status and is available for assignment to interviews in that stage.
3. Given a pipeline stage with one or more active interview kits, when a user views the stage configuration, then all active kits are listed with their titles and guidance summaries.

**Complexity**  
S

**INVEST Check**
- **Independent:** Depends on Story 1.4 (stages must exist).
- **Negotiable:** Yes — prompt structure and guidance formatting are flexible.
- **Valuable:** Yes — interview kits are critical for structured interview preparation.
- **Estimable:** Yes — single entity with clear attributes.
- **Small:** Yes — focused on kit CRUD per stage.
- **Testable:** Yes — verifiable through kit presence, status, and stage linkage.

**Coverage**
- FRs: FR7

---

#### Story 1.7: Assign the Hiring Team

**User Story**  
As a recruiter, I want to assign users to a requisition with specific team roles, so that access and responsibilities are clear for each team member throughout the hiring process.

**Acceptance Criteria**
1. Given an existing requisition, when the recruiter assigns users with typed roles (recruiter_owner, recruiter_collaborator, hiring_manager, interviewer, approver, coordinator), then each assignment is persisted as a `RequisitionTeamMember` record with an active flag.
2. Given a requisition with assigned team members, when the recruiter removes or deactivates a team member, then their `is_active` flag is updated and their access is adjusted accordingly.
3. Given a requisition with an assigned team, when a hiring manager who is not a team member attempts to access the requisition, then access is denied per tenant and assignment-scoped authorization.
4. Given a requisition with team members assigned, when any team member views the requisition, then the full team roster is visible with each member's name, role, and active status.

**Complexity**  
S

**INVEST Check**
- **Independent:** Depends on Story 1.1 (requisition must exist).
- **Negotiable:** Yes — UI for team assignment and role display are flexible.
- **Valuable:** Yes — team assignment defines access control and workflow participation.
- **Estimable:** Yes — junction entity with clear role set.
- **Small:** Yes — focused on team member assignment.
- **Testable:** Yes — verifiable through assignment persistence, authorization denial, and team visibility.

**Coverage**
- FRs: FR8
- NFRs: NFR1, NFR19

---

#### Story 1.8: Create and Publish a Job Posting

**User Story**  
As a recruiter, I want to create a job posting from an approved requisition and publish it with a public URL, so that candidates can discover and apply to the role.

**Acceptance Criteria**
1. Given a requisition in `approved` status, when the recruiter creates a job posting with title, public description, visibility (external, internal, both), and optional application open/close dates, then the posting is persisted in `draft` status linked to the requisition.
2. Given a draft job posting, when the recruiter publishes it, then the posting transitions to `live` status, a public URL is generated, and the requisition transitions to `published` status with `published_at` timestamp recorded.
3. Given a live job posting, when an unauthenticated user navigates to the public URL, then the posting content (title, description, application dates) is visible in read-only mode.
4. Given a live job posting, when the recruiter pauses or closes it, then the posting transitions to `paused` or `closed` status and the public URL either shows a closed notice or becomes inaccessible.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Story 1.2 (requisition must be approved).
- **Negotiable:** Yes — URL generation approach, posting layout, and pause/close behavior are flexible.
- **Valuable:** Yes — publishing makes the role discoverable and enables candidate intake.
- **Estimable:** Yes — posting entity with lifecycle and public read endpoint.
- **Small:** Yes — focused on posting creation, publication, and public read.
- **Testable:** Yes — verifiable through status transitions, URL access, content rendering, and pause/close behavior.

**Coverage**
- FRs: FR9
- NFRs: NFR4, NFR5

**Notes**
- The public URL must be accessible without authentication. Candidate submission flow is out of scope for this story (Epic 2).
- Pause/close behavior is kept negotiable — the exact candidate-facing experience for a closed posting is an implementation decision.

---

#### Story 1.9: Define Role-Specific Application Questions

**User Story**  
As a recruiter, I want to add role-specific application questions to a job posting, so that candidates are asked relevant questions tailored to the role when they apply.

**Acceptance Criteria**
1. Given a job posting, when the recruiter adds application questions with question text, type (short_text, long_text, single_select, multi_select, boolean, number, date, file), required flag, display order, and optional options (JSON), then the questions are persisted linked to the posting.
2. Given a posting with configured questions, when the recruiter edits or reorders the questions, then the changes are persisted and reflected in the question list.
3. Given a live posting with application questions, when the posting is viewed via the public URL, then the questions are listed in display order with their types and required indicators visible.

**Complexity**  
S

**INVEST Check**
- **Independent:** Depends on Story 1.8 (posting must exist).
- **Negotiable:** Yes — question type rendering and validation are flexible.
- **Valuable:** Yes — role-adaptive questions improve candidate signal quality.
- **Estimable:** Yes — well-defined entity with typed fields.
- **Small:** Yes — focused on question CRUD per posting.
- **Testable:** Yes — verifiable through question list, ordering, and public visibility.

**Coverage**
- FRs: FR10

---

#### Epic 1 — Weak Stories Assessment

1. **Story 1.2 (Approval Routing)** — The rejection flow returns the requisition to `draft` status (confirmed assumption). The exact rejection UX (inline rejection reason, separate dialog) is left negotiable. This is the most complex story in the epic due to the multi-step serial approval state machine, but it cannot be split without breaking the approval workflow into non-valuable fragments.

2. **Story 1.8 (Job Posting)** — This story spans both the Internal ATS (posting creation/publication) and a public read endpoint. The public URL serves as the entry point for Epic 2. Pause/close behavior is kept negotiable — the exact candidate-facing experience for a closed posting is an implementation decision.

3. **Stories 1.3–1.6 (Hiring Plan, Stages, Criteria, Kits)** — These four stories form a tight sequence where each depends on the previous. They could theoretically be merged into fewer stories, but keeping them separate preserves independent estimability, testability, and allows parallel work on Stories 1.7 (team assignment) and 1.8 (posting) which only depend on Story 1.1.

---

### Epic 2: Candidate Intake and Profile Creation

**Goal:** Allow candidates to apply to published roles with low friction while producing structured candidate records for downstream workflows.

**Actors served:** Candidate

**FRs covered:** FR11–FR17, FR60  
**NFRs covered:** NFR3, NFR6, NFR7, NFR8, NFR12  
**IRs covered:** IR1, IR3, IR7

---

#### Story 2.1: Upload CV and Extract Structured Candidate Fields

**User Story**  
As a candidate, I want to upload my CV and have the system extract my information automatically, so that I do not have to retype what is already in my resume.

**Acceptance Criteria**
1. Given a candidate is on a live job posting page in the Candidate Application Web App, when they upload a CV file (PDF, DOCX, or DOC), then the file is stored in object storage via a signed-upload path and a `CandidateDocument` record is created with document type, file reference, and `is_primary` flag.
2. Given a CV has been uploaded, when the system sends the document to the AI/parsing provider, then structured candidate fields (name, email, phone, current title, experience, education, skills) are extracted and stored as `extraction_json` on the `CandidateDocument`.
3. Given extraction is complete, when the candidate views the confirmation step, then the extracted fields are pre-populated and clearly presented for the candidate to review.
4. Given the AI/parsing provider is temporarily unavailable, when the candidate uploads a CV, then the system informs the candidate that extraction is delayed and allows them to enter fields manually without blocking the application flow.

**Complexity**  
L

**INVEST Check**
- **Independent:** Yes — this is the entry point for the candidate intake flow. Depends on Epic 1 having a live posting, but is independent within this epic.
- **Negotiable:** Yes — file type support, extraction field set, and fallback UX are flexible.
- **Valuable:** Yes — CV extraction is the core of the low-friction intake differentiator.
- **Estimable:** Yes — involves object storage adapter, AI/parsing adapter, and document entity.
- **Small:** Borderline — involves storage integration and AI provider integration, but both are bounded adapters. Acceptable as a single story given the vertical slice.
- **Testable:** Yes — verifiable through file upload, extraction result checks, and fallback behavior.

**Coverage**
- FRs: FR11, FR60
- NFRs: NFR6, NFR7
- IRs: IR1, IR3

**Notes**
- This story covers the Candidate Application Web App surface, which is a separate Blazor project per the approved architecture.
- Candidate PII in the extraction result must be encrypted at rest.

---

#### Story 2.2: Confirm or Edit Extracted Profile Information

**User Story**  
As a candidate, I want to review the information extracted from my CV and correct any errors before proceeding, so that my application profile is accurate.

**Acceptance Criteria**
1. Given extracted candidate fields are displayed, when the candidate edits any pre-populated field (name, email, phone, current title, experience, education, skills), then the updated values are captured as the confirmed profile data.
2. Given the candidate has reviewed all fields, when they confirm the profile, then the confirmed data is persisted as the candidate's profile information for this application.
3. Given no extraction results are available (manual fallback), when the candidate is on the profile step, then empty fields are presented for manual entry with the same validation rules as the extraction-populated form.

**Complexity**  
S

**INVEST Check**
- **Independent:** Depends on Story 2.1 (extraction must have been attempted or skipped).
- **Negotiable:** Yes — field layout, validation strictness, and edit UX are flexible.
- **Valuable:** Yes — the extract-first/confirm-second flow is a core product differentiator.
- **Estimable:** Yes — form rendering with pre-populated data and persistence.
- **Small:** Yes — focused on profile confirmation UI and data persistence.
- **Testable:** Yes — verifiable through field editing, confirmation persistence, and manual fallback.

**Coverage**
- FRs: FR12

---

#### Story 2.3: Answer Role-Specific Application Questions

**User Story**  
As a candidate, I want to answer the role-specific questions configured for the job posting, so that the recruiter receives targeted information relevant to the role I am applying for.

**Acceptance Criteria**
1. Given a job posting has configured application questions, when the candidate reaches the questions step, then the questions are displayed in display order with correct input types (short_text, long_text, single_select, multi_select, boolean, number, date, file) and required indicators.
2. Given the candidate has answered all required questions, when they proceed to the next step, then each response is persisted as an `ApplicationResponse` linked to the corresponding `ApplicationQuestion`.
3. Given a posting has no configured application questions, when the candidate progresses through the flow, then the questions step is skipped entirely and the candidate proceeds directly to the review/submit step.
4. Given a candidate attempts to proceed without answering a required question, when they try to advance, then the system highlights the missing required responses and prevents progression.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Story 2.2 (profile must be confirmed first in the flow).
- **Negotiable:** Yes — question rendering per type and validation messages are flexible.
- **Valuable:** Yes — role-adaptive questions improve signal quality for recruiters.
- **Estimable:** Yes — dynamic form rendering from question definitions with typed responses.
- **Small:** Yes — focused on question display and response capture.
- **Testable:** Yes — verifiable through question display, required-field enforcement, response persistence, and skip behavior.

**Coverage**
- FRs: FR13

---

#### Story 2.4: Save and Resume an In-Progress Application

**User Story**  
As a candidate, I want to save my application progress and resume it later using a recovery token, so that I do not lose my work if I need to step away.

**Acceptance Criteria**
1. Given a candidate has started an application and completed at least one step, when they trigger a save action (explicit save or auto-save), then the current application state is persisted with `last_saved_at` timestamp and a recovery token is generated and presented to the candidate.
2. Given a candidate has a valid recovery token, when they navigate to the application resume URL with the token, then their in-progress application is loaded at the last completed step with all previously entered data intact.
3. Given a candidate attempts to resume with an invalid or expired token, when they access the resume URL, then the system shows an appropriate error message and offers the option to start a new application.
4. Given a candidate is progressing through the application, when the `started_at` timestamp has not yet been recorded, then it is set on the first save or interaction to capture the application start signal.

**Complexity**  
M

**INVEST Check**
- **Independent:** Can be implemented alongside other intake stories; only requires the application entity to exist.
- **Negotiable:** Yes — token format, expiration policy, and auto-save frequency are flexible.
- **Valuable:** Yes — save/resume directly reduces application abandonment.
- **Estimable:** Yes — token generation, state persistence, and recovery flow are well-scoped.
- **Small:** Yes — focused on save/resume mechanics.
- **Testable:** Yes — verifiable through save, resume, invalid-token, and timestamp checks.

**Coverage**
- FRs: FR14
- NFRs: NFR3, NFR12

---

#### Story 2.5: Submit Application and Create Structured Candidate Record

**User Story**  
As a candidate, I want to review and submit my completed application, so that my profile, documents, and responses are delivered to the recruiter and I receive confirmation.

**Acceptance Criteria**
1. Given a candidate has confirmed their profile, uploaded a CV, and answered all required questions, when they review the application summary, then all entered data (profile, document reference, question responses) is displayed for final review before submission.
2. Given the candidate submits the application, when the submission is processed, then a `Candidate` record is created (or merged if duplicate is detected), an `Application` record is created in the initial pipeline stage with `submitted_at` timestamp, all `ApplicationResponse` records are linked, `CandidateDocument` references are associated, and source attribution is recorded.
3. Given the submission is successful, when the process completes, then the candidate sees an in-app confirmation acknowledgement and the `ApplicationSubmitted` domain event is emitted to the outbox.
4. Given the submission encounters a server error, when the candidate attempts to submit, then the system retries or clearly notifies the candidate of the failure without silently dropping the application.
5. Given `abandoned_at` has not been recorded for a started-but-unsubmitted application, when the system detects the application was never submitted beyond a configurable window, then the `abandoned_at` timestamp is recorded for analytics.

**Complexity**  
L

**INVEST Check**
- **Independent:** Depends on Stories 2.1–2.4 (profile, questions, and save must be functional).
- **Negotiable:** Yes — review layout, confirmation UX, and abandonment detection timing are flexible.
- **Valuable:** Yes — submission is the culmination of the candidate intake flow and creates the records downstream workflows depend on.
- **Estimable:** Yes — involves candidate/application creation, event emission, and confirmation.
- **Small:** Borderline — this is the transactional commit of the entire intake flow. Acceptable as a single story because the component parts are already captured in earlier stories.
- **Testable:** Yes — verifiable through record creation, event emission, confirmation display, failure handling, and abandonment timestamp.

**Coverage**
- FRs: FR15, FR17
- NFRs: NFR6, NFR11, NFR12
- IRs: IR1

**Notes**
- Source attribution (FR17) is captured at submission time. The source value may come from a URL parameter, referral tag, or posting metadata — the exact mechanism is negotiable.
- The `ApplicationSubmitted` domain event enables downstream automation (Epic 6) but dispatch is not in scope for this story.

---

#### Story 2.6: Detect and Handle Duplicate Candidates

**User Story**  
As a recruiter, I want duplicate candidates to be detected automatically when an application is submitted, so that the candidate database remains clean and I can see a candidate's full history across roles.

**Acceptance Criteria**
1. Given a candidate submits an application, when the system detects an existing candidate record with a matching primary email in the same organization, then the system flags the submission as a potential duplicate and associates the new application with the existing candidate record instead of creating a new one.
2. Given a duplicate is detected, when the recruiter views the candidate profile, then all applications from the merged candidate are visible under a single unified profile.
3. Given no matching candidate exists, when the application is submitted, then a new `Candidate` record is created normally with no duplicate flag.

**Complexity**  
M

**INVEST Check**
- **Independent:** Conceptually linked to Story 2.5 (submission flow), but can be implemented as a separate detection service invoked during submission.
- **Negotiable:** Yes — matching criteria (email-only vs. email+name), merge UX, and manual review options are flexible.
- **Valuable:** Yes — prevents fragmented candidate histories and improves recruiter data quality.
- **Estimable:** Yes — email-based matching with merge-into logic.
- **Small:** Yes — focused on detection and merge during submission.
- **Testable:** Yes — verifiable through duplicate detection, merge behavior, and clean-creation scenarios.

**Coverage**
- FRs: FR16
- NFRs: NFR4

**Notes**
- In MVP, duplicate detection is based on email matching at minimum. More sophisticated matching (name + phone) is negotiable but not required.
- The `merged_into_candidate_id` field on the `Candidate` entity supports the merge chain.

#### Epic 2 — Weak Stories Assessment

1. **Story 2.1 (CV Upload and Extract)** — This is the largest story in the epic because it involves two external adapters (object storage + AI/parsing provider). It could theoretically be split into "upload file" and "extract fields" as separate stories, but doing so would create a non-valuable first story (upload without extraction has no user outcome). Keeping it as one vertical slice is the better trade-off.

2. **Story 2.5 (Submit Application)** — Also large because it is the transactional commit of the full intake flow. It cannot be split further without creating stories that don't deliver independent user value. The complexity is mitigated by the fact that the component data (profile, document, responses) is already captured by earlier stories.

3. **Story 2.4 (Save/Resume)** — The abandonment timestamp capture in AC5 of Story 2.5 is related to save/resume. It is placed in 2.5 rather than 2.4 because abandonment is detected after submission fails to occur, not during the save action itself.

---

### Epic 3: Candidate Review and Hiring-Manager Collaboration

**Goal:** Support recruiter triage and hiring-manager collaboration on candidate evaluations using structured evidence, AI summaries, and task-oriented review workflows.

**Actors served:** Recruiter, Hiring Manager

**FRs covered:** FR18–FR23, FR58–FR59, FR61, FR65  
**NFRs covered:** NFR1, NFR4, NFR5, NFR14, NFR15, NFR16, NFR17, NFR19  
**IRs covered:** IR1, IR2, IR7

---

#### Story 3.1: Generate AI-Assisted Candidate Summary

**User Story**  
As a recruiter, I want the system to generate an AI-assisted candidate summary linked to role requirements, so that I can quickly understand a candidate's fit without manually reading every document.

**Acceptance Criteria**
1. Given a submitted application with candidate profile data and a requisition with an active hiring plan, when the recruiter requests a candidate summary from the application detail view, then the system calls the AI provider with candidate data and role requirements, and stores the result as an `AIArtifact` of type `candidate_summary` with `generator_label`, `input_reference_json`, and `review_status` set to `draft`.
2. Given an AI candidate summary has been generated, when the recruiter views the application, then the summary is displayed with a clear "AI-generated" label and shows requirement-linked evidence highlighting candidate strengths and gaps against the hiring plan's must-have and nice-to-have requirements.
3. Given a generated summary, when the recruiter reviews or edits it, then the `review_status` transitions appropriately (`draft → reviewed`, `draft → edited`, etc.) and the `reviewed_by_user_id` is recorded.
4. Given the AI provider is temporarily unavailable, when the recruiter requests a summary, then the system informs the recruiter that generation failed and allows them to proceed with manual review without blocking the workflow.

**Complexity**  
L

**INVEST Check**
- **Independent:** Yes — this is the entry point for Epic 3. Depends on Epic 2 (submitted application) and Epic 1 (hiring plan with requirements), but is independent within this epic.
- **Negotiable:** Yes — summary format, evidence presentation, and requirement-linking depth are flexible.
- **Valuable:** Yes — AI candidate summaries are a P1 differentiator that accelerates recruiter triage.
- **Estimable:** Yes — involves AI provider adapter call, AIArtifact entity creation, and display.
- **Small:** Borderline — involves AI provider integration and artifact entity setup, but is a bounded vertical slice.
- **Testable:** Yes — verifiable through artifact creation, label presence, review status tracking, and fallback behavior.

**Coverage**
- FRs: FR58, FR59, FR61, FR65
- NFRs: NFR14, NFR16, NFR17
- IRs: IR1

**Notes**
- This story establishes the `AIArtifact` entity and AI provider adapter that will be reused by Epics 4 and 5 for interview briefs and debrief summaries.
- The `input_reference_json` must document what candidate data and role requirements were used as input.

---

#### Story 3.2: Record a Structured Recruiter Review

**User Story**  
As a recruiter, I want to record a structured review of a candidate with a recommendation and optional AI artifact linkage, so that my assessment is documented and available for the hiring team.

**Acceptance Criteria**
1. Given a recruiter is viewing an application with candidate evidence (and optionally an AI summary), when they submit a review with recommendation (`advance`, `hold`, `reject`, `request_interview`, `request_more_info`), summary text, and optional AI artifact link, then a `CandidateReview` record is created with `review_type` set to `recruiter`, `status` set to `completed`, and `completed_at` timestamp recorded.
2. Given a recruiter has submitted a review, when any team member views the application, then the recruiter's review is visible in the shared decision log with recommendation, summary, reviewer name, and timestamp.
3. Given a recruiter submits a review, when the review is persisted, then an audit record is created capturing the reviewer identity, recommendation, and timestamp.
4. Given a recruiter has not yet reviewed an application, when they view the application detail, then the review form is available and the application shows no prior recruiter review.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Story 3.1 only if AI summary is linked, but the review itself can be recorded without an AI summary.
- **Negotiable:** Yes — review form layout, recommendation labels, and summary field behavior are flexible.
- **Valuable:** Yes — structured reviews are the backbone of documented hiring evaluation.
- **Estimable:** Yes — single entity creation with defined recommendation set.
- **Small:** Yes — focused on review record creation and display.
- **Testable:** Yes — verifiable through review persistence, decision log visibility, audit record, and pre-review state.

**Coverage**
- FRs: FR19
- NFRs: NFR5, NFR19

---

#### Story 3.3: Create Manager Inbox Items for Pending Reviews

**User Story**  
As a recruiter, I want to request a hiring-manager review for a candidate with a due date, so that the manager is notified of pending work and accountability is visible.

**Acceptance Criteria**
1. Given a recruiter has reviewed an application and the recommendation requires manager input, when the recruiter requests a manager review, then a `CandidateReview` record is created with `review_type` set to `hiring_manager`, `status` set to `pending`, `due_at` set to the specified due date, and the `reviewer_user_id` set to the hiring manager assigned to the requisition.
2. Given a pending manager review exists, when the hiring manager views their task-oriented inbox (derived from pending `CandidateReview`, `RequisitionApproval`, and other pending task records), then the candidate review item appears with the candidate name, role title, due date, and overdue indicator if past due.
3. Given multiple pending reviews exist across requisitions, when the hiring manager opens their workspace, then all pending items are listed sorted by due date with overdue items highlighted.
4. Given no pending reviews exist for a hiring manager, when they open their workspace, then the inbox is empty with an appropriate message.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Story 3.2 (recruiter review must exist to trigger manager review request).
- **Negotiable:** Yes — inbox layout, sorting, and overdue threshold are flexible.
- **Valuable:** Yes — the manager inbox is the core of the collaboration-first differentiator and P0 product requirement.
- **Estimable:** Yes — derived query over pending review records with due-date logic.
- **Small:** Yes — focused on review creation and inbox query.
- **Testable:** Yes — verifiable through inbox item presence, due-date display, overdue highlighting, and empty-state.

**Coverage**
- FRs: FR20, FR23
- NFRs: NFR1, NFR4

**Notes**
- The manager workspace is a derived task view, not a separate entity. It aggregates pending items from `CandidateReview`, `RequisitionApproval`, and later from `InterviewFeedback` and `OfferApproval` (Epics 4–5).

---

#### Story 3.4: Hiring Manager Reviews Candidate and Records Recommendation

**User Story**  
As a hiring manager, I want to view concise candidate evidence and record my recommendation with rationale, so that my input is captured in the shared evaluation record.

**Acceptance Criteria**
1. Given a pending manager review exists in the inbox, when the hiring manager opens the review item, then they see a concise candidate evidence view including: candidate profile summary, AI-generated summary (if available, labeled as AI-generated), role requirements mapped to candidate qualifications, and the recruiter's prior recommendation.
2. Given the hiring manager is reviewing candidate evidence, when they submit their recommendation (`advance`, `hold`, `reject`, `request_interview`, `request_more_info`) with rationale text, then the `CandidateReview` record transitions from `pending` to `completed` with `completed_at` timestamp and the recommendation and rationale are persisted.
3. Given a hiring manager has completed their review, when the recruiter or any team member views the application decision log, then both the recruiter and manager reviews are visible with their respective recommendations, rationale, and timestamps.
4. Given the hiring manager submits a review, when the review is persisted, then an audit record is created and the review item is removed from the manager's pending inbox.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Story 3.3 (pending manager review must exist).
- **Negotiable:** Yes — evidence view layout, information density, and rationale field length are flexible.
- **Valuable:** Yes — manager review completion is the single most important collaboration event in the hiring workflow.
- **Estimable:** Yes — evidence rendering plus review submission with defined state transition.
- **Small:** Yes — focused on evidence display and review completion.
- **Testable:** Yes — verifiable through evidence content, review persistence, decision log, audit trail, and inbox removal.

**Coverage**
- FRs: FR21
- NFRs: NFR1, NFR5, NFR14, NFR16, NFR19

---

#### Story 3.5: Advance, Hold, or Reject Candidate Based on Evaluation

**User Story**  
As a recruiter, I want to advance, hold, or reject a candidate based on the current evaluation state, so that the candidate moves through the pipeline and the stage transition is recorded for audit and analytics.

**Acceptance Criteria**
1. Given an application with completed recruiter and/or manager reviews, when the recruiter selects a stage action (advance to next stage, hold at current stage, or reject to terminal stage), then an `ApplicationStageTransition` record is created with `from_stage_id`, `to_stage_id`, `changed_by_user_id`, `entered_at`, and `exited_at` timestamps, and the application's `current_stage_id` is updated.
2. Given a stage transition has occurred, when any team member views the application, then the current stage is displayed and the full stage transition history is accessible with each transition's actor, timestamps, and from/to stages.
3. Given a candidate is rejected, when the recruiter confirms the rejection action, then the application status is updated to reflect the terminal state and the stage transition to the terminal rejected stage is recorded.
4. Given a stage transition occurs, when the transition is committed, then an audit record is created and a domain event (e.g., `StageChanged`) is emitted to the outbox for downstream automation.
5. Given a recruiter attempts to advance a candidate to a stage that does not follow the configured sequence, when they select the action, then the system prevents the invalid transition and displays an error.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Story 3.2 or 3.4 (reviews should exist before stage decisions, though technically the action is on the application).
- **Negotiable:** Yes — whether both recruiter and manager reviews are required before advancement is a business rule negotiable per implementation.
- **Valuable:** Yes — stage progression is the core pipeline mechanic and the source data for ops analytics.
- **Estimable:** Yes — stage transition entity with defined state constraints.
- **Small:** Yes — focused on stage action, transition recording, and event emission.
- **Testable:** Yes — verifiable through transition records, stage update, history display, audit trail, event emission, and invalid-transition prevention.

**Coverage**
- FRs: FR22
- NFRs: NFR5, NFR11

**Notes**
- The domain event emitted here enables workflow automation (Epic 6) to trigger stage-based communications and alerts, but dispatch is not in scope for this story.

---

#### Epic 3 — Weak Stories Assessment

1. **Story 3.1 (AI Candidate Summary)** — This is the largest story because it establishes the `AIArtifact` entity infrastructure and the AI provider adapter. These components are reused by later epics (interview briefs in Epic 4, debrief summaries in Epic 4). The story cannot be split further without creating a technical-layer "create AIArtifact entity" story that delivers no user value. Keeping it as one vertical slice is the correct trade-off.

2. **Story 3.3 (Manager Inbox)** — The manager workspace is a derived view aggregating multiple pending task types. In this story it only shows `CandidateReview` items and `RequisitionApproval` items (from Epic 1). As Epics 4–5 are implemented, the inbox will naturally expand to include `InterviewFeedback` and `OfferApproval` items without structural changes. This incremental enrichment is by design, not a gap.

3. **Story 3.5 (Stage Advancement)** — The business rule about whether manager review is required before advancement is intentionally left negotiable. The PRD states that the recruiter "advances, holds, or rejects the candidate based on the current evaluation state" but does not mandate that both reviews must be complete. This allows flexibility in implementation.
---

### Epic 4: Interview Coordination and Structured Feedback

**Goal:** Move progressed candidates through structured interviews with AI-assisted preparation, criterion-level feedback, and collaborative debrief.

**Actors served:** Recruiter, Interviewer, Hiring Manager, Recruiting Coordinator

**FRs covered:** FR24–FR31, FR58–FR59, FR62–FR63, FR65  
**NFRs covered:** NFR1, NFR4, NFR5, NFR14, NFR15, NFR16, NFR17, NFR19  
**IRs covered:** IR1, IR2, IR7

---

#### Story 4.1: Plan an Interview Loop for an Application

**User Story**  
As a recruiter, I want to plan an interview loop for a candidate's application at the current interview stage, so that the interview structure is defined before scheduling begins.

**Acceptance Criteria**
1. Given an application has been advanced to an interview-type pipeline stage, when the recruiter creates an interview record for that application, then the `Interview` record is persisted with `application_id`, `stage_id`, `schedule_status` set to `planned`, and an optional `interview_kit_id` linked from the stage configuration.
2. Given an interview loop is being planned, when the recruiter adds multiple interview records for the same application (e.g., technical interview, behavioral interview), then each interview is persisted independently, all linked to the same application and stage.
3. Given an interview record has been created, when any team member views the application detail, then the interview loop is visible with each interview's stage, linked kit title, and current scheduling status.

**Complexity**  
M

**INVEST Check**
- **Independent:** Yes — this is the entry point for Epic 4. Depends on Epic 3 (candidate advanced to interview stage) and Epic 1 (interview kits), but is independent within this epic.
- **Negotiable:** Yes — number of interviews per loop, kit assignment UX, and loop visualization are flexible.
- **Valuable:** Yes — interview loop planning is the prerequisite for all downstream interview activity.
- **Estimable:** Yes — well-defined entity with clear attributes from the data model.
- **Small:** Yes — focused on interview record creation linked to application and stage.
- **Testable:** Yes — verifiable through interview record creation, kit linkage, and loop visibility.

**Coverage**
- FRs: FR24, FR26
- NFRs: NFR4, NFR19

---

#### Story 4.2: Assign Interviewers with Participant Roles

**User Story**  
As a recruiter, I want to assign interviewers to each interview with specific participant roles, so that each person knows their responsibility during the interview.

**Acceptance Criteria**
1. Given an interview record exists in `planned` status, when the recruiter assigns users as participants with typed roles (`interviewer`, `observer`, `coordinator`, `note_taker`), then `InterviewParticipant` records are created with the participant's `user_id`, `participant_role`, and `attendance_status` set to a default value.
2. Given participants have been assigned, when the recruiter or coordinator views the interview detail, then all assigned participants are listed with their names, roles, and attendance status.
3. Given a participant is assigned to an interview, when they view their pending tasks in the manager/interviewer workspace, then the interview assignment appears with the candidate name, role title, interview stage, and scheduling status.
4. Given the recruiter assigns a coordinator to an interview, when the `coordinator_user_id` is set on the interview record, then that user is also reflected as the coordination owner for scheduling purposes.

**Complexity**  
S

**INVEST Check**
- **Independent:** Depends on Story 4.1 (interview must exist).
- **Negotiable:** Yes — participant role set, attendance tracking, and assignment UX are flexible.
- **Valuable:** Yes — clear role assignment prevents confusion and enables structured feedback collection.
- **Estimable:** Yes — junction entity with defined role types.
- **Small:** Yes — focused on participant assignment CRUD.
- **Testable:** Yes — verifiable through participant records, role display, workspace visibility, and coordinator linkage.

**Coverage**
- FRs: FR25
- NFRs: NFR1

---

#### Story 4.3: Track Interview Scheduling State

**User Story**  
As a recruiter or coordinator, I want to track the scheduling state of each interview, so that the team knows where each interview stands in the coordination process.

**Acceptance Criteria**
1. Given an interview in `planned` status, when the recruiter or coordinator updates the scheduling state, then the interview transitions through the defined lifecycle (`planned → scheduling → scheduled → completed → cancelled`) and each transition is persisted with a timestamp.
2. Given an interview transitions to `scheduled` status, when the coordinator sets the `scheduled_start_at` datetime and optional `calendar_event_ref`, then the scheduling details are persisted and visible on the interview detail view.
3. Given an interview is in `scheduled` status, when any participant views the interview, then they see the scheduled date/time, linked kit title, and their assigned role.
4. Given an interview is cancelled, when the coordinator updates the status to `cancelled`, then the interview is marked as cancelled with a timestamp and is excluded from pending feedback expectations.

**Complexity**  
S

**INVEST Check**
- **Independent:** Depends on Story 4.1 (interview must exist).
- **Negotiable:** Yes — calendar reference format, scheduling UX, and state transition validation are flexible.
- **Valuable:** Yes — scheduling visibility reduces coordination overhead.
- **Estimable:** Yes — state machine with defined transitions and timestamp fields.
- **Small:** Yes — focused on status updates and date/time tracking.
- **Testable:** Yes — verifiable through state transitions, timestamp persistence, scheduling detail display, and cancellation handling.

**Coverage**
- FRs: FR27
- NFRs: NFR5

**Notes**
- Calendar integration is reference-only in MVP — the system stores `calendar_event_ref` but does not perform bidirectional calendar sync. Full calendar adapter integration is deferred to integration hardening.

---

#### Story 4.4: Generate AI-Assisted Interview Briefs

**User Story**  
As an interviewer, I want to receive an AI-generated interview brief before my interview, so that I have role-specific and candidate-specific context to prepare effectively.

**Acceptance Criteria**
1. Given an interview is in `scheduled` status with an assigned participant and linked interview kit, when a brief is requested (by the recruiter or automatically), then the system calls the AI provider with role requirements, candidate profile data, and interview kit context, and stores the result as an `AIArtifact` of type `interview_brief` with `generator_label`, `input_reference_json`, `review_status` set to `draft`, and `related_entity_type`/`related_entity_id` pointing to the interview.
2. Given an interview brief has been generated, when the interviewer views their upcoming interview, then the brief is displayed with a clear "AI-generated" label, showing candidate context, role-specific focus areas, and suggested questions from the interview kit.
3. Given a generated brief, when the interviewer or recruiter reviews or edits the content, then the `review_status` transitions appropriately and the `reviewed_by_user_id` is recorded.
4. Given the AI provider is unavailable, when a brief is requested, then the system notifies the requestor that generation failed and the interviewer can still access the interview kit guidance and candidate profile manually.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Story 4.1 (interview exists) and reuses the AIArtifact infrastructure from Epic 3 Story 3.1.
- **Negotiable:** Yes — brief content depth, trigger mechanism (manual vs. automatic), and format are flexible.
- **Valuable:** Yes — AI interview briefs are a P1 differentiator that improves interview quality.
- **Estimable:** Yes — reuses AI provider adapter and AIArtifact entity; focused on a new artifact type and display.
- **Small:** Yes — the AI infrastructure already exists; this adds a new artifact type and interviewer-facing display.
- **Testable:** Yes — verifiable through artifact creation, label, traceability, review status, and fallback behavior.

**Coverage**
- FRs: FR28, FR58, FR59, FR62, FR65
- NFRs: NFR14, NFR16, NFR17

---

#### Story 4.5: Submit Structured Interview Feedback

**User Story**  
As an interviewer, I want to submit structured feedback after my interview with criterion-level ratings and evidence, so that my assessment is captured consistently for the debrief.

**Acceptance Criteria**
1. Given an interview is in `completed` status and the interviewer has a pending feedback record, when the interviewer submits feedback with overall recommendation (`strong_hire`, `hire`, `no_hire`, `strong_no_hire`), strengths text, concerns text, notes, and criterion-level ratings (`FeedbackCriterionRating` with `rating_value`, `rating_label`, and optional evidence text per criterion), then the `InterviewFeedback` record transitions from `pending` to `submitted` with `submitted_at` timestamp.
2. Given feedback has been submitted, when the recruiter or hiring manager views the application, then the interviewer's feedback is visible with the overall recommendation, strengths, concerns, and criterion-level ratings.
3. Given an interview has been completed, when the feedback `due_at` date passes without submission, then the `feedback_status` transitions to `late` and the overdue feedback is visible in the manager workspace and recruiter task views.
4. Given an interviewer's feedback has been waived (e.g., the interview was cancelled or the interviewer was removed), when the recruiter marks the feedback as `waived`, then it is excluded from completion tracking and debrief expectations.
5. Given feedback is submitted, when the record is persisted, then an audit record is created capturing the interviewer identity, recommendation, and timestamp.

**Complexity**  
L

**INVEST Check**
- **Independent:** Depends on Stories 4.1–4.3 (interview must exist and reach completed status).
- **Negotiable:** Yes — rating scale labels, recommendation options, and feedback form layout are flexible.
- **Valuable:** Yes — structured feedback is the core data that drives debrief quality and decision consistency.
- **Estimable:** Yes — well-defined entities (InterviewFeedback + FeedbackCriterionRating) with clear attributes.
- **Small:** Borderline — involves feedback entity, criterion ratings, due-date tracking, and waiver handling. Acceptable as one story because these are tightly coupled parts of one workflow action.
- **Testable:** Yes — verifiable through feedback persistence, criterion ratings, late detection, waiver handling, and audit trail.

**Coverage**
- FRs: FR29, FR30
- NFRs: NFR5, NFR19

---

#### Story 4.6: Prepare Debrief with Consolidated Feedback and AI Summary

**User Story**  
As a recruiter, I want to view consolidated interview feedback and an AI-generated debrief summary, so that the hiring team can run an efficient, evidence-based debrief.

**Acceptance Criteria**
1. Given all expected interview feedback has been submitted (or waived) for an application's interview loop, when the recruiter opens the debrief preparation view, then all feedback records are displayed in a consolidated view with each interviewer's overall recommendation, strengths, concerns, and criterion-level ratings side by side.
2. Given consolidated feedback is available, when the recruiter requests a debrief summary, then the system calls the AI provider with the consolidated feedback data and stores the result as an `AIArtifact` of type `debrief_summary` with `generator_label`, `input_reference_json`, and `review_status` set to `draft`.
3. Given a debrief summary has been generated, when the hiring team views the debrief preparation, then the AI-generated summary is displayed with a clear "AI-generated" label, highlighting areas of agreement, disagreement, and key evidence across interviewers.
4. Given a recruiter reviews or edits the debrief summary, when they update the artifact, then the `review_status` transitions appropriately and the `reviewed_by_user_id` is recorded.
5. Given some feedback is still pending (not submitted or waived), when the recruiter opens the debrief view, then the system indicates which feedback is missing and warns that the debrief summary may be incomplete.

**Complexity**  
L

**INVEST Check**
- **Independent:** Depends on Story 4.5 (feedback must be submitted).
- **Negotiable:** Yes — consolidated view layout, summary depth, and agreement/disagreement highlighting are flexible.
- **Valuable:** Yes — debrief preparation with AI summaries is a P1 differentiator that improves decision quality.
- **Estimable:** Yes — reuses AI provider adapter; adds consolidated query and new artifact type.
- **Small:** Borderline — combines consolidated view with AI generation, but both are part of the same user outcome (debrief preparation).
- **Testable:** Yes — verifiable through consolidated display, AI artifact creation, label, traceability, review status, and missing-feedback warning.

**Coverage**
- FRs: FR31, FR58, FR59, FR63, FR65
- NFRs: NFR14, NFR15, NFR16, NFR17

---

#### Epic 4 — Weak Stories Assessment

1. **Story 4.5 (Structured Feedback)** — This is the largest story in the epic because it combines feedback submission, criterion-level ratings, due-date tracking, late status, and waiver handling. Splitting into "submit feedback" and "track feedback status" would create a first story where overdue feedback is invisible — reducing operational value. The trade-off favors keeping it as one vertical slice.

2. **Story 4.6 (Debrief Preparation)** — Combines two user outcomes (consolidated view + AI summary). These could theoretically be split, but the consolidated view alone without an AI summary would be a weaker differentiator, and the AI summary without consolidated data has no input. They are naturally coupled as one debrief preparation experience.

3. **Story 4.4 (AI Interview Briefs)** — Reuses the AIArtifact infrastructure established in Epic 3 Story 3.1. If Epic 3 is not yet implemented, this story would need to include the AIArtifact entity setup, making it larger. The dependency is acceptable because Epic 3 precedes Epic 4 in the approved ordering.
---

### Epic 5: Hiring Decision, Offer, and Onboarding Handoff

**Goal:** Record documented hiring decisions with criterion-level rationale, create and approve offers, track candidate responses, and initiate onboarding handoff.

**Actors served:** Recruiter, Hiring Manager, Approver, Candidate, People Operations

**FRs covered:** FR32–FR43, FR58–FR59, FR65  
**NFRs covered:** NFR1, NFR4, NFR5, NFR11, NFR14, NFR16, NFR19  
**IRs covered:** IR1, IR2, IR7

---

#### Story 5.1: Record a Hiring Decision

**User Story**  
As a recruiter, I want to record a formal hiring decision after the debrief with a decision type, rationale, and AI debrief summary linkage, so that the outcome is documented with clear accountability.

**Acceptance Criteria**
1. Given an application with completed interview feedback and a debrief summary available, when the recruiter records a hiring decision with type (`hire`, `reject`, `hold`, `no_hire`), outcome status (`proposed`, `confirmed`, `reversed`), rationale text, and deciding user, then a `HiringDecision` record is created with `decided_at` timestamp, `decision_stage_id`, and `application_id`.
2. Given an AI debrief summary exists for the application, when the recruiter records the decision, then the `ai_artifact_id` on the decision links to the relevant `AIArtifact` of type `debrief_summary`, preserving the connection between AI-assisted analysis and the human decision.
3. Given a hiring decision has been recorded, when any team member views the application, then the decision is visible with its type, outcome status, rationale, deciding user, timestamp, and linked AI debrief summary (labeled as AI-generated).
4. Given a decision is recorded, when the record is persisted, then an audit record is created capturing the deciding user, decision type, outcome status, and timestamp, and a domain event (e.g., `HiringDecisionRecorded`) is emitted to the outbox.

**Complexity**  
M

**INVEST Check**
- **Independent:** Yes — this is the entry point for Epic 5. Depends on Epic 4 (debrief completed), but is independent within this epic.
- **Negotiable:** Yes — decision form layout, outcome status options, and debrief linkage UX are flexible.
- **Valuable:** Yes — the documented hiring decision is the governance backbone for legal defensibility and quality tracking.
- **Estimable:** Yes — single entity with well-defined attributes.
- **Small:** Yes — focused on decision recording with AI artifact linkage.
- **Testable:** Yes — verifiable through decision persistence, AI linkage, visibility, audit trail, and event emission.

**Coverage**
- FRs: FR32, FR35, FR58, FR65
- NFRs: NFR5, NFR11, NFR14, NFR16

---

#### Story 5.2: Record Decision Participants and Criterion-Level Assessments

**User Story**  
As a recruiter, I want to capture each stakeholder's individual recommendation and criterion-level assessments as part of the hiring decision, so that the decision record reflects the full deliberation with structured rationale.

**Acceptance Criteria**
1. Given a hiring decision is being recorded, when the recruiter adds decision participants with stakeholder role (`hiring_manager`, `recruiter`, `interviewer`, `executive_sponsor`), individual recommendation (`hire`, `reject`, `hold`, `no_hire`), and rationale text per participant, then `DecisionParticipant` records are created linked to the `HiringDecision`.
2. Given a hiring decision is being recorded, when the recruiter records criterion-level assessments with rating value, rating label, and rationale text per evaluation criterion, then `DecisionCriterionAssessment` records are created linked to the `HiringDecision` and the corresponding `EvaluationCriterion`.
3. Given a decision with participants and criterion assessments has been recorded, when any team member views the decision detail, then all participant recommendations and criterion-level assessments are visible alongside the overall decision.
4. Given a decision is recorded with participants and assessments, when the records are persisted, then audit records are created capturing each participant's recommendation and each criterion assessment.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Story 5.1 (decision must exist) and Epic 1 (evaluation criteria must exist).
- **Negotiable:** Yes — participant role set, assessment form layout, and level of criterion detail are flexible.
- **Valuable:** Yes — criterion-level rationale directly improves decision consistency and legal defensibility.
- **Estimable:** Yes — two child entities with clear attributes linked to the parent decision.
- **Small:** Yes — focused on participant and criterion assessment CRUD within a decision.
- **Testable:** Yes — verifiable through participant records, criterion assessments, decision detail visibility, and audit trail.

**Coverage**
- FRs: FR33, FR34
- NFRs: NFR5, NFR19

---

#### Story 5.3: Create and Version an Offer

**User Story**  
As a recruiter, I want to create an offer for a hired candidate with compensation details and terms, so that the offer can be routed for approval and sent to the candidate.

**Acceptance Criteria**
1. Given a hiring decision of type `hire` exists for an application, when the recruiter creates an offer with compensation summary (JSON), terms text, proposed start date, and expiration date, then an `Offer` record is created in `draft` status with `offer_version` set to 1, linked to the `application_id` and `hiring_decision_id`.
2. Given an offer has been sent and the candidate requests changes, when the recruiter creates a revised offer, then a new `Offer` record is created with `offer_version` incremented, linked to the same application and decision, preserving the previous version as a historical record.
3. Given an offer exists, when the recruiter views the offer detail, then the compensation summary, terms, proposed start date, expiration, version number, and current status are visible.
4. Given an offer exists with multiple versions, when the recruiter views the offer history, then all versions are listed with their version number, status, and creation timestamp.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Story 5.1 (decision of type `hire` must exist).
- **Negotiable:** Yes — compensation summary structure, terms formatting, and versioning UX are flexible.
- **Valuable:** Yes — offer creation is the direct path from hiring decision to candidate engagement.
- **Estimable:** Yes — single entity with versioning logic and defined attributes.
- **Small:** Yes — focused on offer creation and versioning.
- **Testable:** Yes — verifiable through offer persistence, version incrementing, history display, and status checks.

**Coverage**
- FRs: FR36, FR37
- NFRs: NFR1, NFR4

**Notes**
- Offer data contains sensitive compensation information. Access must be scoped to authorized team members per NFR1/NFR19.

---

#### Story 5.4: Route Offer for Approval

**User Story**  
As a recruiter, I want to route an offer through an ordered approval path with due dates, so that the offer receives required authorization before being sent to the candidate.

**Acceptance Criteria**
1. Given an offer in `draft` status, when the recruiter configures approval steps with an assigned approver and due date per step in serial order, then `OfferApproval` records are created with correct `step_order` sequence.
2. Given an offer with configured approvals, when the recruiter submits the offer for approval, then the offer transitions to `pending_approval` status, the first approval step becomes actionable, and an audit record is created.
3. Given an offer in `pending_approval` status, when an approver approves their step, then their step is marked `approved` with `decided_at` timestamp, and the next step becomes actionable; when the final step is approved, the offer transitions to `approved` status.
4. Given an offer in `pending_approval` status, when an approver rejects their step, then their step is marked `rejected`, the offer transitions back to `draft` status for revision, and an audit record is created with the rejection reason.
5. Given a pending offer approval exists, when the approver views their task inbox, then the offer approval item appears with the role title, compensation summary, due date, and overdue indicator.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Story 5.3 (offer must exist). Reuses the approval routing pattern from Epic 1 Story 1.2.
- **Negotiable:** Yes — approval UX, number of steps, and rejection flow are flexible.
- **Valuable:** Yes — offer approval is a mandatory governance gate.
- **Estimable:** Yes — reuses the serial approval pattern already established for requisitions.
- **Small:** Yes — focused on offer approval entity and lifecycle transitions.
- **Testable:** Yes — verifiable through step ordering, status transitions, rejection handling, inbox visibility, and audit records.

**Coverage**
- FRs: FR38
- NFRs: NFR5, NFR11, NFR19

**Notes**
- This reuses the same serial approval pattern as requisition approvals (Story 1.2). The implementation may share approval routing infrastructure.

---

#### Story 5.5: Track Offer Lifecycle and Candidate Response

**User Story**  
As a recruiter, I want to track the full offer lifecycle including sending, candidate response, withdrawal, and expiration, so that the offer status is always visible and the candidate's decision is recorded.

**Acceptance Criteria**
1. Given an offer in `approved` status, when the recruiter marks the offer as sent, then the offer transitions to `sent` status with a `sent_at` timestamp recorded and a domain event (e.g., `OfferSent`) is emitted.
2. Given an offer in `sent` status, when the recruiter records the candidate's response as `accepted` or `declined`, then the offer transitions to the corresponding status with `accepted_at` or `declined_at` timestamp, and a domain event (e.g., `OfferAccepted` or `OfferDeclined`) is emitted to the outbox.
3. Given an offer in `sent` status, when the recruiter withdraws the offer, then the offer transitions to `withdrawn` status with a timestamp and audit record.
4. Given an offer in `sent` status, when the expiration date passes without candidate response, then the offer transitions to `expired` status (this may be detected by a scheduled check or automation rule).
5. Given offer lifecycle transitions occur, when any team member views the application or offer detail, then the current offer status, response timestamps, and full lifecycle history are visible.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Story 5.4 (offer must be approved).
- **Negotiable:** Yes — expiration detection mechanism, notification to candidate, and response recording UX are flexible.
- **Valuable:** Yes — offer tracking closes the loop between decision and candidate engagement.
- **Estimable:** Yes — state machine with defined transitions and timestamp fields.
- **Small:** Yes — focused on lifecycle status updates and response tracking.
- **Testable:** Yes — verifiable through status transitions, timestamp persistence, event emission, withdrawal, expiration, and history display.

**Coverage**
- FRs: FR39, FR40
- NFRs: NFR5, NFR11

**Notes**
- The `OfferAccepted` domain event is the trigger for onboarding handoff initiation (Story 5.6). Event dispatch is handled by the automation layer (Epic 6).

---

#### Story 5.6: Initiate Onboarding Handoff on Offer Acceptance

**User Story**  
As a recruiter, I want to initiate an onboarding handoff when a candidate accepts an offer, so that the transition to the onboarding team begins without re-entering core information.

**Acceptance Criteria**
1. Given an offer has been accepted, when the recruiter initiates the onboarding handoff, then an `OnboardingHandoff` record is created with `offer_id`, `initiated_by_user_id`, `target_system` designation, `status` set to `pending`, `initiated_at` timestamp, and a `transfer_package_json` containing core candidate and role metadata assembled from existing records.
2. Given a handoff has been initiated, when the recruiter or people operations user views the handoff, then the target system, transfer package contents, status, and initiation timestamp are visible.
3. Given a handoff exists, when the status is updated through its lifecycle (`pending → in_progress → sent → acknowledged → completed → failed`), then each transition is persisted with a timestamp and an audit record is created.
4. Given a handoff fails, when the status transitions to `failed`, then the failure is visible in the handoff detail and the recruiter can re-initiate or take corrective action.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Story 5.5 (offer must be accepted).
- **Negotiable:** Yes — transfer package content, target system options, and handoff initiation UX are flexible.
- **Valuable:** Yes — onboarding handoff completes the end-to-end hiring workflow without data re-entry.
- **Estimable:** Yes — single entity with lifecycle state machine and JSON metadata.
- **Small:** Yes — focused on handoff record creation and lifecycle tracking.
- **Testable:** Yes — verifiable through handoff creation, transfer package content, lifecycle transitions, failure handling, and audit trail.

**Coverage**
- FRs: FR41, FR43
- NFRs: NFR5, NFR11

**Notes**
- The transfer package is assembled from existing candidate, application, decision, and offer data — no new data entry required. The exact package structure is negotiable.
- Downstream HRIS execution is explicitly out of scope per PRD §4.4.

---

#### Story 5.7: Manage Handoff Checklist Items

**User Story**  
As a people operations user, I want to manage onboarding handoff checklist items with assignees, due dates, and status tracking, so that handoff tasks are visible and accountable.

**Acceptance Criteria**
1. Given an onboarding handoff exists, when the recruiter or people operations user adds checklist items with item name, assignee user, due date, and status (set to `pending` by default), then `OnboardingHandoffItem` records are created linked to the handoff.
2. Given checklist items exist, when an assignee completes their item and updates the status to `completed`, then the status and completion timestamp are persisted and the handoff progress is updated accordingly.
3. Given a checklist item has a due date, when the due date passes without completion, then the item is identifiable as overdue in the handoff detail view.
4. Given all checklist items for a handoff are completed, when the recruiter or people operations user views the handoff, then the overall handoff status can be advanced to `completed`.

**Complexity**  
S

**INVEST Check**
- **Independent:** Depends on Story 5.6 (handoff must exist).
- **Negotiable:** Yes — checklist item templates, assignee selection UX, and completion flow are flexible.
- **Valuable:** Yes — trackable checklists ensure handoff accountability and visibility.
- **Estimable:** Yes — child entity with defined attributes and simple status tracking.
- **Small:** Yes — focused on checklist item CRUD and status management.
- **Testable:** Yes — verifiable through item creation, status updates, overdue detection, and handoff completion.

**Coverage**
- FRs: FR42
- NFRs: NFR4

---

#### Epic 5 — Weak Stories Assessment

1. **Story 5.1 + 5.2 (Decision Recording)** — The hiring decision is split into two stories: core decision (5.1) and participant/criterion detail (5.2). These could be merged into one large story, but keeping them separate allows 5.1 to deliver a complete decision record that is immediately useful, while 5.2 adds structured depth. Story 5.2 is not independently valuable without 5.1, but it is independently estimable, testable, and implementable as an enhancement.

2. **Story 5.4 (Offer Approval)** — Reuses the same serial approval pattern as requisition approvals (Story 1.2). The implementation may share approval routing infrastructure. This dependency is by design — the pattern is established in Epic 1 and extended here.

3. **Story 5.5 (Offer Lifecycle)** — The expiration detection mechanism is left negotiable. It could be a scheduled job, an automation rule (Epic 6), or a query-time check. The story does not prescribe the mechanism, only the outcome.

4. **Story 5.6 (Onboarding Handoff)** — The transfer package JSON is assembled from existing data, not manually entered. The exact structure is negotiable. Downstream HRIS execution is explicitly out of scope — the handoff ends at package preparation and status tracking.
---

### Epic 6: Workflow Automation and Notifications

**Goal:** Reduce manual coordination by automating reminders, escalations, communications, and handoff triggers based on configurable rules.

**Actors served:** Recruiter (config), System (execution), all users (recipients)

**FRs covered:** FR44–FR48, FR64  
**NFRs covered:** NFR5, NFR13, NFR14, NFR15, NFR16, NFR17  
**IRs covered:** IR1, IR7, IR8

---

#### Story 6.1: Configure Workflow Automation Rules

**User Story**  
As a recruiter, I want to create and manage automation rules with triggers, conditions, and actions, so that routine coordination tasks are handled automatically without engineering support.

**Acceptance Criteria**
1. Given a recruiter is authenticated and tenant-scoped, when they create a workflow automation rule with name, scope (requisition, organization), trigger type (`due_date_missed`, `stage_changed`, `status_changed`, `offer_accepted`), conditions (JSON), action type (`send_reminder`, `send_candidate_message`, `escalate`, `create_alert`, `route_approval`, `start_handoff`), optional template key, and active flag, then a `WorkflowAutomationRule` record is persisted linked to the organization.
2. Given automation rules exist, when the recruiter views the automation rules list, then all rules are displayed with their name, trigger type, action type, scope, and active/inactive status.
3. Given an automation rule exists, when the recruiter edits, activates, or deactivates the rule, then the changes are persisted, an audit record is created for the change, and only active rules are evaluated during trigger processing.
4. Given a recruiter creates or modifies a rule, when the rule is saved, then it is validated to ensure the trigger type and action type form a supported combination, and invalid combinations are rejected with a descriptive error.
5. Given a non-recruiter user without rule configuration permissions, when they attempt to access the automation rules management, then access is denied per role-based authorization.

**Complexity**  
M

**INVEST Check**
- **Independent:** Yes — this is the entry point for Epic 6. Rule configuration is independent of rule execution.
- **Negotiable:** Yes — rule editor UX, condition schema, template key approach, and validation rules are flexible.
- **Valuable:** Yes — self-service rule configuration is a core P1 requirement that eliminates engineering dependency for workflow changes.
- **Estimable:** Yes — well-defined entity with typed triggers and actions from the data model.
- **Small:** Yes — focused on rule CRUD, not execution.
- **Testable:** Yes — verifiable through rule creation, editing, activation/deactivation, validation, and authorization.

**Coverage**
- FRs: FR44, FR45, FR46, FR48
- NFRs: NFR5, NFR19
- IRs: IR1

**Notes**
- The supported trigger-action combinations are defined by the product scope (FR45, FR46). The validation in AC4 ensures only documented combinations are allowed.
- The conditions JSON schema is negotiable — it may be a simple key-value filter or a more expressive rules engine. MVP should favor simplicity.

---

#### Story 6.2: Process Trigger Events and Execute Automation Actions

**User Story**  
As the system, I want to process domain events against active automation rules and execute the configured actions, so that automation runs reliably without manual intervention.

**Acceptance Criteria**
1. Given a domain event is published to the outbox (e.g., `StageChanged`, `OfferAccepted`, `DueDateMissed`), when the async worker picks up the event, then it evaluates the event against all active automation rules whose trigger type matches the event type and whose conditions match the event context.
2. Given a matching rule is found, when the action is executed (e.g., `send_reminder` creates a notification, `create_alert` creates an operational alert, `start_handoff` initiates an onboarding handoff), then the action is performed idempotently and a log record is created with the rule ID, trigger event, action taken, and execution timestamp.
3. Given the async worker encounters a transient failure during action execution, when the worker retries the event, then the action is re-executed idempotently without creating duplicate side effects.
4. Given a `due_date_missed` trigger type, when the system detects that a review, feedback, or approval due date has passed without completion, then the corresponding domain event is emitted so that matching automation rules can fire.

**Complexity**  
L

**INVEST Check**
- **Independent:** Depends on Story 6.1 (rules must exist) and on domain events emitted by Epics 3–5.
- **Negotiable:** Yes — worker scheduling, retry strategy, and due-date detection frequency are flexible.
- **Valuable:** Yes — this is the runtime engine that makes all configured automation actually work.
- **Estimable:** Yes — involves outbox consumer, rule matching, and action dispatch.
- **Small:** Borderline — involves the async worker, rule evaluation engine, and multiple action handlers. Acceptable because the outbox worker skeleton already exists (IR8) and each action handler is a bounded unit.
- **Testable:** Yes — verifiable through event processing, rule matching, action execution, idempotency, and due-date detection.

**Coverage**
- FRs: FR45, FR46
- NFRs: NFR13
- IRs: IR8

**Notes**
- The outbox worker skeleton already exists per IR8. This story builds the rule evaluation and action dispatch logic on top of it.
- Idempotency is critical — workers must handle redelivered events without creating duplicate notifications, alerts, or handoffs.
- Due-date detection for `due_date_missed` may be implemented as a scheduled scan or a delayed event. The mechanism is negotiable.

---

#### Story 6.3: Create and Deliver Notifications

**User Story**  
As a user, I want to receive notifications via email and in-app channels when relevant events occur, so that I am informed of actions requiring my attention without manually checking the system.

**Acceptance Criteria**
1. Given an automation action triggers a notification (e.g., `send_reminder`, `send_candidate_message`), when the notification is created, then a `Notification` record is persisted with `recipient_user_id`, `channel` (`email`, `in_app`), `subject`, `body_text`, `related_entity_type`/`related_entity_id`, `template_key`, and `delivery_status` set to `queued`.
2. Given a notification is in `queued` status, when the notification delivery worker processes it, then the notification is sent via the configured channel (email via email provider adapter, in-app via persistence for UI polling/retrieval) and the `delivery_status` transitions through the lifecycle (`queued → sent → delivered → failed → read`).
3. Given a notification delivery fails, when the worker encounters a transient error, then the delivery is retried with the `delivery_status` remaining in `queued` or transitioning to `failed` after maximum retries, and the failure is logged.
4. Given an in-app notification has been delivered, when the user views their notification list, then unread notifications are displayed with subject, body preview, related entity link, and timestamp, and can be marked as `read`.
5. Given multiple notifications exist for a user, when they view the notification list, then notifications are sorted by timestamp with unread items visually distinguished.

**Complexity**  
L

**INVEST Check**
- **Independent:** Depends on Story 6.2 (automation actions create notifications), but can also be invoked directly for system-initiated notifications.
- **Negotiable:** Yes — notification UI, email template engine, retry policy, and in-app delivery mechanism are flexible.
- **Valuable:** Yes — notifications are the primary mechanism for keeping all actors informed of pending work.
- **Estimable:** Yes — involves notification entity, email provider adapter, in-app persistence, and delivery worker.
- **Small:** Borderline — involves two delivery channels and a delivery lifecycle. Acceptable because each channel is a bounded adapter.
- **Testable:** Yes — verifiable through notification creation, delivery status tracking, failure handling, in-app display, and read marking.

**Coverage**
- FRs: FR47
- NFRs: NFR13
- IRs: IR8

**Notes**
- Email delivery uses the email/notification provider adapter per NFR20. The exact email provider (SendGrid, SES, etc.) is an infrastructure decision.
- In-app notifications are persisted for UI retrieval. Real-time push (WebSocket/SignalR) is negotiable for MVP — polling is acceptable.

---

#### Story 6.4: Generate AI-Assisted Draft Candidate Communications

**User Story**  
As a recruiter, I want to generate AI-assisted draft messages for candidates, so that I can communicate quickly while maintaining a professional and role-appropriate tone.

**Acceptance Criteria**
1. Given a recruiter is viewing an application at any stage, when they request a draft candidate communication, then the system calls the AI provider with candidate context, role context, and communication purpose, and stores the result as an `AIArtifact` of type `message_draft` with `generator_label`, `input_reference_json`, and `review_status` set to `draft`.
2. Given a draft communication has been generated, when the recruiter views the draft, then it is displayed with a clear "AI-generated" label and the recruiter can review and edit the content before sending.
3. Given a recruiter has reviewed and edited the draft, when they approve the message for sending, then the `review_status` transitions to `reviewed` or `edited`, the `reviewed_by_user_id` is recorded, and the message is queued as a notification for delivery to the candidate.
4. Given the AI provider is unavailable, when the recruiter requests a draft, then the system informs the recruiter that generation failed and provides a blank message form for manual composition.

**Complexity**  
M

**INVEST Check**
- **Independent:** Reuses AIArtifact infrastructure from Epic 3 and notification delivery from Story 6.3.
- **Negotiable:** Yes — message templates, communication purpose taxonomy, and editing UX are flexible.
- **Valuable:** Yes — AI-drafted communications reduce recruiter effort while maintaining quality.
- **Estimable:** Yes — reuses AI provider adapter and AIArtifact entity; adds a new artifact type and review-before-send flow.
- **Small:** Yes — the AI infrastructure already exists; this adds a new artifact type with a mandatory review gate.
- **Testable:** Yes — verifiable through artifact creation, label, review-before-send enforcement, notification queuing, and fallback behavior.

**Coverage**
- FRs: FR64, FR58, FR59, FR65
- NFRs: NFR14, NFR15, NFR16, NFR17

**Notes**
- This is the only AI artifact type that requires mandatory human review before external delivery (NFR15). All other AI artifacts are internal-facing and labeled but not gated.
- The message is delivered as a notification (Story 6.3) after recruiter approval — the recruiter never bypasses the review step.

---

#### Epic 6 — Weak Stories Assessment

1. **Story 6.2 (Trigger Processing)** — This is the largest story because it builds the automation runtime engine. It could theoretically be split by trigger type (one story per trigger), but each trigger handler is small and they share the same evaluation/dispatch infrastructure. Splitting would create 4 near-identical stories that are not independently valuable. The outbox worker skeleton already exists (IR8), reducing the implementation surface.

2. **Story 6.3 (Notifications)** — Involves two delivery channels (email + in-app) and a delivery lifecycle. These could be split into "email notifications" and "in-app notifications," but doing so would create a notification system that only works on one channel — reducing operational value. The two channels share the same entity and lifecycle; only the delivery adapter differs.

3. **Story 6.4 (AI Draft Communications)** — This is the only story where NFR15 (mandatory human review before send) applies. The review-before-send gate is critical and non-negotiable. The story is otherwise straightforward because it reuses the AIArtifact infrastructure from Epic 3.
---

### Epic 7: Recruiting Operations Visibility

**Goal:** Give recruiters and talent leaders real-time visibility into funnel health, overdue actions, and stalled workflows through derived metrics, projection views, and operational alerts.

**Actors served:** Talent Acquisition Leader, Recruiter

**FRs covered:** FR49–FR57  
**NFRs covered:** NFR4, NFR18  
**IRs covered:** IR1, IR8, IR9

---

#### Story 7.1: View Time-in-Stage and Pipeline Velocity Metrics

**User Story**  
As a talent acquisition leader, I want to view time-in-stage metrics by role and team, so that I can identify where candidates are spending too long and optimize pipeline throughput.

**Acceptance Criteria**
1. Given applications have stage transitions recorded (`ApplicationStageTransition` with `entered_at` and `exited_at`), when a recruiter or leader opens the pipeline velocity dashboard, then time-in-stage is computed per stage for each requisition and displayed as average, median, and maximum durations.
2. Given time-in-stage data is available, when the user filters by department, hiring manager, or date range, then the metrics update to reflect only the filtered subset.
3. Given pipeline velocity metrics are displayed, when the user views a specific requisition’s pipeline, then per-candidate time-in-stage is visible alongside the aggregate metrics for comparison.
4. Given projection data is derived from transactional `ApplicationStageTransition` records, when the underlying transitions are updated, then the projection is refreshed via the event-driven projection mechanism to maintain reconcilability with source data.

**Complexity**  
M

**INVEST Check**
- **Independent:** Yes — this is the entry point for Epic 7. Depends on Epic 3 (stage transitions must exist), but is independent within this epic.
- **Negotiable:** Yes — dashboard layout, aggregation granularity, and filter options are flexible.
- **Valuable:** Yes — time-in-stage is the most requested recruiting ops metric and the foundation for SLA visibility.
- **Estimable:** Yes — involves a projection query over existing transition data with aggregation.
- **Small:** Yes — focused on one metric category with filtering.
- **Testable:** Yes — verifiable through metric computation, filter behavior, per-requisition drill-down, and projection refresh.

**Coverage**
- FRs: FR49
- NFRs: NFR18
- IRs: IR9

---

#### Story 7.2: View Hiring-Manager Responsiveness and Feedback Completion Metrics

**User Story**  
As a talent acquisition leader, I want to view hiring-manager responsiveness metrics and feedback completion rates, so that I can identify collaboration bottlenecks and coach underperforming stakeholders.

**Acceptance Criteria**
1. Given candidate reviews have `due_at` and `completed_at` timestamps, when a leader views the responsiveness dashboard, then hiring-manager responsiveness is computed as the distribution of response times (due-to-completion delta) grouped by hiring manager.
2. Given interview feedback records have `due_at` and `submitted_at` timestamps, when the leader views feedback completion metrics, then the feedback completion rate (submitted / expected) and average delay for late submissions are displayed per interviewer and per requisition.
3. Given responsiveness and completion metrics are displayed, when the user filters by department, hiring manager, or date range, then the metrics update to reflect only the filtered subset.
4. Given a hiring manager or interviewer has consistently late responses, when the leader views their metrics, then the pattern is visually highlighted to support coaching conversations.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Epics 3 and 4 (reviews and feedback with due dates must exist).
- **Negotiable:** Yes — responsiveness thresholds, visualization style, and grouping dimensions are flexible.
- **Valuable:** Yes — responsiveness metrics directly support the collaboration-first differentiator.
- **Estimable:** Yes — involves projection queries over review and feedback timestamps with grouping.
- **Small:** Yes — focused on two related metric categories derived from existing timestamp data.
- **Testable:** Yes — verifiable through metric computation, filter behavior, and late-pattern highlighting.

**Coverage**
- FRs: FR50, FR51
- NFRs: NFR18

---

#### Story 7.3: View Overdue Approvals, Reviews, and Feedback Items

**User Story**  
As a recruiter, I want to see a consolidated view of all overdue approvals, reviews, and feedback items across my requisitions, so that I can follow up on blocked work and prevent pipeline stalls.

**Acceptance Criteria**
1. Given pending approvals (`RequisitionApproval`, `OfferApproval`), reviews (`CandidateReview`), and feedback (`InterviewFeedback`) have `due_at` timestamps, when a recruiter opens the overdue items dashboard, then all items past their due date are listed with the item type, assignee, requisition, candidate name, due date, and days overdue.
2. Given overdue items are displayed, when the recruiter clicks on an overdue item, then they navigate to the relevant entity detail view (approval, review, or feedback) to take action.
3. Given overdue items exist, when the recruiter filters by item type, assignee, or requisition, then the list updates to show only matching overdue items.
4. Given no overdue items exist for a recruiter’s requisitions, when they open the overdue dashboard, then an empty state is displayed with an appropriate message.

**Complexity**  
M

**INVEST Check**
- **Independent:** Depends on Epics 1, 3–5 (approval, review, and feedback entities must exist with due dates).
- **Negotiable:** Yes — overdue threshold, grouping, and drill-down behavior are flexible.
- **Valuable:** Yes — overdue visibility is a P0 operational requirement that directly prevents pipeline stalls.
- **Estimable:** Yes — involves a cross-entity query filtering by due date and pending status.
- **Small:** Yes — focused on overdue item aggregation and drill-down.
- **Testable:** Yes — verifiable through overdue item list, filtering, drill-down navigation, and empty state.

**Coverage**
- FRs: FR52
- NFRs: NFR4

---

#### Story 7.4: View Application Funnel and Abandonment Analytics

**User Story**  
As a talent acquisition leader, I want to view application completion rates and abandonment analytics, so that I can identify drop-off points in the candidate intake flow and improve conversion.

**Acceptance Criteria**
1. Given applications have `started_at`, `submitted_at`, and `abandoned_at` timestamps, when a leader views the application analytics dashboard, then the completion rate (submitted / started) and abandonment rate (abandoned / started) are displayed per posting and in aggregate.
2. Given application funnel data is available, when the user views the funnel breakdown, then drop-off counts are shown per intake step (CV upload, profile confirmation, questions, submission) where derivable from application state.
3. Given analytics are displayed, when the user filters by posting, department, or date range, then the metrics update to reflect only the filtered subset.

**Complexity**  
S

**INVEST Check**
- **Independent:** Depends on Epic 2 (application lifecycle timestamps must exist).
- **Negotiable:** Yes — funnel step granularity, visualization style, and filter options are flexible.
- **Valuable:** Yes — abandonment analytics directly inform intake UX improvements and posting optimization.
- **Estimable:** Yes — involves aggregation queries over application timestamp fields.
- **Small:** Yes — focused on one metric category with straightforward derivation.
- **Testable:** Yes — verifiable through rate computation, funnel breakdown, and filter behavior.

**Coverage**
- FRs: FR53
- NFRs: NFR18

---

#### Story 7.5: View Offer Pipeline Status

**User Story**  
As a recruiter, I want to view a summary of all active offers and their current statuses across my requisitions, so that I can track offer progress and identify offers requiring attention.

**Acceptance Criteria**
1. Given offers exist with lifecycle statuses (`draft`, `pending_approval`, `approved`, `sent`, `accepted`, `declined`, `withdrawn`, `expired`), when a recruiter opens the offer status dashboard, then all offers are listed grouped by status with counts per status and sortable by requisition, candidate, or expiration date.
2. Given offers are displayed, when the recruiter clicks on an offer, then they navigate to the offer detail view for that application.
3. Given offers are approaching expiration (within a configurable threshold), when the recruiter views the dashboard, then expiring offers are visually highlighted.

**Complexity**  
S

**INVEST Check**
- **Independent:** Depends on Epic 5 (offers must exist).
- **Negotiable:** Yes — dashboard layout, status grouping, and expiration threshold are flexible.
- **Valuable:** Yes — offer visibility prevents missed deadlines and provides pipeline closure tracking.
- **Estimable:** Yes — involves a query over offer records with status grouping.
- **Small:** Yes — focused on offer status aggregation and drill-down.
- **Testable:** Yes — verifiable through status grouping, counts, drill-down navigation, and expiration highlighting.

**Coverage**
- FRs: FR54

---

#### Story 7.6: Detect Stuck Roles and Manage Operational Alerts

**User Story**  
As a talent acquisition leader, I want the system to detect stuck roles exceeding SLA thresholds and surface them as operational alerts with lifecycle management, so that I can intervene before bottlenecks cause candidate loss.

**Acceptance Criteria**
1. Given requisitions have pipeline stages with SLA target hours and applications have `ApplicationStageTransition` timestamps, when a scheduled detection process runs, then roles where any application’s current stage duration exceeds the configured SLA threshold are identified and an `OperationalAlert` record is created with `alert_type` (e.g., `stuck_role`, `sla_breach`), `severity` (`low`, `medium`, `high`, `critical`), `status` set to `open`, `metric_value`, `threshold_value`, `related_entity_type`/`related_entity_id`, and `detected_at` timestamp.
2. Given an operational alert exists in `open` status, when a recruiter or leader views the alerts dashboard, then all open alerts are listed with their type, severity, related requisition/application, metric value, threshold, and detection timestamp, sorted by severity and age.
3. Given an open alert, when the recruiter acknowledges it, then the alert transitions to `acknowledged` status with an `acknowledged_at` timestamp; when the underlying issue is resolved (e.g., the candidate is advanced), the alert transitions to `resolved` status with a `resolved_at` timestamp.
4. Given an alert is linked to a stuck entity, when the recruiter clicks the drill-down link, then they navigate to the related requisition or application detail to take corrective action.
5. Given the detection process runs periodically, when it detects an already-alerted entity that is still stuck, then it does not create a duplicate alert but updates the existing alert’s metric value if changed.

**Complexity**  
L

**INVEST Check**
- **Independent:** Depends on Epics 1 and 3 (SLA targets and stage transitions must exist).
- **Negotiable:** Yes — detection frequency, severity thresholds, alert type taxonomy, and dashboard layout are flexible.
- **Valuable:** Yes — stuck-role detection is a P1 differentiator that directly prevents candidate loss due to process delays.
- **Estimable:** Yes — involves scheduled detection, OperationalAlert entity, and lifecycle state machine.
- **Small:** Borderline — combines detection logic, entity creation, lifecycle management, and dashboard. Acceptable because detection and lifecycle are tightly coupled — an alert without lifecycle management is not operationally useful.
- **Testable:** Yes — verifiable through SLA breach detection, alert creation, lifecycle transitions, drill-down navigation, and duplicate prevention.

**Coverage**
- FRs: FR55, FR56, FR57
- NFRs: NFR4, NFR18
- IRs: IR8, IR9

**Notes**
- The detection process may run as a scheduled async worker (IR8) or be triggered by stage-change events. The mechanism is negotiable.
- Severity assignment may be rule-based (e.g., 1× SLA = medium, 2× SLA = high, 3× SLA = critical) or configurable. The exact thresholds are negotiable.
- Duplicate prevention ensures the alerts dashboard remains clean and actionable.

---

#### Epic 7 — Weak Stories Assessment

1. **Story 7.6 (Stuck Roles and Operational Alerts)** — This is the largest story in the epic because it combines detection logic, the `OperationalAlert` entity, lifecycle management, and a dashboard view. Splitting into "detect stuck roles" and "manage alerts" would create a first story that detects problems but provides no way to track or resolve them — reducing operational value. The trade-off favors keeping it as one vertical slice.

2. **Stories 7.1–7.2 (Pipeline Velocity and Responsiveness Metrics)** — These are projection-based dashboards that derive metrics from existing transactional data. They could be merged into a single "recruiting metrics dashboard" story, but keeping them separate preserves independent estimability and allows parallel implementation. Each delivers a distinct analytical lens.

3. **Stories 7.4–7.5 (Application Analytics and Offer Status)** — These are the smallest stories in the epic. They could theoretically be merged with other stories, but they serve different actors (leader vs. recruiter) and different analytical purposes. Keeping them separate maintains INVEST compliance and allows prioritization flexibility.

4. **NFR18 (Event-Driven Projections)** — All dashboard metrics in this epic must be reconcilable to underlying transactional state per NFR18. Stories 7.1, 7.2, and 7.4 explicitly note event-driven projection refresh. The exact projection update mechanism (synchronous query, materialized view, or async projection worker) is an implementation decision constrained by IR9 (single PostgreSQL cluster).

---

## 6. Validation Summary

> **Status:** Complete — All 7 epics approved.

- **Coverage completeness:** FR1–FR65 fully covered by Epics 1–7. All 65 functional requirements are mapped to at least one story. All 20 NFRs are addressed as either epic-specific or cross-cutting constraints. All 10 IRs are referenced.
- **Dependency validation:** Stories within all epics are ordered so later stories depend only on earlier stories. Epic 2 depends on Epic 1 (live posting). Epic 3 depends on Epics 1–2 (hiring plan + submitted application). Epic 4 depends on Epics 1 and 3 (interview kits + candidate at interview stage). Epic 5 depends on Epic 4 (debrief completed for decision) and Epic 1 (evaluation criteria for criterion assessments). Epic 6 depends on domain events emitted by Epics 3–5 and on AIArtifact infrastructure from Epic 3. Epic 7 depends on transactional data produced by Epics 1–5 and on the async worker runtime from Epic 6/IR8.
- **INVEST quality summary:** All 38 stories across 7 epics pass INVEST checks. Acceptance criteria range from 3 to 5 per story. Weak stories assessments are documented per epic.
- **Story count by epic:**
  - Epic 1: 9 stories (FR1–FR10)
  - Epic 2: 6 stories (FR11–FR17, FR60)
  - Epic 3: 5 stories (FR18–FR23, FR58–FR59, FR61, FR65)
  - Epic 4: 6 stories (FR24–FR31, FR58–FR59, FR62–FR63, FR65)
  - Epic 5: 7 stories (FR32–FR43, FR58–FR59, FR65)
  - Epic 6: 4 stories (FR44–FR48, FR58–FR59, FR64–FR65)
  - Epic 7: 6 stories (FR49–FR57)
  - **Total: 43 stories**
- **Assumptions made:**
  - Approval rejection returns the requisition to `draft` status (confirmed).
  - Candidate Application Web App is a separate Blazor project (confirmed).
  - Calendar integration is reference-only in MVP (confirmed).
  - SMS notification channel is excluded from MVP (confirmed).
  - Draft candidate communication generation is an AI artifact output reviewed before use (confirmed).
  - Duplicate candidate detection uses email matching at minimum in MVP.
  - Source attribution mechanism (URL param, referral tag, or posting metadata) is negotiable.
  - AI/parsing provider fallback allows manual entry without blocking the flow.
  - Manager review is not strictly required before stage advancement — the recruiter decides based on evaluation state.
  - The manager workspace is a derived view that incrementally enriches as later epics add pending task types.
  - AIArtifact entity and AI provider adapter established in Epic 3 are reused by Epics 4, 5, and 6.
  - Calendar event reference is stored as a string field — no bidirectional sync in MVP.
  - Feedback recommendation labels (strong_hire, hire, no_hire, strong_no_hire) are negotiable during implementation.
  - Debrief summary generation uses consolidated feedback as input — partial feedback triggers a warning.
  - Offer approval reuses the same serial approval pattern as requisition approvals (Story 1.2).
  - Offer expiration detection mechanism is negotiable (scheduled job, automation rule, or query-time check).
  - Transfer package JSON for onboarding handoff is assembled from existing data — no manual re-entry.
  - Downstream HRIS execution is explicitly out of scope — handoff ends at package preparation and status tracking.
  - Decision participant roles (hiring_manager, recruiter, interviewer, executive_sponsor) are negotiable.
  - Automation rule conditions JSON schema favors simplicity in MVP — simple key-value filters over complex expressions.
  - Due-date detection for `due_date_missed` triggers may use scheduled scan or delayed events — mechanism is negotiable.
  - In-app notification delivery uses persistence + polling in MVP — real-time push (SignalR) is negotiable.
  - AI-drafted candidate communications are the only artifact type with mandatory human review before external delivery (NFR15).
  - Outbox worker skeleton exists (IR8) — Epic 6 builds rule evaluation and action dispatch on top of it.
  - Ops dashboard projections use event-driven refresh within a single PostgreSQL cluster (IR9) — exact projection mechanism (materialized view, async worker, or query-time computation) is negotiable.
  - Stuck-role detection severity thresholds are configurable — default mapping (1×/2×/3× SLA) is negotiable.
  - Operational alerts prevent duplicates for the same stuck entity — existing alerts are updated rather than duplicated.
- **Unresolved questions:** None. All epics complete.

---

# 7. Stories Priorization

## 7.1 Scope and document interpretation summary

### Documents used and weighting

| Priority | Document | Role in prioritization |
|---|---|---|
| 1 (highest) | `/docs/LTI-prd.md` | Primary source for MVP scope, execution phases (§8), sequencing constraints, success metrics (§4.4), and implementation guardrails (§7). Defined the 9-phase execution sequence that anchors dependency ordering. |
| 2 | `/docs/LTI-design.md` | Canonical source for product intent (§1–2), competitive advantages (§1), deferred capabilities (§4.5.3), data-model consistency (§6), use-case alignment (§5), and architectural congruence (§7–8). Used to validate MVP boundaries and flag potential Post-MVP candidates. |
| 3 | `/docs/LTI-epics.md` (§1–6) | Current backlog to evaluate: 43 stories across 7 epics, with dependency annotations, INVEST checks, and weak-story assessments. Story ordering within epics was treated as the baseline sequence. |
| 4 | `/docs/project-implementation.md` | Implementation context only — stack details, scaffold state (IR5), and infrastructure decisions. Not used to expand scope. |
| 5 | `/README.md` | Repository and runtime context only — confirmed stack (.NET 10, Blazor, PostgreSQL 18) and project structure. |

### Backlog interpretation

- The 43 stories in §5 are assumed to represent the **complete MVP backlog** unless documentation clearly indicates otherwise.
- All functional requirements (FR1–FR65) are mapped to at least one story. All 20 NFRs and 10 IRs are referenced.
- No story was found to explicitly exceed the documented MVP scope boundaries.
- The PRD execution phases (§8) define a clear dependency chain that was used as the primary sequencing constraint.

### Ambiguity found

- **No critical ambiguity** was found that prevents prioritization. Minor negotiable decisions (e.g., approval rejection UX, calendar reference format, due-date detection mechanism) are documented in the backlog's weak-story assessments and do not affect priority ordering.
- The PRD distinguishes **Phase 9 (Integration Hardening)** as a production-readiness phase that does not add product scope. None of the 43 stories correspond to Phase 9 specifically, confirming all stories are MVP-scoped.

---

## 7.2 Proposed prioritization model

### Factors and weights

| # | Factor | Weight | Scoring direction |
|---|---|---|---|
| 1 | **Business Value** | **25** | 5 = highest business/user value; 1 = lowest |
| 2 | **Urgency** | **15** | 5 = most urgent for MVP delivery; 1 = least urgent |
| 3 | **Dependencies** | **20** | 5 = unlocks the most downstream work; 1 = terminal, unlocks nothing |
| 4 | **Implementation Cost** | **10** | 5 = lowest cost / easiest; 1 = highest cost / most complex |
| 5 | **Risks and Obstacles** | **10** | 5 = lowest risk; 1 = highest risk |
| 6 | **User Feedback Proxy** | **10** | 5 = highest inferred user importance; 1 = lowest |
| 7 | **Technology Maturity** | **10** | 5 = most mature / straightforward; 1 = least mature |
| | **Total** | **100** | All factors score in the same favorable direction: higher = better for prioritization |

### Scoring scale

Each story is scored **1–5** per factor. All scores use a **favorable direction** (higher is better for prioritization):

- **Business Value:** 5 = critical differentiator or mandatory workflow backbone; 1 = marginal enhancement.
- **Urgency:** 5 = absolute MVP prerequisite or market-table-stakes; 1 = deferrable within MVP.
- **Dependencies:** 5 = major unblocking story (enables many downstream stories); 1 = terminal story (nothing depends on it).
- **Implementation Cost:** 5 = small/simple implementation; 1 = large/complex with multiple integrations.
- **Risks and Obstacles:** 5 = negligible risk; 1 = high risk (external dependencies, compliance, reliability).
- **User Feedback Proxy:** 5 = all primary actors depend on or strongly benefit from this story; 1 = narrow actor benefit. *(Note: this is a proxy derived from documented stakeholder needs, product goals, and acceptance criteria — not direct user feedback.)*
- **Technology Maturity:** 5 = standard CRUD/entity work, proven patterns; 1 = requires novel integration or immature technology.

### Formula

```
Weighted Score = (BV × 25) + (Urg × 15) + (Dep × 20) + (IC × 10) + (Risk × 10) + (UFP × 10) + (TM × 10)
```

Maximum possible score: **500**. Minimum possible score: **100**.

### Weight justification

| Factor | Weight | Justification from documentation |
|---|---|---|
| **Business Value** | 25 | The PRD (§4.4) emphasizes that LTI wins by being "visibly better at collaboration, automation, ops intelligence, and AI assistance." Competitive advantage (LTI-design.md §1) depends on delivering differentiating value, not just basic features. Business value is the dominant driver. |
| **Dependencies** | 20 | The PRD (§8–9) defines a strict 9-phase dependency chain. Story sequencing within epics is explicitly dependency-ordered (§6 validation). Dependency-unaware prioritization would produce an unimplementable plan. |
| **Urgency** | 15 | All stories target the MVP, but the PRD (§9) identifies highest-risk areas (Phase 4 UX quality, Phase 7 async reliability) and items attractive but better deferred. Urgency differentiates within the MVP. |
| **Implementation Cost** | 10 | The PRD (§7.10) warns against prioritizing by technical convenience. Cost is a factor, not the driver. Complexity scores from the backlog (S/M/L) inform this factor. |
| **Risks and Obstacles** | 10 | The PRD identifies specific risks per requirement group (§6) and highest-risk areas (§9.3). Risk mitigation matters but should not override business value. |
| **User Feedback Proxy** | 10 | No direct user feedback exists. Proxy is derived from stakeholder needs (PRD §4.3.5), acceptance criteria, and the emphasis on hiring-manager adoption as the strongest differentiator (LTI-design.md §2.B). Moderate weight since this is inferred, not empirical. |
| **Technology Maturity** | 10 | The stack is defined and scaffolded (IR1–IR9). Most stories use standard patterns. AI integration (3 stories) and async workers (2 stories) are the main maturity concerns. Moderate weight. |

---

## 7.3 MVP congruence check

### Stories clearly aligned with MVP

All 43 stories map to functional requirements FR1–FR65, which are explicitly listed in the PRD §4.1 (In-scope MVP capabilities) and §6 (Requirement groups RG-1 through RG-10). The PRD traceability matrix (§10) confirms that all requirement groups are covered by execution phases 1–8, which are all MVP phases.

**Conclusion:** All 43 stories are within the documented MVP scope.

### Stories that may be borderline

| Story | Concern | Assessment |
|---|---|---|
| **6.4** — Generate AI-Assisted Draft Candidate Communications | This is the lowest-scored story and involves AI-generated candidate-facing messages with mandatory human review (NFR15). It could be perceived as a "nice-to-have" AI enhancement. | **Retained in MVP.** FR64 is explicitly listed in the PRD §4.1 capability #13 ("stage-based candidate communications"). The PRD §6 RG-7 explicitly lists "send_candidate_message" as a supported automation action. The story is within scope but lowest priority. |
| **5.7** — Manage Handoff Checklist Items | Handoff checklist items are at the very end of the hiring pipeline. | **Retained in MVP.** FR42 is explicitly in scope per PRD §4.1 capability #16. The PRD §4.4 states "Onboarding handoff ends at transfer-package preparation, checklist tracking, and status." Checklist tracking is the defined MVP boundary. |
| **7.4 / 7.5** — Application Funnel Analytics / Offer Pipeline Status | These are the smallest analytics stories and could be perceived as analytics depth beyond MVP. | **Retained in MVP.** FR53 and FR54 are explicitly listed in PRD §4.1 capability #14. The PRD §6 RG-8 lists "application completion and abandonment analytics" and "offer status visibility" as in-scope behavior. These are derived from existing transactional data, not a separate analytics warehouse. |

### Stories that may be Post-MVP

**None identified.** After reviewing all 43 stories against:
- PRD §4.1 (in-scope MVP capabilities),
- PRD §4.2 (explicit non-goals),
- PRD §4.3 (deferred capabilities),
- PRD §4.4 (scope boundaries),
- LTI-design.md §4.5.3 (deferred capabilities),

no story was found to exceed the documented MVP scope or contradict the deferred-scope boundaries. All stories trace to in-scope functional requirements (FR1–FR65) and approved requirement groups (RG-1 through RG-10).

The PRD §9.2 identifies "Areas to implement later despite being attractive" as: advanced AI recommendations, broad job-board syndication, and deep analytics/benchmarking. None of the 43 stories implement these deferred capabilities.

---

## 7.4 Prioritization table

> **Note:** All User Feedback Proxy scores are derived proxies, not direct user feedback. Scoring direction: higher = better for all factors.

| Story ID | Epic | Story Title | Primary Actor | Backbone Activity | BV | Urg | Dep | IC | Risk | UFP | TM | Score | MVP | Wave | Rationale |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1.1 | E1 | Create a Requisition | Recruiter | Requisition Setup | 5 | 5 | 5 | 4 | 5 | 4 | 5 | **480** | MVP | 0 | Foundational record; entry point for the entire product. |
| 1.3 | E1 | Define Hiring Plan | Recruiter | Hiring Plan Config | 5 | 5 | 4 | 4 | 5 | 5 | 5 | **470** | MVP | 0 | Evaluation backbone; shared criteria drive all downstream assessment. |
| 1.4 | E1 | Configure Pipeline Stages | Recruiter | Hiring Plan Config | 5 | 5 | 4 | 4 | 5 | 4 | 5 | **460** | MVP | 0 | Candidate progression path; SLA targets enable ops visibility. |
| 1.8 | E1 | Create and Publish Job Posting | Recruiter | Job Publication | 5 | 5 | 5 | 3 | 4 | 5 | 4 | **460** | MVP | 0 | Makes role discoverable; gateway to entire candidate pipeline. |
| 3.2 | E3 | Record Structured Recruiter Review | Recruiter | Recruiter Triage | 5 | 5 | 4 | 3 | 4 | 5 | 5 | **450** | MVP | 1 | Evaluation backbone; documented reviews drive decisions. |
| 2.5 | E2 | Submit Application | Candidate | Candidate Intake | 5 | 5 | 5 | 2 | 3 | 5 | 4 | **440** | MVP | 1 | Creates records all downstream workflows depend on. |
| 3.5 | E3 | Advance, Hold, or Reject Candidate | Recruiter | Recruiter Triage | 5 | 5 | 4 | 3 | 4 | 4 | 5 | **440** | MVP | 1 | Core pipeline mechanic; source data for ops analytics. |
| 3.3 | E3 | Create Manager Inbox Items | Recruiter | Manager Review | 5 | 5 | 3 | 3 | 4 | 5 | 5 | **430** | MVP | 1 | Core collaboration-first differentiator (P0). |
| 3.4 | E3 | HM Reviews Candidate | Hiring Manager | Manager Review | 5 | 5 | 3 | 3 | 4 | 5 | 5 | **430** | MVP | 1 | Single most important collaboration event per PRD. |
| 4.5 | E4 | Submit Structured Feedback | Interviewer | Feedback & Debrief | 5 | 5 | 4 | 2 | 4 | 5 | 4 | **430** | MVP | 2 | Core data driving debrief quality and decision consistency. |
| 5.1 | E5 | Record Hiring Decision | Recruiter | Hiring Decision | 5 | 4 | 4 | 3 | 4 | 4 | 5 | **425** | MVP | 2 | Governance backbone; unlocks offer workflow. |
| 2.2 | E2 | Confirm or Edit Extracted Profile | Candidate | Candidate Intake | 4 | 5 | 3 | 4 | 5 | 5 | 5 | **425** | MVP | 1 | Extract-first/confirm-second flow; core product differentiator. |
| 1.7 | E1 | Assign the Hiring Team | Recruiter | Requisition Setup | 4 | 4 | 4 | 4 | 4 | 4 | 5 | **410** | MVP | 0 | Defines access control and workflow participation. |
| 2.1 | E2 | Upload CV and Extract Fields | Candidate | Candidate Intake | 5 | 5 | 4 | 2 | 3 | 5 | 3 | **410** | MVP | 1 | Core low-friction intake differentiator; involves AI/parsing. |
| 1.2 | E1 | Configure Approval Routing | Recruiter | Requisition Setup | 4 | 5 | 4 | 3 | 4 | 4 | 4 | **405** | MVP | 0 | Governance gate before publication; approval pattern reused. |
| 1.5 | E1 | Define Evaluation Criteria | Recruiter | Hiring Plan Config | 4 | 4 | 3 | 4 | 5 | 4 | 5 | **400** | MVP | 0 | Enables criterion-level ratings in feedback and decisions. |
| 4.1 | E4 | Plan Interview Loop | Recruiter | Interview Coordination | 4 | 4 | 4 | 3 | 4 | 4 | 5 | **400** | MVP | 2 | Entry point for all interview activity. |
| 3.1 | E3 | Generate AI Candidate Summary | Recruiter | Recruiter Triage | 5 | 4 | 4 | 2 | 3 | 5 | 3 | **395** | MVP | 1 | P1 differentiator; establishes AIArtifact infrastructure. |
| 6.1 | E6 | Configure Automation Rules | Recruiter | Automation Config | 4 | 4 | 4 | 3 | 4 | 4 | 4 | **390** | MVP | 3 | Self-service rule config eliminates engineering dependency. |
| 4.6 | E4 | Prepare Debrief with AI Summary | Recruiter | Feedback & Debrief | 5 | 4 | 3 | 2 | 3 | 5 | 4 | **385** | MVP | 2 | P1 differentiator; AI debrief summary improves decisions. |
| 5.3 | E5 | Create and Version Offer | Recruiter | Offer Management | 4 | 4 | 3 | 3 | 4 | 4 | 5 | **380** | MVP | 2 | Direct path from decision to candidate engagement. |
| 4.2 | E4 | Assign Interviewers | Recruiter | Interview Coordination | 3 | 4 | 3 | 4 | 5 | 4 | 5 | **375** | MVP | 2 | Role assignment prevents confusion in feedback. |
| 6.2 | E6 | Process Trigger Events | System | Automation Execution | 5 | 4 | 3 | 2 | 3 | 4 | 3 | **365** | MVP | 3 | Runtime engine that makes all configured automation work. |
| 5.5 | E5 | Track Offer Lifecycle | Recruiter | Offer Management | 4 | 3 | 3 | 3 | 4 | 4 | 5 | **365** | MVP | 2 | Closes loop between decision and candidate response. |
| 7.3 | E7 | View Overdue Items | Recruiter | Ops Visibility | 4 | 4 | 2 | 3 | 4 | 5 | 4 | **360** | MVP | 3 | P0 operational requirement; prevents pipeline stalls. |
| 6.3 | E6 | Create and Deliver Notifications | System | Automation Execution | 4 | 4 | 3 | 2 | 3 | 5 | 3 | **350** | MVP | 3 | Primary mechanism keeping all actors informed. |
| 5.2 | E5 | Record Decision Participants | Recruiter | Hiring Decision | 4 | 3 | 2 | 3 | 4 | 3 | 5 | **335** | MVP | 2 | Structured depth for legal defensibility. |
| 5.4 | E5 | Route Offer for Approval | Recruiter | Offer Management | 4 | 3 | 2 | 3 | 4 | 3 | 5 | **335** | MVP | 2 | Governance gate; reuses approval pattern from 1.2. |
| 5.6 | E5 | Initiate Onboarding Handoff | Recruiter | Onboarding Handoff | 4 | 3 | 2 | 3 | 4 | 3 | 5 | **335** | MVP | 2 | Completes full-cycle promise. |
| 7.1 | E7 | Time-in-Stage Metrics | TA Leader | Ops Visibility | 4 | 3 | 2 | 3 | 4 | 4 | 4 | **335** | MVP | 3 | Most requested ops metric; foundation for SLA visibility. |
| 7.2 | E7 | HM Responsiveness Metrics | TA Leader | Ops Visibility | 4 | 3 | 2 | 3 | 4 | 4 | 4 | **335** | MVP | 3 | Directly supports collaboration-first differentiator. |
| 1.6 | E1 | Create Interview Kits | Recruiter | Hiring Plan Config | 3 | 3 | 2 | 4 | 5 | 3 | 5 | **330** | MVP | 0 | Interview preparation material for structured evaluation. |
| 1.9 | E1 | Define Application Questions | Recruiter | Job Publication | 3 | 3 | 2 | 4 | 5 | 3 | 5 | **330** | MVP | 0 | Role-adaptive questions improve signal quality. |
| 4.3 | E4 | Track Interview Scheduling | Coordinator | Interview Coordination | 3 | 3 | 2 | 4 | 5 | 3 | 5 | **330** | MVP | 2 | Reduces coordination overhead; calendar ref-only in MVP. |
| 2.3 | E2 | Answer Role-Specific Questions | Candidate | Candidate Intake | 3 | 4 | 2 | 3 | 4 | 4 | 4 | **325** | MVP | 1 | Role-adaptive questions improve recruiter signal. |
| 4.4 | E4 | Generate AI Interview Briefs | Interviewer | Interview Coordination | 4 | 3 | 2 | 3 | 3 | 4 | 4 | **325** | MVP | 2 | P1 differentiator; improves interview quality. |
| 2.4 | E2 | Save and Resume Application | Candidate | Candidate Intake | 3 | 3 | 2 | 3 | 4 | 4 | 4 | **310** | MVP | 1 | Reduces abandonment; quality improvement for intake. |
| 7.6 | E7 | Detect Stuck Roles and Alerts | TA Leader | Ops Visibility | 4 | 3 | 2 | 2 | 3 | 4 | 3 | **305** | MVP | 3 | P1 differentiator; prevents candidate loss. |
| 2.6 | E2 | Detect Duplicate Candidates | Recruiter | Candidate Intake | 3 | 3 | 2 | 3 | 4 | 3 | 4 | **300** | MVP | 1 | Data quality; prevents fragmented candidate histories. |
| 5.7 | E5 | Manage Handoff Checklist | People Ops | Onboarding Handoff | 3 | 2 | 1 | 4 | 5 | 3 | 5 | **295** | MVP | 2 | Handoff accountability; defined MVP boundary. |
| 7.4 | E7 | Application Funnel Analytics | TA Leader | Ops Visibility | 3 | 2 | 1 | 4 | 5 | 3 | 5 | **295** | MVP | 3 | Informs intake UX improvements. |
| 7.5 | E7 | Offer Pipeline Status | Recruiter | Ops Visibility | 3 | 2 | 1 | 4 | 5 | 3 | 5 | **295** | MVP | 3 | Prevents missed offer deadlines. |
| 6.4 | E6 | AI Draft Candidate Comms | Recruiter | Automation Execution | 3 | 3 | 1 | 3 | 3 | 3 | 4 | **270** | MVP | 3 | AI-drafted comms with mandatory review gate (NFR15). |

---

## 7.5 Explanation of the prioritization table

### What rose to the top and why

1. **Story 1.1 (Create a Requisition)** scored highest (480) because it is the absolute entry point for the entire product. Every downstream entity — hiring plans, postings, applications, reviews, decisions, offers — depends on a requisition existing. It combines maximum business value, urgency, unblocking power, and low implementation risk.

2. **Stories 1.3, 1.4, 1.8** (Hiring Plan, Pipeline Stages, Job Posting) scored 460–470 because they are the structural backbone. Without a hiring plan, there are no evaluation criteria. Without pipeline stages, there is no candidate progression. Without a published posting, there are no candidates.

3. **Story 3.2 (Structured Recruiter Review)** scored 450 because documented reviews are the backbone of all hiring evaluation. The PRD (§6 RG-3) identifies this as the entry point for the collaboration-first differentiator.

4. **Stories 2.5, 3.5** (Submit Application, Stage Advancement) scored 440 because they are critical-path mechanics: application submission creates the records all downstream workflows depend on, and stage advancement is the core pipeline mechanic.

5. **Stories 3.3, 3.4** (Manager Inbox, Manager Review) scored 430 because the PRD and design doc consistently identify hiring-manager collaboration as the **strongest differentiator**. The PRD states: "If LTI becomes the ATS that hiring managers actually like using, that creates real preference and retention power."

### What scored lower and why

- **Epic 5 late stories (5.6, 5.7)**: Onboarding handoff is at the end of the hiring pipeline. While valuable for the "full-cycle promise," it does not differentiate LTI and unlocks nothing downstream. Scored 295–335.

- **Epic 7 analytics stories (7.4, 7.5)**: Application funnel analytics and offer pipeline status are small, derived dashboards. They are valuable for ops visibility but are not blocking stories and serve narrower actor sets. Scored 295.

- **Story 6.4 (AI Draft Communications)**: Lowest overall score (270) because it is a terminal story (unlocks nothing), serves a single actor (recruiter), and while useful, its absence does not break any core workflow. The mandatory human review gate (NFR15) adds implementation friction.

### Critical-path enablers

The following stories form the **critical path** for the MVP — they are high-unblocking stories without which downstream work cannot proceed:

1. **1.1 → 1.2 → 1.8** — Requisition to publication chain (unlocks all candidate flow)
2. **1.3 → 1.4 → 1.5** — Hiring plan to criteria chain (unlocks structured evaluation)
3. **2.1 → 2.2 → 2.5** — Candidate intake chain (creates application records)
4. **3.1 → 3.2 → 3.5** — Review and stage advancement chain (moves candidates through pipeline)
5. **4.1 → 4.5 → 4.6** — Interview to debrief chain (enables hiring decisions)
6. **5.1 → 5.3 → 5.5** — Decision to offer chain (completes hiring cycle)

### Strategically important but not first

- **Story 3.1 (AI Candidate Summary)**: P1 differentiator and establishes the AIArtifact infrastructure reused by Epics 4–6. However, it depends on both candidate data (Epic 2) and hiring plan requirements (Epic 1), so it cannot be implemented before Wave 1.

- **Stories 6.1, 6.2, 6.3 (Automation Runtime)**: These stories deliver visible ROI through automated reminders and escalations. However, the PRD (§9) explicitly states: "Automation requires the complete domain event surface to be useful — building it earlier would mean constant rework as events are added."

- **Story 7.6 (Stuck Roles and Alerts)**: P1 differentiator for ops intelligence, but requires SLA targets (Epic 1), stage transitions (Epic 3), and preferably the async worker infrastructure (Epic 6) to be effective.

### Candidates for later waves

Stories scoring below 310 are natural candidates for Wave 3 (MVP Differentiation / Hardening):
- All Epic 6 and Epic 7 stories
- These deliver operational excellence and intelligence but are not required for the core hiring workflow to function end-to-end.

---

## 7.6 Recommended implementation waves

### Wave 0 — Structured Hiring Foundation

**Objective:** Establish the requisition lifecycle, structured hiring plan, evaluation framework, and job publication so that the product has a complete role-definition backbone and candidates can discover open positions.

**Included stories:**

| # | Story | Score | Rationale for inclusion |
|---|---|---|---|
| 1 | 1.1 — Create a Requisition | 480 | Entry point; everything depends on this |
| 2 | 1.7 — Assign the Hiring Team | 410 | Enables role-based access for all downstream work |
| 3 | 1.3 — Define Hiring Plan | 470 | Evaluation backbone for structured hiring |
| 4 | 1.4 — Configure Pipeline Stages | 460 | Candidate progression path with SLA targets |
| 5 | 1.5 — Define Evaluation Criteria | 400 | Enables criterion-level feedback and decisions |
| 6 | 1.6 — Create Interview Kits | 330 | Interview preparation material per stage |
| 7 | 1.2 — Configure Approval Routing | 405 | Governance gate before publication |
| 8 | 1.8 — Create and Publish Job Posting | 460 | Makes role discoverable; gateway to candidates |
| 9 | 1.9 — Define Application Questions | 330 | Role-adaptive questions for intake |

**Why these stories belong together:** These 9 stories form a complete, self-contained workflow: requisition → hiring plan → pipeline → criteria → kits → approval → publication. They correspond to PRD Phase 2 and Epic 1. Every subsequent epic depends on at least one output of this wave.

**Capability after Wave 0:** A recruiter can create a requisition, configure a complete structured hiring plan with stages, criteria, and interview kits, route the requisition for approval, and publish a job posting with a public URL. The product has a usable role-definition workflow.

---

### Wave 1 — First Usable Hiring Flow

**Objective:** Enable candidates to apply to published roles and establish the recruiter triage and hiring-manager collaboration workflow — the core differentiator.

**Included stories:**

| # | Story | Score | Rationale for inclusion |
|---|---|---|---|
| 10 | 2.1 — Upload CV and Extract Fields | 410 | Entry point for candidate intake; AI/parsing integration |
| 11 | 2.2 — Confirm or Edit Extracted Profile | 425 | Extract-first/confirm-second differentiator |
| 12 | 2.3 — Answer Role-Specific Questions | 325 | Role-adaptive signal quality |
| 13 | 2.4 — Save and Resume Application | 310 | Reduces abandonment |
| 14 | 2.5 — Submit Application | 440 | Creates structured candidate records |
| 15 | 2.6 — Detect Duplicate Candidates | 300 | Data quality for candidate history |
| 16 | 3.1 — Generate AI Candidate Summary | 395 | P1 differentiator; establishes AIArtifact infrastructure |
| 17 | 3.2 — Record Structured Recruiter Review | 450 | Evaluation backbone |
| 18 | 3.3 — Create Manager Inbox Items | 430 | Core collaboration-first differentiator |
| 19 | 3.4 — HM Reviews Candidate | 430 | Most important collaboration event |
| 20 | 3.5 — Advance, Hold, or Reject Candidate | 440 | Core pipeline mechanic |

**Why these stories belong together:** These 11 stories deliver the first complete hiring flow: candidate applies → recruiter triages with AI summary → manager reviews in inbox → candidate advances or is rejected. This corresponds to PRD Phases 3–4 and Epics 2–3. The collaboration-first differentiator becomes tangible here.

**Capability after Wave 1:** The product supports the complete flow from candidate application through recruiter/manager review to pipeline advancement. The hiring-manager collaboration workspace is functional. AI candidate summaries are available. The strongest competitive differentiator (collaboration-first design) is demonstrable.

---

### Wave 2 — Complete Hiring Pipeline

**Objective:** Complete the end-to-end hiring workflow from interview coordination through offer management to onboarding handoff.

**Included stories:**

| # | Story | Score | Rationale for inclusion |
|---|---|---|---|
| 21 | 4.1 — Plan Interview Loop | 400 | Entry point for interviews |
| 22 | 4.2 — Assign Interviewers | 375 | Role assignment for structured feedback |
| 23 | 4.3 — Track Interview Scheduling | 330 | Coordination visibility |
| 24 | 4.4 — Generate AI Interview Briefs | 325 | P1 differentiator; interviewer preparation |
| 25 | 4.5 — Submit Structured Feedback | 430 | Core data for decisions |
| 26 | 4.6 — Prepare Debrief with AI Summary | 385 | P1 differentiator; decision quality |
| 27 | 5.1 — Record Hiring Decision | 425 | Governance backbone |
| 28 | 5.2 — Record Decision Participants | 335 | Structured decision depth |
| 29 | 5.3 — Create and Version Offer | 380 | Path from decision to hire |
| 30 | 5.4 — Route Offer for Approval | 335 | Governance gate for offers |
| 31 | 5.5 — Track Offer Lifecycle | 365 | Candidate response tracking |
| 32 | 5.6 — Initiate Onboarding Handoff | 335 | Full-cycle promise |
| 33 | 5.7 — Manage Handoff Checklist | 295 | Handoff accountability |

**Why these stories belong together:** These 13 stories complete the hiring lifecycle: interview → feedback → debrief → decision → offer → handoff. They correspond to PRD Phases 5–6 and Epics 4–5. After this wave, the product supports the full requisition-to-handoff workflow described in PRD §5.2.

**Capability after Wave 2:** The product supports the complete hiring cycle from requisition through onboarding handoff. All six end-to-end workflows from PRD §11.2 are functional (except ops visibility and automated notifications). The product is a complete, usable ATS.

---

### Wave 3 — Operational Excellence and MVP Differentiation

**Objective:** Add workflow automation, notification delivery, and recruiting operations visibility to complete the MVP's differentiated capabilities.

**Included stories:**

| # | Story | Score | Rationale for inclusion |
|---|---|---|---|
| 34 | 6.1 — Configure Automation Rules | 390 | Self-service rule configuration |
| 35 | 6.2 — Process Trigger Events | 365 | Automation runtime engine |
| 36 | 6.3 — Create and Deliver Notifications | 350 | Notification delivery across all channels |
| 37 | 6.4 — AI Draft Candidate Communications | 270 | AI-drafted messages with review gate |
| 38 | 7.3 — View Overdue Items | 360 | P0 operational requirement |
| 39 | 7.1 — Time-in-Stage Metrics | 335 | Core ops metric |
| 40 | 7.2 — HM Responsiveness Metrics | 335 | Collaboration measurement |
| 41 | 7.6 — Detect Stuck Roles and Alerts | 305 | P1 differentiator; proactive ops intelligence |
| 42 | 7.4 — Application Funnel Analytics | 295 | Intake optimization |
| 43 | 7.5 — Offer Pipeline Status | 295 | Offer tracking |

**Why these stories belong together:** These 10 stories deliver the automation and ops intelligence layers that differentiate LTI from generic ATS products. They correspond to PRD Phases 7–8 and Epics 6–7. The PRD (§9) explicitly states that automation "requires the complete domain event surface to be useful" and ops dashboard "requires both workflow data and the async worker infrastructure," justifying their placement in the final wave.

**Capability after Wave 3:** The MVP is complete. Automated reminders, escalations, and communications are operational. Recruiters and talent leaders have real-time visibility into pipeline health, overdue actions, and stuck roles. All 43 stories are delivered. All PRD §11.2 end-to-end workflows are fully functional including ops visibility.

---

## 7.7 User Story Map

### Markdown Story Map

The horizontal axis represents the major user activities in chronological product-flow order. The vertical axis shows stories under each activity, ordered from higher to lower priority. Wave cuts are marked.

| Requisition Setup | Hiring Plan Config | Job Publication | Candidate Intake | Recruiter Triage | Manager Review | Interview Coord. | Feedback & Debrief | Hiring Decision | Offer Mgmt | Onboarding Handoff | Automation | Ops Visibility |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **━━ WAVE 0 ━━** | | | | | | | | | | | | |
| 1.1 Create Requisition | 1.3 Hiring Plan | 1.8 Publish Posting | | | | | | | | | | |
| 1.7 Assign Team | 1.4 Pipeline Stages | 1.9 App Questions | | | | | | | | | | |
| 1.2 Approval Routing | 1.5 Eval Criteria | | | | | | | | | | | |
| | 1.6 Interview Kits | | | | | | | | | | | |
| **━━ WAVE 1 ━━** | | | | | | | | | | | | |
| | | | 2.1 CV Upload+Extract | 3.1 AI Summary | 3.3 Manager Inbox | | | | | | | |
| | | | 2.2 Confirm Profile | 3.2 Recruiter Review | 3.4 HM Review | | | | | | | |
| | | | 2.3 Questions | 3.5 Advance/Reject | | | | | | | | |
| | | | 2.5 Submit App | | | | | | | | | |
| | | | 2.4 Save/Resume | | | | | | | | | |
| | | | 2.6 Duplicates | | | | | | | | | |
| **━━ WAVE 2 ━━** | | | | | | | | | | | | |
| | | | | | | 4.1 Plan Loop | 4.5 Feedback | 5.1 Record Decision | 5.3 Create Offer | 5.6 Init Handoff | | |
| | | | | | | 4.2 Assign Interviewers | 4.6 Debrief+AI | 5.2 Participants | 5.4 Offer Approval | 5.7 Checklist | | |
| | | | | | | 4.3 Scheduling | 4.4 AI Briefs | | 5.5 Offer Lifecycle | | | |
| **━━ WAVE 3 ━━** | | | | | | | | | | | | |
| | | | | | | | | | | | 6.1 Config Rules | 7.3 Overdue Items |
| | | | | | | | | | | | 6.2 Process Events | 7.1 Time-in-Stage |
| | | | | | | | | | | | 6.3 Notifications | 7.2 HM Response |
| | | | | | | | | | | | 6.4 AI Comms | 7.6 Stuck Roles |
| | | | | | | | | | | | | 7.4 App Funnel |
| | | | | | | | | | | | | 7.5 Offer Status |

### Key observations from the story map

1. **Wave 0** is concentrated in the left three columns (Requisition, Hiring Plan, Publication). This is the structural foundation.
2. **Wave 1** spans Candidate Intake through Manager Review — the first end-to-end user journey. This is where the collaboration-first differentiator becomes real.
3. **Wave 2** spans Interview through Onboarding — completing the full hiring cycle.
4. **Wave 3** adds horizontal cross-cutting capabilities (Automation, Ops Visibility) that span the entire backbone.
5. The critical path runs left-to-right through: 1.1 → 1.8 → 2.1 → 2.5 → 3.2 → 3.5 → 4.1 → 4.5 → 5.1 → 5.3 → 5.5.

---

## 7.8 Final prioritized order

| # | Story ID | Title | Wave | Justification |
|---|---|---|---|---|
| 1 | **1.1** | Create a Requisition | 0 | Foundational entry point; all downstream entities depend on this. |
| 2 | **1.7** | Assign the Hiring Team | 0 | Establishes role-based access control needed across all workflows. |
| 3 | **1.3** | Define Hiring Plan | 0 | Creates the evaluation backbone; criteria and kits depend on this. |
| 4 | **1.4** | Configure Pipeline Stages | 0 | Defines candidate progression path with SLA targets. |
| 5 | **1.5** | Define Evaluation Criteria | 0 | Enables criterion-level ratings in feedback and decision workflows. |
| 6 | **1.6** | Create Interview Kits | 0 | Provides structured preparation material for interview stages. |
| 7 | **1.2** | Configure Approval Routing | 0 | Governance gate required before a requisition can be published. |
| 8 | **1.8** | Create and Publish Job Posting | 0 | Makes the role discoverable; gateway to the entire candidate pipeline. |
| 9 | **1.9** | Define Application Questions | 0 | Enables role-adaptive questions in the candidate intake flow. |
| 10 | **2.1** | Upload CV and Extract Fields | 1 | Entry point for candidate intake; establishes AI/parsing integration. |
| 11 | **2.2** | Confirm or Edit Extracted Profile | 1 | Completes the extract-first/confirm-second differentiator. |
| 12 | **2.3** | Answer Role-Specific Questions | 1 | Captures role-adaptive signal quality from candidates. |
| 13 | **2.4** | Save and Resume Application | 1 | Reduces application abandonment with token-based recovery. |
| 14 | **2.5** | Submit Application | 1 | Creates the structured candidate and application records all downstream workflows require. |
| 15 | **2.6** | Detect Duplicate Candidates | 1 | Prevents fragmented candidate histories; invoked during submission. |
| 16 | **3.1** | Generate AI Candidate Summary | 1 | P1 differentiator; establishes AIArtifact entity and adapter reused by later epics. |
| 17 | **3.2** | Record Structured Recruiter Review | 1 | Backbone of documented hiring evaluation; enables shared decision log. |
| 18 | **3.3** | Create Manager Inbox Items | 1 | Core collaboration-first differentiator; the manager task-oriented workspace. |
| 19 | **3.4** | HM Reviews Candidate | 1 | Single most important collaboration event in the hiring workflow. |
| 20 | **3.5** | Advance, Hold, or Reject Candidate | 1 | Core pipeline mechanic; emits stage-change events for downstream automation. |
| 21 | **4.1** | Plan Interview Loop | 2 | Entry point for interview coordination; prerequisite for all feedback. |
| 22 | **4.2** | Assign Interviewers | 2 | Defines interview participants and their roles for structured feedback. |
| 23 | **4.3** | Track Interview Scheduling | 2 | Provides scheduling visibility; calendar reference-only in MVP. |
| 24 | **4.4** | Generate AI Interview Briefs | 2 | P1 differentiator; AI-generated preparation context for interviewers. |
| 25 | **4.5** | Submit Structured Feedback | 2 | Core evaluation data with criterion-level ratings driving debrief quality. |
| 26 | **4.6** | Prepare Debrief with AI Summary | 2 | P1 differentiator; consolidated feedback + AI debrief summary for decisions. |
| 27 | **5.1** | Record Hiring Decision | 2 | Governance backbone with documented rationale and AI artifact linkage. |
| 28 | **5.2** | Record Decision Participants | 2 | Adds structured depth with participant-level recommendations and criterion assessments. |
| 29 | **5.3** | Create and Version Offer | 2 | Direct path from hiring decision to candidate engagement. |
| 30 | **5.4** | Route Offer for Approval | 2 | Governance gate for offers; reuses approval pattern from Story 1.2. |
| 31 | **5.5** | Track Offer Lifecycle | 2 | Tracks candidate response and emits events for handoff triggers. |
| 32 | **5.6** | Initiate Onboarding Handoff | 2 | Completes the full-cycle promise with automated transfer package assembly. |
| 33 | **5.7** | Manage Handoff Checklist | 2 | Provides handoff task accountability and completion tracking. |
| 34 | **6.1** | Configure Automation Rules | 3 | Self-service rule configuration; eliminates engineering dependency. |
| 35 | **6.2** | Process Trigger Events | 3 | Runtime engine that evaluates rules and executes automated actions. |
| 36 | **6.3** | Create and Deliver Notifications | 3 | Notification delivery via email and in-app channels. |
| 37 | **6.4** | AI Draft Candidate Communications | 3 | AI-drafted messages with mandatory human review before external delivery. |
| 38 | **7.3** | View Overdue Items | 3 | P0 operational requirement; consolidated overdue visibility across all entities. |
| 39 | **7.1** | Time-in-Stage Metrics | 3 | Most requested ops metric; foundation for pipeline velocity analysis. |
| 40 | **7.2** | HM Responsiveness Metrics | 3 | Measures collaboration quality; supports coaching conversations. |
| 41 | **7.6** | Detect Stuck Roles and Alerts | 3 | P1 differentiator; proactive SLA-breach detection with alert lifecycle. |
| 42 | **7.4** | Application Funnel Analytics | 3 | Informs intake UX improvements and posting optimization. |
| 43 | **7.5** | Offer Pipeline Status | 3 | Prevents missed offer deadlines with status overview. |

---

## 7.9 Final recommendation

### Prioritization principles that drove the result

1. **Dependency-first sequencing:** The PRD's 9-phase execution sequence (§8–9) defines a strict dependency chain. No amount of business value can override the fact that a story cannot be implemented before its prerequisites exist. Dependencies were weighted at 20% — the second-highest factor.

2. **Business value dominance within waves:** Within each wave, stories were ordered by business value and strategic importance. The collaboration-first differentiator (manager workspace, structured reviews) was consistently prioritized over supporting capabilities (kits, application questions).

3. **Critical path awareness:** The critical path runs through: Requisition → Publication → Candidate Intake → Review → Stage Advancement → Interviews → Feedback → Decision → Offer → Handoff. Stories on this path were never deprioritized below their unblocking value.

4. **Cross-cutting capabilities deferred to Wave 3:** Automation and ops visibility are intentionally placed last because the PRD explicitly states they "require the complete domain event surface" and "both workflow data and the async worker infrastructure" to be useful. Building them earlier would cause rework.

### Critical path for building the MVP successfully

```
1.1 → 1.2 → 1.8 → 2.1 → 2.5 → 3.2 → 3.5 → 4.1 → 4.5 → 5.1 → 5.3 → 5.5 → 6.1 → 6.2 → 7.3
```

This chain represents the minimum sequence of stories that, if any one is delayed, delays the entire MVP. The longest risk exposure is in **Wave 1** (11 stories including two with external integration dependencies: CV parsing and AI summary generation).

### Highest-value differentiators that should not be delayed too long

| Differentiator | Stories | Wave | Risk if delayed |
|---|---|---|---|
| **Collaboration-first design** | 3.3, 3.4 (Manager Inbox, HM Review) | 1 | If delayed past Wave 1, the core competitive advantage is missing from early demos and feedback loops. |
| **AI-assisted summaries and briefs** | 3.1, 4.4, 4.6 (Candidate Summary, Interview Briefs, Debrief Summary) | 1–2 | These establish the AIArtifact infrastructure. Delaying 3.1 would cascade delays to all AI features. |
| **Recruiting ops intelligence** | 7.1, 7.2, 7.3, 7.6 (Time-in-Stage, Responsiveness, Overdue Items, Stuck Roles) | 3 | If Wave 3 is significantly delayed, LTI loses its ops intelligence differentiator. Consider implementing 7.3 (Overdue Items) earlier if possible, as it is a P0 operational requirement. |
| **Workflow automation** | 6.1, 6.2, 6.3 (Rules, Trigger Processing, Notifications) | 3 | Without automation, all reminders and escalations are manual — negating a key value proposition. |

### Biggest prioritization risks or trade-offs

1. **Wave 1 integration risk:** Stories 2.1 (CV parsing) and 3.1 (AI summary) both depend on external AI/parsing providers. If provider integration is delayed or unreliable, the entire intake and triage flow is affected. **Mitigation:** Both stories include graceful fallback behavior (manual entry, proceed without AI summary).

2. **Wave 3 compression risk:** All 10 automation and ops visibility stories are in the final wave. If Wave 3 is rushed or deprioritized, LTI ships without its automation and ops intelligence differentiators — the PRD (§1) warns this would make LTI "another mid-market ATS with familiar messaging and no compelling reason to switch." **Mitigation:** Wave 3 should be treated as mandatory MVP, not optional. Consider splitting Wave 3 into "3a (Automation)" and "3b (Ops Visibility)" if timeline pressure requires partial delivery.

3. **AI infrastructure dependency chain:** Story 3.1 establishes the AIArtifact entity and AI provider adapter reused by 4.4, 4.6, and 6.4. Any delay or architectural issue in 3.1 cascades to three downstream AI stories across two later waves. **Mitigation:** Prioritize 3.1 infrastructure quality; the adapter pattern should be robust and testable.

4. **Manager workspace incremental enrichment:** The manager inbox (Story 3.3) initially shows only CandidateReview and RequisitionApproval items. As Waves 2–3 add InterviewFeedback and OfferApproval, the inbox must expand without structural changes. **Mitigation:** The backlog explicitly notes this is "by design, not a gap" — the derived view pattern must be implemented generically from the start.

### Post-MVP reclassification

**No story should be reclassified as Post-MVP.** All 43 stories trace to in-scope functional requirements (FR1–FR65) as documented in the PRD §4.1 and the requirement groups RG-1 through RG-10. No story contradicts the deferred-scope boundaries in PRD §4.3 or LTI-design.md §4.5.3.

Story 6.4 (AI Draft Candidate Communications) is the lowest-priority story and could be the first to defer if extreme timeline pressure forces a scope cut, but the PRD explicitly includes "stage-based candidate communications" and "send_candidate_message" as in-scope automation actions, making deferral a product-scope compromise rather than a correction.

---

# 8. Story 1.1: Create a Requisition

## 8.1 Status

`ready-for-implementation`

## 8.2 Clear and Concise Title

**Create a Requisition with Role Details and Hiring Manager Assignment**

## 8.3 Story Summary

- **Original story title:** Create a Requisition
- **User story:** As a recruiter, I want to create a new requisition with role details, so that the hiring need is formally captured and ready for planning.
- **Epic:** Epic 1 — Requisition and Hiring Plan Setup
- **Story ID:** 1.1
- **Priority context:** #1 in the final prioritized order (score 480/500). Foundational entry point; all downstream entities depend on this.
- **Implementation wave:** Wave 0 — Structured Hiring Foundation

## 8.4 Detailed Description

### Purpose

This story exists because the **Requisition** is the foundational record for the entire LTI product. Every downstream entity — hiring plans, pipeline stages, evaluation criteria, interview kits, job postings, applications, reviews, decisions, offers, and onboarding handoffs — depends on a requisition existing first.

Without this story, no other product workflow can begin. It solves the recruiter's need to formally capture a hiring need with structured role details so that the role can proceed through approval, planning, and publication.

In the MVP context, this is the absolute entry point for the product's value proposition: structured, collaboration-first hiring starts with a well-defined requisition.

### Specific Details

- **Position in the end-to-end workflow:** This is the very first step. The recruiter creates a requisition, which then flows into hiring plan configuration (Story 1.3), team assignment (Story 1.7), approval routing (Story 1.2), and eventually publication (Story 1.8).
- **Required fields:** title, department, location, employment type, workplace type, headcount, business need.
- **Optional fields:** target start date.
- **Auto-set fields:** `status` defaults to `draft`, `organization_id` set from the authenticated user's tenant context, `recruiter_owner_user_id` set to the creating recruiter.
- **Hiring manager assignment:** The recruiter can assign a hiring manager from existing users in their organization during requisition creation.
- **Requisition code:** A human-readable reference code unique within the organization (per the data model). Generation mechanism is negotiable (auto-generated or recruiter-provided).
- **List view:** After creation, the requisition must appear in a requisition list view showing title, status, department, and assigned hiring manager.
- **Tenant isolation:** All requisitions are scoped to `organization_id`. All queries and commands must filter by the authenticated tenant (NFR4).
- **Authorization:** Only authenticated users with recruiter-level access may create requisitions (NFR1, NFR19).
- **Transactional:** Requisition creation must be synchronous and transactional (NFR11).

## 8.5 Source References

| Source | Section | Relevance |
|---|---|---|
| `/docs/LTI-epics.md` | §5 — Story 1.1 | Story definition, acceptance criteria, INVEST check, coverage |
| `/docs/LTI-prd.md` | §4.1 — Capability #1 | Requisition creation as in-scope MVP capability |
| `/docs/LTI-prd.md` | §6 — RG-1 | Requisition and hiring plan management requirement group |
| `/docs/LTI-design.md` | §6.3 — Entity: Requisition | Canonical entity definition with attributes and relationships |
| `/docs/LTI-design.md` | §6.3 — Entity: Organization, User | Prerequisite entities for tenant scope and recruiter/HM assignment |
| `/docs/LTI-design.md` | §4.10 — FR-1 | Requisition and hiring plan management functional requirement |
| `/docs/project-implementation.md` | §Final Technology Stack | Stack confirmation: .NET 10, C# 14, EF Core 10, PostgreSQL 18 |
| `/README.md` | §Architecture, §Folder Structure | Clean Architecture layers, project layout |

## 8.6 Functional Scope

### In scope

- Create a new requisition with all required and optional fields as defined in the Requisition entity
- Assign a hiring manager from existing users in the same organization
- Persist the requisition in `draft` status with `organization_id` from authenticated context
- Set `recruiter_owner_user_id` to the authenticated recruiter
- Display the new requisition in a requisition list view (title, status, department, hiring manager)
- Validate required fields and return specific error messages per missing field
- Tenant-scoped data isolation

### NOT in scope

- Approval routing (Story 1.2)
- Hiring plan creation (Story 1.3)
- Team assignment beyond the hiring manager (Story 1.7)
- Job posting creation or publication (Story 1.8)
- Requisition editing or status transitions beyond initial `draft` creation
- Full role-based access control infrastructure (cross-cutting concern implemented incrementally)
- SSO/OIDC authentication setup (prerequisite infrastructure assumed to exist or stubbed)

### Remains for later stories

- Approval routing and requisition status transitions (`draft → pending_approval → approved`) — Story 1.2
- Hiring plan, pipeline stages, evaluation criteria — Stories 1.3–1.5
- Interview kits — Story 1.6
- Full hiring team assignment — Story 1.7
- Job posting publication — Story 1.8

## 8.7 Technical Scope

### Affected bounded area / module

- **Domain layer:** `LTI.ATS.Domain` — Requisition entity with value objects for employment type, workplace type, and status enum
- **Application layer:** `LTI.ATS.Application` — Create requisition command/handler, requisition list query/handler
- **Infrastructure layer:** `LTI.ATS.Infrastructure` — EF Core entity configuration, migration, repository implementation
- **API layer:** `LTI.ATS.Api` — Requisition controller with POST (create) and GET (list) endpoints
- **Frontend layer:** `LTI.ATS.Blazor` — Requisition creation form page, requisition list page

### Backend responsibilities

- Define `Requisition` domain entity with properties matching the logical data model (§6.3)
- Define enums: `RequisitionStatus` (draft, pending_approval, approved, published, closed, cancelled), `EmploymentType` (full_time, part_time, contract, etc.), `WorkplaceType` (remote, hybrid, onsite)
- Implement `CreateRequisitionCommand` with validation (title required, department required, headcount required and ≥ 1)
- Implement `GetRequisitionsQuery` filtered by `organization_id`
- Implement EF Core configuration for the Requisition table with proper column types, constraints, and indexes
- Create the initial EF Core migration
- Implement API endpoints:
  - `POST /api/requisitions` — create a requisition
  - `GET /api/requisitions` — list requisitions for the authenticated tenant

### Frontend responsibilities

- Create a requisition creation form with fields: title, department, location, employment type (dropdown), workplace type (dropdown), headcount (number), business need (textarea), target start date (date picker, optional), hiring manager (dropdown from organization users)
- Create a requisition list page displaying: title, status badge, department, assigned hiring manager name
- Form validation (required fields, headcount ≥ 1)
- Navigation from list to create form

### Data/entities involved

- **Requisition** (new entity) — primary entity for this story
- **Organization** (prerequisite) — tenant context
- **User** (prerequisite) — recruiter owner and hiring manager assignment

### Validation rules

- `title` — required, non-empty string
- `department_name` — required, non-empty string
- `headcount` — required, integer ≥ 1
- `location_text` — required, non-empty string
- `employment_type` — required, must be a valid enum value
- `workplace_type` — required, must be a valid enum value
- `business_need_text` — required, non-empty string
- `target_start_date` — optional; if provided, should be a valid date
- `hiring_manager_user_id` — optional; if provided, must reference an existing active user in the same organization

### Authorization / access constraints

- Only authenticated users with recruiter-level roles may create requisitions
- All queries must filter by the authenticated user's `organization_id` (NFR4)
- Authorization enforced in the backend, not only in the UI (NFR19)

### Audit / logging expectations

- Standard `created_at` and `updated_at` timestamps on the Requisition entity
- Correlation ID on all requests (NFR10)
- No specific audit log entry required for creation in this story (audit logging for approvals and sensitive actions starts in Story 1.2)

### Error handling expectations

- Return HTTP 400 with specific validation errors per missing/invalid field
- Return HTTP 401/403 for unauthenticated/unauthorized requests
- Return HTTP 404 if hiring manager user ID does not exist in the organization

### Non-functional requirements that apply

- NFR1 — Role-based access control (recruiter can create)
- NFR4 — Tenant isolation via `organization_id`
- NFR10 — Correlation IDs on requests
- NFR11 — Synchronous transactional command
- NFR19 — Backend-enforced authorization

## 8.8 Acceptance Criteria

1. **AC1:** Given a recruiter is authenticated and tenant-scoped, when they submit a new requisition with title, department, location, employment type, workplace type, headcount, business need, and optional target start date, then the requisition is persisted in `draft` status with the recruiter as owner and `organization_id` set from the authenticated context.

2. **AC2:** Given a recruiter is creating a requisition, when they assign a hiring manager from existing users in their organization, then the `hiring_manager_user_id` is stored on the requisition and the hiring manager can view the requisition.

3. **AC3:** Given a requisition has been created, when the recruiter views the requisition list, then the new requisition appears with its title, status, department, and assigned hiring manager.

4. **AC4:** Given a recruiter attempts to create a requisition without required fields (title, department, headcount), when they submit, then the system rejects the request with specific validation error messages per missing field.

### Technical Validation Notes

- **AC1 validation:** Unit test the command handler to verify entity creation with correct default status, owner, and organization. Integration test the API endpoint with valid payload to confirm HTTP 201 and persisted entity.
- **AC2 validation:** Unit test that `hiring_manager_user_id` is set when provided. Integration test that the hiring manager user must exist in the same organization. Test that an invalid user ID returns HTTP 404 or validation error.
- **AC3 validation:** Integration test the GET endpoint to confirm the created requisition appears in the list with correct fields. UI component test for the list page rendering.
- **AC4 validation:** Unit test the command handler validation for each required field. Integration test the API endpoint with missing fields to confirm HTTP 400 with per-field error messages.

## 8.9 Priority

- **Urgency level:** Critical
- **Justification:** This is the #1 priority story in the entire backlog. It is the absolute entry point for the product — every downstream entity and workflow depends on a requisition existing. No other story can be implemented without this one. It is the first story in Wave 0.

## 8.10 Effort Estimation

- **Methodology:** Fibonacci story points
- **Estimate:** **5 story points**
- **Justification:** Medium complexity (rated M in the backlog). Involves creating a new domain entity with multiple attributes and enums, application-layer command/query handlers, EF Core configuration and migration, two API endpoints, and two Blazor pages (form + list). The patterns established here (entity creation, validation, CQRS pattern, EF Core configuration, API controller structure) will be reused by all subsequent stories, so the first implementation carries a setup cost. However, no external integrations or complex state machines are involved.

## 8.11 Assignment Recommendation

- **Primary:** Full-stack developer
- **Rationale:** This story spans all layers (domain, application, infrastructure, API, frontend). A full-stack developer can implement the complete vertical slice most efficiently. The patterns established here set the foundation for all future stories.
- **Supporting:** QA / test automation support for verifying acceptance criteria and establishing test patterns.

## 8.12 Tags

`epic-1`, `story-1.1`, `backend`, `frontend`, `requisition`, `wave-0`, `foundation`, `crud`, `clean-architecture`

## 8.13 Tasks and Subtasks

- [ ] **Task 1: Define Requisition domain entity and enums**
  - [ ] Create `RequisitionStatus` enum (draft, pending_approval, approved, published, closed, cancelled)
  - [ ] Create `EmploymentType` enum (full_time, part_time, contract, internship, temporary)
  - [ ] Create `WorkplaceType` enum (remote, hybrid, onsite)
  - [ ] Create `Requisition` entity class with all attributes from the logical data model
  - [ ] Write unit tests for entity creation and default values

- [ ] **Task 2: Implement application-layer command and query**
  - [ ] Create `CreateRequisitionCommand` with validation rules
  - [ ] Create `CreateRequisitionCommandHandler` 
  - [ ] Create `GetRequisitionsQuery` with `organization_id` filter
  - [ ] Create `GetRequisitionsQueryHandler`
  - [ ] Define DTOs for request/response
  - [ ] Write unit tests for command handler (valid creation, validation failures)
  - [ ] Write unit tests for query handler (filtered by organization)

- [ ] **Task 3: Implement infrastructure persistence**
  - [ ] Create EF Core entity configuration for `Requisition` (table name, column types, indexes, constraints)
  - [ ] Create repository interface and implementation
  - [ ] Add `DbSet<Requisition>` to `AppDbContext`
  - [ ] Generate and apply EF Core migration
  - [ ] Write integration tests verifying persistence roundtrip

- [ ] **Task 4: Implement API endpoints**
  - [ ] Create `RequisitionsController` with `POST /api/requisitions` endpoint
  - [ ] Add `GET /api/requisitions` endpoint
  - [ ] Add proper HTTP status codes (201 Created, 200 OK, 400 Bad Request, 401/403)
  - [ ] Add correlation ID middleware or ensure it exists
  - [ ] Write API integration tests for all endpoints and error scenarios

- [ ] **Task 5: Implement Blazor frontend pages**
  - [ ] Create requisition creation form page with all fields
  - [ ] Create requisition list page with table (title, status, department, hiring manager)
  - [ ] Add navigation menu entry for requisitions
  - [ ] Wire frontend to backend API via `ApiClient` service
  - [ ] Add client-side form validation
  - [ ] Write UI component tests

- [ ] **Task 6: Seed data and prerequisites**
  - [ ] Ensure Organization and User seed data exists for development (or create minimal seed)
  - [ ] Verify that the hiring manager dropdown is populated from organization users

## 8.14 Dependencies

### Prerequisite stories

- **None.** This is the very first story in the backlog. It has no story dependencies.

### Dependent data/entities

- **Organization entity** must exist in the database. If it does not, a minimal seed or migration must be created as part of this story.
- **User entity** must exist for recruiter owner and hiring manager assignment. If it does not, a minimal seed or stub must be created.

### Dependent infrastructure

- PostgreSQL 18 running via Docker Compose (already configured at port 5435)
- EF Core 10 with Npgsql provider (already configured in the project)
- Clean Architecture project structure (already scaffolded)

### Why this is the first story

This story is selected as #1 because it scored highest in the prioritization model (480/500) and is the absolute entry point for the product. Every subsequent story in all 7 epics depends directly or transitively on a requisition existing.

## 8.15 Risks, Unknowns, and Assumptions

### Implementation risks

- **Foundation patterns:** This is the first real entity implementation. The patterns chosen here (entity structure, validation approach, CQRS style, EF Core configuration conventions, API controller patterns, Blazor page patterns) will be replicated across all subsequent stories. Extra care should be taken to establish clean, consistent patterns.
- **Authentication stub:** The story assumes an authenticated user context. If SSO/OIDC is not yet implemented, a development stub for authentication context (providing `user_id` and `organization_id`) will be needed.

### Assumptions

- **Assumption (from docs):** Organization and User entities exist or will be created as minimal prerequisites. The data model (LTI-design.md §6.3) defines these entities, but they may not yet be implemented in the codebase.
- **Assumption (labeled):** The `requisition_code` (human-readable reference) generation mechanism is not specified. **Assumed:** auto-generated sequential or short-UUID code unique within the organization. This is negotiable.
- **Assumption (from docs):** `department_name` is a free-text field in the MVP (not a lookup table), per LTI-design.md §6.3.
- **Assumption (from docs):** `location_text` is free text in the MVP, per LTI-design.md §6.3.

### Spike recommendation

- **Authentication context spike:** If no authentication/authorization infrastructure exists yet, a brief spike (1–2 hours) to establish a development-time auth stub that provides `user_id`, `organization_id`, and `user_type` from a request context would be valuable before implementing this story. This can be a task within this work item rather than a separate spike story.

## 8.16 Comments and Notes

- **Pattern-setting story:** This is the most important story from an implementation-patterns perspective. The team should review the completed implementation together to confirm the established patterns before proceeding to subsequent stories.
- **Requisition status:** Only `draft` status is used in this story. The full status lifecycle (pending_approval, approved, published, closed, cancelled) is defined in the enum for forward compatibility but transitions are not implemented until later stories.
- **Hiring manager visibility:** AC2 mentions that the hiring manager "can view the requisition." In this story, this is satisfied by the requisition appearing in the list view filtered by organization. Full role-based visibility refinement happens as the authorization model matures.
- **Existing scaffold:** The current codebase has placeholder pages (Jobs, Candidates, Applications, Assessments, Interviews) with no business logic. The Jobs page may be repurposed or replaced by the Requisitions page.

## 8.17 Links and References

- `/docs/LTI-epics.md` — Story 1.1 definition and prioritized order (#1)
- `/docs/LTI-prd.md` — §4.1 (MVP capabilities), §6 RG-1 (Requisition management)
- `/docs/LTI-design.md` — §6.3 Requisition entity, §4.10 FR-1
- `/docs/project-implementation.md` — Stack details and scaffold state
- `/README.md` — Project structure and port map
- Downstream stories: 1.2 (Approval Routing), 1.3 (Hiring Plan), 1.7 (Team Assignment), 1.8 (Job Posting)

## 8.18 Testing Notes

### Unit tests

- Requisition entity creation with default values
- `CreateRequisitionCommand` validation: each required field missing individually
- `CreateRequisitionCommandHandler`: successful creation with correct defaults
- `GetRequisitionsQueryHandler`: returns only requisitions for the specified organization

### Integration tests

- `POST /api/requisitions` with valid payload → HTTP 201, entity persisted in database
- `POST /api/requisitions` with missing required fields → HTTP 400 with per-field errors
- `POST /api/requisitions` with invalid hiring manager user ID → appropriate error
- `GET /api/requisitions` → returns requisitions filtered by tenant
- EF Core persistence roundtrip: create and read back entity with all fields

### UI / component tests

- Requisition creation form renders all fields with correct types
- Form validation prevents submission with missing required fields
- Successful creation navigates to list or shows confirmation
- Requisition list page displays created requisition with correct columns

### End-to-end tests (Playwright)

- Full flow: navigate to create form → fill all fields → submit → verify appears in list

### Regression concerns

- This is the first entity; no regression concerns yet. However, the patterns established here should be verified for consistency as subsequent stories are implemented.

### Test setup references

- xUnit + Moq for unit and integration tests (IR4)
- Playwright NUnit for E2E tests (IR4)
- PostgreSQL test database via Docker Compose

## 8.19 Definition of Done

- [ ] Requisition domain entity and enums are defined and unit-tested
- [ ] Create and list command/query handlers are implemented and unit-tested
- [ ] EF Core configuration and migration are created and applied successfully
- [ ] `POST /api/requisitions` and `GET /api/requisitions` endpoints work correctly
- [ ] Blazor creation form and list page are functional
- [ ] All 4 acceptance criteria are satisfied and verified by tests
- [ ] Validation errors return specific per-field messages
- [ ] Tenant isolation is enforced on all queries
- [ ] Code compiles and builds without errors (`dotnet build`)
- [ ] All unit, integration, and API tests pass
- [ ] At least one Playwright E2E test covers the create-and-list flow
- [ ] Code follows the project's Clean Architecture conventions

## 8.20 Change Log

| Date | Action | Basis |
|---|---|---|
| 2025-07-25 | Created | Story 1.1 from `/docs/LTI-epics.md`, supported by `/docs/LTI-prd.md` §6 RG-1, `/docs/LTI-design.md` §6.3 Requisition entity, and implementation context from `/docs/project-implementation.md` and `/README.md`. Selected as priority #1 per the final prioritized order (§7.8). |
