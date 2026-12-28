# StreetAid

Early-stage pilot: report civic issues and animals in distress, with planned AI triage and duplicate detection.

> **Status:** Preliminary. This describes the planned product; features are not built yet.

## Problem
People want to help but often don't know how, or whom to contact.

## Pilot scope
One small locality (to be decided), one report form, one responder dashboard.

| Type | Categories |
|---|---|
| Civic | Pothole, Streetlight, Waste |
| Animal | Injured, Ill, Stray |

## How it works
```mermaid
flowchart TD
    A[Resident reports: photo + location] --> B[AI triage: category, priority, duplicates]
    B --> C[Responder dashboard]
    C --> D[Reported > Accepted > In Progress > Resolved]
```

## Core features (planned)
1. Photo and location reporting
2. AI triage and duplicate detection
3. One responder dashboard with a type filter
4. Status tracking
5. Nearest-contact directory for unaccepted cases

## AI feature
An AI API suggests category and priority and flags likely duplicates among nearby open reports. **No animal diagnosis or treatment advice.**

## Roles
- **Resident:** reports and tracks cases
- **Responder:** civic staff, NGOs and animal healthcare providers
- **Admin:** verifies responders and corrects AI labels

## Data stored
Users, reports, photos, locations, status history and responder contacts.

## Tech stack (proposed)
React, Node.js, MongoDB and an AI API.

## Roadmap
| Week | Goal |
|---|---|
| 2 | Choose locality, talk to residents and an NGO, sketch screens |
| 3 | Database design, login and roles |
| 4 | Report form; deploy a basic version |
| 5 | Dashboard and status tracking |
| 6 | AI category and priority |
| 7 | Duplicate detection |
| 8 | Contact directory and admin corrections |
| 9 | User testing and fixes |
| 10 | Final deployment and demo |

## Business perspective
Free for residents and NGOs. Potential revenue (untested): dashboard subscriptions for housing societies, campuses and municipal bodies, plus CSR sponsorship.

## Context
Open Innovation project, TBI-GEU Winter Internship Program 2026 (AI-Assisted Full Stack Web Development).
