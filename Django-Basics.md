# Django Basics

This page explains the main Django concepts our team needs for this project. It is meant for teammates who know Python but are new to Django and web development.

## What Django Is

Django is a Python web framework used to build websites and web applications.

Django helps with:

- URL routing
- HTML templates
- Database models
- User accounts
- Forms
- Admin pages
- Static files
- Security features
- Testing

Instead of building everything from scratch, Django gives us a structure to follow.

## Basic Request Flow

A normal Django page follows this pattern:

```text
URL -> view -> template
```

Example:

```text
/about/ -> about view -> about.html
```

More detailed flow:

```text
User visits a page in the browser
        |
        v
Django checks config/urls.py
        |
        v
Django checks the app's urls.py
        |
        v
Django runs the matching view function
        |
        v
The view returns an HTML template
        |
        v
The browser displays the page
```

## Project Structure

A basic Django project may look like this:

```text
project/
  accounts/
    admin.py
    apps.py
    forms.py
    models.py
    urls.py
    views.py
  core/
    admin.py
    apps.py
    models.py
    urls.py
    views.py
  config/
    settings.py
    urls.py
    wsgi.py
    asgi.py
  static/
    css/
    js/
    images/
  templates/
    accounts/
    pages/
    partials/
    base.html
  manage.py
  requirements.txt
```

## Project vs App

A Django project is the full website/application.

A Django app is one section of the project.

For example:

```text
config/      -> project settings
core/        -> home page, about page, dashboard
accounts/    -> register, login, logout, profile
```

Later we may add more apps, such as:

```text
planner/
courses/
tasks/
resources/
events/
```

## `manage.py`

`manage.py` is used to run Django commands.

Common commands:

```bash
python manage.py runserver
python manage.py migrate
python manage.py makemigrations
python manage.py createsuperuser
python manage.py startapp app_name
python manage.py test
python manage.py check
```

## `settings.py`

`config/settings.py` controls the main settings for the project.

It includes:

- Installed apps
- Database settings
- Static file settings
- Template settings
- Login redirects
- Security settings
- Environment variables

Example installed apps:

```python
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "core",
    "accounts",
]
```

Whenever we create a new app, we usually add it to `INSTALLED_APPS`.

## URLs

URLs decide which view function should handle a request.

The project has a main URL file:

```text
config/urls.py
```

Each app can also have its own URL file:

```text
core/urls.py
accounts/urls.py
```

Example `config/urls.py`:

```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("accounts/", include("accounts.urls")),
    path("", include("core.urls")),
]
```

Example `core/urls.py`:

```python
from django.urls import path
from . import views

urlpatterns = [
    path("", views.home, name="home"),
    path("about/", views.about, name="about"),
    path("dashboard/", views.dashboard, name="dashboard"),
]
```

The `name` lets us link to the URL in templates:

```html
<a href="{% url 'dashboard' %}">Dashboard</a>
```

This is better than hardcoding:

```html
<a href="/dashboard/">Dashboard</a>
```

## Views

Views are Python functions that receive a request and return a response.

Example:

```python
from django.shortcuts import render

def home(request):
    return render(request, "pages/home.html")
```

This means:

- User visits the home URL
- Django calls the `home` view
- The view returns the `pages/home.html` template

A view can also send data to a template.

Example:

```python
def about(request):
    context = {
        "school": "SJSU",
        "course": "CMPE 131",
    }
    return render(request, "pages/about.html", context)
```

Template:

```html
<p>{{ school }}</p>
<p>{{ course }}</p>
```

## Templates

Templates are HTML files used to display pages.

Our templates are organized like this:

```text
templates/
  base.html
  pages/
    home.html
    about.html
    dashboard.html
  accounts/
    login.html
    register.html
    profile.html
  partials/
    navbar.html
    footer.html
```

## `base.html`

`base.html` is the shared layout for the site.

It usually contains:

- HTML document setup
- Page title block
- CSS links
- Navbar
- Main content block
- Footer
- JavaScript links

Example:

```html
{% load static %}

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>{% block title %}Student Project{% endblock %}</title>
    <link rel="stylesheet" href="{% static 'css/style.css' %}">
</head>
<body>
    {% include "partials/navbar.html" %}

    <main>
        {% block content %}
        {% endblock %}
    </main>

    {% include "partials/footer.html" %}
</body>
</html>
```

## Extending Templates

A page can reuse `base.html` with:

```html
{% extends "base.html" %}
```

Example page:

```html
{% extends "base.html" %}

{% block title %}Home | Student Project{% endblock %}

{% block content %}
<h1>Home</h1>
<p>Welcome to the project.</p>
{% endblock %}
```

## Partials

Partials are reusable template pieces.

Examples:

```text
partials/navbar.html
partials/footer.html
```

Use partials with:

```html
{% include "partials/navbar.html" %}
```

This keeps repeated code in one place.

## Static Files

Static files are files used by the browser.

Examples:

- CSS
- JavaScript
- Images
- PWA icons
- Manifest files

Our static files may look like:

```text
static/
  css/
    style.css
  js/
    main.js
  images/
  icons/
    icon-192.png
    icon-512.png
  manifest.json
  serviceworker.js
```

To use static files in a template:

```html
{% load static %}
<link rel="stylesheet" href="{% static 'css/style.css' %}">
```

For an image:

```html
<img src="{% static 'images/example.png' %}" alt="Example">
```

## Models

Models define database tables using Python classes.

Example:

```python
from django.db import models

class Course(models.Model):
    name = models.CharField(max_length=100)
    code = models.CharField(max_length=20)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.code
```

This creates a table for courses.

Each field becomes a database column.

Common field types:

```python
models.CharField(max_length=100)
models.TextField()
models.IntegerField()
models.BooleanField(default=False)
models.DateField()
models.DateTimeField()
models.ForeignKey()
```

## Migrations

Migrations update the database when models change.

After creating or editing models, run:

```bash
python manage.py makemigrations
python manage.py migrate
```

What they do:

```text
makemigrations -> creates migration files
migrate        -> applies migration files to the database
```

Do this whenever model fields are added, removed, or changed.

## Admin Site

Django includes a built-in admin site.

Create an admin user:

```bash
python manage.py createsuperuser
```

Start the server:

```bash
python manage.py runserver
```

Visit:

```text
http://127.0.0.1:8000/admin/
```

To make a model show in the admin, register it in `admin.py`.

Example:

```python
from django.contrib import admin
from .models import Course

admin.site.register(Course)
```

## Forms

Forms let users submit data.

Django forms can validate input and create or update database records.

Example form:

```python
from django import forms
from .models import Course

class CourseForm(forms.ModelForm):
    class Meta:
        model = Course
        fields = ["name", "code"]
```

Example view:

```python
from django.shortcuts import redirect, render
from .forms import CourseForm

def create_course(request):
    if request.method == "POST":
        form = CourseForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect("dashboard")
    else:
        form = CourseForm()

    return render(request, "pages/create_course.html", {"form": form})
```

Example template:

```html
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Save</button>
</form>
```

Always include:

```html
{% csrf_token %}
```

inside POST forms.

## Authentication

Django includes built-in user accounts.

Common account features:

- Register
- Log in
- Log out
- Profile
- Password reset
- Permission checks

To check if a user is logged in inside a template:

```html
{% if user.is_authenticated %}
    <p>Welcome, {{ user.username }}</p>
{% else %}
    <a href="{% url 'login' %}">Log In</a>
{% endif %}
```

## Protecting Pages

Use `login_required` to protect views.

Example:

```python
from django.contrib.auth.decorators import login_required
from django.shortcuts import render

@login_required
def dashboard(request):
    return render(request, "pages/dashboard.html")
```

This prevents logged-out users from viewing the dashboard.

In `settings.py`, set:

```python
LOGIN_URL = "login"
LOGIN_REDIRECT_URL = "dashboard"
LOGOUT_REDIRECT_URL = "home"
```

## Messages

Django messages let us show success or error messages after actions.

Example in a view:

```python
from django.contrib import messages

messages.success(request, "Course added successfully.")
messages.error(request, "Something went wrong.")
```

Example in `base.html`:

```html
{% if messages %}
    <div class="messages">
        {% for message in messages %}
            <div class="message {{ message.tags }}">
                {{ message }}
            </div>
        {% endfor %}
    </div>
{% endif %}
```

## Querying The Database

Django lets us query data through model classes.

Examples:

```python
Course.objects.all()
Course.objects.get(id=1)
Course.objects.filter(code="CMPE 131")
Course.objects.order_by("code")
```

Example view:

```python
def courses(request):
    courses = Course.objects.all()
    return render(request, "pages/courses.html", {"courses": courses})
```

Example template:

```html
{% for course in courses %}
    <p>{{ course.code }} - {{ course.name }}</p>
{% empty %}
    <p>No courses yet.</p>
{% endfor %}
```

## Creating A New Page

To create a new page, follow this pattern.

### 1. Add A View

In `views.py`:

```python
def contact(request):
    return render(request, "pages/contact.html")
```

### 2. Add A URL

In `urls.py`:

```python
path("contact/", views.contact, name="contact"),
```

### 3. Add A Template

Create:

```text
templates/pages/contact.html
```

```html
{% extends "base.html" %}

{% block title %}Contact | Student Project{% endblock %}

{% block content %}
<h1>Contact</h1>
<p>This is the contact page.</p>
{% endblock %}
```

### 4. Add A Link If Needed

In `navbar.html`:

```html
<a href="{% url 'contact' %}">Contact</a>
```

## Creating A New App

Use:

```bash
python manage.py startapp app_name
```

Example:

```bash
python manage.py startapp planner
```

Then add it to `INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    ...
    "planner",
]
```

Usually, an app should have its own `urls.py`.

Example:

```python
from django.urls import path
from . import views

urlpatterns = [
    path("", views.index, name="planner"),
]
```

Then include it in `config/urls.py`:

```python
path("planner/", include("planner.urls")),
```

## Environment Variables

Private settings should go in `.env`, not directly in `settings.py`.

Examples:

```env
SECRET_KEY=replace-this
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
```

The `.env` file should not be committed to GitHub.

The `.env.example` file should be committed so teammates know what variables are needed.

## Common Errors

### Template Does Not Exist

This usually means Django cannot find the template.

Check:

- Is the file name correct?
- Is it inside the right folder?
- Is `TEMPLATES["DIRS"]` set to `BASE_DIR / "templates"`?
- Did you spell the template path correctly in `render()`?

Example:

```python
return render(request, "pages/home.html")
```

### No Reverse Match

This usually means a URL name is wrong.

Example problem:

```html
<a href="{% url 'dashbord' %}">
```

But the actual URL name is:

```python
name="dashboard"
```

Fix the spelling.

### Static File Not Loading

Check:

- Did you include `{% load static %}`?
- Is the file inside `static/`?
- Is the path correct?
- Is `STATICFILES_DIRS` configured?

Example:

```html
<link rel="stylesheet" href="{% static 'css/style.css' %}">
```

### Database Table Missing

This usually means migrations were not run.

Run:

```bash
python manage.py makemigrations
python manage.py migrate
```

### Server Is Already Running

If port 8000 is busy, use another port:

```bash
python manage.py runserver 8001
```

## Common Commands

Start server:

```bash
python manage.py runserver
```

Run migrations:

```bash
python manage.py migrate
```

Create migrations:

```bash
python manage.py makemigrations
```

Create admin user:

```bash
python manage.py createsuperuser
```

Run tests:

```bash
python manage.py test
```

Check project:

```bash
python manage.py check
```

Create app:

```bash
python manage.py startapp app_name
```

## Quick Cheat Sheet

Adding a page:

```text
view -> url -> template -> navbar link
```

Adding database data:

```text
model -> makemigrations -> migrate -> admin/view/template
```

Protecting a page:

```text
add @login_required above the view
```

Adding shared layout:

```text
edit base.html or a file in partials/
```

Adding styling:

```text
edit static/css/style.css
```

Adding JavaScript:

```text
edit static/js/main.js
```

## Team Tips

- Keep pages simple at first.
- Do not put repeated HTML on every page.
- Use `base.html` and partials.
- Use named URLs instead of hardcoded paths.
- Run migrations after model changes.
- Test the page after adding a view or URL.
- Ask questions in GitHub Discussions if stuck.
- Open an Issue when a task is ready to assign.
- Use Pull Requests before merging into `main`.