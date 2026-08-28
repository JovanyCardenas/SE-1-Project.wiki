# Django Basics

Django is a Python web framework used to build web applications.

## Basic Request Flow

A normal Django page works like this:

```text
URL -> view -> template
```

Example:

```text
/about/ -> about view -> about.html
```

## Important Parts

### URLs

URLs decide which view should handle a browser request.

Example:

```python
path("about/", views.about, name="about")
```

### Views

Views are Python functions that return a response.

Example:

```python
def about(request):
    return render(request, "pages/about.html")
```

### Templates

Templates are HTML files used to display pages.

Example:

```html
{% extends "base.html" %}

{% block content %}
<h1>About</h1>
{% endblock %}
```

### Models

Models define database tables.

Example:

```python
class Course(models.Model):
    name = models.CharField(max_length=100)
```

After changing models, run:

```bash
python manage.py makemigrations
python manage.py migrate
```

## Authentication

Django has built-in support for user accounts.

Private pages should use:

```python
@login_required
```

Example:

```python
@login_required
def dashboard(request):
    return render(request, "pages/dashboard.html")
```

## Templates And Partials

Reusable page layout should go in:

```text
templates/base.html
```

Reusable pieces should go in:

```text
templates/partials/
```

Examples:

```text
navbar.html
footer.html
```