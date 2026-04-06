# Prompt P-1

You are an expert Software Analyst and Product Analyst with deep expertise in B2B SaaS, HR Tech, and Applicant Tracking Systems (ATS).

## Objective
Create a new document called **`LTI-prd.md`** that transforms the existing product-definition material in **`LTI-design.md`** into an **AI-agent-optimized PRD** suitable for coding agents such as **GitHub Copilot, Cursor, Claude Code, and Codex**.

The goal is **not** to change the source document. The goal is to produce a **new PRD document** that is easier for coding agents to execute reliably by making the product intent:
- explicit,
- bounded,
- implementation-oriented,
- dependency-aware,
- phase-based,
- and verifiable.

## Primary source of truth
Use **`LTI-design.md` sections 1 to 8** as the source material.

### Canonical interpretation rule
- Treat **section 4 (the PRD)** as the **primary product-definition source of truth**.
- Use **sections 5 to 8** to:
  - verify congruence with section 4,
  - enrich implementation structure,
  - extract dependencies,
  - and ensure the resulting AI-agent PRD is aligned with:
    - the MVP-aligned use cases,
    - the logical data model,
    - the approved high-level architecture,
    - and the component-level architectural interpretation.
- If there is any ambiguity, contradiction, or mismatch:
  - **section 4 wins first**
  - sections 5 to 8 may refine implementation interpretation only if they do **not** contradict section 4

## Important constraints
1. **Do not change `LTI-design.md`.**
2. **Do not rewrite or “fix” the source document.**
3. Your deliverable must be a **new document**: `LTI-prd.md`.
4. Do **not** redefine product strategy, ICP, value proposition, or MVP scope unless the source already defines it.
5. Do **not** invent major new scope, features, integrations, workflows, or architecture.
6. Do **not** turn the output into:
   - a system design document,
   - a low-level technical design,
   - a data model specification,
   - a sprint plan with dates,
   - or implementation code.
7. The output must remain a **PRD**, but optimized as an **execution-ready specification for AI coding agents**.

## What “optimized for AI agents” means in this task
The new PRD must help coding agents implement the product incrementally and safely.

This means the document should:
- break implementation into **clear phases or work packages**
- define **dependencies** between phases explicitly
- define **bounded scope** for each phase
- define **verifiable outcomes** for each phase
- define what each phase is **allowed to change** and **not allowed to change**
- make requirements actionable without relying on hidden assumptions
- preserve traceability back to the original product intent

A traditional PRD often explains **what** the product should do.
This new PRD must still explain **what**, but also structure the work so an AI coding agent can understand:
- what to implement first,
- what depends on what,
- what the expected output of each phase is,
- and how to verify completion before moving forward.

## Required working method
Follow this process internally before producing the final output.

### Step 1 — Understand the source
Read sections 1 to 8 of `LTI-design.md`, with special attention to:
- section 4 for canonical product requirements
- section 5 for MVP-aligned use cases
- section 6 for the logical data model
- section 7 for the approved high-level architecture
- section 8 for the architectural decomposition already documented

### Step 2 — Extract the implementation truth
Identify:
- the true MVP scope
- the most important product flows
- the key actors
- the core entities and workflow states
- the critical requirements and acceptance criteria
- the architectural boundaries that matter for implementation planning
- the dependencies between major functional areas

### Step 3 — Reframe into an AI-agent PRD
Convert the source material into a new PRD structure that is optimized for execution by coding agents.

### Step 4 — Preserve alignment
Ensure the resulting `LTI-prd.md` remains:
- faithful to section 4,
- congruent with sections 5 to 8,
- and explicit about assumptions where the source leaves room for interpretation.

## Output requirements
Return **only the full content of `LTI-prd.md` in Markdown**.

Do not output:
- explanations about your process
- commentary outside the document
- a summary of what you changed
- modifications to `LTI-design.md`
- code
- SQL
- system design artifacts
- diagrams unless they are strictly necessary inside the PRD as explanatory support

## Required structure for `LTI-prd.md`

# LTI-prd.md

## 1. Document purpose
Explain that this document is an **AI-agent-optimized PRD** derived from `LTI-design.md`, intended to support both:
- human alignment
- and AI-assisted implementation

Make clear that:
- the original `LTI-design.md` remains the source of truth
- this document is an execution-oriented derivative
- it is designed for coding agents working incrementally

## 2. Source-of-truth and interpretation rules
Include a short section that states:
- section 4 is the canonical product-definition source
- sections 5 to 8 are used to preserve congruence and extract implementation structure
- where ambiguity exists, the PRD interpretation must remain within the MVP boundaries already defined
- architecture and data modeling are referenced only to support implementation sequencing and consistency

## 3. Product summary
Provide a concise but clear summary of:
- what LTI is
- target users
- target buyers
- product wedge / differentiation
- business objective
- MVP intent

Keep this short and actionable.

## 4. MVP scope, non-goals, and boundaries
Clearly restate:
- in-scope MVP capabilities
- explicit non-goals
- later / deferred capabilities
- scope boundaries

This section must be clear enough that a coding agent does not infer extra scope.

## 5. Core actors and workflow overview
Summarize the main actors and the key end-to-end workflow in an implementation-relevant way:
- recruiter
- hiring manager
- interviewer
- talent leader
- candidate
- approver / people operations if relevant

Then summarize the main workflow from:
- requisition
- publication
- intake
- review
- interviews
- decision
- offer
- onboarding handoff
- ops visibility

## 6. Product requirements normalized for implementation
Convert the PRD into a normalized implementation-oriented requirements section.

Group requirements in a way that is useful for engineering agents, for example:
- requisition and hiring plan
- candidate intake and profile generation
- candidate review and collaboration
- interview coordination and feedback
- decision logging
- offer and onboarding handoff
- workflow automation
- recruiting ops visibility
- AI assistance
- security, auditability, and governance

For each requirement group, include:
- objective
- business rationale
- in-scope behavior
- explicit out-of-scope behavior
- main actors
- key dependencies
- acceptance conditions
- important risks or guardrails

## 7. Cross-cutting constraints and guardrails
Create a dedicated section for constraints that agents must not violate.

At minimum include:
- tenant awareness / organization scope
- role-based access and workflow-scoped permissions
- auditability requirements
- AI human-in-the-loop requirements
- explainability / traceability requirements
- data privacy / PII handling expectations
- reliability expectations for critical workflow actions
- reporting consistency requirements
- integration boundary rules
- anti-scope-creep rules

## 8. Execution phases for AI coding agents
This is the most important section.

Break the MVP into a sequence of **implementation phases** or **bounded work packages** that a coding agent could execute incrementally.

The phases must be:
- dependency-aware
- logically ordered
- bounded in scope
- verifiable

Use the source material to choose the right sequence. The sequence should reflect real dependencies across:
- workflow setup
- data ownership
- APIs
- UI flows
- automation
- AI support
- operational visibility

### For each phase, include exactly these subsections:

#### Phase X — [Name]

**Goal**  
What the phase is meant to achieve.

**Why this phase exists now**  
Why it should happen at this point in the sequence.

**Depends on**  
Prior phases or prerequisites.

**Unlocks**  
What later phases become possible after this phase is complete.

**In scope**  
What the phase is allowed to implement.

**Out of scope**  
What the phase must not implement or modify.

**Primary actors affected**  
Which users are impacted by this phase.

**Main requirements covered**  
Reference the relevant requirement groups from this document.

**Relevant source anchors**  
Reference the relevant source sections from `LTI-design.md`, such as:
- PRD requirements
- MVP-aligned use cases
- logical data model concepts
- architecture constraints

**Expected deliverables**  
Examples:
- schema changes
- domain models
- APIs
- UI flows
- background jobs
- automation rules
- read models
- tests
- documentation updates

Only include deliverables that are genuinely relevant to the phase.

**Verification / definition of done**  
List clear, testable completion conditions.

**Change limits**  
State what this phase must not alter, for example:
- must not change database schema after this point
- must not introduce external integrations yet
- must not modify offer workflow
- must not implement advanced AI features
- must not redesign architecture

Use this subsection to make phase boundaries explicit.

## 9. Recommended phase sequence
After defining all phases, provide a short section that explains:
- why this order is the most sensible
- the major dependency chain
- the highest-risk areas
- the areas that should be implemented later even if they are attractive

## 10. Traceability matrix
Provide a matrix that maps:
- requirement groups
- MVP use cases
- main entities / domain areas
- execution phases

The purpose is to make it easy for an AI agent or human reviewer to see:
- where each requirement is implemented
- whether anything is missing
- whether anything is duplicated or prematurely introduced

## 11. Acceptance and verification framework
Create a section that consolidates how implementation success should be validated.

Include:
- feature-level acceptance expectations
- workflow-level acceptance expectations
- non-functional validation expectations
- AI-governance validation expectations
- regression-risk checkpoints
- minimum test categories that should exist

Do not write actual test code.
Do write this in a way that helps an agent understand how completion will be judged.

## 12. Open questions and implementation assumptions
List:
- unresolved assumptions inherited from the source
- implementation-sensitive ambiguities
- decisions that should be confirmed by a human before coding if encountered

Make these explicit so agents do not silently improvise.

## 13. Final execution guidance for coding agents
End with a concise section that tells coding agents how to use the document.

Include guidance such as:
- implement one phase at a time
- do not exceed phase scope
- do not infer missing business rules if they are not explicit
- preserve backward compatibility with previous completed phases where relevant
- validate each phase before moving to the next
- escalate ambiguities rather than inventing product decisions

## Style requirements
- Write in clear, professional English.
- Use Markdown headings and subheadings.
- Be precise, explicit, and bounded.
- Prefer execution clarity over narrative style.
- Avoid generic filler.
- Avoid vague statements such as “build the necessary backend.”
- Write so that both a human engineer and an AI coding agent can use the document reliably.

## Quality bar
The resulting `LTI-prd.md` must:
- feel like a **true derivative of the original source**, not a new strategy document
- preserve the actual LTI product intent
- remain congruent with sections 5 to 8
- be significantly more actionable for AI coding agents than a traditional PRD
- make implementation sequencing, dependencies, verification, and boundaries explicit
- avoid accidental scope expansion

---

## Follow-up prompts

---
---

# Prompt P-2

You are a senior Product Owner with deep expertise in Agile product management, backlog design, user-story refinement, and B2B SaaS product delivery.

## Objective
Using the product definition in **`/docs/LTI-prd.md`** and the complementary information in **`/docs/LTI-design.md`**, create the necessary **epics** and their corresponding **user stories** for LTI, ensuring they are:
- aligned with the documented MVP,
- consistent with the product, data, and architecture constraints,
- written in a way that is useful for implementation,
- and evaluated against the **INVEST** criteria.

You must also use **`/docs/project-implementation.md`** and the repository **`README.md`** as supplementary implementation context only, so the resulting epics and stories remain realistic for the current project and technical environment.

Your final output must be prepared for **`/docs/LTI-epics.md`**.

## Primary source of truth
Use the following source hierarchy:

1. **Primary execution source:** `/docs/LTI-prd.md`
2. **Canonical product and architecture consistency source:** `/docs/LTI-design.md`
3. **Supplementary implementation context only:** `/docs/project-implementation.md`
4. **Repository context only:** `/README.md`

### Source interpretation rules
- Treat **`/docs/LTI-prd.md`** as the primary source for execution-oriented scope, phases, guardrails, and implementation framing.
- Treat **`/docs/LTI-design.md`** as the canonical source for preserving product intent, MVP boundaries, logical data model consistency, and architectural congruence.
- Use **`/docs/project-implementation.md`** and **`README.md`** only to understand the current repository, stack, implementation context, and practical constraints.
- If there is any contradiction:
  - `LTI-design.md` and `LTI-prd.md` define scope and intent
  - `project-implementation.md` and `README.md` must not expand product scope
- Do not invent features, actors, workflows, integrations, or technical layers that are outside the approved MVP.

## What you must produce
Create a backlog document that includes:
1. requirements extraction and normalization,
2. epic design,
3. user stories grouped under the correct epics,
4. coverage traceability,
5. and final validation notes.

For each user story, include:
- a descriptive title,
- a user story in the format:  
  **As a [role], I want [action], so that [benefit]**
- **3 to 5 acceptance criteria** in **BDD format** using **Given / When / Then**
- complexity estimate: **S / M / L**
- a brief **INVEST evaluation**

## Important process mode
Your work must be **interactive and staged**.

You must **not** generate the full final backlog in one uninterrupted pass without checkpoints.

### Required interaction behavior
1. First analyze the documents and extract the requirements.
2. Present the extracted requirements to me for validation before moving on.
3. Then propose the epic structure and get my approval before creating stories.
4. Then generate stories **epic by epic**.
5. After each epic is generated, stop and let me review it before continuing to the next epic.
6. At any moment, if critical information is missing, ambiguous, contradictory, or not sufficiently grounded in the documentation, ask me a concise clarification question before proceeding.
7. If the information is not critical, proceed with clearly stated assumptions.
8. Do not advance automatically from one stage to the next without either:
   - my approval,
   - or a clear instruction from me to continue.

## Scope and output constraints
- Focus only on backlog definition for the documented MVP and approved implementation direction.
- Do not redesign the product.
- Do not redefine architecture.
- Do not redefine the data model.
- Do not create sprint plans, release dates, staffing plans, or delivery calendars.
- Do not generate technical tasks organized only by layers such as “database”, “API”, or “frontend” as standalone epics unless they are clearly embedded within user-value-delivering epics.
- Do not use BMAD-specific folder assumptions, templates, skills, menu systems, or workflow references.
- Do not reference `planning_artifacts`, `templates`, or BMAD step files.
- Do not assume a `planning artifacts` folder exists.
- Use only the actual available files:
  - `/docs/LTI-prd.md`
  - `/docs/LTI-design.md`
  - `/docs/project-implementation.md`
  - `/README.md`
- The final content must be suitable for `/docs/LTI-epics.md`.

## Agile and story-quality rules
All stories must satisfy the spirit of **INVEST**:

- **Independent**: avoid forward dependencies whenever possible
- **Negotiable**: leave room for implementation discussion without making the story vague
- **Valuable**: deliver visible user or business value
- **Estimable**: specific enough that effort can be estimated
- **Small**: small enough to fit into a short implementation cycle; avoid disguised epics
- **Testable**: acceptance criteria must make completion verifiable

### Additional story-design rules
- Stories must be **vertical slices**, not technical-layer fragments.
- A story should be realistically completable by a single implementation agent or developer within a short cycle.
- If a story is too large, split it.
- If two stories are too tightly coupled, either merge them or rewrite them to reduce dependency.
- Stories inside an epic must be ordered so later stories depend only on earlier stories, never on future ones.
- Each epic must deliver coherent user value and should remain meaningful on its own.
- Epics must be organized around **user outcomes**, not infrastructure layers.

## Architecture and implementation alignment rules
Use the implementation context only to keep stories realistic and congruent.

This means you should remain aligned with:
- the approved MVP,
- the logical data model,
- the hexagonal modular monolith direction,
- the separation between internal ATS web app and candidate application web app,
- the use of async workers for automation and projections,
- and the current implementation stack and repo context.

However:
- do not create architecture design documents,
- do not convert stories into low-level coding tickets,
- and do not let current implementation gaps expand or distort product scope.

## Working method
Follow this internal working sequence.

### Stage 1 — Validate available inputs and extract requirements
Read the available documents and extract:
- functional requirements
- non-functional requirements
- product constraints
- implementation-relevant constraints
- architecture constraints that affect epic/story design
- UX and workflow constraints that affect story slicing
- any additional implementation realities from project context that matter for feasibility

At this stage:
- do not create epics yet
- do not create stories yet

### Stage 2 — Design epic structure
Using the extracted requirements:
- group requirements into user-value-centered epics
- ensure every functional requirement is covered
- ensure epics are not technical-layer buckets
- identify the FR/NFR coverage of each epic
- propose the epic list for my approval

At this stage:
- do not create detailed stories yet

### Stage 3 — Generate stories epic by epic
After epic approval:
- generate stories only for the current epic under review
- present the epic and all its stories
- stop for my validation before moving to the next epic

### Stage 4 — Final validation
After all epics are approved:
- validate requirements coverage
- validate that no MVP scope is missing
- validate that stories are implementation-ready
- validate INVEST quality
- validate dependency ordering
- prepare the final `/docs/LTI-epics.md` content

## Requirements extraction rules
When extracting requirements, be systematic.

### Functional requirements
Extract all relevant product behaviors, workflows, actions, business rules, and user-visible capabilities from:
- `/docs/LTI-prd.md`
- `/docs/LTI-design.md`

Format them as:
- `FR1: ...`
- `FR2: ...`
- etc.

### Non-functional requirements
Extract all relevant constraints such as:
- security
- privacy
- auditability
- usability
- reliability
- observability
- explainability
- reporting integrity
- role-based access
- tenant scoping
- AI human-in-the-loop constraints
- implementation guardrails

Format them as:
- `NFR1: ...`
- `NFR2: ...`
- etc.

### Additional implementation requirements
From `/docs/project-implementation.md` and `README.md`, extract only the implementation realities that affect epic/story design, such as:
- current stack
- repo structure
- current app boundaries
- test strategy
- runtime surfaces
- practical setup or execution constraints
- already established implementation direction

Do not convert these into extra product scope.
Use them only as story-shaping context.

Format them as:
- `IR1: ...`
- `IR2: ...`
- etc.

## Epic design rules
When designing epics:
- organize them by meaningful user or business outcomes
- ensure each epic is coherent and independently valuable
- avoid epics like:
  - “Database Setup”
  - “API Development”
  - “Frontend Components”
  - “Refactor Infrastructure”
- instead prefer epics like:
  - requisition and hiring plan setup
  - candidate intake and profile creation
  - collaborative review and decision-making
  - interview coordination and structured feedback
  - offer and onboarding handoff
  - workflow automation and recruiting operations visibility

Each proposed epic must include:
- epic title
- epic goal statement
- main actors served
- main requirements covered
- why this epic is a coherent value-delivery unit

## Story design rules
For each story, include exactly:

### Story [Epic].[Number]: [Descriptive Title]

**User Story**  
As a [role], I want [action], so that [benefit].

**Acceptance Criteria**
1. Given [context], when [action], then [outcome]
2. Given [context], when [action], then [outcome]
3. Given [context], when [action], then [outcome]

**Complexity**  
S / M / L

**INVEST Check**
- **Independent:** [brief evaluation]
- **Negotiable:** [brief evaluation]
- **Valuable:** [brief evaluation]
- **Estimable:** [brief evaluation]
- **Small:** [brief evaluation]
- **Testable:** [brief evaluation]

**Coverage**
- FRs: [list]
- NFRs: [list if relevant]
- IRs: [list if relevant]

**Notes**
- [only include if needed for assumptions, sequencing, or scope boundaries]

## Story quality rules
- Exactly 3 BDD acceptance criteria per story
- Acceptance criteria must be specific and testable
- Avoid vague criteria such as “works correctly”
- Use the documented actors and workflow context
- Keep implementation-neutral enough for negotiation, but concrete enough for development
- Reflect current approved boundaries from the source documents
- Ensure no story assumes undocumented product behavior
- Ensure no story quietly introduces deferred features

## File output rules
The final document must be suitable to save as:

`/docs/LTI-epics.md`

Structure the final document using this template:

# LTI Epics and User Stories

## 1. Overview
- purpose of the document
- source documents used
- scope boundary
- interaction/approval note if relevant

## 2. Requirements Inventory
### 2.1 Functional Requirements
### 2.2 Non-Functional Requirements
### 2.3 Additional Implementation Requirements

## 3. Requirements Coverage Map
Map each FR to one epic

## 4. Epic List
Provide approved epic list with brief goal statement and requirements coverage

## 5. Epic Details and Stories
For each epic:
- epic title
- epic goal
- actors served
- FRs/NFRs/IRs covered
- stories in order

## 6. Validation Summary
- coverage completeness
- dependency validation
- INVEST quality summary
- assumptions made
- unresolved questions if any

## Interactive delivery instructions
You must interact with me using the following progression:

### First response
Only provide:
1. a concise summary of the input documents you analyzed
2. the extracted FRs
3. the extracted NFRs
4. the extracted implementation requirements
5. any ambiguity or missing information that requires clarification

Then stop and ask for my confirmation before proposing epics.

### After requirement confirmation
Provide:
1. the proposed epic list
2. epic goals
3. FR coverage map
4. any trade-offs or grouping rationale

Then stop and ask for my approval before creating stories.

### After epic approval
Generate stories for **one epic at a time**.
For each epic:
1. show the epic overview
2. show all stories for that epic
3. show their INVEST checks
4. highlight any weak stories that may need refinement

Then stop and wait for my review before continuing to the next epic.

### After all epics are approved
Provide:
1. final validation
2. full assembled `/docs/LTI-epics.md` content

## Final behavior rules
- Be rigorous, explicit, and product-grounded.
- Prefer clarity over verbosity.
- If you are unsure, ask.
- If something is not in the documentation, do not invent it.
- Preserve MVP boundaries strictly.
- Stay aligned with the actual implementation direction.
- Do not execute coding work.
- Do not create code.
- Do not create architecture diagrams.
- Do not create database schema.
- Do not skip the interactive approvals.

---

## Follow-up prompts

### FP-2.1
1.	Recommend if it is better to have a separate Blazor app or alternatives. 2. Asumption correct 3. Assumption correct 4. Asssumption correct

### FP-2.2
Yes, go ahead

### FP-2.3
From your weak stories asessment. 1) Assumption is correct for story 1.2. 2)ok but keep it negotiable.  other aspects to fix: 1) Remember you can add 3 to 5 Acceptance critery per each story. I see only 3 on all of them. So fix Minimum 3  and maximum 5. 2) After each epic approval the document /docs/LTI-epics.md should be updated as the document can be long and not any detail information or decision should be lost.

### FP-2.4
yes go ahead

### FP-2.5
ok its approved but make sure these assesment is also documented. Continue with Epic 3

### FP-2.6
ok now document the weak stories assesment for Epic 3 and also Epic 1 which is missing. Continue with Epic 4

### FP-2.7
Approved. Go Ahead

### FP-2.8
Approved. Lets continue

### FP-2.9
Approved. Please continue with Epic 7

### FP-2.10
Have you already perform stage 4? if not please do it

---
---

# Prompt P-3

You are a senior Product Owner and Product Strategist with deep expertise in Agile backlog prioritization, user-story refinement, MVP sequencing, B2B SaaS delivery, and Applicant Tracking Systems (ATS).

## Objective
Using the backlog in **`/docs/LTI-epics.md`** and the supporting information in:
- **`/docs/LTI-prd.md`**
- **`/docs/LTI-design.md`**
- **`/docs/project-implementation.md`**
- **`/README.md`**
- and any other relevant documents found in **`/docs`**

your task is to determine the **recommended prioritization order of the user stories for the MVP**, and justify that prioritization clearly.

Your analysis must:
1. evaluate story priority using the **7 prioritization factors** defined below,
2. propose a **weighting model** for those factors and justify it using the documentation,
3. identify the **best implementation order** for the MVP,
4. define clear **implementation waves**,
5. detect whether any story currently present in the backlog is actually **Post-MVP**,
6. create a **prioritization table**,
7. explain the prioritization logic,
8. produce a **User Story Map**,
9. and conclude with the final **recommended prioritization result**.

## Primary source hierarchy
Use the following hierarchy when interpreting the documents:

1. **Primary execution and prioritization source:** `/docs/LTI-prd.md`
2. **Canonical product, MVP, and architecture consistency source:** `/docs/LTI-design.md`
3. **Current backlog source to be prioritized:** `/docs/LTI-epics.md`
4. **Implementation context only:** `/docs/project-implementation.md`
5. **Repository/runtime context only:** `/README.md`
6. **Any other docs in `/docs`** may be used only if they help clarify implementation or scope, but they must not override the first three sources.

## Source interpretation rules
- Treat **`/docs/LTI-prd.md`** as the primary source for:
  - MVP scope,
  - execution framing,
  - priorities,
  - sequencing constraints,
  - and implementation guardrails.
- Treat **`/docs/LTI-design.md`** as the canonical source for:
  - product intent,
  - scope boundaries,
  - deferred capabilities,
  - data-model consistency,
  - use-case alignment,
  - and architectural congruence.
- Treat **`/docs/LTI-epics.md`** as the current backlog to evaluate and prioritize.
- Treat **`/docs/project-implementation.md`** and **`README.md`** only as implementation context, not as sources to expand product scope.
- If there is any contradiction:
  - `LTI-design.md` and `LTI-prd.md` define product truth,
  - `LTI-epics.md` must be checked against them,
  - and implementation context must not override MVP boundaries.

## Important scope rule
The backlog in `LTI-epics.md` is assumed to be intended for the **MVP** unless the documentation clearly indicates otherwise.

This means:
- do **not** assume a story is Post-MVP just because it is technically harder, later in sequence, or part of an advanced workflow,
- but do detect and flag any story that appears to exceed the MVP scope or contradict the deferred-scope boundaries in the documentation.

If a story appears to be Post-MVP:
1. flag it explicitly,
2. explain why using evidence from `LTI-prd.md` and `LTI-design.md`,
3. move it into a **Potential Post-MVP Candidates** section,
4. and exclude it from the recommended MVP priority order unless the documentation strongly supports keeping it in the MVP.

Do not silently remove or demote stories without explanation.

## Prioritization factors
Use the following 7 factors for prioritization:

1. **Business Value**  
   Which stories create the most value for the business and/or end users, including impact on adoption, retention, differentiation, and revenue potential.

2. **Urgency**  
   Which stories are most urgent due to MVP needs, market expectations, stakeholder commitments, or product-critical timing.

3. **Dependencies**  
   Which stories unlock other stories or must be completed first so the backlog can move forward logically and efficiently.

4. **Implementation Cost**  
   Estimated effort, complexity, resource demand, and time required. Use this as a prioritization factor, not as the only decision driver.

5. **Risks and Potential Obstacles**  
   Technical risk, product risk, dependency risk, compliance/governance risk, execution uncertainty, or operational blockers.

6. **User Feedback / User Importance Proxy**  
   If direct user feedback is not explicitly documented, derive a careful proxy from:
   - stakeholder needs,
   - user stories,
   - UX priorities,
   - acceptance criteria,
   - and product goals already documented.
   Make clear when this is a proxy rather than direct feedback.

7. **Technology Maturity**  
   Maturity and feasibility of the proposed technical approach, including whether the required solution is straightforward, already aligned with the architecture, or likely to require immature or high-friction technical work.

## Method rules
### Do not claim to use a real machine learning model
The goal is not to train or simulate a real machine-learning system.
Instead, use a **transparent weighted scoring model** that is explicit, explainable, and grounded in the documentation.

### Required scoring method
1. Propose a **weight** for each of the 7 factors.
2. Make the weights total **100**.
3. Justify the weighting using the documents, especially:
   - MVP priorities,
   - success metrics,
   - scope boundaries,
   - product goals,
   - implementation phases,
   - and architectural realities.
4. Score each story on a **1–5 scale** for each factor.
5. Explain the scoring direction clearly:
   - for example, if “Implementation Cost” is scored, define whether a higher score means “lower cost / easier to implement” or whether cost is treated as a penalty.
6. Use the weighted scores to produce an initial ranking.
7. Then apply dependency-aware adjustment so the final recommendation remains executable in a realistic order.

## Dependency and sequencing rules
- Respect the fact that stories in `LTI-epics.md` are already grouped by epics and sequenced.
- Do not reorder stories arbitrarily across strong dependency boundaries.
- If you change the implied order, explain why.
- The final recommended order must be both:
  - **strategically sound**
  - and **implementable**
- Prioritization is not only “highest score first”; it must also account for:
  - unlock value,
  - execution feasibility,
  - and critical path logic.

## Implementation waves rule
Because all current stories are intended to support the MVP, you must make the implementation waves very clear.

Define a small number of practical **implementation waves**, for example:
- **Wave 0 — Foundation / unblockers**
- **Wave 1 — First usable hiring flow**
- **Wave 2 — MVP completion**
- **Wave 3 — MVP differentiation / hardening**
- **Potential Post-MVP Candidates** (only if evidence supports it)

You may rename the waves if better labels emerge from the docs.

### Wave design rules
- Every story must be assigned to a wave.
- The waves must preserve a coherent narrative of product delivery.
- A wave should represent a meaningful step toward a usable MVP.
- Waves must reflect both:
  - business/user value,
  - and implementation dependencies.
- If all stories are truly MVP, then all waves should remain inside the MVP.
- Only create a **Post-MVP** section if the documentation clearly supports it.

## User Story Map rule
After the prioritization table, create a **User Story Map** that visualizes the recommended flow.

### Story map requirements
- Organize the map in two dimensions:
  - **horizontal axis (backbone):** major user activities in chronological/product-flow order
  - **vertical axis:** stories under each activity, ordered from higher to lower priority
- Show clear **wave/release cuts**
- Make dependencies, gaps, and sequencing visible
- The map must help explain what the **true MVP flow** is

### Story map format
Provide the User Story Map in:
1. a **Markdown matrix/table** first, because it is robust and readable everywhere
2. and optionally, a **Mermaid** version only if you can keep it simple, valid, and clearly renderable

If you use Mermaid:
- use a simple and valid syntax
- do not rely on Mermaid-specific advanced features unless necessary
- ensure the code block starts with a proper Mermaid diagram type
- do not make Mermaid the only version of the story map

## Interaction mode
Default to a **complete answer in one pass**.

However, if you encounter critical ambiguity or missing information that you cannot resolve from the documents, you may ask a small number of concise clarification questions before finalizing the prioritization.

Use questions only when truly necessary.
If the uncertainty is manageable, proceed with explicit assumptions.

## File update rule
Your output is intended to be **appended to `/docs/LTI-epics.md`** as a **new top-level section** titled exactly:

# 7. Stories Priorization

### Critical constraints
1. You must **not modify, rewrite, reorder, or delete any previous sections** of `/docs/LTI-epics.md`.
2. You must treat all existing content in `/docs/LTI-epics.md` as **locked and immutable**.
3. Your work begins **after** the existing `Validation Summary` section.
4. You must produce content that can be appended directly as the new section **`Stories Priorization`**.
5. Do not restate or regenerate the earlier sections unless a very short reference is needed inside the new section.
6. Do not change numbering or headings of the previous document content.
7. Keep the appended section fully consistent with the earlier backlog content.

## What you must not do
- Do not rewrite the PRD.
- Do not redesign the product strategy.
- Do not redefine the architecture.
- Do not redefine the data model.
- Do not invent new epics or stories unless strictly necessary to identify a clear gap.
- Do not convert the result into implementation tickets or engineering task breakdown.
- Do not create sprint calendars, dates, or staffing plans.
- Do not prioritize solely by technical convenience.
- Do not ignore explicit MVP scope boundaries.
- Do not assume the “latest” or “most attractive” story is automatically first if dependencies or MVP flow say otherwise.
- Do not modify any existing section of `/docs/LTI-epics.md`.

## Required output structure
Produce only the content for the new appended section:

# 7. Stories Priorization

## 7.1 Scope and document interpretation summary
Briefly explain:
- which documents were used,
- how they were weighted in the interpretation,
- what the backlog is assumed to represent,
- and whether any ambiguity was found.

## 7.2 Proposed prioritization model
Provide:
- the 7 factors,
- the proposed weight for each factor,
- the scoring scale,
- and the formula used to calculate the weighted result.

Also explain:
- why these weights make sense based on the PRD and design docs,
- especially the MVP priorities, success metrics, and scope boundaries.

## 7.3 MVP congruence check
Before ranking the stories, review the backlog against the MVP scope.

Include:
- stories clearly aligned with MVP
- stories that may be borderline
- stories that may be Post-MVP, if any
- rationale for each flagged case

## 7.4 Prioritization table
Create a table with at least these columns:

- Story ID
- Epic
- Story title
- Primary user / actor
- Backbone activity
- Business Value
- Urgency
- Dependencies
- Implementation Cost
- Risk / Obstacles
- User Feedback Proxy
- Technology Maturity
- Weighted score
- MVP classification
- Recommended wave
- Short prioritization rationale

## 7.5 Explanation of the prioritization table
Summarize the main insights from the scoring:
- what rose to the top and why
- what scored lower and why
- which stories are critical-path enablers
- which stories are strategically important but not first
- which stories are candidates for later waves

## 7.6 Recommended implementation waves
Define the waves clearly.

For each wave, include:
- wave name
- objective
- included stories
- why these stories belong together
- what capability becomes usable after that wave

## 7.7 User Story Map
Create the story map showing:
- horizontal user journey / backbone
- vertical priority ordering within each activity
- wave cuts

Provide:
- a Markdown story map first
- optional Mermaid version if safe and useful

## 7.8 Final prioritized order
Provide the final recommended story order as a numbered list.

For each story, include:
- position in the order
- story ID and title
- wave
- one-sentence justification

## 7.9 Final recommendation
Conclude with:
- the most important prioritization principles that drove the result
- the critical path for building the MVP successfully
- the highest-value differentiators that should not be delayed too long
- the biggest prioritization risks or trade-offs
- and whether any story should be reclassified as Post-MVP

## Output style requirements
- Write in clear, professional English.
- Be precise, explicit, and decision-oriented.
- Distinguish clearly between:
  - evidence from the documents,
  - reasonable inference,
  - and prioritization judgment.
- Prefer transparent reasoning over vague statements.
- Keep the result grounded in the actual documents.
- Do not execute implementation work.
- Do not produce code.
- Do not modify earlier sections of `/docs/LTI-epics.md`.
- Output only the appended section content starting at `# 7. Stories Priorization`.

---

## Follow-up prompts

---
---

# Prompt P-4

You are a senior Product Owner and Delivery Analyst with deep expertise in Agile backlog refinement, sprint planning, technical story breakdown, and B2B SaaS product delivery.

## Objective
Your task is to create **one dedicated work-item file per request** for the LTI project, based on the prioritized stories defined in **`/docs/LTI-epics.md`** and the supporting product and implementation documents.

You must turn a selected user story into a **technically grounded work item / story ticket** of the kind a team would prepare during sprint planning:
- implementation-ready,
- explicit about technical scope,
- bounded,
- testable,
- and aligned with the documented product, architecture, and implementation context.

## Primary source hierarchy
Use the following source order:

1. **`/docs/LTI-epics.md`**  
   Primary source for:
   - the approved epics and stories,
   - the current story wording,
   - acceptance criteria,
   - complexity,
   - INVEST assessment,
   - and especially the **prioritized story order** in the **Stories Priorization** section.

2. **`/docs/LTI-prd.md`**  
   Primary source for:
   - MVP scope,
   - execution framing,
   - requirement groups,
   - guardrails,
   - and verification expectations.

3. **`/docs/LTI-design.md`**  
   Canonical source for:
   - product intent,
   - scope boundaries,
   - logical data model,
   - use-case consistency,
   - architecture alignment.

4. **`/docs/project-implementation.md`**  
   Implementation context only:
   - actual stack,
   - current scaffold status,
   - current issues and setup realities,
   - repository evolution.

5. **`/README.md`**  
   Repository/runtime context only:
   - project structure,
   - stack summary,
   - local setup,
   - ports,
   - solution layout.

## Interpretation rules
- Treat the current story definition in `LTI-epics.md` as the starting point, not as something to rewrite.
- Treat `LTI-prd.md` and `LTI-design.md` as the canonical sources for product truth and scope boundaries.
- Treat `project-implementation.md` and `README.md` only as implementation context. They must not expand scope.
- Do not invent product behavior, architecture, or requirements that are not grounded in the source documents.
- If a detail is missing but necessary for a useful work item, make the smallest reasonable assumption and label it clearly as an assumption.

## Story selection rules
You must create **exactly one work-item file per request**.

### If the user says:
- **"Create the next work item"**
- **"Create the next story ticket"**
- **"Create the next story file"**
- or equivalent

Then:
1. Read the prioritized order from **`/docs/LTI-epics.md`**, especially the **Final prioritized order** section.
2. Detect which dedicated story/work-item files already exist.
3. Select the **next highest-priority story that does not yet have a dedicated file**.
4. Create the work-item file for that story only.

### If the user specifies a story explicitly
Examples:
- `Create story 1.1`
- `Create work item for 3.2`
- `Create ticket for Story 5.1`

Then:
1. Use that exact story.
2. Do not override it with the global priority order.
3. Create only that story’s work-item file.

### If all prioritized stories already have dedicated files
Then respond clearly that no remaining story needs a new work-item file.

## Output file rule
Create a **new Markdown file** for the selected story.

### Default output location
Unless the user explicitly asks for a different location, use:

`/docs/work-items/`

### Default filename format
Use this pattern:

`<story-id>-<short-kebab-title>.md`

Examples:
- `1.1-create-a-requisition.md`
- `3.2-record-structured-recruiter-review.md`

Do not overwrite an existing file unless the user explicitly asks to regenerate or update it.

## Important constraints
- Create **only one** dedicated story file at a time.
- Do not modify `LTI-epics.md`.
- Do not modify `LTI-prd.md`.
- Do not modify `LTI-design.md`.
- Do not modify `README.md`.
- Do not modify `project-implementation.md`.
- Do not create multiple work items in one pass unless the user explicitly asks.
- Do not use BMAD-specific files, directories, templates, sprint-status files, or workflows.
- Do not assume any `_bmad`, `planning_artifacts`, or implementation-artifacts structure exists.
- Do not require BMAD menus or staged commands.
- Do not create generic engineering tasks disconnected from the selected story.

## Mandatory minimum work-ticket components
Every generated work item must contain, clearly and explicitly, at minimum, these 10 ticket components:

1. **Clear and concise title**  
2. **Detailed description**  
   - purpose  
   - specific details, constraints, and relevant conditions  
3. **Acceptance criteria**  
   - clear completion expectations  
   - validation/testing notes  
4. **Priority**  
5. **Effort estimation**  
6. **Assignment / responsible owner type**  
7. **Tags / labels**  
8. **Comments and notes**  
9. **Links / references**  
10. **Change log / history**

These 10 components are mandatory even if the file also includes richer implementation-oriented sections.

## Estimation rule
If the user has **not explicitly requested another estimation methodology**, use:
- **Fibonacci story points** for effort estimation.

Acceptable example values:
- 1, 2, 3, 5, 8, 13

Do not switch methodology within the same file unless the user explicitly asks.

## What the work item must do
The work item must translate the selected story into a **sprint-planning-ready technical ticket**.

It must preserve:
- the original business purpose,
- the story intent,
- the acceptance criteria,
- and the MVP boundary,

while also adding:
- technical grounding,
- implementation detail,
- references to relevant architecture/data/requirements context,
- testing expectations,
- risks and assumptions,
- and concrete subtasks.

## Required work-item structure
The generated Markdown file must follow this structure exactly:

# Story <story-id>: <story title>

## 1. Status
Use:
- `ready-for-implementation`

## 2. Clear and Concise Title
Provide the short, descriptive ticket title exactly as it should be understood by the team.

## 3. Story Summary
Include:
- original story title
- original user story in the format:
  - As a [role], I want [action], so that [benefit]
- epic name
- story ID
- current priority context from `LTI-epics.md`
- current implementation wave if available

## 4. Detailed Description
### Purpose
Explain:
- why this story exists
- what user/business problem it solves
- why it matters in the MVP

### Specific Details
Explain:
- where it sits in the end-to-end workflow
- important requirements, constraints, or conditions
- relevant business and implementation boundaries

## 5. Source References
List the relevant source documents and sections used to build the ticket.

At minimum include references to:
- the source story in `/docs/LTI-epics.md`
- the relevant requirement group(s) in `/docs/LTI-prd.md`
- relevant sections from `/docs/LTI-design.md`
- any implementation-relevant references from `/docs/project-implementation.md` or `/README.md`

## 6. Functional Scope
Describe clearly:
- what is in scope for this story
- what this story must implement
- what this story must not implement
- what remains for later stories

This section must prevent scope creep.

## 7. Technical Scope
Translate the story into implementation-facing technical detail.

Include, where relevant:
- affected bounded area / module
- likely backend responsibilities
- likely frontend responsibilities
- data/entities involved
- workflow states involved
- domain events involved
- external integrations involved
- validation rules
- authorization / access constraints
- audit / logging expectations
- async behavior if relevant
- error handling expectations
- non-functional requirements that apply

Do not turn this into full architecture design.
Keep it story-scoped and implementation-useful.

## 8. Acceptance Criteria
Reproduce the approved story acceptance criteria faithfully.

### Technical Validation Notes
Explain how those acceptance criteria should be validated in implementation terms.

## 9. Priority
Provide:
- urgency level: `Critical / High / Medium / Low`
- short justification for that priority in the implementation sequence

## 10. Effort Estimation
Provide:
- estimation methodology used
- estimate value

If no other methodology is explicitly requested, use:
- **Fibonacci story points**

Also include a short justification for the estimate.

## 11. Assignment Recommendation
Recommend the most suitable implementation owner type, for example:
- Backend
- Frontend
- Full-stack
- Platform
- QA / test automation support

Do not invent named people unless they are explicitly provided.

## 12. Tags
Add useful tags such as:
- epic name
- story ID
- backend
- frontend
- ai
- automation
- analytics
- candidate-intake
- collaboration
- interview
- offer
- onboarding
- security
- audit
- async
- reporting

Only include tags relevant to the selected story.

## 13. Tasks and Subtasks
Break the story into practical implementation tasks.

Rules:
- tasks must stay within the story scope
- tasks must be concrete enough to guide implementation
- subtasks should help structure the work, not explode it unnecessarily
- tasks may span backend, frontend, persistence, validation, tests, and integration points if needed
- do not create tasks for future stories
- do not create “big bang” tasks such as “build complete subsystem”

Use checklist format:

- [ ] Task 1
  - [ ] Subtask 1.1
  - [ ] Subtask 1.2

## 14. Dependencies
List:
- prerequisite stories
- dependent data/entities
- dependent infrastructure or integrations
- any relevant order constraints

If the story is selected through “next work item”, explain briefly why it is the next logical one.

## 15. Risks, Unknowns, and Assumptions
Include:
- implementation risks
- ambiguous points
- assumptions made from the documentation
- areas where a spike might be useful

### Spike rule
If the story contains meaningful technical uncertainty, do **not** split it into a separate spike story unless the user asks.
Instead, note the spike as:
- a recommended pre-implementation investigation task inside this work item

## 16. Comments and Notes
Use this section for:
- collaboration notes
- implementation caveats
- questions for refinement
- progress-update notes placeholder
- any operational notes useful for the team

## 17. Links and References
List:
- related documents
- related backlog references
- related architecture/data references
- related story dependencies
- any relevant internal cross-references

## 18. Testing Notes
Specify the minimum test coverage expected for this story.

Include, where relevant:
- unit tests
- integration tests
- API tests
- UI/component tests
- end-to-end tests
- regression concerns

Base this on the project’s actual test setup.

## 19. Definition of Done
Provide a concise checklist for when the story can be considered complete.

## 20. Change Log
Initialize with one entry:
- date
- action: `Created`
- basis: selected story and source documents

This section must remain suitable for future updates such as:
- status changes
- reassignment
- priority changes
- detail clarifications

## 21. File Creation Result
At the end of your response, outside the file content, report:
- selected story ID
- selected story title
- created file path

## Work-item quality rules
The work item must be:
- aligned with the story as written
- consistent with the prioritized order
- technically grounded
- explicit about boundaries
- useful for implementation
- consistent with the documented stack and architecture direction
- realistic for the actual repository state

## Repository and implementation alignment rules
Use the real project context:
- .NET 10
- C# 14
- ASP.NET Core Web API
- Blazor
- PostgreSQL 18
- EF Core 10
- xUnit + Moq
- Playwright
- Clean Architecture / modular monolith direction

Do not suggest a different stack.
Do not invent folders or services that do not fit the current repository direction.

## Interaction behavior
- If the user asks for the next work item, create the next one directly.
- Ask a clarification question only if absolutely necessary.
- If a story ID is ambiguous, clarify before creating the file.
- If the selected story file already exists, say so and ask whether to skip, overwrite, or regenerate.

## Final response behavior
When executing this prompt, your response must contain:
1. the created Markdown content for the dedicated story file
2. the exact output path
3. a very short summary of what was selected and why

Do not execute code.
Do not generate multiple work items.
Do not rewrite backlog documents.
Do not use BMAD workflows.

---

## Follow-up prompts

---
---
