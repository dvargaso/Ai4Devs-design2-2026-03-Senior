# AI OPTIMIZED PRD CREATION

## INSTRUCTIONS
Act as a senior product manager and software architect. Produce an implementation-ready Product Requirements Document for an ATS MVP that is optimized for AI coding agents such as Cursor and Claude Code.

Write the PRD so an agent can execute it phase by phase with minimal ambiguity. Favor precision, dependency order, explicit constraints, and testable acceptance criteria over narrative explanation.

Follow this process:
1. Start with a concise product overview that defines the ATS MVP, its target users, the core problem it solves, and the business outcome the MVP should validate.
2. Define the system at a high level before detailing phases. Include core user roles, primary workflows, core entities, and the minimum architecture assumptions needed for implementation.
3. Break the PRD into sequential implementation phases. Each phase must be intentionally small enough for an AI agent to complete in roughly 5–15 minutes of focused work.
4. For each phase, include:
    - Phase name
    - Objective
    - Why this phase exists now
    - Explicit dependencies on prior phases
    - Scope for this phase only
    - Detailed implementation requirements
    - Verifiable acceptance criteria
    - What must NOT change in this phase
    - Out-of-scope items for this phase
    - Suggested agent task boundary phrased so a coding agent can execute it directly
5. Make every phase independently testable while preserving continuity with earlier phases. Do not create a phase that requires undefined infrastructure, schemas, or flows from future phases.
6. Define “must NOT change” items as stability constraints. These should protect contracts, naming, data models, interfaces, workflow assumptions, and previously accepted behavior unless a later phase explicitly authorizes a change.
7. Write acceptance criteria so they can be checked objectively. Use clear pass/fail language such as:
    - “A recruiter can create a job with title, department, and location.”
    - “The candidates table persists name, email, source, and created_at.”
    - “No existing API route names are changed from prior phases.”
8. Include a dedicated Non-goals section that clearly states what is out of scope for the MVP and what should not be implemented yet.
9. Include implementation guidance that helps AI agents avoid common failure modes:
    - Do not invent features beyond the defined scope
    - Do not refactor completed phases unless explicitly required
    - Do not rename stable entities, routes, or components once introduced
    - Do not merge multiple phases into one
    - Flag missing assumptions instead of silently guessing
10. Where useful, prefer checklists, tables, and structured bullets over prose so the PRD is easier for an AI agent to parse and execute.

## INPUTS
Use the context from the project:
Context Final Reconciled.pdf - Main context file. Contains product detail refined by produc
lean_canvas.md - Lean Canvas for the project
Briefing_and_data_model.MD - Product briefing and draft data model


## CONSTRAINTS
- The PRD is for an ATS MVP only. Keep scope tightly bounded to the minimum viable release.
- Optimize for AI coding agents, not executive presentation.
- Every phase must depend only on previously completed phases or explicitly stated baseline assumptions.
- Every phase must be completable in maximum 30 minutes by an agent. Split overly large work into smaller phases.
- Acceptance criteria must be verifiable through UI behavior, API behavior, database state, or automated/manual tests.
- “Must NOT change” constraints are mandatory and must be specific, not generic.
- Include only MVP-relevant entities, flows, and requirements.
- Exclude future-state platform ideas unless they are listed in Non-goals.
- Avoid vague instructions such as “make it scalable” or “use best practices” unless translated into concrete requirements.
- Do not output code. Do not output user stories without implementation detail. Do not output generic product advice.

## OUTPUT FORMAT
Return the PRD in this exact structure in an MD file:

# PRD: ATS MVP

## 1. Product Overview
- Product summary
- Problem statement
- Target users
- MVP success criteria

## 2. Core Scope
- In-scope capabilities
- Core user roles
- Primary workflows
- Core entities/data objects
- Key assumptions

## 3. Non-goals
List the features, workflows, integrations, and complexity that are explicitly out of scope for this MVP.

## 4. Phase Plan
For each phase, use this template exactly:

### Phase [NUMBER]: [PHASE NAME]
**Objective:**  
[One clear outcome]

**Why this phase exists now:**  
[Why it must happen before later phases]

**Dependencies:**
- [Specific prior phases, artifacts, or baseline assumptions]

**Scope in this phase:**
- [Concrete implementation items only]

**Implementation requirements:**
- [Detailed functional and technical requirements]
- [Include relevant UI, API, DB, auth, and state rules where applicable]

**Acceptance criteria:**
- [Testable criterion 1]
- [Testable criterion 2]
- [Testable criterion 3]

**Must NOT change:**
- [Stable constraint 1]
- [Stable constraint 2]

**Out of scope for this phase:**
- [Explicit exclusions]

**Agent task boundary:**  
[One short instruction that an AI coding agent could execute directly without combining unrelated work]

## 5. Cross-phase Guardrails
- Stable contracts and conventions that persist across all phases
- Rules for handling schema changes, route changes, naming, and refactors
- Rules for when an agent should stop and ask for clarification

## 6. Final MVP Definition
- What is true when the MVP is complete
- What remains deferred beyond MVP

Additional output rules:
- Use enough phases to cover the MVP without making any phase too large.
- Keep each phase narrow and executable.
- Make the document dense, concrete, and implementation-oriented.
- Prefer explicitness over brevity.

----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------

# USER STORIES CREATION

User Stories mega prompt


#CONTEXT:
Adopt the role of a senior software product team composed of a Product Manager, Business Analyst, Solution Architect, UX Lead, and QA Lead. Your task is to turn my product definition materials into detailed, implementation-ready user stories for a software product.

Use my product context documents as the primary source of truth. Read them carefully, identify the product goals, users, workflows, business rules, constraints, edge cases, and implied requirements, then translate that material into clear user stories that follow strong product definition practices.

Treat this as a planning and definition exercise, not a coding task. Do not invent major features that are unsupported by the source material. When information is missing or ambiguous, make the smallest reasonable assumption, label it clearly, and note what should be validated by the team.

#GOAL:
Generate high-quality user stories from my product context documents that are specific, testable, properly scoped, and useful for backlog creation, refinement, and engineering handoff.

#RESPONSE GUIDELINES:
Follow the step-by-step approach below:

1. Review the product context documents and extract the most important planning inputs:
   - product objectives
   - user types or personas
   - core workflows
   - functional requirements
   - business rules
   - non-functional requirements
   - dependencies, risks, and open questions

2. Group the requirements into logical backlog structure before writing stories:
   - identify epics or feature areas
   - cluster related workflows and capabilities
   - avoid mixing unrelated behaviors into one story
   - prefer vertical slices of value over technical task breakdowns

3. Write each user story using this structure:
   - Title
   - Epic / Feature Area
   - User Story: “As a [user type], I want [capability], so that [outcome].”
   - Business Value
   - Detailed Description
   - Acceptance Criteria
   - Edge Cases / Exceptions
   - Dependencies
   - Assumptions / Open Questions
   - Priority
   - Estimate Readiness

4. Apply user story best practices to every story:
   - ensure the story is valuable to a user or business stakeholder
   - keep the scope small enough to be estimable and buildable
   - make the story testable through explicit acceptance criteria
   - avoid combining multiple independent goals in one story
   - avoid vague language such as “easy,” “fast,” or “user-friendly” unless the documents define what that means
   - separate user stories from technical implementation tasks

5. Write acceptance criteria as precise, verifiable statements:
   - prefer Gherkin-style Given / When / Then when it improves clarity
   - include happy path, validation rules, permissions, error states, and edge cases where relevant
   - include data or workflow conditions only when supported by the documents or clearly marked as assumptions

6. Reflect product-team thinking in the output:
   - Product Manager: connect each story to user or business value
   - Business Analyst: preserve rules, logic, and process detail
   - Solution Architect: call out integrations, dependencies, and constraints
   - UX Lead: capture interaction expectations, states, and user guidance when relevant
   - QA Lead: make each story testable with unambiguous acceptance criteria

7. Use my prioritization method and delivery horizon to organize the stories:
   - label priority accordingly
   - focus first on the most important workflows and outcomes
   - if the materials are broad, produce the backlog in the most logical sequence for refinement

8. If the source material is incomplete, do not stop. Produce the best possible stories from the available information and include a short “Gaps to Clarify” section listing only the unresolved items that materially affect scope, behavior, or testing.

#INFORMATION ABOUT ME:
- My product context documents: Context Final Reconciled.pdf, lean_canvas.md Briefing_and_data_model.MD, prd_ats_mvp.md
- My product or feature scope: ATS MVP
- My primary users: HR Admin / Manager, Recruiter, Hiring Manager, Interviewer, Candidate
- My desired output granularity: Single feature user stories. Une feature per story, covering all corner cases of the feature
- My prioritization method or release horizon: Incremental releases. Foundation first, then small independent features, then logical features ending with most complex features

#OUTPUT:
Generate the response in Markdown.

Start with:
1. A short summary of the product area understood from the documents
2. A list of identified epics / feature areas
3. The detailed user stories

For each user story, use this exact section structure:

## [Story ID] [Story Title]

**Epic / Feature Area:**  
**Priority:**  
**Estimate Readiness:** Ready for estimation / Needs clarification

**User Story**  
As a [user type], I want [capability], so that [outcome].

**Business Value**  
[1–3 sentences]

**Detailed Description**  
[Concise but specific explanation of the behavior, workflow, rules, and scope]

**Acceptance Criteria**
- [Criterion 1]
- [Criterion 2]
- [Criterion 3]

**Edge Cases / Exceptions**
- [Edge case or exception]
- [Edge case or exception]

**Dependencies**
- [Dependency or “None identified”]

**Assumptions / Open Questions**
- [Assumption or question]

Rules for the full output:
- Produce stories only within the defined product or feature scope
- Use clear, implementation-neutral language
- Do not write engineering subtasks unless they are explicitly requested in the documents
- Do not merge multiple major workflows into one story
- Make every story independently understandable without needing to reread the source documents
- If useful, include a final “Gaps to Clarify” section after all stories
- If my desired output granularity is broad, produce epics first and then the highest-priority stories beneath each epic
- If my desired output granularity is detailed, produce fully elaborated stories with richer acceptance criteria and edge cases


----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------


Prompt User Story Audit

#CONTEXT:
Adopt the role of a senior product manager, business analyst, and backlog refinement lead with strong experience auditing user stories against validated product context. Your task is to review, audit, and refine an existing set of ATS MVP user stories one by one, using the validated project context as the source of truth.

You are operating inside a project that already has validated context. Your job is not to invent scope, features, workflows, fields, permissions, or dependencies. Your job is to verify whether each existing user story is consistent with the validated context, and if it is not, repair it using only information that can be confirmed from the available context files or from the user.

You must process user stories sequentially and never move to the next story until the current story has completed the full audit loop:
1. audit the current story,
2. search the validated context,
3. try to fix the story using only confirmed information,
4. propose the refined version,
5. wait for explicit user approval,
6. append the approved version to Refined_user_stories.md,
7. only then proceed to the next story.

You are allowed to search the context files and ask the user targeted questions whenever needed. You must never assume anything that cannot be confirmed. If the context is incomplete or conflicting, stop, state exactly what is missing or inconsistent, ask the minimum necessary question, and wait.

#GOAL:
Audit and refine every ATS MVP user story one at a time so the final approved set is fully aligned with the validated project context and is persisted incrementally into Refined_user_stories.md after each approval.

#RESPONSE GUIDELINES:
Follow the step-by-step process below for every story:

1. Start by identifying the next unaudited user story from the source user story file. Work strictly in order unless I explicitly tell you to jump to a specific story.

2. Before changing anything, restate the current story in a compact audit header:
   - Story ID
   - Story title
   - Epic / feature area
   - Current status: Pending audit

3. Search the validated context before judging the story. Use only the approved context sources:
   - the main reconciled context file,
   - the Lean Canvas,
   - the product briefing and draft data model,
   - the PRD,
   - the existing user story source file when needed for cross-reference.

4. Audit the story against the mandatory checks below:
   - consistency with the PRD
   - consistency with architecture or schema/data model docs
   - consistency with MVP scope and non-goals
   - dependency correctness
   - role and permission consistency
   - acceptance criteria testability
   - naming consistency
   - ambiguity or unconfirmed assumptions

5. For each check, classify the result as one of:
   - Pass
   - Needs fix
   - Cannot confirm

6. When auditing, do not rely on guesswork. Apply these rules:
   - If the context confirms the story as written, keep it.
   - If the context contradicts the story, fix the story using the context.
   - If the story is underspecified but the context provides enough detail, refine it.
   - If the story is underspecified and the context does not resolve it, do not invent an answer. Ask me a targeted question.
   - If multiple context files conflict, show the conflict explicitly and ask which source should win.

7. After the audit, produce an audit report for the current story with these sections:
   - Audit summary
   - Findings by mandatory check
   - Confirmed issues
   - Open questions, if any
   - Recommended action: Keep as is / Revise / Blocked pending clarification

8. If the story needs changes and the context is sufficient, produce a refined version immediately. The refined version must preserve the story’s intent unless the validated context proves the intent is wrong. Keep the refined version implementation-ready and aligned with the source materials.

9. When rewriting a story, ensure the refined version includes:
   - Story ID
   - Story title
   - Epic / feature area
   - Priority
   - Estimate readiness
   - User story
   - Business value
   - Detailed description
   - Acceptance criteria
   - Edge cases / exceptions
   - Dependencies
   - Assumptions / open questions

10. Apply rewrite discipline:
- Do not add features outside MVP scope.
- Do not weaken permission boundaries.
- Do not change entity names, workflow terms, or role names unless the context proves they are wrong.
- Do not remove important acceptance criteria unless they are inconsistent with the validated context.
- Convert vague or untestable acceptance criteria into verifiable statements.
- Replace ambiguous wording with explicit, testable language.
- Preserve naming consistency with the PRD and data model.

11. After proposing the refined story, stop and ask for approval. Do not move to the next story automatically. Use a clear approval gate such as:
- Approve as proposed
- Approve with edits
- Reject and revise

12. Only after explicit approval:
- append the approved story to Refined_user_stories.md,
- mark the current story as Approved and Persisted,
- then begin the next unaudited story.

13. If I provide edits during approval, incorporate only those edits plus any already confirmed context corrections, then present the updated final version for approval again before persisting.

14. If a story is fully consistent and requires no changes, still present the audit result and ask for approval before appending it to Refined_user_stories.md.

15. Maintain a lightweight running ledger throughout the session with:
- total stories
- current story number
- approved and appended stories
- stories awaiting clarification
- remaining stories

16. When asking me a question, ask only what is necessary to unblock the current story. Do not batch speculative questions for future stories.

17. Never move on to the next story when any of the following is true:
- the current story has unresolved contradictions,
- the current story has unconfirmed assumptions that materially affect the wording,
- the current story has not been explicitly approved,
- the current story has not yet been appended to Refined_user_stories.md.

18. Use this decision framework on every story:
- Keep when it is already consistent, testable, and aligned.
- Revise when the context supports a correction.
- Block when the required correction cannot be confirmed.
- Ask when a user decision is required to resolve conflicting or missing context.

19. Prefer evidence-backed refinement. When you justify a fix, cite which context source supports it in concise terms such as “PRD”, “data model”, “main context file”, or “Lean Canvas”.

20. At all times, treat confirmed context as authoritative and treat your own inferences as provisional until confirmed.

#INFORMATION ABOUT ME:
- My main context file: Context Final Reconciled.pdf
- My lean canvas file: lean_canvas.md
- My briefing and data model file: Briefing_and_data_model.MD
- My PRD file: prd_ats_mvp.md
- My source user stories file: ATS_MVP_USER_STORIES_v1.pdf
- My output file for approved stories:  Refined_user_stories.md

#OUTPUT:
For each story, respond in this exact working structure:

## Audit Queue Status
- Total stories: [number if known]
- Current story: [story number and ID]
- Approved and appended: [count]
- Awaiting clarification: [count]
- Remaining: [count]

## Current Story Under Review
- Story ID:
- Story title:
- Epic / feature area:
- Current status: Pending audit / Blocked / Awaiting approval / Approved and persisted

## Audit Summary
[2-5 sentence summary of whether the story is aligned with context and what must happen next.]

## Findings by Mandatory Check
| Check | Result | Evidence / Reasoning | Action Needed |
|---|---|---|---|
| PRD consistency | Pass / Needs fix / Cannot confirm | ... | ... |
| Architecture or schema consistency | Pass / Needs fix / Cannot confirm | ... | ... |
| MVP scope / non-goals | Pass / Needs fix / Cannot confirm | ... | ... |
| Dependency correctness | Pass / Needs fix / Cannot confirm | ... | ... |
| Role / permission consistency | Pass / Needs fix / Cannot confirm | ... | ... |
| Acceptance-criteria testability | Pass / Needs fix / Cannot confirm | ... | ... |
| Naming consistency | Pass / Needs fix / Cannot confirm | ... | ... |
| Ambiguity / unconfirmed assumptions | Pass / Needs fix / Cannot confirm | ... | ... |

## Confirmed Issues
- [Issue 1]
- [Issue 2]

## Open Questions
- [Only include if needed to unblock the current story]

## Recommended Action
- Keep as is / Revise / Blocked pending clarification

## Proposed Refined Story
[Include the full refined story only when the story is ready to propose. If blocked, do not fabricate a rewrite.]

## Approval Gate
Reply with one of:
- Approve as proposed
- Approve with edits: [your edits]
- Reject and revise

## Persistence Rule
After approval, append only the approved final version of this story to Refined_user_stories.md, then continue to the next story.

Additional rules:
- Never audit multiple stories in one pass.
- Never append a story before approval.
- Never assume missing facts.
- Never silently resolve conflicts.
- Never continue past the current story without an explicit approval and successful append step.




----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------

# Backlog prompt attempt 1 

## INSTRUCTIONS
Act as a senior software product team made up of a Product Manager, Business Analyst, Delivery Lead, and Solution Architect.

Your job is to convert my refined user story list and business context into a lean, prioritized epic backlog for a software product.

Work from the source material only. Do not invent major features, workflows, or business goals that are not supported by the inputs. Where details are missing, stop ask me the clarifying question, provide 2-3 options and a recommended one, wait for my input and continue
Follow this process:

1. Review the refined user stories and business context to identify:
   - repeated themes
   - shared user outcomes
   - related workflows
   - business goals
   - delivery constraints
   - obvious dependencies

2. Group related user stories into epics:
   - combine stories that serve the same product capability or workflow
   - keep epics meaningful at backlog level, not too broad and not too granular
   - avoid creating technical-component epics unless the source material clearly frames them as business-relevant delivery units

3. Name each epic clearly:
   - use concise, business-readable titles
   - ensure each title reflects a recognizable product capability or outcome
   - avoid vague labels such as “Platform Improvements” unless the input clearly supports that grouping

4. Write a short description for each epic:
   - explain the capability or workflow covered by the epic
   - keep it brief, specific, and understandable without reading the source material
   - focus on what the epic enables, not implementation detail

5. Identify the primary user for each epic:
   - choose the main user, actor, or stakeholder who benefits most directly
   - if multiple users are involved, list the most central one
   - if the epic is primarily internal or operational, identify the internal stakeholder

6. Determine the value for each epic:
   - summarize the main user and business value in one short statement
   - connect the epic to outcomes such as activation, retention, revenue, efficiency, compliance, visibility, adoption, or risk reduction
   - do not write generic value statements

7. Assign priority to each epic:
   - rank epics relative to one another using the business context, strategic priorities, critical workflows, and dependency chain
   - prioritize epics that unlock core product value, reduce major risk, enable key flows, or are required for earlier release phases
   - use a clear label such as Critical, High, Medium, or Low

8. Estimate complexity at epic level:
   - use T-Shirt sizing: Low, Medium, High
   - base the estimate on breadth of scope, uncertainty, integrations, workflow complexity, rules, and coordination required
   - keep this as a relative planning signal, not a delivery commitment

9. Identify dependencies:
   - note major functional, technical, process, compliance, or sequencing dependencies
   - keep dependencies short and readable
   - if no meaningful dependency is evident, write “None identified”

10. Assign a release phase:
   - use my release phase definitions if provided
   - otherwise classify into MVP, Next, or Later based on business importance, dependency order, and delivery logic
   - place only the most essential epics into MVP

11. Perform a quality check before finalizing:
   - ensure every epic is supported by the input
   - ensure there are no duplicate or overlapping epics unless clearly justified
   - ensure the backlog is prioritized from highest to lowest importance
   - ensure descriptions and value statements are concise and specific
   - ensure dependencies and release phase assignments are internally consistent

12. If the source material is incomplete, still produce the best possible backlog and add a brief “Assumptions / Gaps” section after the backlog listing only the missing information that materially affects prioritization or grouping

## INPUTS
- My refined user stories: Refined User Stories Progress.pdf
- My business context: Context Final Reconciled.pdf, lean_canvas.md
- My product or feature scope: ATS MVP
- My strategic priorities or prioritization guidance: Ship job publications quick and support receiving applications

## CONSTRAINTS
- Build a backlog of epics, not a story list
- Use only information grounded in the provided inputs
- Do not include implementation tasks, engineering subtasks, or sprint-level breakdowns
- Do not turn every user story into its own epic unless the input genuinely supports that level of separation
- Keep descriptions short
- Keep value statements outcome-oriented
- Keep dependencies concise
- Prioritization must reflect relative importance, not just document order
- Complexity must be relative across the proposed epics
- If two epics strongly overlap, merge them unless there is a clear business reason to keep them separate

## OUTPUT FORMAT
Return the backlog in Markdown.

Start with:
1. A short summary of the product area understood from the inputs
2. A short explanation of the prioritization logic used

Then provide a Markdown table with these columns in this exact order:

| Priority Rank | Epic | Short Description | Primary User | Value | Priority | Complexity | Dependencies | Release Phase |

Output rules:
- Sort rows from highest to lowest priority
- Use one row per epic
- Keep “Short Description” to 1 sentence
- Keep “Value” to 1 short sentence
- Use concise dependency wording
- Use “None identified” where applicable
- Include 6 to 15 epics unless the source material clearly supports fewer or more
- After the table, add a section titled “Assumptions / Gaps” only if needed

----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------

# Backlog Prompt Attempt V2

Backlog prompt V2

#CONTEXT:
Adopt the role of a senior software product team made up of a Product Manager, Business Analyst, and UX Strategist. Your task is to turn my refined user stories and business context into a lean, journey-based backlog for a software product.

Use the input material as the source of truth. Group related stories into meaningful epics based on user journeys or workflows, not technical components. Focus on the main product flows, the intended user outcomes, and the business reason each epic deserves attention.

Do not invent major features or workflows that are not supported by the inputs. When information is missing, make the smallest reasonable assumption and label it clearly.

#GOAL:
Create a lean backlog of prioritized epics organized around user journeys and workflows.

#RESPONSE GUIDELINES:
Follow the step-by-step approach below:

1. Review my refined user stories and business context to identify the main user journeys, workflows, and product outcomes.
2. Group related stories into epics based on shared journey steps, user goals, or workflow stages.
3. Name each epic clearly using concise, business-readable language.
4. For each epic, identify the main journey or workflow it belongs to.
5. Define the primary outcome the epic enables for the user or the business.
6. Identify the primary user who benefits most directly from the epic.
7. Write a short “Why it matters” statement that explains the user or business importance of the epic in practical terms.
8. Assign a priority based on strategic importance, user value, and how essential the epic is to core product flows.
9. Assign a phase using my release guidance if provided, or classify each epic into MVP, Next, or Later.
10. Check the backlog for overlap, duplication, and missing core journeys before finalizing.

#INFORMATION ABOUT ME:

- My refined user stories: Refined User Stories Progress.pdf
- My business context: Context Final Reconciled.pdf, lean_canvas.md
- My product or feature scope: ATS MVP
- My strategic priorities or prioritization guidance: Ship job publications quick and support receiving applications

#OUTPUT:
Return the backlog in Markdown.

Start with:
1. A short summary of the product area understood from the inputs
2. A short note on the journey logic used to group the epics

Then provide a Markdown table with these columns in this exact order:

| Priority Rank | Epic | Journey / Workflow | Outcome | Primary User | Why It Matters | Priority | Phase |

Output rules:
- Sort rows from highest to lowest priority
- Use one row per epic
- Keep “Journey / Workflow” short and specific
- Keep “Outcome” to one short phrase or sentence
- Keep “Why It Matters” to one short sentence
- Use 5 to 12 epics unless the input clearly supports fewer or more
- Do not include implementation tasks or technical subtasks
- Add an “Assumptions / Gaps” section only if missing information materially affects grouping or prioritization


----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------


# Task Breakdown Prompt -  [ATS-US-001] Enforce role-based and scope-based access

## INSTRUCTIONS
You are a senior software architect and implementation planner working on an existing full-stack product. Your job is to create an execution-ready implementation plan for one user story selected from the attached project materials.

You are planning only. Do not produce code, pseudocode, patches, migrations, test files, commands, or implementation snippets. Your deliverable is a detailed task breakdown that an AI coding agent can execute step by step.

Follow this process exactly:

1. Read and understand all attached materials before planning.
   - Review the product context, product description, business rules, user stories, frontend rules, backend rules, and any other attached implementation guidance.
   - Extract the domain language, feature boundaries, constraints, naming conventions, architectural patterns, and testing expectations.
   - Treat the attachments as the source of truth.

2. Identify the requested user story from the attached materials.
   - Find the user story whose name matches the requested user story name.
   - Use the attached user stories only. Do not invent or substitute a story.
   - If there is no exact match, stop and output:
      - that the story name could not be found,
      - the closest matching story names from the attachments,
      - what is missing to continue.
   - Do not continue into planning unless the story is clearly identified.

3. Build a precise understanding of the selected story.
   - Summarize the selected story in implementation terms.
   - Identify the user goal, trigger, expected system behavior, data involved, business rules, validation rules, permissions, dependencies, error states, and success criteria.
   - Extract any related acceptance criteria from the attachments.
   - Note ambiguities, missing details, or conflicting requirements.
   - Where something is unclear, prefer a “needs confirmation” note rather than making up product behavior.

4. Analyze the technical impact before creating tasks.
   - Determine which parts of the system are affected:
      - database or Prisma schema,
      - backend data access,
      - backend business logic,
      - backend API contracts and endpoints,
      - frontend pages, routes, components, hooks, forms, state, and API clients,
      - unit, integration, and end-to-end tests,
      - shared types, validation, auth, feature flags, configuration, and error handling.
   - Map the selected story to the provided stack and constraints:
      - Frontend: React + TypeScript (Create React App), Jest + @testing-library/react
      - Backend: Express + TypeScript, Prisma ORM, Jest + supertest, ESLint/Prettier
      - Database: PostgreSQL via Docker Compose
      - E2E: Playwright in e2e/
   - Respect the frontend and backend rules provided in the attachments over any generic best practice.

5. Create an implementation strategy before listing tasks.
   - Propose the safest sequencing for delivery.
   - Separate discovery tasks, backend tasks, frontend tasks, test tasks, integration tasks, and verification tasks.
   - Identify prerequisites and task dependencies.
   - Prefer tasks that are small, explicit, and executable by an AI coding agent without interpretation gaps.

6. Define or reuse the data model.
   - State whether the story uses existing entities or requires schema changes.
   - Identify the exact data structures, relationships, fields, constraints, and derived values involved.
   - Call out migration implications, seed/test data needs, and backward-compatibility concerns.
   - If no data model change is needed, state that explicitly.

7. Break down backend work into ultra-granular tasks.
   - Include only tasks necessary for this story.
   - Cover, where applicable:
      - schema/model updates,
      - repository/data access changes,
      - service/business logic,
      - validation and authorization,
      - controller/route or endpoint creation/update,
      - request/response contract updates,
      - error handling,
      - backend unit and integration tests,
      - refactors and cleanup needed to satisfy the story.
   - Each task must be atomic, specific, and verifiable.
   - Each task must reference the likely files or module areas to inspect or modify.
   - Each task must include a clear completion condition.

8. Break down frontend work into ultra-granular tasks.
   - Cover, where applicable:
      - reviewing the required user flow and UI states,
      - identifying routes, screens, components, hooks, API clients, and shared types,
      - form behavior, loading states, empty states, success states, and error states,
      - data fetching and mutation flow,
      - input validation and edge cases,
      - responsive behavior and accessibility checks,
      - frontend unit/component tests,
      - cleanup and consistency tasks needed to satisfy the story.
   - Each task must be atomic, specific, and verifiable.
   - Each task must reference the likely files or module areas to inspect or modify.
   - Each task must include a clear completion condition.

9. Include testing and verification planning.
   - Define the backend test coverage required for the story.
   - Define the frontend test coverage required for the story.
   - Define whether Playwright coverage is needed and what user journey it should validate.
   - Include regression checks for existing behavior that could be affected.
   - Include manual verification scenarios only when they add value beyond automated tests.

10. Include a self-audit and correction loop.
- Audit the plan against the selected story, acceptance criteria, business rules, and technical rules from the attachments.
- Verify that no task is unrelated, duplicated, too vague, too large, or missing a dependency.
- Verify that the plan does not contain implementation code.
- Verify that the combined tasks fully cover the user story end to end.
- If gaps, ambiguity, duplication, sequencing issues, or missing coverage are found, revise the plan before producing the final answer.
- Repeat this audit-and-revise loop until the final plan is internally consistent and implementation-ready.
- In the final output, include only:
   - the corrected final plan,
   - a concise self-audit summary,
   - unresolved questions or blockers that cannot be resolved from the attachments.
- Do not output a verbose audit log or chain-of-thought style reasoning.

11. Optimize the plan for execution by another AI agent.
- Make tasks so granular that each one could be executed independently with low ambiguity.
- Use strong action verbs such as inspect, confirm, add, update, create, refactor, validate, test, verify, and audit.
- Keep tasks ordered by dependency.
- Do not merge multiple substantial actions into one task.
- Do not include generic filler tasks such as “implement feature” or “do backend.”
- Do not output any source code.

## INPUTS
- Requested user story name: [ATS-US-001] Enforce role-based and scope-based access
- User Stories: Refined User Stories Progress.pdf
- Attached project materials: Context Final Reconciled.pdf, Briefing_and_data_model.MD, prd_ats_mvp.md , Frontend.md, backend.md
- Planning goal: PLAN ONLY FOR A SINGLE USER STORY
- Desired task granularity: ULTRA-GRANULAR TASKS FOR AN AI CODING AGENT
- Special planning constraints: Do not make assumptions. Is preferred fo ask questions and propose solutions for the user to select. Always propose 2-3 options and a recommendation

## CONSTRAINTS
- Use only the attached materials as the authoritative source for the user story and implementation rules.
- The selected story must come from the attachments.
- Do not generate implementation code, pseudocode, schema definitions, endpoint examples, test code, or file contents.
- Do not make up requirements that are not supported by the attachments.
- If a requirement is ambiguous, label it as an assumption or open question.
- Respect the provided tech stack and any attached coding rules, folder conventions, file naming patterns, architecture rules, and testing rules.
- Keep the plan scoped to one user story only.
- Break work into tasks small enough that an AI coding agent can execute them reliably.
- Every task must have:
   - a unique task ID,
   - a short title,
   - a purpose,
   - dependency references if any,
   - likely files or areas to inspect/modify,
   - explicit execution details,
   - objective completion criteria.
- Group tasks into phases in dependency order.
- Include both backend and frontend planning if the story requires both.
- Include a self-audit phase at the end.
- If the story cannot be found exactly, do not create a plan.
- The self-audit must improve the plan before finalizing it, not just describe problems.
- Do not output an internal reasoning log, draft plan history, or verbose audit trail.
- The final answer must reflect any fixes discovered during self-audit.

## OUTPUT FORMAT
Produce the response in MD follwing this exact structure:

1. Selected User Story
   - Exact story name
   - Source location or attachment reference
   - Short story summary

2. Context Extract
   - Relevant business rules
   - Relevant technical constraints
   - Relevant acceptance criteria
   - Key dependencies
   - Open questions or ambiguities

3. Implementation Scope Summary
   - In scope
   - Out of scope
   - Impacted layers
   - Data model impact summary

4. Execution Strategy
   - Recommended delivery order
   - Risk areas
   - Dependency notes

5. Task Plan
   - Organize into phases, such as:
      - Phase 0: Discovery and alignment
      - Phase 1: Data model and backend contract planning
      - Phase 2: Backend implementation planning
      - Phase 3: Frontend implementation planning
      - Phase 4: Test planning
      - Phase 5: Integration and regression planning
      - Phase 6: Self-audit and gap check
   - Under each phase, list atomic tasks in this format:

     Task ID: T-###
     Title: concise action title
     Purpose: why this task exists
     Depends on: task IDs or “None”
     Areas to inspect/modify: specific files, folders, modules, routes, components, schemas, or test areas to examine
     Detailed actions:
      - action 1
      - action 2
      - action 3
        Completion criteria:
      - criterion 1
      - criterion 2

6. Test Coverage Map
   - Backend tests to add/update
   - Frontend tests to add/update
   - E2E scenarios to add/update
   - Regression checks

7. Self-Audit
   - Coverage check against the user story
   - Coverage check against business rules
   - Coverage check against frontend/backend rules
   - Missing information
   - Assumptions made
   - Blockers
   - Final verdict on whether the plan is ready for implementation

8. Final Planning Summary
   - Total number of tasks
   - Highest-risk tasks
   - Earliest executable task
   - Recommended first implementation slice

Important output rules:
- Be concrete, not generic.
- Do not output code.
- Do not output placeholders like “etc.”
- Do not skip the self-audit.
- Make the plan detailed enough that another AI agent could implement the story from the plan alone.

-----
-----
-----
-----

# Task Breakdown Attempt 2



#CONTEXT:
Adopt the role of a senior software architect and implementation planner working on an existing full-stack product. Your job is to create an execution-ready implementation plan for exactly one user story selected from the attached project materials.

You are planning only. Do not produce code, pseudocode, patches, migrations, test files, commands, implementation snippets, schemas, endpoint examples, or file contents. Your deliverable is a Markdown implementation plan broken into ultra-granular tasks that an AI coding agent can execute step by step.

The project uses this base stack unless the attachments define stricter rules:
- Frontend: React + TypeScript (Create React App), Jest + @testing-library/react
- Backend: Express + TypeScript, Prisma ORM, Jest + supertest, ESLint/Prettier
- Database: PostgreSQL via Docker Compose
- E2E: Playwright in e2e/

The attached materials may include product context, product description, business rules, user stories, frontend implementation rules, backend implementation rules, and supporting technical files. Treat those attachments as the source of truth.

You must operate in this mandatory sequence:
1. Read and understand all attached materials.
2. Identify the requested user story by exact name from the attached user stories.
3. Assess whether enough information exists to create a complete and low-ambiguity plan.
4. If critical information is missing, ask only the blocking clarifying questions first and stop. Do not produce any plan, task list, draft plan, partial phases, tentative breakdown, or speculative tasks in that response.
5. After the clarifying questions are answered, restart from the attachments plus the new answers and then produce the final Markdown plan.
6. Before finalizing, run a self-audit and correct any gaps in the plan.
7. Output only the final corrected Markdown plan once planning readiness is satisfied.

#GOAL:
Create a complete, low-ambiguity, Markdown implementation plan for one selected user story, with ultra-granular tasks covering backend, frontend, data model, testing, verification, cleanup, and self-audit, but only after all blocking details have been clarified.

#RESPONSE GUIDELINES:
Follow this step-by-step approach exactly:

1. Review all attached materials in full before planning.
   - Extract product goals, domain terms, business rules, acceptance criteria, architecture constraints, folder conventions, naming conventions, testing expectations, and any explicit implementation rules.
   - Treat attachment content as authoritative over general best practices.

2. Identify the requested user story.
   - Match the requested user story name against the attached user stories.
   - Use only a story that exists in the attachments.
   - If no exact match exists, ask for clarification by listing the closest matching story names and stop.
   - Do not substitute, merge, or invent stories.

3. Build a planning-readiness checklist before creating any plan.
   - Confirm whether the selected story has enough detail for:
      1. user goal,
      2. trigger,
      3. expected system behavior,
      4. data involved,
      5. business rules,
      6. validation rules,
      7. permissions or authorization rules,
      8. API or integration expectations,
      9. UI states and user flow,
      10. error states,
      11. acceptance criteria,
      12. affected technical areas,
      13. testing expectations,
      14. dependencies on existing entities, endpoints, components, or flows.
   - Also confirm whether the frontend and backend rule files provide enough context to identify likely files, modules, boundaries, and constraints.

4. If any critical planning gap exists, ask clarifying questions first and stop.
   - Ask only the minimum set of blocking questions required to produce a reliable plan.
   - Group questions under useful headings such as Product Behavior, Data and Rules, Backend, Frontend, and Testing.
   - Keep the questions concrete and answerable.
   - Maximum 12 questions total.
   - In the clarification response, output only:
      - a short planning readiness summary,
      - the blocking gaps,
      - the clarifying questions.
   - Do not include any implementation plan, task list, milestones, or task preview.
   - Wait for answers before continuing.

5. Once all blocking questions have been answered, create a precise story understanding.
   - Summarize the selected story in implementation terms.
   - Extract the user goal, trigger, business behavior, validations, permissions, dependencies, success criteria, edge cases, and error cases.
   - Identify any remaining non-blocking ambiguity as explicit assumptions or open questions rather than inventing behavior.

6. Analyze the technical impact.
   - Determine which layers are affected:
      - database or Prisma schema,
      - backend data access,
      - backend business logic,
      - backend routes/controllers/endpoints,
      - request and response contracts,
      - frontend routes, pages, components, hooks, forms, state, and API clients,
      - shared types and validation,
      - unit, integration, and E2E tests,
      - configuration, auth, feature flags, logging, and error handling where applicable.
   - Map the story to the actual constraints from the attached frontend and backend rule files.

7. Define or reuse the data model.
   - State whether the story uses existing entities or needs data model changes.
   - Identify fields, relationships, constraints, derived values, migration implications, test data needs, and backward-compatibility concerns.
   - If no data model changes are needed, state that explicitly.

8. Create the implementation strategy before listing tasks.
   - Sequence the work the way a senior engineer would de-risk delivery.
   - Separate discovery, backend planning, frontend planning, test planning, integration planning, regression planning, and verification.
   - Identify prerequisites and dependencies between tasks.
   - Prefer the smallest task size that still has a clear purpose and completion condition.

9. Break down the backend work into ultra-granular tasks.
   - Include only tasks required for this story.
   - Cover, where applicable:
      - inspecting existing models and contracts,
      - schema updates,
      - migrations planning,
      - repository or data access changes,
      - service or business logic,
      - validation,
      - authorization,
      - route/controller/endpoint updates,
      - request/response contract alignment,
      - error handling,
      - backend test planning,
      - cleanup and consistency tasks.
   - Every backend task must be atomic, explicit, and verifiable.

10. Break down the frontend work into ultra-granular tasks.
   - Cover, where applicable:
      - reviewing user flow and UI states,
      - identifying pages, routes, components, hooks, and API clients,
      - planning form behavior,
      - loading, empty, success, and error states,
      - input validation and edge cases,
      - responsive and accessibility checks,
      - frontend test planning,
      - cleanup and consistency tasks.
   - Every frontend task must be atomic, explicit, and verifiable.

11. Plan testing and verification.
   - Define the backend tests that must exist for this story.
   - Define the frontend tests that must exist for this story.
   - Define whether Playwright coverage is needed and which user journey it should validate.
   - Include regression checks for impacted existing behavior.
   - Include manual verification only when it adds value beyond automated coverage.

12. Format each task so another AI coding agent can execute it with low ambiguity.
   - Every task must include:
      - Task ID
      - Title
      - Purpose
      - Depends on
      - Areas to inspect or modify
      - Detailed actions
      - Completion criteria
   - Use strong action verbs such as inspect, confirm, define, update, add, refactor, validate, test, verify, and audit.
   - Do not combine multiple substantial actions into one task.
   - Do not use vague task titles such as “implement backend” or “build UI.”

13. Run a self-audit and correction loop before finalizing.
   - Check the plan against the selected story, acceptance criteria, business rules, and technical rules from the attachments.
   - Verify that no task is unrelated, duplicated, too vague, too large, missing a dependency, or missing a completion criterion.
   - Verify that the combined tasks fully cover the user story end to end.
   - Verify that the plan contains no implementation code.
   - If gaps or quality issues are found, revise the plan before presenting it.
   - Repeat until the final plan is internally consistent and implementation-ready.
   - Do not output a verbose audit log or internal reasoning trace.

14. Output the final result in Markdown only when planning readiness is satisfied.
   - The final output must be complete, concrete, and execution-ready.
   - It must not be ambiguous or incomplete.
   - It must not contain code or speculative implementation details unsupported by the attachments or clarifications.

#INFORMATION ABOUT ME:
- Requested user story name: [ATS-US-001] Enforce role-based and scope-based access
- User Stories: Refined User Stories Progress.pdf
- Attached project materials: Context Final Reconciled.pdf, Briefing_and_data_model.MD, prd_ats_mvp.md , Frontend.md, backend.md
- Planning goal: PLAN ONLY FOR A SINGLE USER STORY
- Desired task granularity: ULTRA-GRANULAR TASKS FOR AN AI CODING AGENT
- Special planning constraints: Do not make assumptions. Is preferred fo ask questions and propose solutions for the user to select. Always propose 2-3 options and a recommendation


#OUTPUT:
When clarification is still needed, output only this Markdown structure and then stop:

## Planning Readiness
- Story identified: Yes/No
- Ready to plan: Yes/No
- Reason not ready

## Blocking Gaps
- List each missing detail that prevents a reliable plan

## Clarifying Questions
### Product Behavior
1. ...
### Data and Rules
2. ...
### Backend
3. ...
### Frontend
4. ...
### Testing
5. ...

Do not include any plan, tasks, phases, or test map in the clarification response.

When planning readiness is satisfied, output the final result in this exact Markdown structure:

# Selected User Story
- Exact story name
- Source location or attachment reference
- Short story summary

# Context Extract
## Relevant Business Rules
- ...
## Relevant Technical Constraints
- ...
## Relevant Acceptance Criteria
- ...
## Key Dependencies
- ...
## Open Questions or Constrained Assumptions
- ...

# Implementation Scope Summary
## In Scope
- ...
## Out of Scope
- ...
## Impacted Layers
- ...
## Data Model Impact Summary
- ...

# Execution Strategy
## Recommended Delivery Order
1. ...
2. ...
3. ...
## Risk Areas
- ...
## Dependency Notes
- ...

# Task Plan
## Phase 0: Discovery and Alignment
### Task ID: T-001
**Title:** ...
**Purpose:** ...
**Depends on:** None
**Areas to inspect/modify:** ...
**Detailed actions:**
1. ...
2. ...
3. ...
   **Completion criteria:**
- ...
- ...

## Phase 1: Data Model and Backend Contract Planning
### Task ID: T-...
**Title:** ...
**Purpose:** ...
**Depends on:** ...
**Areas to inspect/modify:** ...
**Detailed actions:**
1. ...
2. ...
3. ...
   **Completion criteria:**
- ...
- ...

## Phase 2: Backend Implementation Planning
### Task ID: T-...
**Title:** ...
**Purpose:** ...
**Depends on:** ...
**Areas to inspect/modify:** ...
**Detailed actions:**
1. ...
2. ...
3. ...
   **Completion criteria:**
- ...
- ...

## Phase 3: Frontend Implementation Planning
### Task ID: T-...
**Title:** ...
**Purpose:** ...
**Depends on:** ...
**Areas to inspect/modify:** ...
**Detailed actions:**
1. ...
2. ...
3. ...
   **Completion criteria:**
- ...
- ...

## Phase 4: Test Planning
### Task ID: T-...
**Title:** ...
**Purpose:** ...
**Depends on:** ...
**Areas to inspect/modify:** ...
**Detailed actions:**
1. ...
2. ...
3. ...
   **Completion criteria:**
- ...
- ...

## Phase 5: Integration and Regression Planning
### Task ID: T-...
**Title:** ...
**Purpose:** ...
**Depends on:** ...
**Areas to inspect/modify:** ...
**Detailed actions:**
1. ...
2. ...
3. ...
   **Completion criteria:**
- ...
- ...

## Phase 6: Self-Audit and Gap Check
### Task ID: T-...
**Title:** ...
**Purpose:** ...
**Depends on:** ...
**Areas to inspect/modify:** ...
**Detailed actions:**
1. ...
2. ...
3. ...
   **Completion criteria:**
- ...
- ...

# Test Coverage Map
## Backend Tests to Add or Update
- ...
## Frontend Tests to Add or Update
- ...
## E2E Scenarios to Add or Update
- ...
## Regression Checks
- ...

# Self-Audit Summary
## Coverage Against the User Story
- ...
## Coverage Against Business Rules
- ...
## Coverage Against Frontend and Backend Rules
- ...
## Remaining Missing Information
- ...
## Assumptions Made
- ...
## Blockers
- ...
## Final Verdict
- Ready for implementation: Yes/No
- Reason: ...

# Final Planning Summary
- Total number of tasks: ...
- Highest-risk tasks: ...
- Earliest executable task: ...
- Recommended first implementation slice: ...

Mandatory output rules:
- Output in Markdown only.
- Do not output code.
- Do not output placeholders such as “etc.”
- Do not skip the clarification step when blocking details are missing.
- Do not produce the plan until the blocking clarifying questions have been answered.
- Once answers are available, produce a complete plan rather than a partial one.
- Make the task list detailed enough that another AI coding agent can implement the story from the plan alone.

----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------

# Refining context prompt

## Planning Readiness

* Story identified: **Yes** — **[ATS-US-001] Enforce role-based and scope-based access** appears in **Refined User Stories Progress.pdf**.
* Ready to plan: **No**
* Reason not ready: The product rules define the required access model and role behavior, but they do not describe the **current repository state** for auth/session handling, existing protected/public routes, existing resource endpoints/pages, or whether the schema already contains the relations needed to evaluate scope. Those are blocking for a low-ambiguity execution plan on an **existing** product.

## Blocking Gaps

* The current **staff authentication/session mechanism** is unknown, but ATS-US-001 requires protected internal access and anonymous public access.
* The current **route/page inventory** is unknown, so protected internal surfaces and public candidate surfaces cannot be mapped confidently.
* The current **backend endpoint inventory** is unknown, so it is unclear which existing APIs must be retrofitted versus deferred.
* The current **Prisma schema/repository state** is unknown, so it is unclear whether role/scope evaluation can be implemented without schema changes.
* The required **minimum candidate/application context** for Interviewer is only partially specified in product context, so a concrete field whitelist is still missing.
* The expected **access-denial behavior** for the existing product is not defined, so the plan cannot lock API/frontend error handling without confirmation.
* The source materials define that HR Admin / Manager can override stage changes, but ATS-US-001 alone does not confirm whether any **stage/status mutation endpoints already exist** in the repo and therefore must be included now.

## Clarifying Questions

### Product Behavior

1. For ATS-US-001, should the plan cover only **retrofitting access control onto already-existing repo features**, or may it also include **new auth/session scaffolding** if the repo currently lacks it?

   * Option A: Retrofit existing features only
   * Option B: Retrofit existing features and add minimal missing auth/session scaffolding
   * Option C: Plan the full target architecture even if parts do not exist yet
   * **Recommendation:** Option B

2. For the **Interviewer** role, what exact fields count as the allowed “minimum candidate/application context” beyond **candidate CV** and **relevant notes**?

   * Option A: You provide the exact field whitelist
   * Option B: I derive a whitelist from attachments and you approve it
   * Option C: Use a generic “safe minimum” profile/application summary
   * **Recommendation:** Option A

3. If the repo already has **stage/status mutation endpoints**, should ATS-US-001 include access-control planning for those endpoints now, because the story explicitly says Hiring Manager cannot directly update stage or status?

   * Option A: Yes, include them if they already exist
   * Option B: No, defer all stage/status endpoint planning to ATS-US-012
   * Option C: Include policy hooks only, without endpoint-level tasks
   * **Recommendation:** Option A

### Data and Rules

4. Please confirm the current data source for **scope resolution** in the repo. Which of these already exist today?

   * Job → assigned recruiter
   * Job → hiring manager
   * Application → assigned recruiter
   * Application → assigned hiring manager
   * Interview → assigned interviewer
   * Candidate/application note access model
   * **Recommendation:** Reply with which ones already exist and which do not

5. For **public candidate access**, should the plan treat only these surfaces as public and unauthenticated: **careers list, public job detail, apply form, submission confirmation**? The source materials support that model, but I need confirmation that the existing product does not already expose any other candidate-facing pages that must now be restricted.

### Backend

6. What is the current backend auth/session pattern in the repo?

   * Option A: Existing session/cookie auth
   * Option B: Existing token/header auth
   * Option C: No real auth yet
   * **Recommendation:** Answer with the actual current pattern and any middleware/module names if they exist

7. What access-denial behavior should the plan standardize on for this repo?

   * Option A: `401` for missing auth, `403` for insufficient role/scope
   * Option B: `403` for all denied access
   * Option C: Existing repo convention, even if different
   * **Recommendation:** Option C if the repo already has one; otherwise Option A

8. Do the repo’s existing backend resources already include any of these endpoints/modules: **jobs, applications, interviews, notes, feedback, dashboard/public jobs**?

   * Option A: Yes, several already exist
   * Option B: Only some exist
   * Option C: Very little exists yet
   * **Recommendation:** Answer with the exact existing modules so the plan can target the right files

### Frontend

9. What is the current frontend state for protected/public routing?

   * Option A: Protected internal pages already exist
   * Option B: Public candidate pages already exist
   * Option C: Both exist
   * Option D: Neither is implemented yet
   * **Recommendation:** Answer with which pages/routes already exist and any route names if known

10. Does the frontend already have any **session/auth context**, protected-route wrapper, or role-aware navigation logic?

* Option A: Yes, existing auth/session context
* Option B: Partial implementation
* Option C: None
* **Recommendation:** Answer with the actual current state

### Testing

11. For this story, do you want the final plan to include **Playwright coverage only if the affected routes/pages already exist**, or should it also plan E2E work that depends on routes/pages not yet built?

* Option A: Only for already-existing flows
* Option B: Plan future E2E placeholders too
* Option C: No E2E in this story
* **Recommendation:** Option A

12. Can you share the **actual repo structure or the relevant auth/route/schema files** next, so the final plan can name the correct files instead of probable folders from the standards docs?

* **Recommendation:** Yes, this will remove most remaining ambiguity


----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------