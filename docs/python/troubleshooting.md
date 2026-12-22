# Resolução de problemas

Começa sempre pelos [logs](../deploys/logs.md) do deploy que falhou.

## Build e arranque

| Sintoma | O que verificar |
|---|---|
| O repositório não aparece na pesquisa | A conta escolhida na lista e as permissões do Wolke no GitHub |
| A framework detectada está errada | Se os ficheiros principais (`app.py`, `manage.py`, `artisan`, `package.json`, `go.mod`, `pom.xml`, `index.html`) estão na raiz |
| As dependências falham a instalar | Se as versões em `requirements.txt` funcionam com Python 3.11 |
| `ModuleNotFoundError` | Se o pacote está no `requirements.txt` |
| O deploy falha sem erro da aplicação | Tenta outra vez com **Deploy now** |
| O endereço devolve erro 502 | Se a aplicação arrancou, no fim dos logs |

## Django

| Sintoma | Solução |
|---|---|
| `DisallowedHost` | Acrescenta o domínio a `ALLOWED_HOSTS` |
| `CSRF verification failed` | Acrescenta o endereço, com `https://`, a `CSRF_TRUSTED_ORIGINS` |
| `KeyError: 'SECRET_KEY'` | Define a variável `SECRET_KEY` |
| Os ficheiros estáticos dão 404 | Confirma o WhiteNoise no `MIDDLEWARE` e o `collectstatic` no Pre-Deploy Command |
| `no such table` ou `relation does not exist` | Põe `python manage.py migrate` no Pre-Deploy Command |

## Base de dados

- Confirma o endereço, a porta e as credenciais em `DATABASE_URL`.
- Confirma que a base de dados aceita ligações externas.
- Se os dados desaparecem depois de um deploy, estás provavelmente a usar SQLite. Muda para PostgreSQL ou MySQL.

## Domínios

| Sintoma | O que verificar |
|---|---|
| O domínio não abre | Se o registo aponta para o **DNS target** certo |
| As alterações de DNS não aparecem | Espera alguns minutos e confirma com `dig` |
| Mudaste os registos no Wolke e nada acontece | Se o domínio usa **Custom nameservers** |

## A versão nova tem problemas

Faz [rollback](../deploys/rollback.md) e corrige o código com calma.
