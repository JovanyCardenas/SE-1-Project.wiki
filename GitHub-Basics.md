# GitHub Basics

This page explains the basic GitHub workflow and tools we will use for this project.

## What GitHub Is

GitHub is where our project code, documentation, issues, pull requests, discussions, and wiki are stored.

We use GitHub so the team can:

- Share code
- Track changes
- Review work
- Manage tasks
- Document the project
- Protect the `main` branch
- Collaborate without overwriting each other's work

## Important GitHub Terms

### Repository

The repository is the main project folder on GitHub.

Our repository contains:

- Django project files
- Templates
- Static files
- Documentation
- GitHub Actions
- Project history

### Branch

A branch is a separate version of the project.

We use branches so each person can work on a feature or fix without changing `main` directly.

Examples:

```text
feature/login-page
fix/navbar-dropdown
setup/docker
docs/update-wiki
```

### Main Branch

The `main` branch is the official stable version of the project.

Rules for `main`:

- Do not work directly on `main`
- Do not push directly to `main`
- Do not force push to `main`
- Merge changes through pull requests only

### Commit

A commit is a saved snapshot of changes.

Example:

```bash
git commit -m "Add login page"
```

Good commit messages should be short and clear.

Examples:

```text
Add account registration page
Fix navbar dropdown layout
Update Docker setup
Add project overview wiki page
```

### Pull Request

A pull request is a request to merge one branch into another branch.

For our project, most pull requests will merge into:

```text
main
```

Pull requests allow teammates to:

- Review code
- Leave comments
- Suggest changes
- Check that GitHub Actions passes
- Approve work before it becomes part of `main`

### Merge

Merging adds the pull request changes into `main`.

Recommended merge option:

```text
Squash and merge
```

This keeps the project history cleaner.

## Basic Git Workflow

Start from `main`:

```bash
git checkout main
```

Get the newest version:

```bash
git pull origin main
```

Create a new branch:

```bash
git checkout -b feature/example-name
```

Make your changes.

Check changed files:

```bash
git status
```

Stage changes:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Describe the change"
```

Push the branch:

```bash
git push -u origin feature/example-name
```

Then open a pull request on GitHub.

## Pull Request Checklist

Before opening a pull request, check:

- The project still runs
- The change matches the goal
- Unrelated files were not changed
- The branch name is clear
- The commit message is clear
- Tests or checks pass locally if possible

## Review Process

Before merging into `main`:

1. Open a pull request.
2. Wait for GitHub Actions to run.
3. Make sure checks pass.
4. Request at least one teammate review.
5. Fix any requested changes.
6. Merge only after approval.

## GitHub Actions

GitHub Actions automatically checks the project when code is pushed or when a pull request is opened.

For this project, GitHub Actions may check things like:

- Dependencies install correctly
- Django project check passes
- Migrations are valid
- Tests pass

If GitHub Actions fails:

1. Click the failed check.
2. Read the error message.
3. Fix the problem locally.
4. Commit the fix.
5. Push again.

The pull request will update automatically.

## Issues

Issues are used to track specific work.

Use Issues for:

- Bugs
- Features
- Tasks
- Setup work
- Documentation work

Good issue examples:

```text
Add login page
Fix mobile navbar dropdown
Create dashboard page
Add Docker setup instructions
```

An issue should explain:

- What needs to be done
- Why it matters
- Any requirements or notes
- Who is assigned to it

## Discussions

Discussions are for open-ended team conversations.

Use Discussions for:

- Asking questions
- Brainstorming ideas
- Planning possible features
- Sharing resources
- Discussing project direction
- Talking before something becomes an issue

Use Issues when the work is clear and ready to be assigned.

## Wiki

The Wiki is for project documentation.

Use the Wiki for:

- Project overview
- Setup guide
- Django basics
- GitHub basics
- Git workflow
- Team notes
- Project requirements
- Design notes
- Final documentation

## Projects Board

GitHub Projects can help track tasks visually.

Suggested columns:

```text
Backlog
Ready
In Progress
In Review
Done
```

A simple workflow:

- Backlog: possible work for later
- Ready: approved work ready to start
- In Progress: someone is working on it
- In Review: pull request is open
- Done: merged or completed

## Protected Main Branch

Our `main` branch is protected.

This helps prevent:

- Accidental direct pushes
- Force pushes
- Unreviewed changes
- Broken code being merged

Expected rule:

```text
Changes must be made through a pull request.
```

Recommended settings:

- Require pull request before merging
- Require at least one approval
- Require GitHub Actions to pass
- Dismiss stale approvals after new commits
- Require conversation resolution
- Do not allow force pushes
- Do not allow branch deletion

## Common Commands

Check current branch and file status:

```bash
git status
```

Switch to main:

```bash
git checkout main
```

Pull latest main:

```bash
git pull origin main
```

Create a branch:

```bash
git checkout -b feature/name
```

Stage changes:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Message"
```

Push branch:

```bash
git push -u origin feature/name
```

Update current branch:

```bash
git pull
```

## Important Team Rules

- Always pull the latest `main` before starting new work.
- Always create a new branch for each fix or feature.
- Never push directly to `main`.
- Never force push to `main`.
- Use pull requests for all changes.
- Get at least one review before merging.
- Keep commits focused.
- Write clear commit messages.
- Update documentation when project setup or workflow changes.
- Ask questions in Discussions when something is unclear.