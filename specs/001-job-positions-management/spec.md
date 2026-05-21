# Feature Specification: Job Positions Management Frontend Module

**Feature Branch**: `001-job-positions-management`
**Created**: 2026-05-21
**Status**: Draft
**Input**: User description: "Job Positions Management Frontend Module for Học Bá Education, a premium recruitment management UI for a Chinese language education company in Vietnam."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Create and Publish a Job Position (Priority: P1)

An HR recruiter or hiring manager can open a guided creation flow, enter the information needed for a new job position, review the summary, and move the position into a publish-ready state.

**Why this priority**: Creating a position is the foundation of the module. Without this flow, the recruiting team cannot launch new hiring campaigns.

**Independent Test**: Using representative job data, a tester can complete the creation flow from start to finish, see validation feedback for missing fields, and confirm that the final review screen reflects the entered information.

**Acceptance Scenarios**:

1. **Given** the user starts a new position with no saved draft, **When** they complete the required information across the guided steps, **Then** the review screen shows a complete summary and the position can move to the publish-ready state.
2. **Given** required information is missing or inconsistent, **When** the user tries to continue, **Then** the flow highlights the missing information and prevents completion until the issue is resolved.
3. **Given** the user chooses internal-only visibility, **When** they review the posting preview, **Then** the preview clearly indicates that the role is not public.

---

### User Story 2 - Manage Positions at Scale (Priority: P1)

A recruiter can scan the dashboard, search the position list, switch between card and table views, apply filters, and perform bulk actions on multiple positions.

**Why this priority**: Most day-to-day work happens in the list and dashboard views, where teams need to understand hiring load and act quickly across many positions.

**Independent Test**: With a seeded set of positions, a tester can find a role by campus or status, switch views, and trigger a bulk action from the list surface.

**Acceptance Scenarios**:

1. **Given** multiple positions are displayed, **When** the user searches by title or filters by campus, recruiter, or status, **Then** the list updates to show only matching positions.
2. **Given** the user wants a denser or more visual view, **When** they switch between table and card layouts, **Then** the same positions remain visible with the chosen presentation style.
3. **Given** several positions are selected, **When** the user opens bulk actions, **Then** the available actions are clearly shown and scoped to the selected items.

---

### User Story 3 - Review Position Detail and Hiring Progress (Priority: P2)

A hiring manager can open a position detail page, inspect applications, interviews, conversion rate, quota progress, and navigate to applicant, pipeline, analytics, and activity information.

**Why this priority**: Once positions exist, managers need a single place to assess progress, spot risks, and take follow-up actions.

**Independent Test**: A tester can open any position detail page and verify that the header, overview metrics, tabs, and action area all reflect the selected role.

**Acceptance Scenarios**:

1. **Given** a position is selected, **When** the detail page opens, **Then** the page shows the position name, status, recruiter ownership, publish state, and quick actions.
2. **Given** the user moves between overview, applicants, pipeline, analytics, and activity, **When** they switch tabs, **Then** each tab shows the relevant information without losing the selected position context.
3. **Given** the position is nearing quota or deadline, **When** the user reviews the overview cards, **Then** the risk is visible through the metrics and status cues.

---

### User Story 4 - Compare Performance Across Campuses (Priority: P3)

An executive viewer or academic manager can use the analytics screen to compare hiring performance across campuses, see application trends, and identify funnel drop-offs.

**Why this priority**: This supports strategic decision-making after the core operational flows are in place.

**Independent Test**: A tester can inspect the analytics screen and verify that trends, comparisons, and funnel insights are presented in a readable dashboard format.

**Acceptance Scenarios**:

1. **Given** multiple campuses have hiring activity, **When** the analytics screen is opened, **Then** the campus comparison is visible and easy to interpret.
2. **Given** the user inspects the hiring funnel, **When** they review the trend and drop-off sections, **Then** the screen highlights where candidates are being lost.
3. **Given** the module has limited or no activity data, **When** the analytics view loads, **Then** the screen still presents a useful empty or low-data state rather than a blank panel.

---

### Edge Cases

- A position has no applications yet and still needs to look complete in the dashboard and detail pages.
- A position is assigned to multiple recruiters and multiple campuses at the same time.
- A position is drafted but missing key fields such as department, deadline, or hiring manager.
- A position is closed or archived but must remain readable in history and analytics.
- A recruiter or hiring manager has no positions assigned and should see a helpful empty state.
- The list contains many positions and must remain readable without overwhelming the user.
- The module opens on a mobile screen and must collapse dense controls into a simplified flow.
- Data for charts or counts is unavailable and must fail gracefully without breaking the page layout.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The module MUST present a dashboard summary for active positions, draft positions, closed positions, hiring target completion, campus comparison, new application activity, hiring velocity, and recent updates.
- **FR-002**: The module MUST provide a list surface that supports search, sticky filters, recruiter filtering, campus filtering, status filtering, and publish-state filtering.
- **FR-003**: The module MUST allow users to switch between a card-based view and a table-based view without losing the current filter or search context.
- **FR-004**: The module MUST support bulk actions on selected positions and clearly show which positions are affected before confirmation.
- **FR-005**: The module MUST provide a multi-step job position creation flow with basic information, recruitment details, description, publishing setup, and confirmation steps.
- **FR-006**: The creation flow MUST show validation guidance at the field and step level so users can see what is missing before final review.
- **FR-007**: The module MUST allow users to review a publish-ready summary before completing a new position.
- **FR-008**: The module MUST show a position detail page with a header, overview cards, tabbed sections, and a persistent quick-action area.
- **FR-009**: The module MUST show applicant, pipeline, analytics, and activity sections within the selected position context.
- **FR-010**: The module MUST present a recruitment pipeline preview that shows the hiring stages, candidate counts, recruiter ownership, and stage-level analytics.
- **FR-011**: The module MUST present an analytics screen with application trends, position performance, recruiter efficiency, campus comparisons, hiring velocity, and drop-off funnel insights.
- **FR-012**: The module MUST display status and publish-state cues using consistent labels, colors, and hierarchy so users can distinguish draft, active, published, closed, and archived positions.
- **FR-013**: The module MUST include empty, loading, and error states for each primary page so the interface remains understandable when data is incomplete or unavailable.
- **FR-014**: The module MUST adapt its layout for desktop, tablet, and mobile usage, with a dense productivity layout on desktop and a simplified list-first experience on mobile.
- **FR-015**: The module MUST support keyboard navigation, readable tables, large hit targets, and clear semantic structure across the primary flows.
- **FR-016**: The module MUST support realistic recruitment data examples for positions, campuses, recruiters, applications, quotas, and timelines so the screens remain meaningful without requiring user-generated content.

### Key Entities *(include if feature involves data)*

- **Job Position**: A hiring request or open role with a title, department, campus, employment type, target count, deadline, status, and publish state.
- **Campus**: A hiring location or branch used to group positions and compare recruiting performance.
- **Recruiter Assignment**: The people responsible for a position, including primary recruiter and supporting stakeholders.
- **Hiring Stage**: A stage in the recruitment workflow such as screening, interview, offer, hired, or rejected.
- **Position Metric**: A summary measure such as applications received, interviews scheduled, conversion rate, hiring velocity, or quota progress.
- **Activity Item**: A visible change or event related to a position, such as updates, publication changes, or workflow actions.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In usability testing, at least 90% of target users can create a new position and reach the final review step in under 5 minutes.
- **SC-002**: In usability testing, at least 90% of target users can locate a position using search or filters in under 30 seconds.
- **SC-003**: In usability testing, at least 4 out of 5 target users can explain the current hiring status of a selected position after one page visit.
- **SC-004**: In moderated review sessions, at least 80% of target users rate the module as clear, premium, and easy to use.
- **SC-005**: During accessibility review, all primary flows can be completed using keyboard input alone.
- **SC-006**: The desktop, tablet, and mobile layouts remain usable at standard viewport sizes without obscuring core actions or key hiring metrics.
- **SC-007**: For seeded sample data, users can identify positions that need attention, such as drafts, overdue roles, or quota gaps, within 20 seconds of opening the dashboard.

## Assumptions

- This feature covers only the frontend presentation layer; data storage, business rules, and server-side workflow handling are provided elsewhere.
- The module will be populated with representative recruitment data and empty states for preview and testing purposes.
- Desktop is the primary working environment, but tablet and mobile layouts must remain fully usable.
- Publish, archive, duplicate, and export actions can be represented as interface states even if the downstream effects are handled by another system.
- Campus, recruiter, and position data already exist in a source system and can be rendered in the interface.
