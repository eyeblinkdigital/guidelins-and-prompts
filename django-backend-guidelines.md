# Django Backend Guidelines — With Git, Env, Deployment & Render Setup (v2.1)

## Table of Contents
1. Overview & Purpose  
2. Coding Standards  
3. Git Commit & Push Rules  
4. .gitignore  
5. Environment Variables (.env)  
6. Python Dependencies (requirements.txt)  
7. Settings Configuration  
   - Env Loading  
   - Database via dj-database-url  
   - Static Files via WhiteNoise  
   - Email Backend (Console in Dev)  
   - Sentry (Optional)  
   - UserAuth Custom Env Settings  
8. Health Check Endpoint (/healthz/)  
9. Build Script (build.sh)  
10. Deployment with Gunicorn + Uvicorn on Render  
   - render.yaml  
11. Local Run Commands  
12. Static & Media Recommendations  
13. Project Creation Checklist  
14. Security & Production Hardening  
15. Optional Operations Enhancements  

## 1) Overview & Purpose
This guideline is used as a base prompt whenever starting or extending a Django backend project. It ensures:

- Clean code standards
- Reproducible environment setup
- Production-ready static & DB configuration
- Render.com deployment support
- Strict commit discipline

## 2) Coding Standards
- PEP 8, 120 char max line length
- Use double quotes consistently
- Prefer f-strings
- Use ORM, avoid raw SQL unless necessary
- Use select_related / prefetch_related to avoid N+1
- Add __str__ to every model
- blank=True for forms; null=True only when needed in DB
- Use pagination in list views
- Name URLs descriptively, ensure / suffix consistency
- get_object_or_404 for single object fetches

## 3) Git Commit & Push Rules
Only commit fully working, tested code.  
Never commit code that breaks the app.

When you say: `commit`  
→ The agent stages meaningful code and writes a short commit message.

When you say: `Push now`  
→ The agent pushes to the current branch.

No WIP or partial commits.  
Keep main always deployable.

## 4) .gitignore
```
__pycache__/
*.py[cod]
*.egg-info/
*.sqlite3
*.log
.env
.env.*
staticfiles/
media/
.venv/
.vscode/
.idea/
.DS_Store
node_modules/
```

## 5) .env Variables
```
DJANGO_SECRET_KEY=
DJANGO_DEBUG=True
DATABASE_URL=
WEB_CONCURRENCY=4
EMAIL_HOST=
EMAIL_PORT=
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
USERAUTH_MAX_TRIES=10
USERAUTH_TOKEN_VALIDITY_DAYS=365
USERAUTH_COOLDOWN_HOURS=1
SENTRY_DSN=
ENVIRONMENT=DEV
```

## 6) requirements.txt
```
Django>=5.0,<6.0
djangorestframework
whitenoise
dj-database-url
python-dotenv
psycopg2-binary
gunicorn
uvicorn
black
isort
pytest
pytest-django
```

## 7) Settings Configuration

### Load `.env`
```python
from pathlib import Path
import os
from dotenv import load_dotenv
import dj_database_url

load_dotenv()
BASE_DIR = Path(__file__).resolve().parent.parent
```

### Core
```python
SECRET_KEY = os.getenv("DJANGO_SECRET_KEY", "unsafe-dev-secret")
DEBUG = os.getenv("DJANGO_DEBUG", "False").lower() in {"1", "true", "yes"}
```

### Allowed Hosts
```python
ALLOWED_HOSTS = [
    "localhost",
    "127.0.0.1",
    os.getenv("RENDER_EXTERNAL_HOSTNAME", "")
]
```

### Database
```python
DATABASES = {
    "default": dj_database_url.parse(
        os.getenv("DATABASE_URL", f"sqlite:///{BASE_DIR / 'db.sqlite3'}"),
        conn_max_age=600,
        ssl_require=not DEBUG,
    )
}
```

### Static via WhiteNoise
```python
STATIC_URL = "/static/"
STATIC_ROOT = BASE_DIR / "staticfiles"

MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "whitenoise.middleware.WhiteNoiseMiddleware",
]
STATICFILES_STORAGE = "whitenoise.storage.CompressedManifestStaticFilesStorage"
```


### Email Backend
```python
EMAIL_BACKEND = os.getenv("EMAIL_BACKEND", "django.core.mail.backends.console.EmailBackend")

EMAIL_HOST = os.getenv("EMAIL_HOST", "")
EMAIL_PORT = int(os.getenv("EMAIL_PORT", "0") or 0)
EMAIL_HOST_USER = os.getenv("EMAIL_HOST_USER", "")
EMAIL_HOST_PASSWORD = os.getenv("EMAIL_HOST_PASSWORD", "")
EMAIL_USE_TLS = True
DEFAULT_FROM_EMAIL = EMAIL_HOST_USER or "webmaster@localhost"
```


### Sentry (Optional Safe)
```python
SENTRY_DSN = os.getenv("SENTRY_DSN", "")
if SENTRY_DSN:
    import sentry_sdk
    from sentry_sdk.integrations.django import DjangoIntegration
    sentry_sdk.init(
        dsn=SENTRY_DSN,
        integrations=[DjangoIntegration()],
        environment=os.getenv("ENVIRONMENT", "DEV"),
    )],
    )
```

## 8) /healthz/
```python
from django.http import JsonResponse
def healthz(request):
    return JsonResponse({"status": "ok"})
urlpatterns += [ path("healthz/", healthz) ]
```

## 9) build.sh
```bash
#!/usr/bin/env bash
set -o errexit

pip install -r requirements.txt
python manage.py collectstatic --no-input
python manage.py migrate
```

## 10) Deployment: render.yaml
```yaml
services:
  - type: web
    name: django-app
    env: python
    buildCommand: ./build.sh
    startCommand: >
      gunicorn projectname.asgi:application
      -k uvicorn.workers.UvicornWorker
      --workers ${WEB_CONCURRENCY:-4}
      --bind 0.0.0.0:${PORT}
    envVars:
      - key: DATABASE_URL
        fromDatabase:
          name: django-db
          property: connectionString

databases:
  - name: django-db
```

## 11) Local Run
```
python manage.py runserver
```
ASGI:
```
uvicorn projectname.asgi:application --reload
```

## 12) Project Creation Checklist
- Create repo + `.gitignore`
- Create `.env`
- Add dependencies + `build.sh`
- Configure DB + WhiteNoise + Email + Sentry
- Add `/healthz/`
- Deploy to Render
- Only commit working code

## End of Guideline
