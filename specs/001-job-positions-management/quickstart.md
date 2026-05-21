# Quickstart: Job Positions Management Frontend Module

## Prerequisites

- Node.js 20 or later
- npm

## Install

```bash
npm install
```

## Run the app

```bash
npm run dev
```

Open the local Vite URL shown in the terminal and navigate to the job positions module once the feature routes are wired.

## Validate the build

```bash
npm run build
npm run lint
```

## Feature entry points

The planned module surfaces are:

- Dashboard: job positions overview and hiring KPIs
- List view: searchable and filterable positions table or card grid
- New position: multi-step creation wizard
- Detail view: single position overview, applicants, pipeline, analytics, and activity
- Pipeline preview: kanban-style recruitment stages
- Analytics: hiring trends, campus comparisons, and funnel analysis

## Sample data expectations

The screens should load with representative sample data for:

- Active, draft, closed, and archived positions
- Multiple campuses
- Multiple recruiters
- Pipeline stage counts
- Dashboard and analytics KPIs

## Review checklist

- Keyboard navigation works across the primary flows
- Loading, empty, and error states are visible
- Mobile layouts collapse dense controls into a simpler view
- Status colors remain readable on light surfaces
- Charts and cards remain legible at standard desktop widths
