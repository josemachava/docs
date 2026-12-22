# ![](../img/logos/django.svg){ .wk-logo-h1 } Django

Publica uma aplicação Django no Wolke.

## Prepara o projecto

O `manage.py` e o `requirements.txt` ficam na raiz do repositório.

```
.
├── manage.py
├── requirements.txt
├── myproject/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── myapp/
```

```text title="requirements.txt"
Django>=5.2,<6.0
gunicorn>=23.0
whitenoise>=6.6
dj-database-url>=2.1
psycopg[binary]>=3.1
```

!!! note "Versão do Python"
    O Wolke usa Python 3.11 para projectos Django. O Django 6 exige Python 3.12, por isso usa o Django 5.2.

## Configura o `settings.py`

```python title="settings.py"
import os

import dj_database_url

SECRET_KEY = os.environ["SECRET_KEY"]
DEBUG = os.getenv("DEBUG", "False") == "True"

ALLOWED_HOSTS = os.getenv("ALLOWED_HOSTS", ".onwolke.app").split(",")
CSRF_TRUSTED_ORIGINS = os.getenv(
    "CSRF_TRUSTED_ORIGINS", "https://*.onwolke.app"
).split(",")

DATABASES = {"default": dj_database_url.config()}

STATIC_URL = "/static/"
STATIC_ROOT = BASE_DIR / "staticfiles"

STORAGES = {
    "default": {"BACKEND": "django.core.files.storage.FileSystemStorage"},
    "staticfiles": {
        "BACKEND": "whitenoise.storage.CompressedManifestStaticFilesStorage"
    },
}

SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
```

Acrescenta o WhiteNoise logo a seguir ao `SecurityMiddleware`:

```python title="settings.py"
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "whitenoise.middleware.WhiteNoiseMiddleware",
    # restantes middlewares
]
```

## Variáveis de ambiente

| Variável | Exemplo |
|---|---|
| `SECRET_KEY` | Uma chave longa e aleatória |
| `DEBUG` | `False` |
| `DATABASE_URL` | `postgresql://user:password@host:5432/db` |
| `ALLOWED_HOSTS` | `minha-app.onwolke.app,www.exemplo.com` |
| `CSRF_TRUSTED_ORIGINS` | `https://minha-app.onwolke.app,https://www.exemplo.com` |

!!! warning "Não uses SQLite em produção"
    O disco da aplicação é temporário. Com SQLite, os dados perdem-se num novo deploy ou reinício. Usa PostgreSQL.

## Faz o deploy

1. Clica em **New Application** e conecta o repositório.
2. Adiciona as variáveis de ambiente.
3. Em **Add Pre-Deploy Command**, escreve:

    ```bash
    python manage.py migrate && python manage.py collectstatic --noinput
    ```

4. Escolhe o plano e clica em **Create Application**.

Nos logs deves ver `Detected: python (django)`.

![Logs de build de uma aplicação Django](../img/logs-django.png){ width="721" loading="lazy" }

## Domínio próprio

Depois de [conectares um domínio](../dominios/conectar.md), acrescenta-o a `ALLOWED_HOSTS` e a `CSRF_TRUSTED_ORIGINS`.

## Problemas?

Consulta a [resolução de problemas](troubleshooting.md).
