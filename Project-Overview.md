# Project Overview

## Course

CMPE 131: Software Engineering 1  
Section Four  
Professor Eswar  

## Team

Group W01

- Terence Aung
- Jovany Cardenas Vargas
- Fawad Afzal
- Aman Bose

## Project

**Spartan Academic Planner (SAP)**

The Spartan Academic Planner is a student-focused academic planning and productivity web application designed to help college students organize their courses, assignments, deadlines, schedules, and academic workload in one place.

Instead of requiring students to manually copy information from syllabi into calendars and planners, SAP is designed to automatically extract important academic information from course syllabi and turn it into useful assignments, events, and deadlines.

The application combines shared course information with each student's private academic planner so that common course information only needs to be created once while every student can still personalize their own schedule and planning.

## Project Goal

Our goal is to create a student-centered academic planning system that reduces the amount of manual organization required throughout a semester.

The application should help students:

- Organize all of their courses in one place.
- Upload and process course syllabi.
- Automatically identify assignments, quizzes, exams, projects, deadlines, and important course events.
- View upcoming academic work through a centralized planner and calendar.
- Add their own assignments, events, reminders, and study sessions.
- Understand upcoming workload and plan their time more effectively.
- Synchronize academic information with external calendars.
- Find and communicate with other students enrolled in the same course.
- Maintain control over their personal information through account privacy settings.

The application should remain useful, user-friendly, mobile-friendly, and structured well enough for collaborative team development throughout the semester.

## Shared Course Model

One of the core ideas behind SAP is that students taking the same exact course should not need to independently recreate the same course information.

A shared course represents a specific class offering and includes information such as:

- Class name
- Short name / course code
- Course section
- Semester
- Year
- Syllabus
- Shared syllabus-generated assignments and events

For example, students enrolled in the same section of CMPE 131 during the same semester can join the same course record.

Once a syllabus has been processed and verified for that course, other students who join it can use the existing course information instead of processing the same syllabus again.

## Shared and Personal Academic Information

SAP separates **shared course information** from **private student information**.

### Shared Course Information

Information that applies to everyone enrolled in the course may include:

- Course information
- Syllabus
- Assignments
- Quizzes
- Exams
- Projects
- Course deadlines
- Important course events
- Grading categories

### Personal Student Information

Each student maintains their own private academic information, including:

- Assignment completion status
- Grades and scores
- Personal notes
- Estimated work/study time
- Manually created assignments
- Study sessions
- Personal reminders
- Personal events
- Calendar connections

A student can manually create an assignment or event and optionally associate it with a course without changing the shared course information for everyone else.

The application should clearly identify whether an item originated from the syllabus, an external calendar, the system, or was manually created by the student.

## Syllabus Parsing

A major feature of the Spartan Academic Planner is syllabus processing.

Students will be able to upload a syllabus for a course. SAP will analyze the syllabus and attempt to identify information such as:

- Homework assignments
- Projects and milestones
- Quizzes
- Exams
- Due dates
- Important course dates
- Grading categories
- Grade weights

Extracted information should be reviewed and verified before becoming shared course information.

Once verified, syllabus-generated assignments and events can automatically appear for students enrolled in that course.

## Calendar Integration

SAP is planned to support external calendar integration, beginning with Google Calendar.

The goal is to provide **two-way calendar synchronization**.

This means:

- Events created in a linked Google Calendar can appear in SAP.
- Events created in SAP can appear in the selected Google Calendar.
- Changes made to synchronized events can be reflected in both systems.
- The application should prevent duplicate calendar entries.
- Students can choose which calendar they want to connect to SAP.

Standard calendar export or subscription formats may also be supported for other calendar applications.

## Classmates and Communication

Students enrolled in the same course should be able to discover and communicate with classmates through SAP.

Course pages may include a classmate directory where students can find other users enrolled in the same course and start conversations.

### Privacy

Students will have control over whether they are visible to classmates.

When an account is set to private:

- The student's identifying information is hidden from the normal classmate directory.
- Other students cannot initiate communication with that student.
- The private student can still choose to contact another student.
- If the private student initiates a conversation, their identity becomes visible to that person within the conversation.
- The student's identity remains private from other classmates.

Personal academic information such as grades, assignments, notes, personal events, and external calendar information is never shared with classmates.

## Academic Planning

Beyond tracking deadlines, SAP is intended to help students understand their semester as a whole.

Planned academic planning features include:

- Upcoming assignment views
- Academic calendar
- Weekly workload summaries
- Estimated study time
- Busy or "crunch week" indicators
- Assignment completion tracking
- Grade tracking
- Hypothetical grade projections
- Study planning
- Customizable planning views

## Planned Technology Stack

- Python
- Django
- HTML
- CSS
- JavaScript
- SQLite for local development
- PostgreSQL for deployment
- Docker
- GitHub
- GitHub Actions
- GitHub Projects
- GitHub Issues
- GitHub Pull Requests
- GitHub Discussions
- GitHub Wiki
- Render
- Progressive Web App setup

Additional libraries and APIs will be selected as development progresses, particularly for syllabus processing and external calendar synchronization.

## Project Priorities

- Student-centered design
- Reduce repetitive manual academic planning
- Reliable syllabus processing
- Shared course information without unnecessary duplication
- Clear separation between shared and private data
- Strong user privacy
- Useful calendar and planning tools
- Mobile and desktop friendly interface
- Clean Django project structure
- User accounts and authentication
- Reusable components and templates
- Protected user data and pages
- Easy development setup for all teammates
- Automated testing where appropriate
- Code review before merging to `main`
- Clear project documentation
- Maintainable architecture that can grow throughout the semester

## Future Vision

The long-term vision for Spartan Academic Planner is to become more than a calendar that simply displays deadlines.

SAP should help students understand **what they need to do, when they should do it, and how their academic responsibilities fit together throughout the semester**.

Future possibilities include smarter study scheduling, workload prediction, hypothetical grade modeling, additional calendar and LMS integrations, customizable dashboards, study groups, notifications, and other tools that help students manage their academic lives more effectively.