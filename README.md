# Django REST Framework Blog API

**English** | [日本語](README.ja.md)

A read-only blog API built with Django REST Framework and SQLite, made as the backend for a Next.js (TypeScript) blog.
Posts are written in the Django admin and served as JSON. This repository contains the API only.

| | Stack |
|---|---|
| API | Django 4.1 / Django REST Framework 3.14 / django-cors-headers |
| Database | SQLite |
| Images | Pillow (`ImageField`, served from `/media/` in debug mode) |

## API

| Method | Path | Description |
|---|---|---|
| GET | `/api/post/` | List posts |
| GET | `/api/post/{id}/` | Get a post |

Each post has `title`, `description`, `image`, `content`, `created_at` and `updated_at`.
CORS allows the Next.js dev server (`http://localhost:3000`).

## Getting started

```bash
python -m venv env
source env/bin/activate   # Windows: env\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver   # http://127.0.0.1:8000
```

Add posts at `http://127.0.0.1:8000/admin/`.

## Settings

| Variable | Description |
|---|---|
| `DJANGO_SECRET_KEY` | Secret key. Required when `DJANGO_DEBUG` is not `True`; in debug mode a random key is used when it is unset |
| `DJANGO_DEBUG` | `True` (default) or `False` |
