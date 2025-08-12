Django Deployment on cPanel with Python 3.13.6

##  Introduction

This guide details the step-by-step process for deploying a Django application on a **cPanel-managed server**, specifically targeting **Python 3.13.6**. It includes both system-level and application-level configurations, tailored for environments using **Passenger WSGI**, **CloudLinux**, and **cPanel/WHM** tools.

This document is ideal for:

* Developers deploying Django projects on shared hosting (with cPanel access).
* Teams transitioning from local development to production.
* Admins who manage Python environments via CloudLinux and WHM.
* Agencies hosting client Django apps on VPS with cPanel.

---

##  Possible Application Scenarios

1. **Healthcare Platform Deployment**

   * Project: `homecare.carelink.co.tz`
   * Context: Hosting a secure, HIPAA/GDPR-compliant web app for managing patient homecare services.

2. **SaaS Startups on Budget VPS**

   * Use cPanel and WHM to quickly deploy MVPs without moving to complex cloud orchestration.

3. **Educational Platforms**

   * Deploy Django-based LMS apps in a controlled VPS/cPanel environment with limited DevOps knowledge required.

4. **Client Web Apps by Agencies**

   * Agencies managing Django apps for multiple clients via cPanel.

---

##  Quick Summary / Decision Points

* **Target Python**: `3.13.6` (may require manual installation if not listed).
* **App Domain**: `homecare.carelink.co.tz`
* **WSGI Entrypoint**: `passenger_wsgi.py`

---

## Pre-deployment Checklist (Server & Account)

```markdown
1. Provision a VPS with supported OS (AlmaLinux/Rocky/CentOS).
2. Install cPanel/WHM (if managing server).
3. Choose DB: MySQL/MariaDB or PostgreSQL.
4. Enable AutoSSL; plan for forced HTTPS.
5. Enable SSH for cPanel user.
6. Set up backups (server + DB).
```

---

## ️ Prepare Your Django Project (Locally)

### 1. Requirements

```bash
pip freeze > requirements.txt  # Prefer clean, curated list
```

### 2. Django Settings

```python
DEBUG = False
ALLOWED_HOSTS = ['homecare.carelink.co.tz', 'www.homecare.carelink.co.tz']
```

* Use `.env` or cPanel environment variables
* Use `django-environ` or `python-decouple` for reading env vars

### 3. Static & Media

```python
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
```

### 4. Database Config

Use environment variables:

```env
DB_NAME, DB_USER, DB_PASSWORD, DB_HOST, DB_PORT
```

### 5. WSGI & Logging

* Ensure `wsgi.py` exists.
* Add `passenger_wsgi.py` (see sample below).
* Add file-based or external logging.

---

##  Install Python 3.13.6 (If Not Available)

### A. Using WHM + CloudLinux

* Use CloudLinux Manager → Python → Install Python 3.13.6.

### B. Manual Install (SSH)

```bash
yum groupinstall "Development Tools" -y
yum install openssl-devel bzip2-devel libffi-devel zlib-devel -y
cd /usr/src
wget https://www.python.org/ftp/python/3.13.6/Python-3.13.6.tgz
tar xvf Python-3.13.6.tgz && cd Python-3.13.6
./configure --enable-optimizations --enable-shared --prefix=/usr/local
make -j$(nproc) && make altinstall
```

### Create venv

```bash
/usr/local/bin/python3.13 -m venv ~/homecare_app/venv3.13
source ~/homecare_app/venv3.13/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

---

##  Setup Python App via cPanel

1. Go to **cPanel → Software → Setup Python App**
2. Fill:

   * Python: 3.13.x or closest available
   * Application root: `~/homecare_app`
   * Application URL: `/`
3. Activate app
4. SSH into app dir if needed

---

## Required Files in App Root

### `passenger_wsgi.py`

```python
import os, sys

PROJECT_ROOT = os.path.dirname(os.path.abspath(__file__))
sys.path.insert(0, PROJECT_ROOT)
os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')

from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
```

### `.htaccess` (if needed)

```apacheconf
PassengerAppRoot "/home/username/homecare_app"
PassengerBaseURI "/"
PassengerPython "/home/username/homecare_app/venv3.13/bin/python3.13"
```

---

##  Database via cPanel

1. Go to **MySQL® Databases**
2. Create DB + User
3. Grant privileges
4. Record credentials & add to env variables

---

## Environment Variables in cPanel

Set in Python App UI:

```env
DJANGO_SETTINGS_MODULE=myproject.settings
SECRET_KEY=...
DEBUG=False
DB_NAME, DB_USER, DB_PASSWORD, DB_HOST, DB_PORT
ALLOWED_HOSTS=homecare.carelink.co.tz
```

Or use a `.env` file (kept out of version control and public\_html)

---

## 🚀 Deployment Steps (SSH)

```bash
source ~/homecare_app/venv3.13/bin/activate
pip install -r requirements.txt

export DJANGO_SETTINGS_MODULE="myproject.settings"
python manage.py migrate --noinput
python manage.py collectstatic --noinput
python manage.py createsuperuser  # optional
```

Restart Passenger:

```bash
touch tmp/restart.txt
```

---

##  Post-deployment Checks

* Visit [https://homecare.carelink.co.tz/](https://homecare.carelink.co.tz/)
* Run: `python manage.py check --deploy`
* Verify static/media served
* Check logs (Apache, Passenger, Django)

---

##  Production Hardening Checklist

```markdown
✔ DEBUG=False
✔ Use HTTPS (AutoSSL + SECURE_SSL_REDIRECT)
✔ Secure cookies
✔ Set HSTS headers
✔ Remove sensitive files from repo
✔ Monitor admin access (IP restrict / move path)
✔ File uploads: validate, store outside public_html
✔ DB: limit privileges
✔ Use pip-audit / Snyk for security
✔ Enable error monitoring (Sentry)
✔ Schedule backups (and test them!)
```

---

## ⚙Performance Recommendations

* Redis for caching/sessions
* Static via CDN
* Media to S3
* GZIP/Brotli compression
* Tune Passenger worker processes
* Celery for background tasks
* Use connection pooling for DB
* Move to Gunicorn+Nginx if scale grows

---

##  Scalability & High Availability

* Stateless app + media in S3
* Load-balanced app servers
* Replicated databases
* Infrastructure as code for re-deployment
* CI/CD for automated deployments

---

##  Backup & Recovery

* Daily DB dumps, full weekly snapshots
* Media backup (S3 replication or `rsync`)
* Document recovery steps in a **Runbook**
* Test restores regularly

---

##  Monitoring & Logging

* Logs: Use `logrotate`, forward to ELK/Datadog
* Monitoring: Prometheus, Sentry, UptimeRobot
* Alerts: Slack/SMS/email

---

##  Final Checklist (Condensed)

```markdown
1. Confirm cPanel supports Python apps
2. Install Python 3.13.6 (or compile)
3. Create DB via cPanel
4. Upload app to app root
5. Create venv + install requirements
6. Configure env vars
7. Add `passenger_wsgi.py`, `.htaccess`
8. Run `migrate`, `collectstatic`
9. Enable HTTPS
10. Smoke test & verify logs
11. Add Redis/Celery if needed
12. Set up monitoring and backups
```

---

##  Useful Commands Recap

```bash
# Activate venv
source ~/homecare_app/venv3.13/bin/activate

# Install requirements
pip install -r requirements.txt

# DB migrations
python manage.py migrate --noinput

# Collect static
python manage.py collectstatic --noinput

# Restart Passenger
touch tmp/restart.txt

# Check production readiness
python manage.py check --deploy
```

---

##  Final Recommendations

* Prefer CloudLinux Python Selector if WHM access is available
* For growing apps, move from cPanel to cloud-based environments (Docker, PaaS, etc.)
* Always test backups and runbooks under simulated disaster conditions

---


