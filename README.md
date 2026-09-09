# Paycheck

## Local development

Create a secret key for your shell session:

```bash
export DJANGO_SECRET_KEY="$(uv run python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())')"
```

Then initialize and run Django:

```bash
uv run python manage.py migrate
uv run python manage.py runserver
```

Production deployments must provide their own stable `DJANGO_SECRET_KEY` through
the hosting platform's secret-management system.
