# 1. Django `settings.py` File

In a Django project, **`settings.py` is the main configuration file**.

It controls how your Django project behaves.

Think of it like the **control panel of your project**.

When Django starts, it first loads the **settings file** to know:

* Which apps are installed
* Database configuration
* Security settings
* Middleware
* Static files location
* Templates
* Allowed hosts
* Secret keys

Example:

```python
DEBUG = True

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
]
```

Here Django reads the settings and configures the project accordingly.

### Important things inside `settings.py`

* `SECRET_KEY`
* `DEBUG`
* `INSTALLED_APPS`
* `MIDDLEWARE`
* `DATABASES`
* `TEMPLATES`
* `STATIC_URL`
* `ALLOWED_HOSTS`

So overall:

**settings.py = central configuration of a Django project**

---

# 2. What is `SECRET_KEY`?

Example:

```python
SECRET_KEY = 'django-insecure-abc123xyz'
```

The **secret key is used for cryptographic signing**.

It protects important security features such as:

* Password reset tokens
* Session cookies
* CSRF tokens
* Authentication security

### Simple example

When Django creates a session cookie:

```
session_id = encrypted using SECRET_KEY
```

If someone changes the cookie, Django can detect it.

### Important Rule

Never share your secret key publicly
Never push it to GitHub

Because if someone gets it, they can:

* forge sessions
* bypass security protections

Best practice:

Use environment variables:

```python
SECRET_KEY = os.environ.get("SECRET_KEY")
```

---

# 3. Default Django Apps (`INSTALLED_APPS`)

When you create a Django project, it automatically includes some **built-in apps**.

Example:

```python
INSTALLED_APPS = [
'django.contrib.admin',
'django.contrib.auth',
'django.contrib.contenttypes',
'django.contrib.sessions',
'django.contrib.messages',
'django.contrib.staticfiles',
]
```

Let’s understand each.

---

### 1. `django.contrib.admin`

Provides the **Django Admin Panel**.

Example:

```
http://127.0.0.1:8000/admin
```

It allows you to:

* Add data
* Edit data
* Delete data
* Manage users

---

### 2. `django.contrib.auth`

Handles **authentication and authorization**.

It provides:

* User login
* Password hashing
* Permissions
* Groups

Example:

```python
from django.contrib.auth.models import User
```

---

### 3. `django.contrib.contenttypes`

Tracks **different model types in Django**.

Used internally by Django.

Example:

Used for permissions and generic relations.

---

### 4. `django.contrib.sessions`

Handles **session management**.

Sessions allow Django to remember users between requests.

Example:

```
User logs in → session created → user stays logged in
```

---

### 5. `django.contrib.messages`

Used for **temporary messages**.

Example:

```
Login successful
Profile updated
Password incorrect
```

---

### 6. `django.contrib.staticfiles`

Helps manage **static files** like:

* CSS
* JavaScript
* Images

Example:

```python
STATIC_URL = '/static/'
```

---

### Can we add more apps?

Yes.

Example:

```python
INSTALLED_APPS = [
'polls',
'blog',
'shop'
]
```

You can also install third-party apps like:

* Django Rest Framework
* Django Debug Toolbar
* Django AllAuth

---

# 4. What is Middleware?

Middleware is a **layer between request and response**.

It processes requests **before reaching the view** and responses **before returning to the browser**.

Flow:

```
Browser Request
       ↓
Middleware
       ↓
View
       ↓
Middleware
       ↓
Response
```

Example middleware:

```python
MIDDLEWARE = [
'django.middleware.security.SecurityMiddleware',
'django.contrib.sessions.middleware.SessionMiddleware',
]
```

---

# Default Django Middleware

### 1. Security Middleware

```python
django.middleware.security.SecurityMiddleware
```

Adds important **security protections**:

* HTTPS redirects
* Secure cookies
* Prevents security attacks

---

### 2. Session Middleware

```python
django.contrib.sessions.middleware.SessionMiddleware
```

Handles **user sessions**.

Example:

```
User login → session stored
```

---

### 3. Common Middleware

```python
django.middleware.common.CommonMiddleware
```

Provides common features:

* URL normalization
* Prevent broken links
* Adds security headers

---

### 4. CSRF Middleware

```python
django.middleware.csrf.CsrfViewMiddleware
```

Protects against **CSRF attacks**.

---

### 5. Authentication Middleware

```python
django.contrib.auth.middleware.AuthenticationMiddleware
```

Associates the **logged-in user with request**.

Example:

```python
request.user
```

---

### 6. Message Middleware

```python
django.contrib.messages.middleware.MessageMiddleware
```

Handles **temporary messages**.

---

### 7. Clickjacking Middleware

```python
django.middleware.clickjacking.XFrameOptionsMiddleware
```

Prevents **clickjacking attacks**.

---

# 5. Django Security

Security is very important in web applications.

Django provides **built-in protections** for common attacks.

---

# 6. CSRF (Cross Site Request Forgery)

CSRF tricks a user into submitting a request they didn’t intend.

Example:

User logged into bank website.

Attacker sends a malicious link:

```
transfer-money?amount=1000
```

User clicks it unknowingly → money transferred.

### Django Protection

Django uses **CSRF tokens**.

Example:

```html
<form method="post">
{% csrf_token %}
</form>
```

Token ensures:

```
request came from your website
```

---

# 7. XSS (Cross Site Scripting)

XSS happens when attackers inject **malicious JavaScript into webpages**.

Example:

```html
<script>alert("Hacked")</script>
```

If a website prints user input directly:

```
Hello <script>...</script>
```

The script runs in users’ browsers.

### Django Protection

Django automatically **escapes HTML in templates**.

Example:

```
{{ user_input }}
```

Output becomes safe text instead of executing script.

---

# 8. Clickjacking

Clickjacking tricks users into clicking hidden buttons.

Example:

A malicious site loads your website in an invisible iframe.

User clicks something thinking it’s safe.

But actually clicks a hidden button like:

```
Delete account
```

### Django Protection

Middleware:

```
XFrameOptionsMiddleware
```

Prevents your site from being embedded in iframes.

---

# 9. Other Security Protections in Django

### SQL Injection Protection

Django ORM prevents SQL injection.

Bad example:

```sql
SELECT * FROM users WHERE name = 'input'
```

Safe Django ORM:

```python
User.objects.get(username=username)
```

---

### Secure Password Hashing

Django hashes passwords automatically.

Example:

```
pbkdf2_sha256
```

Passwords are never stored as plain text.

---

### HTTPS Security

Django supports:

* Secure cookies
* HSTS
* SSL redirection

---

# 10. What is WSGI?

**WSGI = Web Server Gateway Interface**

It is a **standard interface between Python web applications and web servers**.

It allows servers like:

* Gunicorn
* uWSGI
* Apache
* Nginx

to communicate with Django.

---

### Simple Request Flow

```
Browser
   ↓
Web Server (Nginx / Apache)
   ↓
WSGI Server (Gunicorn)
   ↓
Django Application
   ↓
Response returned to browser
```

---

### Django `wsgi.py`

Inside project folder:

```
mysite/
   wsgi.py
```

Example:

```python
import os
from django.core.wsgi import get_wsgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'mysite.settings')

application = get_wsgi_application()
```

This file **loads the Django application for the web server**.

---

# Simple Real World Flow

When a user visits:

```
http://example.com/polls
```

Flow:

```
Browser
↓
Web Server (Nginx)
↓
WSGI Server
↓
Django
↓
Middleware
↓
URL routing
↓
View
↓
Response
↓
Browser
```

---
