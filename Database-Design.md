# Database Design

This page documents the planned database structure for the project.

The final project idea is still being decided, so this database design is an early draft. It will be updated as requirements become clearer.

## Purpose

The database stores the information needed by the web application.

For this project, the database should support:

- User accounts
- User profiles
- Dashboard data
- Project-specific records
- Relationships between users and their saved information

## Current Database Approach

For local development, we are starting with SQLite because it is simple and built into Django.

Later, if needed, the project could move to PostgreSQL for deployment or more realistic production use.

## Django Models

In Django, database tables are created using Python classes called models.

Example:

```python
from django.db import models

class ExampleModel(models.Model):
    name = models.CharField(max_length=100)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.name
```

After creating or changing models, run:

```bash
python manage.py makemigrations
python manage.py migrate
```

## Existing Built-In Django Models

Django already provides built-in models for authentication.

Important built-in model:

```text
User
```

The `User` model stores:

- Username
- Email
- Password
- First name
- Last name
- Staff/admin status
- Active status
- Date joined

We should use Django's built-in authentication system instead of creating our own password system.

## Planned Starter Models

### User

Provided by Django.

Purpose:

Stores account information for each person using the app.

Possible relationships:

- One user can have one profile
- One user can own many records
- One user can create many project-specific items

### Profile

Purpose:

Stores extra information about a user that is not included in Django's built-in `User` model.

Possible fields:

```text
user
display_name
bio
profile_image
created_at
updated_at
```

Possible Django model:

```python
from django.conf import settings
from django.db import models

class Profile(models.Model):
    user = models.OneToOneField(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    display_name = models.CharField(max_length=100, blank=True)
    bio = models.TextField(blank=True)
    profile_image = models.ImageField(upload_to="profiles/", blank=True, null=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return self.user.username
```

Relationship:

```text
User 1 -> 1 Profile
```

## Possible Academic Planner Models

If we choose the academic planner idea, these models may be useful.

### Course

Purpose:

Stores a class/course that belongs to a user.

Possible fields:

```text
user
name
course_code
instructor
color
semester
created_at
updated_at
```

Possible Django model:

```python
from django.conf import settings
from django.db import models

class Course(models.Model):
    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    name = models.CharField(max_length=100)
    course_code = models.CharField(max_length=30)
    instructor = models.CharField(max_length=100, blank=True)
    color = models.CharField(max_length=20, default="#2563eb")
    semester = models.CharField(max_length=50, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return self.course_code
```

Relationship:

```text
User 1 -> many Courses
```

### Assignment

Purpose:

Stores assignments, exams, projects, readings, or other coursework items.

Possible fields:

```text
course
title
description
assignment_type
due_date
estimated_hours
completed
created_at
updated_at
```

Possible Django model:

```python
class Assignment(models.Model):
    ASSIGNMENT_TYPES = [
        ("assignment", "Assignment"),
        ("exam", "Exam"),
        ("project", "Project"),
        ("reading", "Reading"),
        ("quiz", "Quiz"),
        ("other", "Other"),
    ]

    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
    description = models.TextField(blank=True)
    assignment_type = models.CharField(max_length=30, choices=ASSIGNMENT_TYPES, default="assignment")
    due_date = models.DateField()
    estimated_hours = models.DecimalField(max_digits=5, decimal_places=2, default=1.0)
    completed = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return self.title
```

Relationship:

```text
Course 1 -> many Assignments
```

Since a course belongs to a user, assignments are connected to the user through the course.

### GradeCategory

Purpose:

Stores grade weighting categories from a syllabus.

Examples:

- Homework: 30%
- Exams: 40%
- Project: 20%
- Participation: 10%

Possible fields:

```text
course
name
weight
created_at
updated_at
```

Possible Django model:

```python
class GradeCategory(models.Model):
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    name = models.CharField(max_length=100)
    weight = models.DecimalField(max_digits=5, decimal_places=2)

    def __str__(self):
        return f"{self.name} ({self.weight}%)"
```

Relationship:

```text
Course 1 -> many GradeCategories
```

### GradeItem

Purpose:

Stores individual graded items.

Possible fields:

```text
course
category
name
points_earned
points_possible
date
created_at
updated_at
```

Possible Django model:

```python
class GradeItem(models.Model):
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    category = models.ForeignKey(GradeCategory, on_delete=models.SET_NULL, null=True, blank=True)
    name = models.CharField(max_length=200)
    points_earned = models.DecimalField(max_digits=6, decimal_places=2)
    points_possible = models.DecimalField(max_digits=6, decimal_places=2)
    date = models.DateField(blank=True, null=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return self.name
```

Relationships:

```text
Course 1 -> many GradeItems
GradeCategory 1 -> many GradeItems
```

### PersonalTask

Purpose:

Stores tasks that are not tied directly to a course.

Examples:

- Study for exam
- Email professor
- Go to office hours
- Work on group project
- Buy textbook

Possible fields:

```text
user
title
description
due_date
estimated_hours
completed
created_at
updated_at
```

Possible Django model:

```python
class PersonalTask(models.Model):
    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
    description = models.TextField(blank=True)
    due_date = models.DateField(blank=True, null=True)
    estimated_hours = models.DecimalField(max_digits=5, decimal_places=2, default=1.0)
    completed = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return self.title
```

Relationship:

```text
User 1 -> many PersonalTasks
```

## Possible Relationship Summary

For the academic planner idea:

```text
User
  |
  | one-to-one
  v
Profile

User
  |
  | one-to-many
  v
Course
  |
  | one-to-many
  v
Assignment

Course
  |
  | one-to-many
  v
GradeCategory
  |
  | one-to-many
  v
GradeItem

User
  |
  | one-to-many
  v
PersonalTask
```

## Entity Relationship Draft

```text
+--------+        +---------+
|  User  | 1    1 | Profile |
+--------+--------+---------+
    |
    | 1
    |
    | many
+---------+        +------------+
| Course  | 1    * | Assignment |
+---------+--------+------------+
    |
    | 1
    |
    | many
+---------------+        +-----------+
| GradeCategory | 1    * | GradeItem |
+---------------+--------+-----------+
    |
    | many
    |
    | 1
+---------+
| Course  |
+---------+

+--------+        +--------------+
|  User  | 1    * | PersonalTask |
+--------+--------+--------------+
```

## Data Ownership

Most user-created data should belong to a specific user.

This is important because:

- Users should only see their own private information.
- One student's courses should not appear in another student's dashboard.
- Protected pages should display user-specific data.
- Queries should filter by the logged-in user.

Example:

```python
Course.objects.filter(user=request.user)
```

Instead of:

```python
Course.objects.all()
```

## Delete Behavior

Django relationships need delete rules.

Common options:

```python
on_delete=models.CASCADE
```

Deletes related records when the parent is deleted.

Example:

If a course is deleted, its assignments are deleted too.

```python
on_delete=models.SET_NULL
```

Keeps the record but removes the relationship.

Example:

If a grade category is deleted, the grade item can remain without a category.

## Current Database Status

Current status:

- Django's built-in user model is available.
- Profile model may be added for extra user information.
- Project-specific models are not finalized yet.
- Academic planner models are a strong possible direction.
- Final database design will depend on the selected project idea.

## Questions To Decide Later

- What final project idea are we choosing?
- Do we need user profiles beyond Django's default user fields?
- What data should each user be able to create?
- What pages need to display database records?
- What records should be private?
- What records should be shared with other users?
- Do we need file or image uploads?
- Do we need comments, ratings, or collaboration features?
- Should the app use SQLite only, or should we move to PostgreSQL later?

## Database Design Rules

- Use Django models instead of manually creating database tables.
- Use Django's built-in user system for accounts.
- Connect private records to the logged-in user.
- Use clear model and field names.
- Run migrations after model changes.
- Register useful models in the Django admin.
- Keep the first version simple.
- Add complexity only when the requirements are clearer.