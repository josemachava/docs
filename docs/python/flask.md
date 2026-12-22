# ![](../img/logos/flask.svg){ .wk-logo-h1 } Flask

Publica uma aplicação Flask no Wolke.

## Prepara o projecto

Põe o `app.py` e o `requirements.txt` na raiz do repositório. As pastas `static` e `templates` são opcionais.

```
.
├── app.py
├── requirements.txt
├── static/
└── templates/
```

```python title="app.py"
from flask import Flask

app = Flask(__name__)


@app.route("/")
def index():
    return "Olá, Wolke!"


@app.route("/healthz")
def healthz():
    return {"status": "ok"}
```

Usa o nome `app` para a variável da aplicação, como no exemplo.

```text title="requirements.txt"
Flask==3.1.2
gunicorn==23.0.0
```

O `gunicorn` é o servidor que corre a aplicação em produção. Usa dependências compatíveis com Python 3.11.

## Faz o deploy

1. Clica em **New Application** e conecta o repositório.
2. Adiciona as variáveis de ambiente de que precisas.
3. Escolhe o plano e clica em **Create Application**.

Nos logs deves ver `Detected: python (flask)` e, no fim, `Application is now running`.

![Logs de build de uma aplicação Flask](../img/logs-flask.png){ width="721" loading="lazy" }

## Configuração

```python title="config.py"
import os


class Config:
    SECRET_KEY = os.environ["SECRET_KEY"]
    SQLALCHEMY_DATABASE_URI = os.getenv("DATABASE_URL")
```

```python title="app.py"
from config import Config

app.config.from_object(Config)
```

Define `SECRET_KEY` e `DATABASE_URL` nas [variáveis de ambiente](../configuracao/variaveis.md). Para gerar uma chave:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

## Migrações

Com o Flask-Migrate, define este [Pre-Deploy Command](../configuracao/pre-deploy.md):

```bash
flask db upgrade
```

## Ficheiros enviados pelos utilizadores

O disco da aplicação é temporário: os ficheiros guardados nele perdem-se num novo deploy ou reinício. Usa um serviço de armazenamento compatível com S3.

## Problemas?

Consulta a [resolução de problemas](troubleshooting.md).
