# Definições da aplicação

Tudo o que podes mudar numa aplicação está em **Settings**.

![Página Settings com as secções General, Auto Deploy e Manual Deploy](../img/definicoes.png){ width="734" loading="lazy" }

| Secção | Para que serve |
|---|---|
| **General** | Mudar o nome da aplicação |
| **Auto Deploy** | Escolher a branch e [publicar a cada push](../deploys/index.md#deploy-automatico) |
| **Manual Deploy** | [Publicar agora](../deploys/index.md#deploy-manual) |
| **Environment Variables** | Gerir [variáveis de ambiente](variaveis.md) |
| **Pre-Deploy Command** | Definir o [comando antes do arranque](pre-deploy.md) |
| **Domains** | [Conectar domínios próprios](../dominios/conectar.md) |
| **Delete application** | Apagar a aplicação |

## Mudar o nome

Escreve o novo nome em **Application name** e clica em **Save**.

!!! warning "O endereço também muda"
    O nome faz parte do endereço `onwolke.app`. Actualiza os links, os webhooks e as definições como `ALLOWED_HOSTS` que usem o endereço antigo.

## Apagar a aplicação

**Delete application** apaga a aplicação e todos os seus deploys. Não é possível desfazer, e só o dono da aplicação o pode fazer.
