# Project Management Documentation

This directory contains all project management related documents for LobeChat.

## Directory Structure

- **`/prd`** - Product Requirement Documents
  - Feature specifications
  - User stories and requirements
  - Acceptance criteria

- **`/change-requests`** - Change Request Documents
  - Feature modifications
  - Bug fix requests
  - Enhancement proposals

- **`/specs`** - Technical Specifications
  - Architecture designs
  - API specifications
  - Database schemas

- **`/proposals`** - Project Proposals
  - New feature proposals
  - Refactoring proposals
  - Integration proposals

- **`/decisions`** - Architecture Decision Records (ADRs)
  - Technical decisions
  - Trade-off analyses
  - Decision rationale

## Document Templates

### PRD Template

Use `/prd/TEMPLATE.md` for new product requirement documents.

### Change Request Template

Use `/change-requests/TEMPLATE.md` for new change requests.

## Naming Convention

- PRD: `PRD-YYYY-MM-DD-feature-name.md`
- Change Request: `CR-YYYY-MM-DD-brief-description.md`
- Spec: `SPEC-YYYY-MM-DD-component-name.md`
- Proposal: `PROP-YYYY-MM-DD-proposal-title.md`
- Decision: `ADR-NNNN-decision-title.md`

## Status Labels

Documents should include a status in their front matter:

- `draft` - Work in progress
- `review` - Under review
- `approved` - Approved for implementation
- `implemented` - Completed
- `deprecated` - No longer relevant
