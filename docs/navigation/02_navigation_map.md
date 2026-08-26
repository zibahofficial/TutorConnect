# TutorConnect Nigeria MVP Navigation Map

## 1. Document Overview

This navigation map shows the minimum screen structure required for the TutorConnect Nigeria MVP based on the approved user stories in [docs/01_problem_usecases_user_stories.md](../01_problem_usecases_user_stories.md). It covers the three roles in scope: Parent, Tutor, and Admin. The map is intentionally limited to MVP functionality and excludes future-phase features or non-core marketplace functions.

## 2. MVP Screen Inventory

| ID | Role | Screen Name | Purpose | Entry Point | Leads To |
| --- | --- | --- | --- | --- | --- |
| P-01 | Parent | Home | Entry point for parents to begin searching for tutors. | App entry | P-02 |
| P-02 | Parent | Tutor Search | Allows parents to search for tutors using key criteria. | P-01 | P-03 |
| P-03 | Parent | Tutor Results | Shows matching tutors based on search and filter criteria. | P-02 | P-04 |
| P-04 | Parent | Tutor Profile | Displays tutor details such as subject coverage, experience, availability, and price. | P-03 | P-05 |
| P-05 | Parent | Session Request | Lets a parent submit a tutoring session request. | P-04 | Goal: Request submitted |
| T-01 | Tutor | Tutor Registration | Allows a tutor to register on the platform. | App entry / role entry | T-02 |
| T-02 | Tutor | Tutor Profile Setup | Lets a tutor create or update profile details: subjects, location, experience, availability, and price. | T-01 | T-03 |
| T-03 | Tutor | Tutor Dashboard | Central place for tutor status, profile visibility, and request overview. | T-02 | T-04 |
| T-04 | Tutor | Tutor Requests | Displays session requests received from parents. | T-03 | Goal: Respond to parent request |
| A-01 | Admin | Admin Dashboard | Entry point for administrative review and monitoring. | Admin entry | A-02, A-03, A-04 |
| A-02 | Admin | Tutor Review Queue | Lists tutor profiles waiting for approval or rejection. | A-01 | A-01 |
| A-03 | Admin | User Directory | Shows registered users on the platform. | A-01 | A-01 |
| A-04 | Admin | Session Requests Monitor | Displays booking/session requests for monitoring and oversight. | A-01 | A-01 |

## 3. Parent Navigation Flow

```text
[Parent Entry]
      ↓
[Home]
      ↓
[Tutor Search]
      ↓
[Tutor Results]
      ↓
[Tutor Profile]
      ↓
[Session Request]
      ↓
[Goal: Parent requests a tutoring session]
```

## 4. Tutor Navigation Flow

```text
[Tutor Entry]
      ↓
[Tutor Registration]
      ↓
[Tutor Profile Setup]
      ↓
[Tutor Dashboard]
      ↓
[Tutor Requests]
      ↓
[Goal: Tutor receives and responds to session requests]
```

## 5. Admin Navigation Flow

```text
[Admin Entry]
      ↓
[Admin Dashboard]
      ↓
[Tutor Review Queue]
      ↓
[Approve / Reject Tutor]
      ↓
[User Directory / Session Requests Monitor]
      ↓
[Goal: Platform user and tutor activity is reviewed and managed]
```

## 6. Combined MVP Navigation Map

```text
                      TUTORCONNECT NIGERIA
                               │
          ┌────────────────────┼────────────────────┐
          ↓                    ↓                    ↓
       PARENT               TUTOR                 ADMIN
          │                    │                    │
          ↓                    ↓                    ↓
      [Home]             [Tutor Registration]   [Admin Dashboard]
          ↓                    ↓                    ↓
    [Tutor Search]      [Tutor Profile Setup]  [Tutor Review Queue]
          ↓                    ↓                    ↓
   [Tutor Results]        [Tutor Dashboard]     [User Directory]
          ↓                    ↓                    ↓
   [Tutor Profile]       [Tutor Requests]   [Session Requests Monitor]
          ↓                    ↓                    ↓
 [Session Request]      [Request Response]    [Review / Oversight]
          ↓                    ↓                    ↓
    [Request Goal]        [Tutor Goal]        [Admin Goal]
```

## 7. User Story → Screen Mapping

| User Story ID | Role | User Story / Short Description | Primary Screen | Supporting Screen(s) |
| --- | --- | --- | --- | --- |
| PS-01 | Parent | As a parent, I want to search for tutors, so that I can find suitable teaching support for my child. | P-02 Tutor Search | P-01 Home; P-03 Tutor Results |
| PS-02 | Parent | As a parent, I want to filter tutors by subject, location, availability, experience, and price, so that I can narrow down the best options for my needs. | P-02 Tutor Search | P-03 Tutor Results |
| PS-03 | Parent | As a parent, I want to view tutor profiles, so that I can understand each tutor’s background and suitability. | P-04 Tutor Profile | P-03 Tutor Results |
| PS-04 | Parent | As a parent, I want to request a tutoring session, so that I can arrange lessons with a tutor. | P-05 Session Request | P-04 Tutor Profile |
| TS-01 | Tutor | As a tutor, I want to register as a tutor, so that I can offer my services on the platform. | T-01 Tutor Registration | T-02 Tutor Profile Setup |
| TS-02 | Tutor | As a tutor, I want to create a tutor profile, so that parents can learn about my subjects, experience, and availability. | T-02 Tutor Profile Setup | T-03 Tutor Dashboard |
| TS-03 | Tutor | As a tutor, I want to provide my subjects, location, experience, availability, and price, so that I can be found by parents who need my support. | T-02 Tutor Profile Setup | T-03 Tutor Dashboard |
| TS-04 | Tutor | As a tutor, I want to become discoverable after admin approval, so that my profile can be visible to parents. | A-02 Tutor Review Queue | A-01 Admin Dashboard; T-03 Tutor Dashboard |
| TS-05 | Tutor | As a tutor, I want to receive and view session requests, so that I can respond to students who need my services. | T-04 Tutor Requests | T-03 Tutor Dashboard |
| AS-01 | Admin | As an admin, I want to review tutor profiles, so that I can ensure they meet the platform’s standards. | A-02 Tutor Review Queue | A-01 Admin Dashboard |
| AS-02 | Admin | As an admin, I want to approve or reject tutors, so that only suitable tutors are made visible to parents. | A-02 Tutor Review Queue | A-01 Admin Dashboard |
| AS-03 | Admin | As an admin, I want to view registered users, so that I can monitor the platform’s user base. | A-03 User Directory | A-01 Admin Dashboard |
| AS-04 | Admin | As an admin, I want to view and monitor booking/session requests, so that I can track activity on the platform. | A-04 Session Requests Monitor | A-01 Admin Dashboard |

## 8. Navigation Principles

- MVP-first: only screens required by the current user stories are included.
- Minimal number of screens: each screen serves a clear purpose with no extra branches.
- One primary path per role: each role has a simple flow from entry to goal.
- Clear role separation: Parent, Tutor, and Admin journeys are distinct and not mixed.
- No unnecessary navigation branches: features outside the MVP are not represented.
- Every screen supports a business or user requirement from the source document.
- User stories remain the source of truth for the structure.

## Validation Requirements

- Requirement Coverage: Each key MVP user story is represented by at least one screen in the map.
- No Feature Creep: No unsupported payment, chat, review, or advanced feature screens are included.
- Role Separation: Parent, Tutor, and Admin flows are clearly separated.
- Primary Path: Each role has one simple, identifiable journey.
- MVP Scope: This map is limited to tutor discovery, tutor profiles, session requests, and admin review/monitoring.
- Screen Purpose: Every screen has a direct purpose tied to the source requirements.
- Navigation Consistency: Each flow starts from a logical entry and ends at a meaningful outcome.
- Naming Consistency: Screen names are consistent and professional throughout.

## Summary

The navigation map reflects the MVP only. It supports tutor discovery, tutor profile creation and review, request submission, and basic admin oversight, while deliberately excluding payments, chat, video calls, ratings, and AI matching.
