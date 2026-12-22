# Pre-Deploy Command

O **Pre-Deploy Command** corre antes de a aplicação arrancar. O uso mais comum é aplicar migrações da base de dados.

## Definir o comando

1. Abre a aplicação e entra em **Settings**.
2. Em **Pre-Deploy Command**, escreve o comando.
3. Clica em **Save and re-deploy**.

!!! warning "Guardar começa um novo deploy"
    Ao clicares em **Save and re-deploy**, a aplicação é publicada outra vez.

## Exemplos

| Framework | Comando |
|---|---|
| Django | `python manage.py migrate` |
| Flask com Flask-Migrate | `flask db upgrade` |
| FastAPI com Alembic | `alembic upgrade head` |
| Laravel | `php artisan migrate --force` |
| Node.js com Prisma | `npx prisma migrate deploy` |

Escreve migrações que possam correr mais do que uma vez sem estragar dados, porque o comando corre em cada deploy.
