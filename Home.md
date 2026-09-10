# Welcome to the Spartan Academic Planner Wiki

This wiki is the main documentation space for the **Spartan Academic Planner (SAP)**, our CMPE 131 Software Engineering I team project.

The Spartan Academic Planner is a student-focused web application designed to help students organize course information, turn syllabus information into assignments and deadlines, manage personal academic planning, view coursework through a calendar, export academic events, and share useful course resources with classmates.

This wiki will be used throughout the semester to document the project's requirements, architecture, features, team decisions, development workflow, testing, and progress.

---

## Project Overview

The **Spartan Academic Planner** is being developed for:

**SJSU CMPE 131 — Software Engineering I**

Students often manage academic information across several different places, including:

* Course syllabi
* LMS platforms
* Calendars
* Emails
* Personal notes
* Assignment trackers
* Shared class resources

The goal of SAP is to bring the most important academic planning information into one application and reduce repetitive manual work.

A major design principle of the project is:

> **Shared academic information should be created once, while personal planning information remains unique to each student.**

---

# Core Project Concept

The project is centered around two types of information:

```text
SHARED COURSE DATA
Course information
Syllabus
Syllabus-generated assignments
Exams and quizzes
Course deadlines
Shared course resources

            ↓ used by

PRIVATE STUDENT DATA
Completion status
Personal notes
Manual assignments
Personal events
Study planning
```

Students taking the same exact course should not need to independently recreate the same course information.

For example, students enrolled in:

```text
CMPE 131
Section 04
Fall 2026
San José State University
```

can use the same shared course record, assignments, syllabus information, and shared course resources.

Each student can then track their own progress separately.

---

# Core Requirements

The following features make up the main planned scope of the project.

## User Accounts

Students should be able to:

* Register an account
* Log in
* Log out
* View and manage a basic profile
* Access personal planner information only after authentication

---

## Course Management

Students should be able to:

* Create a course
* Search for an existing course
* Join an existing course
* View courses they are enrolled in
* View course details

A course should include information such as:

* Course name
* Course code
* Section
* Semester
* Year
* Instructor
* Institution

The system should try to avoid creating duplicate course records for the same exact course.

---

## Shared Course Assignments

A course can contain assignments that apply to every student enrolled in that course.

Examples include:

* Homework
* Projects
* Quizzes
* Exams
* Midterms
* Final exams
* Important deadlines

These records should be stored once as shared course information.

---

## Personal Assignment Tracking

Students should be able to track their own status for shared assignments.

Personal information may include:

* Completed or incomplete status
* Personal notes
* Estimated effort
* Personal reminders

This information should remain private to each student.

For example:

```text
Shared Course Assignment
        ↓
Homework 3
        ↓
Student A → Completed
Student B → Not Completed
Student C → Completed
```

All students share the same assignment, but each student has their own progress.

---

## Manual Assignments and Events

Students should also be able to create their own private planner items.

Examples include:

* Personal assignments
* Study sessions
* Reminders
* Group meetings
* Office hours
* Personal deadlines

These items may optionally be connected to a course.

Manual items should remain private to the student who created them.

---

# Syllabus Upload and Parsing

Syllabus parsing is one of the main features of the Spartan Academic Planner.

A student should be able to upload a syllabus for a course.

The system should attempt to identify information such as:

* Assignment names
* Homework
* Projects
* Quizzes
* Exams
* Due dates
* Due times
* Important course dates

The system does not need to perfectly understand every syllabus automatically.

Instead, the parser should assist the student and allow extracted information to be reviewed before it becomes shared course data.

```text
Upload Syllabus
      ↓
Extract Text
      ↓
Detect Possible Assignments / Dates
      ↓
Show Results to Student
      ↓
Student Reviews or Edits
      ↓
Save Verified Course Assignments
```

This approach makes syllabus parsing useful while still allowing students to correct incomplete or inaccurate results.

---

# Planner and Calendar

Students should have an academic planner that combines shared course assignments with their own personal events.

The planner should include:

* Upcoming assignments
* Assignment due dates
* Personal events
* Manual assignments
* Completed assignments
* Course filtering
* Calendar-based navigation

## Calendar View

A calendar view should allow students to view academic information by date.

The calendar may support:

* Monthly view
* Weekly view
* Daily view
* Assignment deadlines
* Exams and quizzes
* Personal events
* Study sessions
* Course-based filtering

The calendar should help students understand when work is due instead of only showing assignments as a list.

---

# Calendar Export

Students should be able to export academic events for use in external calendar applications.

The first version should focus on standard calendar export instead of a more complex real-time synchronization system.

Possible support includes:

* `.ics` calendar files
* Exporting assignments
* Exporting exams and quizzes
* Exporting personal events
* Exporting an individual course
* Exporting the student's full academic calendar

This would allow students to import SAP events into applications such as:

* Google Calendar
* Apple Calendar
* Outlook

Full two-way calendar synchronization can remain a future enhancement.

---

# Course Resource Sharing

Each course should include a simple shared resource area where enrolled students can post useful academic materials.

Resources may include:

* Study guides
* Lecture notes
* Lecture summaries
* Helpful websites
* Videos
* Practice materials
* Reference documents
* Exam preparation resources
* Assignment tips

A resource may contain information such as:

* Title
* Description
* Link or file
* Course
* Student who shared it
* Date posted

Students enrolled in the same course should be able to view shared course resources.

The first version should keep this system simple.

More advanced functionality such as voting, extensive comments, moderation systems, or recommendation algorithms can be added later if needed.

---

# Source Tracking

Assignments and events should show where they came from when useful.

Possible source types include:

* `SYLLABUS` — extracted from a syllabus
* `MANUAL` — created by the student
* `SYSTEM` — created by another SAP feature

Additional sources may be added later if external integrations are implemented.

---

# Main User Flow

The main completed project should support a workflow similar to:

```text
Student Registers
      ↓
Logs In
      ↓
Searches for or Creates Course
      ↓
Joins Course
      ↓
Uploads Syllabus if Needed
      ↓
System Detects Possible Assignments
      ↓
Student Reviews Extracted Information
      ↓
Assignments Become Shared Course Records
      ↓
Student Views Assignments in Planner / Calendar
      ↓
Student Tracks Personal Completion
      ↓
Student Adds Personal Assignments / Events
      ↓
Student Can Export Calendar
      ↓
Student Can View or Share Course Resources
```

If this workflow works reliably from beginning to end, the main project goals have been completed.

---

# Project Scope

To keep the project realistic and manageable, features are divided into **core requirements**, **stretch goals**, and **future enhancements**.

## Core Requirements

The team should prioritize completing:

* User authentication
* User profiles
* Course creation
* Course search
* Course joining
* Course enrollment
* Shared course assignments
* Personal assignment tracking
* Manual assignments
* Manual events
* Syllabus upload
* Syllabus text extraction
* Basic syllabus parsing
* Parser review and editing
* Planner/dashboard
* Calendar view
* Calendar export
* Course resource sharing
* Basic responsive user interface
* Testing
* Documentation
* Deployment

---

# Stretch Goals

These features can be added after the core requirements are working reliably.

Possible stretch goals include:

* Workload summaries
* Assignment completion statistics
* Basic grade tracking
* Classmate directory
* Notifications and reminders
* Improved syllabus parsing
* Resource comments
* Resource voting
* Advanced course filtering
* PWA improvements
* More customizable planner views

Stretch goals improve the application but are not necessary for the main project workflow to function.

---

# Future Enhancements

More complex features can remain outside the primary course scope.

Possible future enhancements include:

* Google Calendar two-way synchronization
* Outlook / Microsoft 365 synchronization
* Calendar conflict resolution
* Real-time messaging
* Advanced profile privacy controls
* Blocking and reporting systems
* AI-assisted syllabus parsing
* Canvas or LMS integrations
* Automatic study schedule generation
* Workload prediction
* Grade projections
* Hypothetical grade scenarios
* Study groups
* Customizable dashboards
* Dashboard widgets
* Advanced course collaboration systems

These features are intentionally separated from the main requirements so the team can focus on completing a reliable application first.

---

# Current Project Architecture

The project is organized into multiple Django applications so that major areas of functionality can be developed independently.

Current project structure:

```text
SE-1-Project/
├── accounts/
├── academics/
├── core/
├── degreeplan/
├── households/
├── hub/
├── planner/
├── config/
├── static/
├── templates/
├── manage.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── build.sh
├── README.md
├── ACADEMIC_PLANNER_SPEC.md
├── Git Workflow.md
└── STARTER_GUIDE.md
```

## Main Django Applications

### `accounts`

Handles user-related functionality such as:

* Authentication
* User profiles
* Account preferences
* User-specific settings

### `academics`

Contains the main shared academic data for the Spartan Academic Planner.

This area is intended to handle functionality such as:

* Courses
* Course enrollment
* Course information
* Syllabi
* Shared course assignments
* Exams and quizzes
* Academic course data

### `planner`

Handles student-specific academic planning functionality.

This area is intended to include:

* Personal assignment tracking
* Manual assignments
* Personal events
* Upcoming deadlines
* Planner views
* Calendar views
* Calendar export
* Assignment completion tracking

### `hub`

Provides shared or collaborative functionality associated with courses.

This area can support the course resource-sharing system, including:

* Study resources
* Useful links
* Shared files
* Course materials
* Resources submitted by students

The initial resource-sharing system should remain relatively simple. More advanced features such as comments, voting, moderation, or recommendations can be added later if time allows.

### `degreeplan`

Contains degree-planning functionality.

This module is separate from the main assignment and syllabus workflow and can be developed as appropriate within the overall academic-planning system.

### `core`

Contains shared site functionality and utilities used across the project.

This may include:

* Site-wide configuration
* Shared utilities
* Common views
* Feature toggles
* Reusable functionality

---

# Supporting Project Structure

### `config`

Contains the main Django project configuration, including project-level settings and URL configuration.

### `templates`

Contains shared Django templates and reusable site layouts.

### `static`

Contains static frontend resources such as:

* CSS
* JavaScript
* Images
* Icons

---

# Experimental / Example Applications

### `households`

The `households` application was created as an early example/test application for experimenting with Django functionality and project features.

It is **not part of the core Spartan Academic Planner requirements**.

The application has basic functionality but is controlled through a feature toggle so that it can be hidden and unavailable to normal users when the feature is disabled.

It may remain in the repository as a development example without being considered part of the required SAP feature set.

---

# Architecture Direction

The main Spartan Academic Planner workflow should primarily be built around:

```text
accounts
   ↓
academics
   ↓
planner
   ↓
hub
```

Where:

```text
accounts
   ↓
Who is using the system?

academics
   ↓
What courses and shared academic information exist?

planner
   ↓
How does this student organize and track that information?

hub
   ↓
What useful course resources can students share?
```

Additional modules can support the system without increasing the required scope of the main planner.

The project should continue using modular Django applications rather than placing all functionality into a single application.

--- 

# Current Technology Stack

Current and planned technologies include:

* Python
* Django
* HTML
* CSS
* JavaScript
* SQLite for local development
* PostgreSQL for deployment
* Git
* GitHub
* GitHub Actions
* GitHub Wiki
* Docker
* Render
* Progressive Web App setup

Additional libraries may be added as needed for:

* PDF/text extraction
* Syllabus parsing
* Calendar generation
* File uploads

---

# Team Members

Group W01:

* Terence Aung
* Jovany Cardenas Vargas
* Fawad Afzal
* Aman Bose

---

# Repository Workflow

The repository uses a protected `main` branch.

Team members should not work directly on `main`.

The normal workflow is:

1. Pull the latest version of `main`.
2. Create a feature branch.
3. Make changes.
4. Commit changes.
5. Push the branch.
6. Open a pull request.
7. Wait for GitHub Actions to pass.
8. Get at least one teammate review.
9. Merge the pull request.

Example:

```bash
git checkout main
git pull origin main
git checkout -b feature/example-name

# Make changes

git status
git add .
git commit -m "Describe the change"
git push -u origin feature/example-name
```

Then open a pull request on GitHub.

---

# Development Principles

## Keep the Core Manageable

The team should focus on completing the main academic planning workflow before adding more complex functionality.

## Shared Once, Personalized Per Student

Course-wide academic information should be shared when appropriate.

Personal planning information should remain private.

## Verify Parsed Information

Automatically detected syllabus information should be reviewed before becoming trusted course data.

## Build Incrementally

Features should be developed in smaller pieces that can be tested individually.

## Maintain a Working Application

The project should prioritize stable, complete functionality over adding unnecessary complexity.

## Keep Documentation Updated

Requirements, technical decisions, and major scope changes should be documented throughout development.

---

# Development Roadmap

## Sprint 1 — Project Foundation

* User accounts
* Authentication
* Course model
* Course enrollment
* Shared assignment model
* Personal assignment tracking
* Basic course pages

---

## Sprint 2 — Planner and Calendar

* Manual assignments
* Manual events
* Upcoming assignment dashboard
* Assignment completion tracking
* Planner interface
* Calendar view
* Course filtering

---

## Sprint 3 — Syllabus System

* Syllabus upload
* Text extraction
* Assignment and date detection
* Review extracted information
* Edit parser results
* Save verified assignments to the course

---

## Sprint 4 — Resources, Export, Testing, and Polish

* Course resource sharing
* Calendar `.ics` export
* Bug fixes
* Mobile responsiveness
* Testing
* Security checks
* UI improvements
* Deployment
* Documentation
* Final presentation preparation

---

## If Time Remains

After the main requirements are complete, the team may work on stretch goals such as:

* Workload summaries
* Grade tracking
* Classmate directory
* Notifications
* Resource comments or voting
* Improved syllabus parser functionality
* Additional planner customization

---

# Current Project Status

**Current Phase: Requirements, architecture planning, and early implementation**

The project has been selected and defined as the **Spartan Academic Planner**.

The repository already contains or is planned to contain foundational project infrastructure such as:

* Django project structure
* Base templates and layout
* User authentication
* Login and logout
* User profile functionality
* Protected pages
* Environment-variable configuration
* Docker support
* GitHub Actions
* Protected `main` branch
* Progressive Web App starter configuration

The current focus is moving from starter infrastructure into the application's main academic planning features.

The immediate implementation priority is:

```text
Courses
   ↓
Course Enrollment
   ↓
Shared Assignments
   ↓
Personal Assignment Tracking
   ↓
Planner & Calendar
   ↓
Syllabus Upload & Parsing
   ↓
Calendar Export
   ↓
Course Resources
   ↓
Testing & Polish
```

---

# Testing Priorities

Important testing areas include:

## User Accounts

* Users can register and log in correctly.
* Protected pages require authentication.
* Users cannot access another student's private planner information.

## Courses

* Students can create courses.
* Students can join existing courses.
* Duplicate courses should be minimized.

## Shared Assignments

* Students in the same course can see shared assignments.
* Shared assignments are not unnecessarily duplicated for every student.

## Personal Assignment Data

* Completion status remains unique to each student.
* Personal notes remain private.
* Manual assignments remain private.

## Syllabus Parsing

* Supported syllabus files can be uploaded.
* Text can be extracted.
* Possible assignments and dates can be identified.
* Students can correct parser results before saving them.

## Planner and Calendar

* Upcoming assignments display correctly.
* Assignments appear on the correct calendar date.
* Manual events appear correctly.
* Course filtering works correctly.

## Calendar Export

* Exported calendar files contain the correct dates and events.
* Exported files can be imported into common calendar applications.

## Course Resources

* Only appropriate course members can access course resources.
* Resources are associated with the correct course.
* Users can add and view shared materials.

---

# Suggested Wiki Pages

As development continues, the wiki can include pages such as:

* **Project Overview**
* **Requirements**
* **User Stories**
* **System Architecture**
* **Database Models**
* **Course System**
* **Syllabus Parser**
* **Planner & Calendar**
* **Calendar Export**
* **Course Resources**
* **Testing Plan**
* **Git Workflow**
* **Setup Guide**
* **Docker Setup**
* **Sprint Notes**
* **Meeting Notes**
* **Final Report Notes**
* **Future Enhancements**

The Home page should remain a high-level overview while detailed technical information is kept on dedicated wiki pages.

---

# Documentation Rules

To keep the wiki useful:

* Update documentation when major project decisions are made.
* Keep requirements consistent with the current project scope.
* Clearly separate required features from stretch goals.
* Clearly separate implemented features from planned features.
* Document important database and architecture decisions.
* Keep setup instructions current.
* Use clear headings and terminology.
* Link related wiki pages whenever possible.

---

# Useful Links

* Repository Code: https://github.com/JovanyCardenas/SE-1-Project
* Django Documentation: https://docs.djangoproject.com/
* GitHub Documentation: https://docs.github.com/
* Docker Documentation: https://docs.docker.com/
* Render Documentation: https://render.com/docs

---

# Project Goal

The immediate goal of the Spartan Academic Planner is to build a reliable application where students can:

1. Join or create courses.
2. Share common course assignments.
3. Upload and process a syllabus.
4. Review extracted assignments and deadlines.
5. View coursework through a planner and calendar.
6. Track their own assignment progress.
7. Add private assignments and events.
8. Export academic events to external calendars.
9. Share useful resources with students in the same course.

Once this core system is complete and working reliably, additional features can be added as time allows.
