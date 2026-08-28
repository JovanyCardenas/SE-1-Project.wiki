# Welcome to the SE-1-Project Wiki

This wiki is the main documentation space for our Software Engineering 1 team project.

We will use it to keep project information organized, explain how the app works, document team decisions, and help every teammate understand the current status of the project.

## What This Wiki Is For

Use this wiki for:

- Project overview and goals
- Setup instructions
- Django development notes
- Git and GitHub workflow
- Feature documentation
- Team decisions
- Meeting notes
- Sprint or milestone planning
- Links to useful resources
- Final project documentation

## Project Overview

This project is being built for CMPE 131 Software Engineering 1.

Our team is using Django with Python, HTML, CSS, and JavaScript to build a full-stack web application. The project should be user-friendly, mobile-friendly, and structured in a way that makes it easy for the team to add features throughout the semester.

## Current Technology Stack

- Python
- Django
- HTML
- CSS
- JavaScript
- SQLite for local development
- Git and GitHub
- GitHub Actions for basic CI checks
- Docker for containerized development
- Progressive Web App setup

## Important Project Goals

- Build a useful web application for students
- Practice software engineering principles
- Use Git branches and pull requests
- Require code review before merging to `main`
- Keep documentation updated
- Build features in small, manageable pieces
- Make the app easy to run for every teammate
- Keep the UI simple, responsive, and user-friendly

## Repository Workflow

We use a protected `main` branch.

That means:

- Do not work directly on `main`
- Create a new branch for each feature or fix
- Push your branch to GitHub
- Open a pull request into `main`
- Wait for GitHub Actions to pass
- Get at least one teammate review
- Merge only after approval

Basic workflow:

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

## Suggested Wiki Pages

As the project grows, we should create pages such as:

- Project Overview
- Team Members
- Setup Guide
- Django Basics
- Git Workflow
- Docker Setup
- PWA Setup
- Requirements
- User Stories
- Database Models
- API or URL Routes
- Testing Plan
- Sprint Notes
- Meeting Notes
- Final Report Notes

## Team Members

- Terence Aung
- Jovany Cardenas Vargas
- Fawad Afzal
- Aman Bose

## Development Notes

When adding a new Django page, remember the basic pattern:

```text
URL -> view -> template
```

When adding database features, remember:

```text
model -> migration -> database -> view -> template
```

When protecting a page so only logged-in users can access it, use:

```python
@login_required
```

## Documentation Rules

To keep the wiki useful:

- Update documentation when major project decisions are made
- Keep setup instructions current
- Add notes for anything that may confuse future teammates
- Use clear headings
- Keep pages organized
- Link related pages when possible

## Useful Links

- Repository Code: https://github.com/JovanyCardenas/SE-1-Project
- Django Documentation: https://docs.djangoproject.com/
- GitHub Docs: https://docs.github.com/
- Docker Docs: https://docs.docker.com/

## Current Status

The project is currently in the starter setup phase.

Initial setup includes:

- Django project structure
- Basic templates and layout
- Navbar and reusable partials
- Accounts, login, logout, and profile pages
- Protected dashboard page
- Environment variable setup
- Docker setup
- GitHub Actions
- Protected `main` branch
- PWA starter setup

This wiki will be updated as the project idea, requirements, and implementation become more complete.