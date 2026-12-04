# Cafe — Django Web App

A café website built with **Django**: the `cafe` app serves the site's pages and data with Django models, views, and templates.

## Stack

- **Django** (Python)
- SQLite (development database included)

## Run it

```bash
pip install django
python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000/ in your browser.

## Layout

- `cafe/` — the main Django app (models, views, urls, templates)
- `cafe_project/` — project settings and URL configuration
- `manage.py` — Django's command-line utility
