# Requirements

This page tracks project requirements. Requirements describe what the system should do and how it should behave.

The final project idea is still being decided, so these requirements may be updated later.

## Requirement Types

### Functional Requirements

Functional requirements describe what the app should do.

Examples:

- Users can create accounts.
- Users can log in and log out.
- Users can view a dashboard.
- Users can create, edit, and delete records.

### Non-Functional Requirements

Non-functional requirements describe how the app should perform or behave.

Examples:

- The app should be easy to use.
- The app should work on mobile and desktop.
- The app should protect private user data.
- The app should be maintainable for the team.

## General Functional Requirements

### Accounts

- The system shall allow users to create an account.
- The system shall allow users to log in.
- The system shall allow users to log out.
- The system shall allow logged-in users to view their profile.
- The system shall protect private pages from logged-out users.

### Navigation

- The system shall provide a navbar on all main pages.
- The system shall provide a dropdown menu for additional pages.
- The system shall provide navigation that works on mobile devices.
- The system shall provide reusable page templates.

### Dashboard

- The system shall provide a dashboard for logged-in users.
- The dashboard shall display user-specific information.
- The dashboard shall be protected so only logged-in users can access it.

### Documentation

- The project shall include setup instructions.
- The project shall include Django basics documentation.
- The project shall include GitHub workflow documentation.
- The project shall include testing documentation.

### Development Workflow

- The repository shall use GitHub for source control.
- The `main` branch shall be protected.
- Changes shall be submitted through pull requests.
- Pull requests shall be reviewed before merging.
- GitHub Actions shall run basic checks.

## Possible Academic Planner Functional Requirements

If we choose the academic planner idea:

- The system shall allow users to create courses.
- The system shall allow users to create assignments.
- The system shall allow users to create exams and projects.
- The system shall allow users to assign due dates to academic tasks.
- The system shall allow users to estimate effort hours for academic tasks.
- The system shall allow users to mark academic tasks as complete.
- The system shall show upcoming assignments.
- The system shall show a weekly workload summary.
- The system shall allow users to organize tasks by course.
- The system shall allow users to calculate grades using weighted categories.
- The system shall provide a mobile-friendly academic dashboard.

## Non-Functional Requirements

- The app should be user-friendly.
- The app should be mobile-friendly.
- The app should be desktop-friendly.
- The app should have a simple and consistent layout.
- The app should use reusable templates to reduce repeated code.
- The app should load quickly for normal use.
- The app should protect user-specific pages.
- The app should be easy for teammates to set up locally.
- The codebase should be organized into Django apps.
- The project should be documented in the GitHub Wiki.
- The app should be testable with Django tests.
- The project should use GitHub Actions for basic automated checks.
- The project should support Docker-based development.
- The project should have a basic Progressive Web App setup.

## Constraints

- The project is for CMPE 131 Software Engineering 1.
- The project must be completed during the semester.
- The team is learning Django while building the project.
- The first version should avoid unnecessary complexity.
- The app should not depend on paid external APIs.
- Advanced integrations should be treated as stretch goals.

## Assumptions

- Users will access the app through a web browser.
- Users may use either desktop or mobile devices.
- Each user should have their own account.
- The project will use Django as the main framework.
- SQLite will be used for local development unless changed later.
- GitHub will be used for collaboration and review.