# py-django-collectstatic 🔴

Django with **static files** configured (`django.contrib.staticfiles`,
`STATIC_ROOT`, `STATICFILES_DIRS`, a `static/hello.txt`).

## Expected on deploy
**Verify the collectstatic step + static serving.** The platform's auto-generated
Django build runs `python manage.py collectstatic --noinput`. With staticfiles
properly configured, that step should actually collect assets (not "Unknown
command"). Verify: does the buildpack/collectstatic step succeed, and are static
assets served (e.g. `/static/hello.txt`)? Served via the committed `Procfile`
(gunicorn `proj.wsgi`).

## Run
```bash
pip install -r requirements.txt
python manage.py collectstatic --noinput
gunicorn proj.wsgi --bind 0.0.0.0:8000
```
