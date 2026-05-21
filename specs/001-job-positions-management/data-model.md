# Data Model: Job Positions Management Frontend Module

## Entities

### JobPosition

Represents a hiring request or open role displayed in the dashboard, list, wizard, detail page, and analytics screens.

| Field | Type | Notes |
|---|---|---|
| id | string | Stable unique identifier |
| title | string | Position title shown in lists and headers |
| department | string | Academic or operational department |
| campusIds | string[] | One or more campuses tied to the position |
| employmentType | string | Full-time, part-time, contract, or internship |
| targetOpenings | number | Planned number of hires |
| hiredCount | number | Current successful hires |
| applicationsCount | number | Total applications received |
| interviewsCount | number | Interview count or scheduled interviews |
| conversionRate | number | Derived metric shown on detail and analytics pages |
| status | JobPositionStatus | Draft, active, closed, or archived lifecycle state |
| publishState | PublishState | Internal/public/published/unpublished state used by the UI |
| recruiterIds | string[] | Assigned recruiters |
| hiringManagerId | string | Primary hiring manager |
| deadline | string | Display date for the closing deadline |
| applicationAlias | string | Public-facing alias for the posting |
| visibility | PositionVisibility | Internal or public posting visibility |
| responsibilities | string[] | Description section content |
| requirements | string[] | Requirements section content |
| skills | string[] | Skills section content |
| benefits | string[] | Benefits section content |
| createdAt | string | Audit timestamp |
| updatedAt | string | Audit timestamp |

### Campus

Represents a hiring location or branch.

| Field | Type | Notes |
|---|---|---|
| id | string | Stable unique identifier |
| name | string | Campus display name |
| city | string | Location label for comparison views |
| colorToken | string | Used for campus tags and analytics accents |

### Recruiter

Represents an assigned recruiter or hiring stakeholder.

| Field | Type | Notes |
|---|---|---|
| id | string | Stable unique identifier |
| name | string | Display name |
| role | string | Recruiter, lead, or hiring manager role label |
| avatarUrl | string | Avatar shown in avatar groups |
| campusIds | string[] | Campuses this recruiter covers |

### HiringStage

Represents one step in the recruitment pipeline preview.

| Field | Type | Notes |
|---|---|---|
| id | string | Stable unique identifier |
| key | string | New, screening, interview-1, interview-2, offer, hired, rejected |
| label | string | Stage label |
| order | number | Sort order in the kanban preview |
| candidateCount | number | Count shown in the stage header |
| ownerId | string | Primary recruiter owner |
| colorToken | string | Stage accent for analytics and cards |

### CandidateApplication

Represents a candidate card moving through the pipeline preview.

| Field | Type | Notes |
|---|---|---|
| id | string | Stable unique identifier |
| positionId | string | Parent position |
| candidateName | string | Card title |
| stageKey | string | Current hiring stage |
| ownerId | string | Assigned recruiter |
| source | string | Job board, referral, internal, or campus source |
| lastActivityAt | string | Most recent status update |
| priority | string | Optional urgency label |

### PositionMetric

Represents a KPI tile or chart value on the dashboard and analytics pages.

| Field | Type | Notes |
|---|---|---|
| id | string | Stable unique identifier |
| label | string | KPI label |
| value | string | Display value |
| delta | string | Trend delta shown in the UI |
| trend | string | Up, down, or flat |
| context | string | Short supporting caption |

### ActivityItem

Represents a visible event in the activity log or recent updates feed.

| Field | Type | Notes |
|---|---|---|
| id | string | Stable unique identifier |
| positionId | string | Related position |
| actorName | string | Person or system source |
| action | string | Published, edited, assigned, reviewed, archived |
| timestamp | string | Display time |
| description | string | Human-readable summary |

## Relationships

- One `JobPosition` belongs to one primary department and can be linked to multiple campuses.
- One `JobPosition` can have many recruiters through `recruiterIds`.
- One `JobPosition` can have many `HiringStage` records and many `CandidateApplication` records.
- One `JobPosition` can have many `ActivityItem` records.
- `PositionMetric` entries are derived for a selected position, campus group, or dashboard summary.

## Validation Rules

- Position title, department, campus, employment type, opening count, and deadline are required in the creation flow.
- `targetOpenings` must be greater than zero.
- `hiredCount` cannot exceed `targetOpenings` in the UI summary.
- Public postings require an `applicationAlias`.
- Draft positions may omit publishing details until the final review step.
- Closed or archived positions remain visible in history views but cannot be edited as active roles.

## State Transitions

- Draft -> Published: the creation wizard completes and the posting is ready for release.
- Published -> Active: the role is open and receiving candidates.
- Active -> Closed: hiring is complete or paused.
- Closed -> Archived: the role is removed from active workflows but kept for reference.
- Any non-draft state may be duplicated into a new draft for reuse.
