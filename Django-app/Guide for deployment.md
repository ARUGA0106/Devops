# Django Deployment on cPanel (Passenger) — Target: Python **3.13.6**

An in-depth, practical guide for deploying a Django app on a cPanel-managed server using Passenger WSGI and Python **3.13.6**. Uses `homecare.carelink.co.tz` as the worked example.

> Audience: Developers or small-ops teams deploying Django on shared/VPS hosting with cPanel/WHM (CloudLinux optional). Assumes SSH access to the cPanel account.

---

# Table of contents

1. [Overview & goals](#overview--goals)
2. [Assumptions & prerequisites](#assumptions--prerequisites)
3. [High-level flow](#high-level-flow)
4. [Detailed steps — server prep](#detailed-steps--server-prep)
5. [Install Python 3.13.6 (CloudLinux or manual)](#install-python-3136-cloudlinux-or-manual)
6. [Prepare Django project locally](#prepare-django-project-locally)
7. [Create Python app in cPanel & venv layout](#create-python-app-in-cpanel--venv-layout)
8. [Key files you must include](#key-files-you-must-include)
9. [Database setup via cPanel](#database-setup-via-cpanel)
10. [Environment variables and secrets](#environment-variables-and-secrets)
11. [Deploying — migrate, collectstatic, restart passenger](#deploying--migrate-collectstatic-restart-passenger)
12. [SSL, domains, and HTTPS enforcement](#ssl-domains-and-https-enforcement)
13. [Security & production hardening checklist](#security--production-hardening-checklist)
14. [Performance & scaling tips](#performance--scaling-tips)
15. [Monitoring, logging & backups](#monitoring-logging--backups)
16. [Troubleshooting common errors](#troubleshooting-common-errors)
17. [Appendix: example files & snippets](#appendix-example-files--snippets)

---

# Overview & goals

Deploy a production-ready Django app on a cPanel account using Passenger WSGI and Python **3.13.6**. The guide covers:

* getting Python 3.13.6 available (CloudLinux selector or compile),
* configuring a virtualenv and installing dependencies,
* cPanel "Setup Python App" configuration,
* WSGI entrypoint and `.htaccess` tweaks for Passenger,
* DB, static/media, env vars,
* common hardening, performance and troubleshooting tips.

Example app root path throughout: `~/homecare_app` and domain `homecare.carelink.co.tz`.

---

# Assumptions & prerequisites

* You have root or WHM access (recommended) **or** at minimum cPanel user with SSH access.
* Server OS: AlmaLinux/Rocky/CentOS/RHEL-compatible (what cPanel supports).
* cPanel has **Apache + Passenger** enabled (default for cPanel Python apps).
* If CloudLinux is present, Python Selector via LVE Manager is available.
* You own DNS for `homecare.carelink.co.tz` and can point it to server IP.
* A working Django project locally (`myproject` in examples).

---

# High-level flow

1. Ensure Python 3.13.6 is available on server (CloudLinux or compile).
2. Create Python app in cPanel (app root, virtualenv).
3. Upload project files to the app root (via git/rsync/SFTP).
4. Install requirements into venv.
5. Create `passenger_wsgi.py` and optionally `.htaccess`.
6. Configure DB credentials, env vars in cPanel UI or `.env`.
7. Run `migrate`, `collectstatic`.
8. Restart Passenger and smoke-test.
9. Harden production settings, setup SSL, backups, monitoring.

---

# Detailed steps — server prep

## 1. Access & system packages

SSH into the cPanel user or root as appropriate:

```bash
# SSH as cpanel user
ssh cpaneluser@your.server.ip
```

Install essential build tools (only if compiling Python):

```bash
# as root (or via sudo)
yum groupinstall "Development Tools" -y
yum install -y openssl-devel bzip2-devel libffi-devel zlib-devel sqlite-devel readline-devel tk-devel
```

If you don't need to compile (CloudLinux/WHM installer available), skip above.

## 2. Check cPanel Python support

In cPanel: **Software → Setup Python App**. If the UI doesn't list Python 3.13.6, you'll either install it via CloudLinux or compile and register it.

---

# Install Python 3.13.6 (CloudLinux or manual)

## A. Prefer CloudLinux / WHM Python selector

If CloudLinux is present:

1. WHM → CloudLinux Manager → Python Selector (or **Python App**).
2. Install Python `3.13.6` (or the nearest 3.13.x).
3. After install, the cPanel "Setup Python App" should show it.

> CloudLinux is the easiest, safe, and supported option for shared hosts.

## B. Manual compile & install (root)

If no CloudLinux, compile system-wide. Danger: this affects system and requires root.

```bash
cd /usr/src
wget https://www.python.org/ftp/python/3.13.6/Python-3.13.6.tgz
tar xvf Python-3.13.6.tgz && cd Python-3.13.6
./configure --enable-optimizations --enable-shared --prefix=/usr/local
make -j$(nproc)
make altinstall   # creates python3.13 and python3.13-config
```

Create a shared lib path if needed:

```bash
ldconfig
```

**Note:** Updating system Python can break system packages. Prefer `altinstall`.

---

# Prepare Django project locally

1. Pin dependencies:

```bash
pip freeze > requirements.txt
```

Curate this list — avoid dev/test-only packages in production.

2. Settings adjustments:

```python
# settings.py (production block)
DEBUG = False
ALLOWED_HOSTS = ['homecare.carelink.co.tz', 'www.homecare.carelink.co.tz']
STATIC_ROOT = BASE_DIR / 'staticfiles'  # or os.path.join(BASE_DIR, 'staticfiles')
MEDIA_ROOT = BASE_DIR / 'media'
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_HSTS_SECONDS = 31536000
SECURE_BROWSER_XSS_FILTER = True
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_SSL_REDIRECT = True
```

3. Use env vars: add `django-environ` or `python-decouple` to read DB, SECRET\_KEY, etc.

4. WSGI: confirm `wsgi.py` exists and works locally.

---

# Create Python App in cPanel & venv layout

1. In cPanel: **Software → Setup Python App**. Fill:

   * Python version: `3.13.6` or closest (if installed).
   * Application root: `homecare_app` (cPanel will create `~/homecare_app`).
   * Application URL: choose domain or enter `/`.
   * Passenger entry point: `passenger_wsgi.py` (we’ll create it).
2. Click **Create**. cPanel creates a virtualenv at something like:

```
/home/username/homecare_app/venv3.13
```

3. SSH into app directory:

```bash
cd ~/homecare_app
source venv3.13/bin/activate
pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
```

If cPanel didn’t create a venv, create one manually using the system python path you installed (e.g. `/usr/local/bin/python3.13`).

---

# Key files you must include

## `passenger_wsgi.py`

This is the WSGI entrypoint Passenger will import.

```python
import os, sys

PROJECT_ROOT = os.path.dirname(os.path.abspath(__file__))
# Put project root and project package on pythonpath
sys.path.insert(0, PROJECT_ROOT)
# If your project code is inside a subdirectory like 'myproject/', adjust path accordingly
sys.path.insert(0, os.path.join(PROJECT_ROOT, 'myproject'))

# Environment variable for Django settings
os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')

from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
```

> Ensure `myproject` is the Python package name for your Django project (the folder that contains `settings.py`).

## `.htaccess` (optional / for advanced Passenger settings)

Place in app root or public\_html depending on routing. Example:

```apache
# /home/username/homecare_app/.htaccess
PassengerAppRoot "/home/username/homecare_app"
PassengerBaseURI "/"
PassengerPython "/home/username/homecare_app/venv3.13/bin/python3.13"
# Optional log locations
# ErrorLog /home/username/logs/passenger_error.log
# CustomLog /home/username/logs/passenger_access.log combined
```

**Note:** On some cPanel setups, configuring Passenger via the cPanel Python UI is enough and `.htaccess` can be omitted.

## `wsgi.py` (Django's default)

Keep the default `myproject/wsgi.py`, but `passenger_wsgi.py` should import the project settings as above.

---

# Database setup via cPanel

1. In cPanel: **MySQL® Databases**

   * Create database (e.g. `username_homecare`), create DB user, set password, and **add user to DB** with all privileges needed.
2. Record credentials. Use these credentials in env vars.

**Example `DATABASES` using env vars (django-environ):**

```python
DATABASES = {
    'default': env.db('DATABASE_URL', default='mysql://user:pass@127.0.0.1:3306/dbname')
}
```

If using PostgreSQL on cPanel, use `postgres` connection strings similarly.

---

# Environment variables and secrets

Two recommended approaches:

* **cPanel Python App UI:** there is an environment variable form in the "Setup Python App" screen. Add:

  * `DJANGO_SETTINGS_MODULE=myproject.settings`
  * `SECRET_KEY=...` (or use a secrets manager)
  * `DATABASE_URL` or `DB_NAME, DB_USER, DB_PASSWORD, DB_HOST, DB_PORT`
  * `ALLOWED_HOSTS=homecare.carelink.co.tz`

* **.env file:** store `.env` outside of `public_html`, and load with `django-environ`. Ensure `.env` is not committed to git.

**Example `.env` (do not commit):**

```
SECRET_KEY=super-secret-very-long
DATABASE_URL=mysql://dbuser:dbpass@127.0.0.1:3306/username_homecare
DEBUG=False
ALLOWED_HOSTS=homecare.carelink.co.tz
```

---

# Deploying — migrate, collectstatic, restart passenger

SSH into the app folder and activate venv:

```bash
cd ~/homecare_app
source venv3.13/bin/activate

# Install/upgrade requirements
pip install -r requirements.txt

# Set any needed env vars for the shell session (optional if set via cPanel UI)
export DJANGO_SETTINGS_MODULE="myproject.settings"

# Migrate & collect static
python manage.py migrate --noinput
python manage.py collectstatic --noinput
```

If you need to create an admin user non-interactively:

```bash
echo "from django.contrib.auth import get_user_model; User=get_user_model(); \
      User.objects.filter(username='admin').exists() or \
      User.objects.create_superuser('admin','admin@example.com','YourStrongPass')" | python manage.py shell
```

### Restart Passenger

The canonical way to restart Passenger is to touch the `tmp/restart.txt` file in your app root:

```bash
mkdir -p tmp
touch tmp/restart.txt
```

Passenger will detect the touch and reload the app.

---

# SSL, domains, and HTTPS enforcement

1. In cPanel: **SSL/TLS → AutoSSL** (enable for domain). Or install certificates manually.
2. Force HTTPS in Django settings:

```python
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
# HSTS
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
```

3. If behind a proxy/load balancer, set `SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')`.

---

# Security & production hardening checklist

* `DEBUG = False`
* Robust `SECRET_KEY` stored outside VCS
* Enforce HTTPS and HSTS
* `SESSION_COOKIE_SECURE` and `CSRF_COOKIE_SECURE`
* Limit `ALLOWED_HOSTS` strictly
* Use database users with least privilege
* Validate uploaded files, store uploads outside `public_html` or serve via S3
* Remove developer endpoints and debug panels
* Disable directory listings in Apache
* Keep `requirements.txt` scanned with `pip-audit` and update vulnerable libs
* Log rotation for Django and Apache logs (use `logrotate`)
* Rate-limit or protect admin via IP allowlist or 2FA
* Use Sentry / error tracker for production exceptions

---

# Performance & scaling tips

* Use `mod_passenger` worker tuning (PassengerMaxPoolSize / PassengerMinInstances) in global Apache config if you have WHM/root access.
* Offload static assets to a CDN (Cloudflare, S3 + CloudFront).
* Use Redis for caching and session backend:

  ```python
  CACHES = {"default": {"BACKEND": "django_redis.cache.RedisCache", "LOCATION": "redis://127.0.0.1:6379/1"}}
  SESSION_ENGINE = "django.contrib.sessions.backends.cached_db"
  ```
* Use Celery + Redis/RabbitMQ for async tasks (run as separate worker process).
* For high traffic, consider migrating from Passenger (single-server Apache) to containerized Gunicorn + Nginx or PaaS.
* Database connection pooling (use `pgbouncer` for Postgres or connection poolers for MySQL).

---

# Monitoring, logging & backups

* Logs: rotate Apache, Passenger, Django logs (`/home/username/logs/`).
* Error tracking: Sentry, Rollbar.
* Uptime: UptimeRobot or your monitoring provider with alerts to Slack/email.
* Backups:

  * DB: nightly dumps (`mysqldump`) saved to another server or S3.
  * Media: rsync to remote storage or push to S3.
  * Test restores monthly.
* Use a runbook documenting recovery steps and credentials location.

---

# Troubleshooting common errors

### 1. `ModuleNotFoundError: No module named 'django'`

* venv not active or Passenger using different Python than venv. Ensure `PassengerPython` points to the venv python and that `sys.path` includes project path in `passenger_wsgi.py`.

### 2. Passenger 500 — `Application error`

* Check `/home/username/logs/error_log`, Passenger logs, and `passenger_wsgi.py` import errors.
* Run `python manage.py check --deploy` locally.

### 3. Static files not found (404)

* `collectstatic` not run or `STATIC_ROOT` misconfigured.
* Ensure Apache serves `STATIC_ROOT` (cPanel may map static to `public_html/static/` depending on setup).

### 4. Permission errors

* Ensure files and directories have correct ownership (`username:username`) and are not world-writable.
* Avoid 777. Use 755 for dirs and 644 for files typically.

### 5. Database connection refused

* DB host/port incorrect; on cPanel MySQL server often `127.0.0.1` or `localhost` — verify. If external DB, ensure firewall allows connections.

---

# Appendix: example files & snippets

## Example `passenger_wsgi.py` (full)

```python
# /home/username/homecare_app/passenger_wsgi.py
import os, sys
PROJECT_ROOT = os.path.dirname(os.path.abspath(__file__))
sys.path.insert(0, PROJECT_ROOT)
sys.path.insert(0, os.path.join(PROJECT_ROOT, 'myproject'))

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')

from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
```

## Example `.htaccess`

```apache
# .htaccess
PassengerAppRoot "/home/username/homecare_app"
PassengerBaseURI "/"
PassengerPython "/home/username/homecare_app/venv3.13/bin/python3.13"
# Turn off Apache directory listing
Options -Indexes
```

## Helpful shell script — deploy.sh

```bash
#!/usr/bin/env bash
set -euo pipefail
APP_DIR="${HOME}/homecare_app"
VENV="${APP_DIR}/venv3.13"
cd "$APP_DIR"

# activate venv
source "${VENV}/bin/activate"

# install
pip install -r requirements.txt

# django tasks
export DJANGO_SETTINGS_MODULE="myproject.settings"
python manage.py migrate --noinput
python manage.py collectstatic --noinput

# restart passenger
mkdir -p tmp
touch tmp/restart.txt

echo "Deployment complete: $(date)"
```

---

# Final recommendations & when to move on from cPanel

* For small/low-to-moderate traffic apps, cPanel + Passenger is fine.
* If you need auto-scaling, zero-downtime deploys, container orchestration, or more control over reverse proxies, consider migrating to:

  * Managed PaaS (Render, Fly, Heroku-like providers) or
  * Cloud provider with Docker + Kubernetes / ECS, or
  * Gunicorn + NGINX on a dedicated VM with proper process manager (systemd) for production.

---

# Quick one-page checklist (copy/paste)

```text
[ ] Python 3.13.6 available (CloudLinux or compiled)
[ ] cPanel app created (Setup Python App)
[ ] Virtualenv created and requirements installed
[ ] passenger_wsgi.py present and correct
[ ] .htaccess configured (optional)
[ ] DB created and credentials stored (env)
[ ] DJANGO_SETTINGS_MODULE & SECRET_KEY set (env)
[ ] migrate, collectstatic run
[ ] Passenger restarted (tmp/restart.txt)
[ ] SSL (AutoSSL) enabled and HTTPS enforced
[ ] Logging, backups, monitoring configured
[ ] Security checks complete (pip-audit, secure cookies, HSTS)
```

---

If you’d like, I can:

* Produce a ready-to-run `deploy.sh` tailored to your exact project layout (`myproject` vs. other names).
* Generate a `.gitignore`, `systemd` service template for background tasks (Celery), or a sample `Dockerfile` if you plan to migrate off cPanel later.

Which of those should I generate now?
