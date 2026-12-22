# Logs

Os logs mostram o build e a execução da aplicação no mesmo sítio.

## Abrir os logs

1. Abre a aplicação e entra em **Overview**.
2. Em **Deployment History**, clica em **view logs** no deploy que queres ver.

![Logs de build de uma aplicação Flask](../img/logs-flask.png){ width="721" loading="lazy" }

## O que procurar

| Linha | O que significa |
|---|---|
| `Repository cloned successfully` | O Wolke conseguiu ler o repositório |
| `Detected: python (flask)` | A framework que o Wolke encontrou |
| `Image built and pushed successfully` | A imagem ficou pronta |
| `Application is now running` | A aplicação arrancou |

Depois do arranque, aparece aqui também o que a aplicação escreve em `stdout` e `stderr`, incluindo erros e pedidos.

!!! warning "Não escrevas segredos nos logs"
    Quem tem acesso à aplicação, incluindo o papel **Viewer**, pode ler os logs.

## O deploy falhou?

Lê a última linha antes da paragem e consulta a [resolução de problemas](../python/troubleshooting.md).
