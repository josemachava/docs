# Como funcionam os deploys

Em cada deploy, o Wolke copia o código do GitHub, detecta a framework, cria uma imagem e põe-na em execução.

```
git push → build → imagem → live
```

## Detecção da framework

Não precisas de escrever um Dockerfile. O Wolke analisa o repositório e mostra o resultado nos logs, por exemplo `Detected: python (flask)`.

| Tipo de projecto | O que aparece nos logs | Imagem base |
|---|---|---|
| Site estático | `html (static)` | `python:3.12-alpine` |
| Flask | `python (flask)` | `python:3.11-slim` |
| Django | `python (django)` | `python:3.11-slim` |

## Deploy automático

Com o deploy automático ligado, cada push para a branch escolhida cria um novo deploy.

1. Abre a aplicação e entra em **Settings**.
2. Em **Auto Deploy**, escolhe a branch.
3. Clica em **Enable auto deploy**.

```bash
git add .
git commit -m "Nova funcionalidade"
git push origin main
```

## Deploy manual

Em **Settings**, na secção **Manual Deploy**, clica em **Deploy now**. O Wolke usa o código e a configuração mais recentes e abre os logs do novo deploy.

## Histórico

A página **Overview** lista todos os deploys, com o commit, a mensagem e a data.

![Histórico com um deploy live e um deploy anterior com a opção rollback](../img/overview-deploys.png){ width="612" loading="lazy" }

| Estado | Significado |
|---|---|
| **started** | O deploy começou |
| **live** | É a versão que está online |
| **deployed** | Foi publicada antes e já foi substituída |
| **failed** | O deploy falhou. Abre **view logs** para veres porquê. |

## A seguir

- [Ver os logs](logs.md)
- [Voltar a uma versão anterior](rollback.md)
