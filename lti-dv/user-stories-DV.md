# Refined User Stories&#x20;

---

## [ATS-US-001] Enforce role-based and scope-based access

**Epic / Feature Area:** Access control and workflow governance\
**Priority:** Foundation\
**Estimate Readiness:** Ready for estimation

**User Story**\
As an internal hiring user, I want the system to enforce role-based permissions and scope-based visibility, so that I can see and act only on the jobs, applications, and workflow actions that belong to my responsibility.

**Business Value**\
This protects candidate data while preserving the MVP’s simplicity. It also supports the product’s core promise of clear ownership, reliable workflow control, and trust in the ATS as the default place to manage hiring.

**Detailed Description**\
The ATS must combine role-based access with scope-based visibility. HR Admin / Manager has full access to all jobs and applications and override rights over stage changes. Recruiters can access only assigned jobs and related applications. Hiring Managers can access only jobs they own and related applications, can review candidates and approve decisions within scope, but cannot directly change stages or statuses. Interviewers can access only assigned interviews and the minimum candidate/application context required, including candidate CV and relevant notes, and cannot browse all candidates for a job. Candidates are external public applicants only and can access only the public careers page, application form, and submission confirmation.

**Acceptance Criteria**

- HR Admin / Manager can view all jobs and applications and can perform override stage changes.
- Recruiter can access only assigned jobs and related applications and cannot access unrelated jobs or applications.
- Hiring Manager can access only jobs they own and related applications, can review candidates and approve decisions within scope, and cannot directly update application stage or application status.
- Interviewer can access only assigned interviews plus the minimum candidate/application context needed for those interviews, including candidate CV and relevant notes.
- Interviewer cannot browse all candidates for a job.
- Public candidate pages are accessible without staff authentication.
- Candidate access is limited to the public careers page, application form, and submission confirmation, and does not include post-application details, status tracking, or interview information.

**Edge Cases / Exceptions**

- A user with the correct role but outside the required scope is denied access.
- A candidate cannot access any internal ATS workflow page.
- A Hiring Manager cannot bypass Recruiter or HR operational control by changing stage or status directly.

**Dependencies**

- None identified

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-002] Create a job opening

**Epic / Feature Area:** Job opening management\
**Priority:** Foundation\
**Estimate Readiness:** Ready for estimation

**User Story**\
As an HR Admin / Manager, I want to create a job opening with the approved hiring data, so that the team can start a structured hiring process for that role.

**Business Value**\
A job opening is the entry point for the hiring workflow. Without it, the team cannot assign ownership, track applications, or publish roles to the ATS-managed public careers page.

**Detailed Description**\
HR Admin / Manager creates a job opening using the approved MVP job-opening fields. The job opening includes the assigned recruiter, hiring manager, job details, hiring metadata, and one of the allowed job-opening statuses. Once created, the job becomes the parent record for related applications and is visible internally according to role-based access and scope-based visibility rules.

**Acceptance Criteria**

- HR Admin / Manager can create a job opening with the approved MVP fields: job title, seniority level, department or team, hiring manager, assigned recruiter, employment type, location, job description, required skills, status, number of openings, target hire date, salary range, and closing reason.
- The job opening can be saved only with a valid job-opening status from Draft, Open, On Hold, or Closed.
- A non-admin user cannot create a job opening.
- After creation, the job opening is visible internally according to role-based access and scope-based visibility rules.
- A job opening saved as Draft is not visible to candidates on the public careers page.

**Edge Cases / Exceptions**

- A user without HR Admin / Manager permissions is denied job-creation access.
- A Draft job opening remains internal only until later changed to an eligible public status.
- Creating a job opening does not imply publication to any external posting destination.

**Dependencies**

- ATS-US-001

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-003] Publish a job to the ATS-managed public careers page

**Epic / Feature Area:** Job opening management\
**Priority:** Foundation\
**Estimate Readiness:** Ready for estimation

**User Story**\
As an HR Admin / Manager, I want an open job opening to appear on the ATS-managed public careers page, so that candidates can discover the role and apply to it.

**Business Value**\
This connects internal job management to external candidate intake without introducing non-MVP posting channels. It ensures the public careers page is the single approved publishing surface for the ATS MVP.

**Detailed Description**\
Publishing in MVP is limited to the ATS-managed public careers page. Public visibility is controlled by the job-opening status: only job openings with status **Open** appear on the public careers page. Draft, On Hold, and Closed job openings remain unavailable to candidates. The system must not offer external posting destinations, channel selection, or multi-channel publishing behavior.

**Acceptance Criteria**

- Only job openings with status **Open** appear on the ATS-managed public careers page.
- Job openings with status **Draft**, **On Hold**, or **Closed** do not appear on the public careers page.
- If an **Open** job opening is changed to **On Hold** or **Closed**, it is removed from public visibility.
- Public job pages show candidate-relevant job information only and do not expose internal-only administrative data.
- The system does not offer external posting destinations or channel-selection options.

**Edge Cases / Exceptions**

- A Draft job opening remains internal only and is not accessible to candidates.
- Changing a public job opening from **Open** to any non-public status removes it from candidate-facing visibility.
- Publishing behavior is limited to the ATS-managed public careers page and does not extend to job boards or external channels.

**Dependencies**

- ATS-US-001
- ATS-US-002

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-004] Close a job and cascade closure to active applications

**Epic / Feature Area:** Job opening management\
**Priority:** High\
**Estimate Readiness:** Ready for estimation

**User Story**\
As an HR Admin / Manager, I want to close a job even if active applications still exist, so that the hiring team can end the requisition cleanly without manual cleanup across every related application.

**Business Value**\
This prevents orphaned workflow states and keeps job and application outcomes operationally consistent. It also ensures job closure is handled in one controlled action instead of requiring manual updates across linked application records.

**Detailed Description**\
When an HR Admin / Manager closes a job opening, the system must allow the closure even if active applications still exist for that job. The system must automatically update all remaining active applications linked to the closed job to application status **Closed**, store a standard closure reason such as **Job closed**, and log the job-closure cascade in the audit trail.

**Acceptance Criteria**

- HR Admin / Manager can close a job opening even when active applications still exist for that job.
- When a job opening is closed, all remaining active applications linked to that job are automatically updated to application status **Closed**.
- Each auto-closed application stores a standard closure reason such as **Job closed**.
- Applications already in a final status are not overwritten by the cascade action.
- The job closure and the related application-closure cascade are logged in the audit trail.
- A user without HR Admin / Manager permissions cannot close a job opening.

**Edge Cases / Exceptions**

- Active applications are auto-closed only when they are still in an active application state.
- Applications already in final states remain unchanged.
- Closing a job opening does not require manual per-application cleanup before the closure can be completed.

**Dependencies**

- ATS-US-001
- ATS-US-002

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-005] Browse open jobs and view job details publicly

**Epic / Feature Area:** Public careers page and candidate intake\
**Priority:** Foundation\
**Estimate Readiness:** Ready for estimation

**User Story**\
As a candidate, I want to browse open jobs and view public job details, so that I can decide whether to apply.

**Business Value**\
This is the public entry point for candidate intake and the only approved candidate-facing discovery surface in the MVP. It connects public job visibility to the later application flow without introducing candidate accounts or post-application features.

**Detailed Description**\
The ATS-managed public careers page must expose a list of open jobs and a public job detail page for each open job. The public experience must remain anonymous and limited to pre-application discovery only. It must not provide a candidate portal, saved jobs, status tracking, interview information, or other post-application interactions. Each public job detail page must provide a path to the public apply form for that job.

**Acceptance Criteria**

- A public visitor can view a list of currently open jobs without authentication.
- A public visitor can open a public job detail page for an open job.
- Job openings with status **Draft**, **On Hold**, or **Closed** do not appear in the public jobs list.
- A non-open job opening does not expose an active public job detail page.
- Each public job detail page provides a clear path to the application form for that job.
- The public careers experience does not show candidate account actions, saved jobs, post-application status, or interview details.

**Edge Cases / Exceptions**

- Direct access to a non-open public job URL returns a non-public result such as unavailable or not found.
- Public browsing remains anonymous and does not require candidate login.
- Viewing public job details does not expose internal-only administrative job data.

**Dependencies**

- ATS-US-003

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-006] Submit an application through the public apply form

**Epic / Feature Area:** Public careers page and candidate intake\
**Priority:** Foundation\
**Estimate Readiness:** Ready for estimation

**User Story**\
As a candidate, I want to submit my application through the public apply form with the required information and CV / resume, so that I can be considered for a job.

**Business Value**\
This is the core candidate-intake workflow and the handoff from public job discovery into internal hiring operations. Without it, the ATS cannot turn public job interest into candidate and application records that the hiring team can manage.

**Detailed Description**\
The public apply form must collect the approved required fields—full name, email, CV / resume upload, and phone—and the approved optional fields—current location, LinkedIn profile, and portfolio / website. When the candidate submits the form successfully, the system creates the candidate/application intake records required for the ATS workflow and shows a submission confirmation page. The public submission flow must remain anonymous and must not create a candidate account, portal access, status view, or other post-application self-service behavior.

**Acceptance Criteria**

- The public apply form requires full name, email, CV / resume upload, and phone before submission.
- The public apply form optionally accepts current location, LinkedIn profile, and portfolio / website.
- If a required field is missing, submission is blocked.
- On successful submission, the system creates the candidate/application intake records required for the internal ATS workflow.
- Public submission ends on a submission confirmation page only.
- The submission confirmation page does not expose internal workflow state, candidate status tracking, interview details, or future candidate self-service actions.
- Submitting an application does not create a candidate login or authenticated account.

**Edge Cases / Exceptions**

- A candidate cannot submit the form without all approved required fields.
- After submission, the candidate can see submission confirmation only.
- The public apply flow does not provide a candidate portal, application-status tracking, or submission-editing behavior.

**Dependencies**

- ATS-US-005

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-007] Reuse existing candidate profiles and prevent same-job duplicate active applications

**Epic / Feature Area:** Public careers page and candidate intake\
**Priority:** High\
**Estimate Readiness:** Ready for estimation

**User Story**\
As a recruiter, I want the system to reuse existing candidate profiles by email and prevent duplicate active applications for the same job, so that candidate data stays clean and hiring records stay accurate.

**Business Value**\
This preserves one shared candidate database and prevents the confusion caused by duplicate active applications. It also ensures that repeated submissions are handled consistently without fragmenting the candidate record across unnecessary duplicates.

**Detailed Description**\
During public application submission, the system must check whether a candidate profile already exists by email. If no matching email exists, the system creates a new candidate profile and a new job application. If a matching email exists and the candidate applies to a different job, the system reuses the existing candidate profile and creates a new job application for that different job. If a matching email exists and the candidate submits again to the same job while an active application already exists for that job, the system must not create a second active application and must instead record the submission as a reapplication event on the existing application.

**Acceptance Criteria**

- When a submitted email does not match an existing candidate profile, the system creates a new candidate profile and a new job application.
- When a submitted email matches an existing candidate profile and the candidate applies to a different job, the system reuses the existing candidate profile and creates one new job application for that different job.
- When a submitted email matches an existing candidate profile and the candidate already has an active application for the same job, the system does not create a second active application.
- In the same-job repeat-submission case, the system records a reapplication event on the existing application.
- The system records an audit event for application creation or reapplication event handling.

**Edge Cases / Exceptions**

- A candidate may have multiple active applications across different jobs.
- A candidate may not have multiple active applications for the same job.
- Same-job repeat submission updates the existing application context through a reapplication event instead of creating a duplicate active application.

**Dependencies**

- ATS-US-006

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-008] Search applications by approved search fields

**Epic / Feature Area:** Application discovery and review\
**Priority:** High\
**Estimate Readiness:** Ready for estimation

**User Story**\
As an internal hiring user, I want to search applications by the approved search fields, so that I can quickly find a specific candidate or application record.

**Business Value**\
Search reduces operational friction and supports the MVP goal of making hiring status easy to understand without parallel trackers. It helps internal users locate candidate and application records quickly while preserving the ATS as the single working system for hiring.

**Detailed Description**\
Application search in MVP is an internal capability and must remain separate from filters. The system supports search only by the approved fields: candidate name, candidate email, and job opening name. Search results must always respect role-based access and scope-based visibility, so users can only find records they are permitted to view.

**Acceptance Criteria**

- An internal hiring user can search applications by candidate name.
- An internal hiring user can search applications by candidate email.
- An internal hiring user can search applications by job opening name.
- Search results are limited to application records the current user is permitted to view based on role and scope.
- Search remains separate from filters in the application-browsing experience.
- Unsupported search fields are not part of approved MVP search behavior.

**Edge Cases / Exceptions**

- A recruiter does not see matching records outside assigned scope.
- A user can receive zero results without error when no permitted records match the search input.
- Searching does not bypass access restrictions on applications tied to unrelated jobs.

**Dependencies**

- ATS-US-001
- ATS-US-007

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-009] Filter applications by approved filter dimensions

**Epic / Feature Area:** Application discovery and review\
**Priority:** High\
**Estimate Readiness:** Ready for estimation

**User Story**\
As an internal hiring user, I want to filter applications by the approved filter dimensions, so that I can narrow the working set to the records that need attention.

**Business Value**\
Filtering supports day-to-day hiring execution and helps internal users focus on the most relevant application records. It reduces operational noise while preserving the ATS as the working system for managing candidate progress.

**Detailed Description**\
Application filtering in MVP is an internal capability and must remain separate from search. The system supports filtering only by the approved dimensions: job opening, current stage, application status, and assigned recruiter. Filtered results must always respect role-based access and scope-based visibility, so users can only narrow records they are permitted to view.

**Acceptance Criteria**

- An internal hiring user can filter applications by job opening.
- An internal hiring user can filter applications by current stage.
- An internal hiring user can filter applications by application status.
- An internal hiring user can filter applications by assigned recruiter.
- Filtered results are limited to application records the current user is permitted to view based on role and scope.
- Filtering remains separate from search in the application-browsing experience.
- Unsupported filter dimensions are not part of approved MVP filter behavior.

**Edge Cases / Exceptions**

- Applying one or more approved filters can return zero results without error.
- A user cannot filter their way into application records outside their permitted scope.
- Filtering does not bypass access restrictions on applications tied to unrelated jobs.

**Dependencies**

- ATS-US-001
- ATS-US-007

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-010] View an application with stage, ownership, and next action context

**Epic / Feature Area:** Application discovery and review\
**Priority:** High\
**Estimate Readiness:** Ready for estimation

**User Story**\
As an internal hiring user, I want to open an application and see its current stage, ownership, and next action context, so that I can immediately understand what should happen next.

**Business Value**\
This directly supports the product’s guiding principle of instant clarity on candidate status and next steps. It helps internal users understand workflow state, ownership, and required follow-up without relying on external trackers or clarification from other team members.

**Detailed Description**\
The application detail page must present the candidate/application context and the workflow fields needed for daily hiring work. At minimum, it must show candidate identity, applied job, application date, current stage, application status, assigned recruiter, assigned hiring manager, last stage update date, next action, and next action owner. Candidate stable profile data must remain distinct from job-specific application process data. The page must respect role-based access and scope-based visibility, including the Interviewer rule that only the minimum candidate/application context for assigned interviews is visible.

**Acceptance Criteria**

- The application detail page shows candidate identity and the applied job.
- The application detail page shows application date.
- The application detail page shows current stage, application status, assigned recruiter, assigned hiring manager, and last stage update date.
- The application detail page shows next action and next action owner.
- The page respects role-based access and scope-based visibility and does not expose unrelated records.
- An Interviewer sees only the minimum candidate/application context allowed for assigned interviews.
- Candidate stable profile data and job-specific application process data are shown as distinct information rather than merged into one ambiguous block.

**Edge Cases / Exceptions**

- A user outside the permitted role/scope cannot access the application detail page.
- An Interviewer cannot use the detail view to browse unrelated candidates or applications.
- The detail page shows workflow context only and does not itself introduce stage-mutation behavior for this story.

**Dependencies**

- ATS-US-001
- ATS-US-008
- ATS-US-009

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-011] Record recruiter screen outcome

**Epic / Feature Area:** Screening and pipeline progression\
**Priority:** High\
**Estimate Readiness:** Ready for estimation

**User Story**\
As a recruiter, I want to record the recruiter screen outcome with notes and a recommendation, so that early-stage fit can be assessed consistently.

**Business Value**\
This standardizes the first meaningful internal evaluation step and reduces ad hoc screening. It helps the hiring team capture the outcome of early fit review in a consistent, visible way before later stage transitions and interviews.

**Detailed Description**\
HR / Recruiter Screen is a pipeline stage, not an interview record. Its purpose is to assess basic fit, motivation, availability, and salary alignment. The recruiter screen outcome is recorded on the application and consists of notes plus a proceed or reject recommendation. The recorded outcome remains visible only to users who have access to that application within the approved role-based and scope-based model.

**Acceptance Criteria**

- A recruiter can add recruiter-screen notes to an application in the **HR / Recruiter Screen** stage.
- A recruiter can record a **proceed** or **reject** recommendation for that application.
- The recorded recruiter-screen outcome is visible to users who have access to that application based on role and scope.
- Recording recruiter-screen notes and recommendation does not create an interview record.

**Edge Cases / Exceptions**

- A Hiring Manager cannot substitute this step by directly changing the application stage or status.
- Recruiter screening remains distinct from later interview records inside the **Interview** stage.
- A recruiter cannot record a recruiter-screen outcome on an application outside permitted access scope.

**Dependencies**

- ATS-US-010

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-012] Move an application through allowed pipeline stages with role rules

**Epic / Feature Area:** Screening and pipeline progression\
**Priority:** High\
**Estimate Readiness:** Ready for estimation

**User Story**\
As a recruiter, I want to move a candidate forward or backward within the allowed pipeline rules, so that the application accurately reflects current hiring progress.

**Business Value**\
This is the operational core of the ATS. Without controlled stage progression, the system cannot serve as the source of truth for candidate progress, ownership, and next steps.

**Detailed Description**\
The ATS MVP uses one fixed hiring pipeline: **Applied**, **HR / Recruiter Screen**, **Hiring Manager Review**, **Interview**, and **Offer**. Recruiters can move an application only to the next allowed stage or back to a previous stage. Hiring Managers provide decision input at defined checkpoints but do not directly change stages or statuses. HR Admin / Manager has full override rights over stage changes. Terminal outcomes are tracked in **application status**, not as additional pipeline stages. When a stage transition occurs, the system updates the application record, including `last_stage_update_date`, and the application detail context must reflect the updated current stage, next action, and next action owner.

**Acceptance Criteria**

- A recruiter can move an application to the next allowed pipeline stage.
- A recruiter can move an application backward to a previous pipeline stage.
- A Hiring Manager cannot directly change application stage or application status.
- HR Admin / Manager can override stage changes.
- When a stage transition occurs, the system updates `last_stage_update_date`.
- When a stage transition occurs, the system creates an audit trail entry for the change.
- After a stage transition, the application detail context reflects the updated current stage, next action, and next action owner.
- Terminal outcomes such as **Hired**, **Rejected**, **Withdrawn**, and **Closed** are not added as pipeline stages.

**Edge Cases / Exceptions**

- An application in **Offer** remains in an active pipeline stage until a final application status is recorded.
- Final outcomes are recorded through application status rather than by extending the pipeline.
- A user outside the permitted role/scope cannot perform a stage transition on the application.

**Dependencies**

- ATS-US-001
- ATS-US-011

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-013] Create and maintain interview records

**Epic / Feature Area:** Interviews and feedback\
**Priority:** High\
**Estimate Readiness:** Ready for estimation

**User Story**\
As a recruiter, I want to create and maintain interview records in the ATS, so that upcoming and completed interviews are tracked in one shared operational system.

**Business Value**\
This supports coordination and visibility without adding non-MVP scheduling automation. It gives the hiring team a single place to record interview details and track interview progress within the standard hiring workflow.

**Detailed Description**\
Recruiters create interview records inside the ATS for applications that are in the **Interview** stage. Interview records are part of the standard interview process and do not create additional pipeline stages. In MVP, interview records capture the candidate, related job application, interview step, date and time, interviewer, format, location or meeting link, status, and notes. Supported interview steps are **Hiring Manager Interview** and **Final Interview**. Calendar sync, automatic invites, interviewer availability checks, self-scheduling, and advanced timezone logic remain out of scope.

**Acceptance Criteria**

- A recruiter can create an interview record linked to a job application in the **Interview** stage.
- The interview record captures candidate, related job application, interview step, date and time, interviewer, format, location or meeting link, status, and notes.
- Supported MVP interview steps are **Hiring Manager Interview** and **Final Interview**.
- Interview records are visible only to users with access to the related application based on role and scope.
- Creating or updating an interview record does not create a new pipeline stage.

**Edge Cases / Exceptions**

- Interview records are stored operationally in the ATS but do not send calendar invites automatically.
- Interview steps do not create new workflow stages beyond the standard **Interview** stage.
- A user outside the permitted role/scope cannot view or maintain interview records for unrelated applications.

**Dependencies**

- ATS-US-012

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-014] Submit structured interview feedback

**Epic / Feature Area:** Interviews and feedback\
**Priority:** High\
**Estimate Readiness:** Ready for estimation

**User Story**\
As a hiring manager or interviewer, I want to submit structured feedback using the standard template, so that candidate evaluation is consistent and reviewable.

**Business Value**\
Standardized feedback improves decision quality, comparability, and traceability across the hiring process. It gives the hiring team a consistent evaluation record that supports later decisions without relying on informal or inconsistent notes.

**Detailed Description**\
The ATS MVP uses one standard feedback template. Hiring Managers and Interviewers can submit structured feedback within their permitted scope. Feedback is tied to an application and, where applicable, to an interview record. The feedback form includes overall recommendation, role-fit rating, strengths, concerns, comments, and confidence level. Feedback can be updated only through an explicit edit action, all feedback changes must create audit entries, and feedback becomes locked after the final decision is recorded.

**Acceptance Criteria**

- A Hiring Manager or Interviewer can submit structured feedback within permitted scope.
- Structured feedback is tied to an application and, where applicable, to an interview record.
- The feedback form includes overall recommendation, role-fit rating, strengths, concerns, comments, and confidence level.
- Updating submitted feedback requires an explicit edit action rather than silent overwrite.
- Each feedback creation or update creates an audit entry.
- Once a final decision is recorded, the system prevents further feedback edits.

**Edge Cases / Exceptions**

- An Interviewer cannot submit feedback for an interview they are not assigned to.
- A Hiring Manager cannot submit feedback outside jobs they own and related applications.
- Locked feedback cannot be edited after final decision is recorded.

**Dependencies**

- ATS-US-013

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-015] Log candidate communication and follow-up needs

**Epic / Feature Area:** Communication, offer, and decision handling\
**Priority:** Medium\
**Estimate Readiness:** Ready for estimation

**User Story**\
As an internal hiring user, I want to log candidate communication and follow-up needs in the application timeline, so that the team can coordinate outreach without relying on memory or external trackers.

**Business Value**\
This preserves visibility and continuity while staying within the MVP’s no-automation constraint. It gives the hiring team a shared record of outreach and follow-up needs without turning the ATS into an outbound messaging system.

**Detailed Description**\
The ATS MVP supports basic in-system communication logging rather than direct outbound messaging. The communication timeline stores user-visible hiring interactions and follow-up notes on an application. Approved MVP communication entry types are **Email sent**, **Call made**, **Interview invite**, and **Message note**. Each entry captures date, author, type, short summary, and optional follow-up fields. Communication history is operational and remains separate from the audit trail.

**Acceptance Criteria**

- A permitted internal user can add a communication entry to an application within allowed access scope.
- A communication entry includes date, author, type, and short summary.
- The approved MVP communication entry types are **Email sent**, **Call made**, **Interview invite**, and **Message note**.
- A communication entry can optionally capture **next follow-up needed** and **follow-up date**.
- Adding a communication entry does not send an email, message, invite, or any other outbound communication automatically.
- Communication timeline entries remain separate from audit trail records.

**Edge Cases / Exceptions**

- Communication timeline entries are operational notes, not audit records.
- Users without access to the application cannot log or view communication entries on it.
- Logging a communication entry does not create candidate notifications or outbound workflow actions.

**Dependencies**

- ATS-US-010

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-016] Record a basic offer record

**Epic / Feature Area:** Communication, offer, and decision handling\
**Priority:** Medium\
**Estimate Readiness:** Ready for estimation

**User Story**\
As a recruiter or HR Admin / Manager, I want to create and update a basic offer record for a candidate in the Offer stage, so that offer progress is tracked without needing a full offer workflow.

**Business Value**\
This keeps late-stage hiring visible while preserving the MVP’s intentionally narrow scope. It allows the hiring team to track offer progress in a structured way without introducing negotiation workflow, document generation, or advanced approvals.

**Detailed Description**\
Offer handling in MVP is basic only. **Offer** is an active pipeline stage supported by a dedicated offer record. Offer-specific state belongs in the offer record, not in `application_status`. While an application is in the **Offer** stage, its application status remains **Active** until a final outcome is recorded. In MVP, the offer record captures `offer_status`, `extended_date`, and `response_date`. Both Recruiter and HR Admin / Manager can create or update the offer record within their permitted access scope.

**Acceptance Criteria**

- A Recruiter or HR Admin / Manager can create an offer record for an application in the **Offer** stage within permitted access scope.
- A Recruiter or HR Admin / Manager can update an existing offer record within permitted access scope.
- The MVP offer record captures `offer_status`, `extended_date`, and `response_date`.
- Moving an application into the **Offer** stage does not change `application_status` away from **Active** by itself.
- Offer-specific state is stored in the offer record and not in `application_status`.
- Offer data is visible only to users with access to the related application based on role and scope.

**Edge Cases / Exceptions**

- The system does not generate offer documents.
- The system does not support negotiation workflow or advanced approval flows.
- A user outside permitted role/scope cannot create or update the offer record.
- Final outcomes such as **Hired**, **Rejected**, **Withdrawn**, or **Closed** are recorded separately from the offer record.

**Dependencies**

- ATS-US-012

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-017] Record final decision and closure

**Epic / Feature Area:** Communication, offer, and decision handling\
**Priority:** High\
**Estimate Readiness:** Ready for estimation

**User Story**\
As an HR Admin / Manager, I want to record the final application outcome after Hiring Manager decision input, so that the process ends in a controlled, auditable state.

**Business Value**\
This closes the hiring workflow in a way that is reviewable, consistent, and traceable. It ensures final candidate outcomes are recorded in the ATS rather than being left ambiguous or managed outside the system.

**Detailed Description**\
Hiring Manager decides hire or reject within scope, and HR Admin / Manager records the final application status in the system. The explicit final-status set for this story is **Hired**, **Rejected**, **Withdrawn**, and **Closed**. Final decision recording captures closure reason, decision date, final note, and decision maker. Final decision actions must create an audit trail entry, and once final decision is recorded, associated feedback becomes locked from further edits. If an offer is declined, the application may be closed with closure reason **Offer declined**.

**Acceptance Criteria**

- HR Admin / Manager can record a final application status of **Hired**, **Rejected**, **Withdrawn**, or **Closed**.
- Final decision recording captures **closure reason**, **decision date**, **final note**, and **decision maker**.
- Recording a final decision creates an audit trail entry.
- Once final decision is recorded, associated feedback cannot be edited further.
- If an offer is declined, the application can be recorded as **Closed** with closure reason **Offer declined**.
- Hiring Manager decision input is required conceptually, but Hiring Manager does not directly mutate application stage or final status in the system.

**Edge Cases / Exceptions**

- **Withdrawn** is available when the candidate opts out of the process.
- **Closed** remains available for administrative or non-standard end states that are not better represented as **Hired**, **Rejected**, or **Withdrawn**.
- A user without HR Admin / Manager permissions cannot record final application status.
- Final decision recording is distinct from offer-record state and does not replace the dedicated offer record.

**Dependencies**

- ATS-US-014
- ATS-US-016

**Assumptions / Open Questions**

- None identified

---

## [ATS-US-018] Show an operational landing view focused on candidates needing action

**Epic / Feature Area:** Operational visibility\
**Priority:** High\
**Estimate Readiness:** Ready for estimation

**User Story**\
As an internal hiring user, I want a landing view that shows the records that need immediate attention, so that I can run daily hiring work without separate trackers or reports.

**Business Value**\
This is one of the clearest expressions of the product’s value proposition: make status, next action, and ownership obvious. It helps the hiring team use the ATS as the default operational system by surfacing the most important work items at a glance.

**Detailed Description**\
The landing view in MVP is operational rather than analytical. Its highest-priority section is **Candidates needing action**, which shows only candidate name, job, current stage, next action, and next action owner. Additional sections are **Upcoming interviews**, **Recent applications**, and **Open jobs**, each limited to the approved field set. Landing-view data must respect role-based access and scope-based visibility, so users see only records they are permitted to view.

**Acceptance Criteria**

- The landing view includes exactly these four sections: **Candidates needing action**, **Upcoming interviews**, **Recent applications**, and **Open jobs**.
- **Candidates needing action** shows only candidate name, job, current stage, next action, and next action owner.
- **Upcoming interviews** shows only candidate, job, interview step, and date and time.
- **Recent applications** shows only candidate, job, and application date.
- **Open jobs** shows only job title, hiring manager, assigned recruiter, number of active applications, and status.
- The landing view contains no analytics charts, trends, funnels, reports, or other analytical widgets.
- Landing-view results respect role-based access and scope-based visibility.
- Landing-view results differ appropriately by user scope, including HR Admin / Manager versus Recruiter versus Hiring Manager.

**Edge Cases / Exceptions**

- A Recruiter sees only records within assigned scope.
- A Hiring Manager sees only records for owned jobs and related applications.
- The landing view does not expose records outside the current user’s permitted access scope.
- The landing view does not introduce bulk actions or extra workflow controls beyond surfacing operational information.

**Dependencies**

- ATS-US-001
- ATS-US-002
- ATS-US-003
- ATS-US-004
- ATS-US-008
- ATS-US-010
- ATS-US-012
- ATS-US-013
- ATS-US-014
- ATS-US-015
- ATS-US-016
- ATS-US-017

**Assumptions / Open Questions**

- None identified

----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------

# Backlog V1

| Priority Rank | Epic                                       | Short Description                                                                                                                                              | Primary User         | Value                                                                                                      | Priority | Complexity | Dependencies                                                                                                                      | Release Phase |
| ------------: | ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | ---------------------------------------------------------------------------------------------------------- | -------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------- |
|             1 | Access Control & Workflow Governance       | Enforce role-based permissions and scope-based visibility across internal and public ATS workflows.                                                            | HR Admin / Manager   | Reduces operational and data-access risk while enabling safe use of the ATS as the system of record.       | Critical | High       | None identified                                                                                                                   | MVP           |
|             2 | Job Opening Management & Public Publishing | Let HR create jobs, manage job status, publish only to the ATS-managed careers page, and close jobs with cascade behavior.                                     | HR Admin / Manager   | Enables the first externally visible hiring flow and unlocks candidate acquisition.                        | Critical | Medium     | Access Control & Workflow Governance                                                                                              | MVP           |
|             3 | Public Careers & Candidate Intake          | Let candidates browse open jobs, view job details, apply through the public form, and reuse candidate identity without duplicate active same-job applications. | Candidate            | Converts public job interest into clean candidate and application records for hiring operations.           | Critical | High       | Job Opening Management & Public Publishing                                                                                        | MVP           |
|             4 | Application Review Workspace               | Provide internal users with search, filters, and application detail views showing stage, ownership, and next action context.                                   | Recruiter            | Improves triage speed and makes incoming applications actionable without external trackers.                | High     | Medium     | Access Control & Workflow Governance; Public Careers & Candidate Intake                                                           | MVP           |
|             5 | Screening & Pipeline Progression           | Support recruiter screening outcomes and controlled forward/backward movement through the fixed hiring pipeline.                                               | Recruiter            | Turns the ATS into the operational source of truth for candidate progress and workflow control.            | High     | Medium     | Application Review Workspace                                                                                                      | Next          |
|             6 | Interviews & Structured Feedback           | Track interview records in the ATS and collect standardized feedback from hiring managers and interviewers.                                                    | Hiring Manager       | Improves evaluation consistency and keeps interview activity reviewable inside one shared workflow.        | High     | High       | Screening & Pipeline Progression                                                                                                  | Next          |
|             7 | Offer & Final Decision Handling            | Record basic offer data and final application outcomes with the required ownership and auditability.                                                           | HR Admin / Manager   | Closes the hiring loop in a controlled, traceable way and prevents ambiguous end states.                   | High     | Medium     | Screening & Pipeline Progression; Interviews & Structured Feedback                                                                | Next          |
|             8 | Operational Hiring Dashboard               | Surface candidates needing action, upcoming interviews, recent applications, and open jobs in one operational landing view.                                    | Internal hiring user | Increases daily adoption by making status, ownership, and next steps immediately visible.                  | Medium   | Medium     | Application Review Workspace; Screening & Pipeline Progression; Interviews & Structured Feedback; Offer & Final Decision Handling | Next          |
|             9 | Communication Logging & Follow-up          | Let internal users log candidate communications and follow-up needs without outbound automation.                                                               | Recruiter            | Preserves coordination history and follow-up continuity without expanding scope into messaging automation. | Medium   | Low        | Application Review Workspace                                                                                                      | Later         |

# Backlog V2

| Priority Rank | Epic                                          | Journey / Workflow                                   | Outcome                                                                                                   | Primary User         | Why It Matters                                                                                  | Priority | Phase |
| ------------: | --------------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | -------------------- | ----------------------------------------------------------------------------------------------- | -------- | ----- |
|             1 | Job Setup & Public Publishing                 | Plan and publish a role                              | Open jobs can be created, controlled, and made visible to candidates.                                     | HR Admin / Manager   | It unlocks the first external value path and starts the hiring funnel.                          | Critical | MVP   |
|             2 | Public Job Discovery & Application Submission | Discover and apply to a job                          | Candidates can browse roles and submit valid applications.                                                | Candidate            | It directly supports the stated priority of shipping publishing and application intake quickly. | Critical | MVP   |
|             3 | Candidate Intake Integrity                    | Create or reuse candidate records during application | Applications enter a clean shared candidate database without same-job duplicate active applications.      | Recruiter            | It keeps intake usable and prevents data confusion as soon as applications start arriving.      | Critical | MVP   |
|             4 | Access by Role and Scope                      | Work within assigned responsibility                  | Each user sees only the jobs, applications, and actions they should manage.                               | Internal hiring user | It protects hiring data and keeps the ATS trustworthy as the working system.                    | Critical | MVP   |
|             5 | Application Review & Triage                   | Find and assess incoming applications                | Recruiters and managers can quickly locate applications and understand stage, ownership, and next action. | Recruiter            | It turns raw intake into actionable hiring work instead of a passive inbox.                     | High     | MVP   |
|             6 | Screening & Pipeline Progression              | Advance a candidate through the process              | Candidate progress is updated consistently through the fixed hiring pipeline.                             | Recruiter            | It creates the operational control needed for the ATS to be the source of truth.                | High     | Next  |
|             7 | Interviews & Evaluation                       | Run interviews and capture feedback                  | Interviews and structured feedback are tracked in one consistent workflow.                                | Hiring Manager       | It improves decision quality without adding non-MVP scheduling complexity.                      | High     | Next  |
|             8 | Candidate Follow-up, Offers & Final Decisions | Coordinate and close the hiring process              | Communication history, offer progress, and final outcomes are recorded clearly and auditable.             | HR Admin / Manager   | It closes the hiring loop cleanly and avoids ambiguous late-stage outcomes.                     | High     | Next  |
|             9 | Operational Hiring Dashboard                  | Run day-to-day hiring work                           | Teams can see candidates needing action and other key operational items at a glance.                      | Internal hiring user | It reinforces adoption by making daily priorities visible without separate trackers.            | Medium   | Later |


## [ATS-US-001] Enforce role-based and scope-based access - Implementation Plan and task breakdown

* **Exact story name:** [ATS-US-001] Enforce role-based and scope-based access
* **Source location or attachment reference:** `Refined User Stories Progress.pdf` and aligned with `ATS_MVP_USER_STORIES_v1.pdf` foundation story definition.
* **Short story summary:** Build the first working authorization foundation for the ATS MVP so internal staff access is controlled by both role and scope, public candidate pages remain anonymous, and the system has the minimum auth/session, schema, route, API, UI, and test scaffolding needed to enforce that model from scratch.

# Context Extract

## Relevant Business Rules

* The ATS MVP has two access surfaces: an **authenticated internal web app** for staff and an **unauthenticated public careers page** for candidates. Public candidate scope is limited to careers list, job detail, apply form, and submission confirmation, with no candidate portal or post-application interaction.
* The access model combines **role-based permissions** with **scope-based visibility**. Role determines what the user may do; scope determines which jobs and applications those permissions apply to.
* Role rules for ATS-US-001 are explicit:

    * **HR Admin / Manager:** full access to all jobs and applications.
    * **Recruiter:** access only to assigned jobs and related applications.
    * **Hiring Manager:** access only to jobs they own and related applications; can review and approve decisions within scope; cannot directly change stage or status.
    * **Interviewer:** access only to assigned interviews; can see candidate CV and relevant notes within the minimum candidate/application context needed; cannot browse all candidates for a job.
    * **Candidate:** public external applicant only; no authenticated internal access.
* ATS-US-001 also establishes future-safe guardrails: out-of-scope users must be denied, candidates must not access internal workflow pages, and Hiring Manager must not bypass recruiter/HR operational control by directly changing stage or status.

## Relevant Technical Constraints

* Backend must follow **Routes → Controllers → Services** layering, with route registration in `routes/index.ts`, Prisma access through `lib/prisma.ts`, validation via `express-validator`, and error responses using the `errors` array shape.
* Backend tests use **Jest + supertest**, mock Prisma at module level, and should exercise the full middleware chain through the exported app.
* Frontend must use **react-router-dom v6**, `BrowserRouter` in `index.tsx`, routes in `App.tsx`, `Layout` as the wrapper, one service per entity, and testing with Jest + Testing Library + `userEvent`.
* Frontend error handling must use `ApiRequestError`, route rendering must remain accessibility-first, and the current repo already has sample pages/components/services that should be extended or replaced rather than ignored.
* The PRD explicitly says that if no auth system exists, the implementation should add a **simple seeded staff-session mechanism** sufficient for MVP development and testing, while keeping public candidate routes unauthenticated.

## Relevant Acceptance Criteria

* HR Admin / Manager can view all jobs and applications and can perform override stage changes.
* Recruiter cannot access unrelated jobs or unrelated applications.
* Hiring Manager can review and approve decisions within owned jobs but cannot directly update application stage or application status.
* Interviewer can access only assigned interviews, candidate CV, and relevant notes needed for those interviews.
* Public candidate pages are accessible without staff authentication and do not expose internal workflow data.
* Users outside required scope are denied, and candidates cannot access post-application details, status, or interview information.

## Key Dependencies

* The story itself has no upstream user-story dependency, but because the project starts with near-zero business logic, ATS-US-001 must establish the minimum **auth/session scaffolding**, **scope-bearing data model**, and **internal/public route structure** needed for later stories to attach to.
* Later stories depend directly on ATS-US-001 for job creation, publishing, application review, search/filtering, interview access, and dashboard visibility, so contracts introduced here must stay stable.

## Open Questions or Constrained Assumptions

* **Constrained assumption 1:** Because no auth exists and the user asked for the simplest industry-standard approach for this stack, this plan uses a **seeded staff sign-in flow with a server-managed HTTP-only cookie session** for the internal app, while keeping public candidate routes anonymous. This matches the PRD’s “simple seeded staff-session mechanism” requirement and avoids introducing SSO, invitations, or user administration.
* **Constrained assumption 2:** The source confirms that interviewer access must include **candidate CV**, **relevant notes**, and only the **minimum candidate/application context needed** for assigned interviews, but it does not enumerate a fuller field whitelist. This plan therefore includes a task to define and lock an interviewer-safe response contract with the narrowest payload possible and to defer broader application detail fields to later stories.
* **Constrained assumption 3:** Stage/status mutation endpoint planning is explicitly deferred to ATS-US-012 unless existing placeholder routes must be blocked from the start. The current repo has no such business logic yet.

# Implementation Scope Summary

## In Scope

* Add the first working internal auth/session scaffolding.
* Add the minimal scope-bearing schema and seed data needed to evaluate role and scope.
* Add protected internal route/API boundaries and anonymous public candidate route/API boundaries.
* Add minimal read-only jobs, applications, and interviews access surfaces sufficient to enforce and test scope.
* Add interviewer-safe minimum-context data shaping.
* Add frontend routing, session state, protected-route behavior, public-route behavior, and role-aware navigation.
* Add backend, frontend, and Playwright coverage for ATS-US-001 only.

## Out of Scope

* Job creation/editing/closing workflows from ATS-US-002 and ATS-US-004.
* Public jobs browsing behavior from ATS-US-005 beyond anonymous route/page/API accessibility scaffolding.
* Apply form submission behavior from ATS-US-006.
* Search/filter workflows from ATS-US-008 and ATS-US-009.
* Stage/status transition logic from ATS-US-012.
* Interview CRUD, feedback submission, communication logging, offers, final decisions, dashboard analytics, and user administration.

## Impacted Layers

* Prisma schema and migrations
* Seed/test data
* Backend route/controller/service/middleware layers
* Backend shared types and error handling
* Frontend routes, pages, components, services, and session state
* Frontend shared types and guard components
* Jest + supertest backend tests
* Jest + Testing Library frontend tests
* Playwright E2E coverage
* Cleanup of sample candidate scaffolding already present in the repo screenshots

## Data Model Impact Summary

* Because no scope-bearing business entities exist yet, ATS-US-001 needs the **minimum new persistence layer** to express auth and scope:

    * `StaffUser` with role and credential/session-linked identity fields
    * `JobOpening` with ownership/assignment fields needed for recruiter and hiring manager scope
    * `CandidateProfile` with candidate identity, CV, and note-bearing fields needed for interviewer-safe access
    * `JobApplication` with links to candidate, job, recruiter, and hiring manager
    * `InterviewRecord` with interviewer assignment and note-bearing interview context
* This story should create only the minimal subset of fields needed for access control, seeded auth, and read visibility. Full workflow fields should remain deferred unless they are required to prevent near-term schema churn. The canonical broader ATS data model remains defined in the attached product artifacts.

# Execution Strategy

## Recommended Delivery Order

1. Audit and normalize the current sample scaffolding so the story extends existing patterns instead of fighting them.
2. Define the canonical ATS-US-001 access matrix, route split, and minimal entity subset.
3. Add the minimal Prisma schema and seed data needed for role/scope evaluation.
4. Add backend auth/session and authorization foundations before any protected resources.
5. Add minimal protected internal read surfaces and anonymous public route stubs.
6. Add frontend session bootstrap, protected/public routing, and placeholder internal/public pages.
7. Add automated coverage across backend, frontend, and E2E.
8. Run a final scope-creep audit so ATS-US-001 does not accidentally absorb later stories.

## Risk Areas

* The story is foundational and the repo currently contains only sample scaffolding, so overbuilding is the main risk.
* Interviewer minimum context is intentionally narrow in the source and can easily leak broader application data if contracts are not shaped explicitly.
* Because no business logic exists, the plan must create enough read surfaces to enforce scope without sliding into ATS-US-002 through ATS-US-006.
* Sample candidate modules/pages may conflict with the actual ATS route/entity conventions if left in place.

## Dependency Notes

* Backend authorization must be authoritative; frontend guards are secondary UX protection only.
* Minimal resource entities must exist before scope checks can be meaningful.
* Session bootstrap must exist before protected internal routes/pages can be tested.
* Public candidate pages must be created as anonymous shells now, but their actual business logic remains for later stories.
* Stage/status mutation is deferred, so this story should only create policy boundaries that prevent accidental future bypasses, not the workflows themselves.

# Task Plan

## Phase 0: Discovery and Alignment

### Task ID: T-001

**Title:** Audit the current sample scaffold and classify reusable patterns
**Purpose:** Establish exactly which existing sample backend/frontend files should be reused, replaced, or retired before ATS-specific work starts
**Depends on:** None
**Areas to inspect/modify:**

* `backend/src/controllers/candidateController.ts`
* `backend/src/routes/candidateRoutes.ts`
* `backend/src/services/candidateService.ts`
* `backend/src/tests/candidate.test.ts`
* `backend/src/types/candidate.ts`
* `frontend/src/components/AddCandidateForm.tsx`
* `frontend/src/pages/AddCandidatePage.tsx`
* `frontend/src/pages/HomePage.tsx`
* `frontend/src/services/candidateService.ts`
* `frontend/src/tests/AddCandidateForm.test.tsx`
* `frontend/src/App.tsx`
  **Detailed actions:**

1. Inspect all current sample candidate files and document whether each file contains reusable structural patterns or sample-domain behavior that conflicts with ATS-US-001.
2. Confirm which route/page/test patterns should be preserved because they align with `backend.md` and `frontend.md`.
3. Mark all sample files as one of: reuse as pattern, refactor into ATS module, or retire from active routing.
   **Completion criteria:**

* Every current sample file has a disposition decision.
* No later task needs to guess whether sample candidate scaffolding remains active.

### Task ID: T-002

**Title:** Freeze the ATS-US-001 role and scope matrix
**Purpose:** Create one authoritative access matrix so backend, frontend, and tests use the same rules
**Depends on:** T-001
**Areas to inspect/modify:**

* New shared planning artifact or contract module
* `backend/src/types/`
* `frontend/src/types/`
  **Detailed actions:**

1. Define the allowed capabilities for HR Admin / Manager, Recruiter, Hiring Manager, Interviewer, and Candidate.
2. Define the scope source for each role: global, assigned job, owned job, assigned interview, or public anonymous.
3. Explicitly record that Hiring Manager direct stage/status mutation remains blocked and deferred, not implemented in this story.
   **Completion criteria:**

* A single role/scope matrix exists and is referenced by later tasks.
* The matrix matches ATS-US-001 wording and does not introduce new role behavior.

### Task ID: T-003

**Title:** Freeze the canonical route and access surface split
**Purpose:** Prevent route sprawl and keep internal/public boundaries stable from the first story
**Depends on:** T-002
**Areas to inspect/modify:**

* `frontend/src/App.tsx`
* `backend/src/routes/index.ts`
* Route contract documentation or constants module
  **Detailed actions:**

1. Confirm the internal protected surface: `/dashboard`, `/jobs`, `/jobs/:jobId`, `/applications`, `/applications/:applicationId`, `/interviews`.
2. Confirm the public anonymous surface: `/careers`, `/careers/:jobId`, `/careers/:jobId/apply`, `/careers/application-submitted`.
3. Reuse the existing root page as the staff access entry point instead of inventing additional workflow routes unless repo constraints require otherwise.
   **Completion criteria:**

* The route split is documented and stable.
* Internal and public surfaces are clearly separated before implementation starts.

### Task ID: T-004

**Title:** Define the minimal ATS-US-001 entity subset
**Purpose:** Keep schema work limited to what is necessary for access control and scope evaluation
**Depends on:** T-002
**Areas to inspect/modify:**

* `backend/prisma/schema.prisma`
* Shared contract notes
  **Detailed actions:**

1. List the minimum entities required for ATS-US-001: StaffUser, JobOpening, CandidateProfile, JobApplication, InterviewRecord.
2. For each entity, list only the fields needed for identity, assignments, ownership, public/internal visibility, CV access, and relevant notes.
3. Exclude entities and fields that belong only to later stories unless they are required to keep the model coherent.
   **Completion criteria:**

* The schema scope for this story is explicitly bounded.
* No later workflow entity is included without a direct ATS-US-001 need.

## Phase 1: Data Model and Backend Contract Planning

### Task ID: T-005

**Title:** Plan the staff authentication and session contract
**Purpose:** Define the simplest internal auth/session shape before building middleware or UI
**Depends on:** T-002, T-003
**Areas to inspect/modify:**

* `backend/src/types/`
* `backend/src/middleware/`
* `frontend/src/services/`
* `frontend/src/types/`
  **Detailed actions:**

1. Define the minimal StaffUser auth fields required for seeded sign-in.
2. Define the session payload shape returned to the frontend and attached to protected backend requests.
3. Define the missing-auth and invalid-auth outcomes using `401`, and the insufficient-scope outcome using `403`.
   **Completion criteria:**

* Staff identity, session payload, and denial semantics are documented.
* Later auth and route tasks can implement against one stable contract.

### Task ID: T-006

**Title:** Plan the interviewer-safe minimum-context contract
**Purpose:** Convert the source wording about interviewer visibility into an explicit data contract boundary
**Depends on:** T-002, T-004
**Areas to inspect/modify:**

* `backend/src/types/`
* `frontend/src/types/`
* Response contract notes
  **Detailed actions:**

1. Lock the minimum interviewer-visible payload to the narrowest set needed to show an assigned interview, candidate CV, and relevant notes.
2. Explicitly exclude general job/application browsing fields not required for assigned interview use.
3. Mark broader application detail rendering as deferred to ATS-US-010 and ATS-US-013.
   **Completion criteria:**

* A minimal interviewer-safe response contract exists.
* The contract prevents accidental leakage of broader application data.

### Task ID: T-007

**Title:** Plan the minimal backend response contracts for protected and public reads
**Purpose:** Prevent service/controller drift and ensure DTO boundaries exist before endpoint creation
**Depends on:** T-003, T-004, T-005, T-006
**Areas to inspect/modify:**

* `backend/src/types/`
* `frontend/src/types/`
  **Detailed actions:**

1. Define DTO families for staff session, job summary/detail, application summary/detail, interview summary/detail, and public job placeholder payloads.
2. Ensure internal DTOs can differ by access surface where needed, especially for interviewer-safe detail responses.
3. Ensure all DTOs align with backend standards that response types should avoid sensitive/heavy fields unless explicitly needed.
   **Completion criteria:**

* DTO shapes exist for each required ATS-US-001 surface.
* Controller/service tasks have clear response targets.

### Task ID: T-008

**Title:** Plan the seed and fixture matrix for role/scope testing
**Purpose:** Ensure every access scenario can be exercised deterministically in backend, frontend, and E2E tests
**Depends on:** T-002, T-004, T-005
**Areas to inspect/modify:**

* `backend/prisma/`
* `backend/src/tests/`
* `e2e/`
* Shared fixture notes
  **Detailed actions:**

1. Define the minimum seeded staff users for all roles.
2. Define in-scope and out-of-scope jobs, applications, interviews, and candidate data needed for authorization tests.
3. Define which fixture variants are needed for admin, recruiter, hiring manager, interviewer, anonymous candidate, missing-auth, and forbidden cases.
   **Completion criteria:**

* Every acceptance criterion has matching seed/fixture coverage.
* No later test task needs to invent scenario data.

## Phase 2: Backend Implementation Planning

### Task ID: T-009

**Title:** Extend Prisma schema with the ATS-US-001 entity subset
**Purpose:** Create the persistence layer needed for role, scope, and assigned-resource evaluation
**Depends on:** T-004, T-005
**Areas to inspect/modify:**

* `backend/prisma/schema.prisma`
  **Detailed actions:**

1. Add `StaffUser` with role and seeded-auth fields required for internal sign-in.
2. Add `JobOpening`, `CandidateProfile`, `JobApplication`, and `InterviewRecord` with only the minimum fields and relations needed for access control.
3. Reuse the existing CV storage pattern already implied by the repo’s file-upload rules rather than inventing a second file-handling model.
   **Completion criteria:**

* Schema supports all role/scope relationships required by ATS-US-001.
* No unnecessary later-story tables or fields are introduced.

### Task ID: T-010

**Title:** Create migration and seed scaffolding for role/scope scenarios
**Purpose:** Make the new schema usable for local development, automated tests, and E2E access cases
**Depends on:** T-009, T-008
**Areas to inspect/modify:**

* `backend/prisma/migrations/`
* Seed entry points if present
* `.env.example` if new required config is introduced
  **Detailed actions:**

1. Add the migration plan for the new ATS-US-001 entities and relations.
2. Add seeded staff users and seeded in-scope/out-of-scope resource records.
3. Keep seed data minimal and story-focused so it supports auth testing without embedding later workflow logic.
   **Completion criteria:**

* Local and test environments can materialize the minimum authorization dataset.
* Seed data covers all required roles and scope permutations.

### Task ID: T-011

**Title:** Add backend role, route, and request-context types
**Purpose:** Give middleware, controllers, and services a shared typed vocabulary
**Depends on:** T-002, T-003, T-005
**Areas to inspect/modify:**

* `backend/src/types/`
* Request type augmentation location if used
  **Detailed actions:**

1. Add role enums or literal types that match the approved product vocabulary.
2. Add typed request-context support for resolved staff session data.
3. Add route-level/shared constants for protected and public access boundaries if the repo does not already have them.
   **Completion criteria:**

* Backend role and session context types are canonical.
* All later middleware and controller tasks can consume typed request context.

### Task ID: T-012

**Title:** Add backend auth/session middleware foundation
**Purpose:** Resolve staff identity for internal requests and leave public candidate surfaces anonymous
**Depends on:** T-005, T-011
**Areas to inspect/modify:**

* `backend/src/middleware/`
* `backend/src/index.ts`
* `backend/src/routes/index.ts`
  **Detailed actions:**

1. Add middleware that resolves and validates the internal staff session.
2. Ensure missing or invalid session results in a `401` response using the standard `errors` shape.
3. Ensure public candidate routes bypass staff auth requirements.
   **Completion criteria:**

* Protected requests without valid staff session fail with `401`.
* Public candidate routes remain accessible without staff auth.

### Task ID: T-013

**Title:** Add backend auth/session controllers, services, and routes
**Purpose:** Provide the minimal internal sign-in, sign-out, and current-session API needed by the frontend
**Depends on:** T-010, T-012
**Areas to inspect/modify:**

* `backend/src/routes/`
* `backend/src/controllers/`
* `backend/src/services/`
* `backend/src/types/`
  **Detailed actions:**

1. Create the minimal auth route file following the repo route/controller/service pattern.
2. Add controller and service boundaries for sign-in, sign-out, and current session resolution.
3. Keep the implementation limited to seeded staff identity for MVP scaffolding and do not add user administration.
   **Completion criteria:**

* The frontend has stable auth/session endpoints to integrate with.
* Backend auth flow stays minimal and story-scoped.

### Task ID: T-014

**Title:** Add reusable role-check and scope-check helpers
**Purpose:** Centralize authorization logic so resource modules do not duplicate access decisions
**Depends on:** T-011, T-012, T-013
**Areas to inspect/modify:**

* `backend/src/services/` or dedicated authz helper module
* `backend/src/types/`
  **Detailed actions:**

1. Add helpers that evaluate global admin access, recruiter assignment, hiring-manager ownership, and interviewer assignment.
2. Keep role checks and scope checks separate, then compose them.
3. Add a guard path for `403` insufficient-role or insufficient-scope failures.
   **Completion criteria:**

* Shared authorization helpers exist for all ATS-US-001 roles.
* Later route/service tasks do not need ad hoc access branching.

### Task ID: T-015

**Title:** Create minimal internal jobs read endpoints with scope enforcement
**Purpose:** Provide the first protected resource surface for job visibility rules
**Depends on:** T-010, T-014
**Areas to inspect/modify:**

* `backend/src/routes/`
* `backend/src/controllers/`
* `backend/src/services/`
* `backend/src/types/`
* `backend/src/tests/`
  **Detailed actions:**

1. Add minimal jobs list/detail read routes aligned to the canonical internal surface.
2. Enforce HR Admin full visibility, recruiter assigned-job visibility, and hiring-manager owned-job visibility.
3. Return `403` for out-of-scope protected requests rather than exposing unrelated job data.
   **Completion criteria:**

* Internal jobs read endpoints exist and enforce scope correctly.
* No unrelated job data is returned to recruiter or hiring manager.

### Task ID: T-016

**Title:** Create minimal internal applications read endpoints with scope enforcement
**Purpose:** Provide the protected application visibility surface required by ATS-US-001
**Depends on:** T-010, T-014
**Areas to inspect/modify:**

* `backend/src/routes/`
* `backend/src/controllers/`
* `backend/src/services/`
* `backend/src/types/`
* `backend/src/tests/`
  **Detailed actions:**

1. Add minimal applications list/detail read routes aligned to the canonical internal surface.
2. Enforce recruiter access only to assigned-job applications and hiring-manager access only to owned-job applications.
3. Shape responses so they stay minimal and do not imply stage/status mutation support.
   **Completion criteria:**

* Internal applications read endpoints exist and enforce role/scope correctly.
* Hiring Manager can review within scope without receiving mutation capabilities.

### Task ID: T-017

**Title:** Create minimal internal interviews read endpoints with interviewer-safe detail shaping
**Purpose:** Implement the strictest ATS-US-001 access rule without exposing broader application browsing
**Depends on:** T-010, T-014, T-006
**Areas to inspect/modify:**

* `backend/src/routes/`
* `backend/src/controllers/`
* `backend/src/services/`
* `backend/src/types/`
* `backend/src/tests/`
  **Detailed actions:**

1. Add minimal interviews list/detail read routes for assigned interview visibility.
2. Restrict Interviewer access to assigned interviews only.
3. Return only the interviewer-safe minimum context, including candidate CV and relevant notes, while preventing unrelated candidate/application browsing.
   **Completion criteria:**

* Interviewer access is limited to assigned interviews.
* Interview detail payloads are narrower than general internal detail payloads.

### Task ID: T-018

**Title:** Add anonymous public route stubs for candidate-facing surfaces
**Purpose:** Establish the public/no-auth side of ATS-US-001 without implementing later business flows
**Depends on:** T-003, T-012
**Areas to inspect/modify:**

* `backend/src/routes/`
* `backend/src/controllers/`
* `backend/src/services/`
* `backend/src/tests/`
  **Detailed actions:**

1. Add placeholder public routes aligned to the canonical careers list, public job detail, apply entry, and submission confirmation surfaces.
2. Keep these routes anonymous and free of internal workflow data.
3. Return minimal placeholder-safe payloads until ATS-US-005 and ATS-US-006 implement full behavior.
   **Completion criteria:**

* Public routes exist and are auth-exempt.
* Public route responses do not expose internal ATS data.

### Task ID: T-019

**Title:** Standardize auth and authz error handling across controllers
**Purpose:** Ensure all denial paths follow backend error-shape conventions
**Depends on:** T-012, T-014, T-015, T-016, T-017, T-018
**Areas to inspect/modify:**

* `backend/src/controllers/`
* `backend/src/index.ts`
* Shared error helpers if needed
  **Detailed actions:**

1. Add consistent `401` handling for missing or invalid auth.
2. Add consistent `403` handling for insufficient role/scope.
3. Ensure responses use the `errors` array structure expected by frontend services.
   **Completion criteria:**

* All auth denial paths return consistent payload shapes.
* Controllers do not use inconsistent ad hoc denial responses.

### Task ID: T-020

**Title:** Register new backend routes and align Swagger docs
**Purpose:** Make the new auth, internal, and public surfaces discoverable and documented
**Depends on:** T-013, T-015, T-016, T-017, T-018
**Areas to inspect/modify:**

* `backend/src/routes/index.ts`
* New route files under `backend/src/routes/`
* `backend/src/config/swagger.ts` if needed
  **Detailed actions:**

1. Register each new route file in the route aggregator.
2. Add route-level Swagger annotations following the backend pattern.
3. Verify that public and protected routes are clearly identified in the route definitions.
   **Completion criteria:**

* All ATS-US-001 routes are registered and reachable.
* Swagger documentation reflects the new route surfaces.

### Task ID: T-021

**Title:** Retire or refactor sample candidate backend modules
**Purpose:** Remove sample-domain confusion and keep the backend aligned to ATS vocabulary
**Depends on:** T-001, T-020
**Areas to inspect/modify:**

* Existing sample candidate controller/route/service/type/test files
  **Detailed actions:**

1. Remove sample candidate routes from the active route aggregator if they do not belong to ATS-US-001.
2. Preserve any reusable structural patterns while eliminating conflicting sample-domain behavior.
3. Update tests or references that still assume the sample candidate endpoint is the active product surface.
   **Completion criteria:**

* Sample candidate backend behavior no longer conflicts with ATS-US-001.
* The active backend surface uses ATS-specific modules only.

## Phase 3: Frontend Implementation Planning

### Task ID: T-022

**Title:** Replace the sample frontend route map with the ATS canonical route structure
**Purpose:** Establish the internal/public split at the router level before page implementation expands
**Depends on:** T-003
**Areas to inspect/modify:**

* `frontend/src/App.tsx`
* `frontend/src/index.tsx`
* `frontend/src/components/Layout.tsx`
  **Detailed actions:**

1. Replace sample routing with the protected internal route set and the anonymous public route set.
2. Keep the root entry point reserved for staff access bootstrap so public routes stay under `/careers`.
3. Add not-found handling only if required by the current router setup.
   **Completion criteria:**

* The frontend route tree matches the ATS canonical structure.
* Internal and public route branches are separated.

### Task ID: T-023

**Title:** Add frontend session service and session state model
**Purpose:** Give the internal app a stable way to sign in, sign out, and resolve current staff identity
**Depends on:** T-013, T-022
**Areas to inspect/modify:**

* `frontend/src/services/`
* `frontend/src/types/`
* New session/auth state module if needed
  **Detailed actions:**

1. Add a frontend service for sign-in, sign-out, and current-session lookup using relative fetch calls.
2. Add shared types for session payloads and auth error handling.
3. Ensure the service follows the repo’s `ApiRequestError` and network-error conventions.
   **Completion criteria:**

* Frontend can request and interpret current staff session state.
* Session service behavior matches backend contract and frontend error patterns.

### Task ID: T-024

**Title:** Add internal staff sign-in page or entry flow
**Purpose:** Create the minimal UI needed to establish staff identity for protected internal routes
**Depends on:** T-023
**Areas to inspect/modify:**

* `frontend/src/pages/HomePage.tsx` or new auth entry page
* `frontend/src/components/`
* `frontend/src/tests/`
  **Detailed actions:**

1. Reuse the current root page as the internal staff access entry point unless repo constraints force a dedicated auth page.
2. Add the simplest seeded-staff sign-in UI needed for MVP testing.
3. Keep the UI minimal and avoid invitation, registration, password-reset, or user-management behavior.
   **Completion criteria:**

* Internal users have a working entry flow to establish session state.
* The flow remains minimal and story-scoped.

### Task ID: T-025

**Title:** Add frontend session provider or bootstrap mechanism
**Purpose:** Make current staff identity available to protected routes, navigation, and page loaders
**Depends on:** T-023, T-024
**Areas to inspect/modify:**

* `frontend/src/index.tsx`
* `frontend/src/App.tsx`
* New provider/hook module if needed
  **Detailed actions:**

1. Add a shared session state container or bootstrap hook for the internal app.
2. Load current session state before protected pages render.
3. Define explicit loading, missing-session, and signed-in states.
   **Completion criteria:**

* Protected routes can read a consistent staff session state.
* Public routes do not depend on internal session bootstrap.

### Task ID: T-026

**Title:** Add protected-route guard behavior for internal pages
**Purpose:** Prevent anonymous users from accessing internal ATS pages
**Depends on:** T-022, T-025
**Areas to inspect/modify:**

* `frontend/src/App.tsx`
* New protected-route component
* `frontend/src/components/Layout.tsx`
  **Detailed actions:**

1. Add a route guard that blocks access to internal pages without a resolved staff session.
2. Redirect or render the correct missing-auth state for protected routes.
3. Keep public candidate pages outside this guard.
   **Completion criteria:**

* Internal routes are inaccessible without valid staff session.
* Public candidate routes remain reachable without staff auth.

### Task ID: T-027

**Title:** Add anonymous public route rendering for candidate surfaces
**Purpose:** Build the public half of ATS-US-001 at the frontend routing layer
**Depends on:** T-022
**Areas to inspect/modify:**

* `frontend/src/pages/`
* `frontend/src/components/Layout.tsx`
* `frontend/src/App.tsx`
  **Detailed actions:**

1. Add placeholder pages for careers list, public job detail, apply entry, and submission confirmation.
2. Keep these pages anonymous and free of internal navigation or workflow details.
3. Ensure public pages do not display candidate portal affordances, saved jobs, or status-tracking language.
   **Completion criteria:**

* Public candidate pages render without internal auth.
* Public pages do not expose internal ATS workflow UI.

### Task ID: T-028

**Title:** Add internal shell pages for protected ATS surfaces
**Purpose:** Provide the first internal pages needed to prove route protection and role-based visibility
**Depends on:** T-026
**Areas to inspect/modify:**

* `frontend/src/pages/`
* `frontend/src/components/Layout.tsx`
  **Detailed actions:**

1. Add protected placeholder pages for dashboard, jobs, applications, application detail, and interviews.
2. Keep these pages minimal and access-focused; do not add later-story business controls.
3. Ensure each page has stable containers for future stories to extend.
   **Completion criteria:**

* All protected ATS pages resolve without runtime errors.
* No page introduces workflow features beyond visibility and access boundaries.

### Task ID: T-029

**Title:** Add frontend services for jobs, applications, interviews, and public route stubs
**Purpose:** Connect the new pages to the new ATS-US-001 backend surfaces using repo-standard service patterns
**Depends on:** T-015, T-016, T-017, T-018, T-023
**Areas to inspect/modify:**

* `frontend/src/services/`
* `frontend/src/types/`
  **Detailed actions:**

1. Add one frontend service per new backend entity surface.
2. Add typed handling for `401`, `403`, empty responses, and placeholder public payloads.
3. Keep service responsibilities narrow and aligned to backend route boundaries.
   **Completion criteria:**

* Each ATS-US-001 page has a corresponding service layer entry point.
* Service behavior follows frontend standards and error conventions.

### Task ID: T-030

**Title:** Add role-aware internal navigation and access-state rendering
**Purpose:** Ensure the UI does not invite users into paths they should not use
**Depends on:** T-025, T-028, T-029
**Areas to inspect/modify:**

* `frontend/src/components/Layout.tsx`
* Navigation components
* Protected pages
  **Detailed actions:**

1. Add role-aware navigation visibility for internal staff roles.
2. Add explicit unauthorized (`401`) and forbidden (`403`) UI states on protected pages.
3. Ensure UI-level restrictions are additive and never replace backend enforcement.
   **Completion criteria:**

* Navigation differs appropriately by role.
* Protected pages render correct denial states instead of failing silently.

### Task ID: T-031

**Title:** Add interviewer-safe interview detail rendering
**Purpose:** Keep the frontend aligned with the narrow interviewer payload contract
**Depends on:** T-006, T-017, T-029
**Areas to inspect/modify:**

* Interview-related pages/components
* Shared frontend types
  **Detailed actions:**

1. Build interview detail rendering so it works with the narrowed interviewer-safe payload.
2. Prevent the interview UI from expecting broader application-detail fields.
3. Ensure the UI cannot be used to browse unrelated candidates or applications from interviewer views.
   **Completion criteria:**

* Interviewer views render successfully with minimal payloads.
* No broader application data is required to render assigned interview detail.

### Task ID: T-032

**Title:** Retire or replace sample candidate frontend artifacts
**Purpose:** Remove sample-domain confusion from the first ATS story
**Depends on:** T-001, T-022, T-024, T-027
**Areas to inspect/modify:**

* `frontend/src/components/AddCandidateForm.tsx`
* `frontend/src/pages/AddCandidatePage.tsx`
* `frontend/src/services/candidateService.ts`
* `frontend/src/tests/AddCandidateForm.test.tsx`
* Any related imports in `App.tsx`
  **Detailed actions:**

1. Remove sample candidate pages from active routing.
2. Preserve only reusable UI/testing patterns that fit the ATS route and service model.
3. Update references so the app no longer exposes the sample add-candidate flow as product behavior.
   **Completion criteria:**

* Sample candidate artifacts no longer shape active app behavior.
* Active frontend routes and services are ATS-specific.

## Phase 4: Test Planning

### Task ID: T-033

**Title:** Add backend auth/session integration tests
**Purpose:** Verify sign-in, sign-out, current-session, and missing-auth behavior through the full Express stack
**Depends on:** T-013, T-019
**Areas to inspect/modify:**

* `backend/src/tests/`
* Shared backend fixtures/mocks
  **Detailed actions:**

1. Add tests for successful seeded staff sign-in and current-session retrieval.
2. Add tests for missing or invalid auth on protected routes returning `401`.
3. Add tests ensuring public candidate routes remain reachable without staff auth.
   **Completion criteria:**

* Backend auth/session routes are covered end to end.
* Missing-auth and public-route behaviors are explicitly tested.

### Task ID: T-034

**Title:** Add backend scope-enforcement tests for jobs and applications
**Purpose:** Prove recruiter, hiring manager, and admin visibility rules at the API layer
**Depends on:** T-015, T-016, T-033
**Areas to inspect/modify:**

* `backend/src/tests/`
* Shared backend fixtures/mocks
  **Detailed actions:**

1. Add admin tests confirming global jobs/application visibility.
2. Add recruiter tests confirming access only to assigned jobs/applications and denial for unrelated records.
3. Add hiring-manager tests confirming owned-job access and denial for unrelated records.
   **Completion criteria:**

* Job and application scope rules are covered by integration tests.
* Out-of-scope reads are explicitly denied and tested.

### Task ID: T-035

**Title:** Add backend interviewer and public-access tests
**Purpose:** Cover the narrowest and most leakage-prone ATS-US-001 rules
**Depends on:** T-017, T-018, T-033
**Areas to inspect/modify:**

* `backend/src/tests/`
* Shared backend fixtures/mocks
  **Detailed actions:**

1. Add interviewer tests confirming access only to assigned interviews.
2. Add interviewer tests confirming candidate CV and relevant notes are present while unrelated browsing data is not.
3. Add anonymous-candidate tests confirming internal workflow data is not exposed through public pages/APIs.
   **Completion criteria:**

* Interviewer-safe access is covered by tests.
* Public candidate access constraints are covered by tests.

### Task ID: T-036

**Title:** Add frontend session and route-guard tests
**Purpose:** Verify internal/public route separation and sign-in state handling in the UI
**Depends on:** T-024, T-025, T-026, T-027
**Areas to inspect/modify:**

* `frontend/src/tests/`
* Shared test render helpers and mocks
  **Detailed actions:**

1. Add tests for protected internal routes without session.
2. Add tests for protected internal routes with a valid session.
3. Add tests for public candidate routes rendering without session.
   **Completion criteria:**

* Frontend route guards are test-backed.
* Public/internal route behavior is proven in component tests.

### Task ID: T-037

**Title:** Add frontend role-aware rendering and denial-state tests
**Purpose:** Verify that role-aware navigation and interviewer-safe rendering behave correctly
**Depends on:** T-030, T-031
**Areas to inspect/modify:**

* `frontend/src/tests/`
* Shared mocked services under `frontend/src/tests/__mocks__/`
  **Detailed actions:**

1. Add tests for role-based navigation differences.
2. Add tests for `401` and `403` UI states on protected pages.
3. Add tests confirming interviewer views render correctly with the narrowed payload and no broader application browsing.
   **Completion criteria:**

* Role-aware UI behavior is covered.
* Denial and narrowed-payload states are covered.

### Task ID: T-038

**Title:** Add Playwright ATS-US-001 end-to-end journeys
**Purpose:** Validate the public/internal access split and real session behavior in the browser
**Depends on:** T-033, T-036, T-037
**Areas to inspect/modify:**

* `e2e/`
  **Detailed actions:**

1. Add an anonymous-candidate journey covering public careers, public job detail, apply entry, and submission confirmation route accessibility.
2. Add an internal staff journey covering sign-in and access to protected internal pages.
3. Add forbidden/out-of-scope journeys for recruiter, hiring manager, and interviewer access boundaries.
   **Completion criteria:**

* Browser-level coverage exists for the public/internal split.
* At least one forbidden scope case is validated end to end.

## Phase 5: Integration and Regression Planning

### Task ID: T-039

**Title:** Verify cross-layer contract alignment
**Purpose:** Ensure schema, backend DTOs, frontend types, and route trees all agree before the first story closes
**Depends on:** T-020, T-029, T-038
**Areas to inspect/modify:**

* Backend and frontend shared contract locations
* Tests and route maps
  **Detailed actions:**

1. Compare backend DTOs against frontend types and service expectations.
2. Compare protected/public route definitions across backend and frontend.
3. Resolve any mismatch before later stories build on these foundations.
   **Completion criteria:**

* No contract mismatch remains between backend and frontend for ATS-US-001.
* Route names and payload expectations are stable.

### Task ID: T-040

**Title:** Run a regression audit against sample scaffold leakage and future-story creep
**Purpose:** Keep ATS-US-001 isolated and prevent accidental absorption of later backlog items
**Depends on:** T-021, T-032, T-039
**Areas to inspect/modify:**

* Changed files list
* Active route map
* Active page/service/test surface
  **Detailed actions:**

1. Confirm no sample candidate flow remains reachable in the active product.
2. Confirm no ATS-US-002+ business workflows were introduced beyond the minimum ATS-US-001 read shells and public placeholders.
3. Confirm no stage/status mutation workflows, apply submission workflows, search/filter flows, or dashboard logic slipped into the story.
   **Completion criteria:**

* ATS-US-001 remains scoped to access control and foundational scaffolding.
* The active surface is clean and future-story ready.

## Phase 6: Self-Audit and Gap Check

### Task ID: T-041

**Title:** Audit the finished plan against ATS-US-001 and repository rules
**Purpose:** Ensure the implementation plan is complete, non-duplicative, and execution-ready before handoff
**Depends on:** T-040
**Areas to inspect/modify:**

* Final plan checklist
* User story acceptance criteria
* `backend.md`
* `frontend.md`
  **Detailed actions:**

1. Map every ATS-US-001 acceptance criterion to at least one backend task, one frontend task, and one verification path where applicable.
2. Remove any task that belongs only to a later user story.
3. Confirm every task has a dependency, file area, concrete actions, and objective completion criteria.
   **Completion criteria:**

* The task plan fully covers ATS-US-001 end to end.
* No task is vague, duplicated, or out of scope.

# Test Coverage Map

## Backend Tests to Add or Update

* Auth/session route tests for sign-in, sign-out, current session, and missing-auth `401`.
* Protected jobs read tests for admin global access, recruiter assigned-job access, hiring-manager owned-job access, and forbidden unrelated access.
* Protected applications read tests for admin global access, recruiter assigned-application access, hiring-manager owned-application access, and forbidden unrelated access.
* Interview read tests for assigned interviewer access only, with interviewer-safe minimum payload verification.
* Public route tests for anonymous access and absence of internal workflow data.
* Error-shape tests confirming `401` and `403` responses follow the backend `errors` array convention.

## Frontend Tests to Add or Update

* Router tests for protected internal routes without session.
* Router tests for protected internal routes with valid session.
* Public page tests for careers, job detail, apply entry, and submission confirmation without session.
* Session entry/sign-in page tests.
* Role-aware navigation tests for admin, recruiter, hiring manager, and interviewer.
* Denial-state tests for `401` and `403`.
* Interviewer-safe rendering tests using the narrowed interview detail payload.

## E2E Scenarios to Add or Update

* Anonymous user can reach public candidate pages and cannot reach protected internal pages.
* Staff user can sign in and reach protected internal pages.
* Recruiter is denied an unrelated job or application.
* Hiring Manager is denied an unrelated job or application.
* Interviewer can open only assigned interview detail and cannot browse unrelated candidate/application detail.
* Public candidate pages do not surface internal workflow data.

## Regression Checks

* Active route tree contains only ATS-specific internal/public surfaces plus the minimal staff access entry point.
* Sample candidate scaffolding is no longer exposed through active routes.
* Protected API routes cannot be called anonymously.
* Public routes stay anonymous after auth middleware is introduced.
* Frontend services continue to use relative fetch URLs and `ApiRequestError`.
* Backend continues to use route/controller/service layering and standard error payload shape.

# Self-Audit Summary

## Coverage Against the User Story

* The plan covers the full ATS-US-001 access model across backend, frontend, schema, session handling, and tests.
* It covers all named roles, scope rules, anonymous public candidate access, and denial behavior.
* It deliberately avoids planning stage/status mutation workflows, while still preserving the “Hiring Manager cannot directly mutate stage/status” rule as an authorization contract boundary.

## Coverage Against Business Rules

* The plan preserves the internal staff app vs public careers page split.
* It preserves candidate anonymity and the no-candidate-portal rule.
* It preserves role-based + scope-based access as the core access model.
* It preserves the interviewer minimum-context rule and keeps broader application detail out of this story.

## Coverage Against Frontend and Backend Rules

* Backend tasks follow routes/controllers/services layering, route registration patterns, validation/error conventions, and Jest + supertest testing style.
* Frontend tasks follow React Router v6, service-per-entity, `ApiRequestError`, accessibility requirements, and Testing Library patterns.

## Remaining Missing Information

* The exact final interviewer-safe field whitelist is still not explicitly enumerated in the source documents.
* The exact final seed credential UX for internal staff is not specified beyond “simple seeded staff-session mechanism.”
* The exact neutral root-entry UX is not specified; this plan reuses the existing root page to avoid inventing extra product routes.

## Assumptions Made

* Use a simple server-managed cookie session for internal staff auth because no auth exists and the user requested the simplest standard approach.
* Reuse the existing root page as the minimal staff access entry point instead of inventing a non-canonical business route.
* Build only the minimum read-only resource surfaces needed to make role/scope enforcement real and testable from the first story.

## Blockers

* No blocking product ambiguity remains for planning.
* The only remaining uncertainty is implementation-detail tuning, not story readiness.

## Final Verdict

* **Ready for implementation:** Yes
* **Reason:** The story, business rules, repo constraints, and user clarifications are now sufficient to produce a complete, low-ambiguity, execution-ready plan for ATS-US-001.

# Final Planning Summary

* **Total number of tasks:** 41
* **Highest-risk tasks:** T-006, T-009, T-013, T-017, T-038
* **Earliest executable task:** T-001
* **Recommended first implementation slice:** T-002 → T-004 → T-005 → T-009 → T-012 → T-013
  This slice establishes the role/scope contract, minimal schema, and auth/session foundation before any resource or UI work branches off.

