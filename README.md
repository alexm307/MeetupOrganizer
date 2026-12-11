# MeetupOrganizer
A Python-Django web app where you can organise meet-ups on various subjects.

## Running locally

```bash
pip install -r requirements.txt
DJANGO_DEBUG=true python manage.py migrate
DJANGO_DEBUG=true python manage.py runserver
```

Settings are read from environment variables:

| Variable | Purpose |
| --- | --- |
| `DJANGO_DEBUG` | `true` enables debug mode (local development only). Defaults to off. |
| `DJANGO_SECRET_KEY` | Required when debug is off. In debug mode a throwaway key is generated at startup. |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated host names. Defaults to `localhost,127.0.0.1`. |
