# ![](../img/logos/fastapi.svg){ .wk-logo-h1 } FastAPI

Publica uma API FastAPI no Wolke.

## Prepara o projecto

Põe o `main.py` e o `requirements.txt` na raiz do repositório.

```
.
├── main.py
└── requirements.txt
```

```python title="main.py"
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def index():
    return {"message": "Olá, Wolke!"}


@app.get("/healthz")
def healthz():
    return {"status": "ok"}
```

```text title="requirements.txt"
fastapi
uvicorn[standard]
```

Fixa as versões depois de testares localmente, para cada deploy instalar o mesmo:

```bash
pip freeze > requirements.txt
```

## Testa localmente

```bash
uvicorn main:app --reload
```

Abre `http://127.0.0.1:8000/docs` para veres a documentação automática da API.

## Faz o deploy

1. Clica em **New Application** e conecta o repositório.
2. Adiciona as [variáveis de ambiente](../configuracao/variaveis.md) de que precisas.
3. Escolhe o plano e clica em **Create Application**.
4. Confirma nos [logs](../deploys/logs.md) que a framework foi detectada e que a aplicação arrancou.

A documentação da API fica em `/docs`, no endereço da aplicação.

## CORS

Se um frontend noutro domínio usa a API, autoriza-o:

```python title="main.py"
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://www.exemplo.com"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## Migrações

Com o Alembic, define este [Pre-Deploy Command](../configuracao/pre-deploy.md):

```bash
alembic upgrade head
```

## Problemas?

Consulta a [resolução de problemas](troubleshooting.md).
