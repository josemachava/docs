# Pipelines

Uma pipeline junta as aplicações de desenvolvimento, staging e produção do mesmo projecto. Testas uma versão num stage e só depois a promoves para o seguinte.

![Pipeline com review apps, development, staging e production](../img/pipeline.png){ width="1271" loading="lazy" }

| Stage | Para que serve |
|---|---|
| **Review apps** | Uma aplicação temporária por cada pull request |
| **Development** | Integrar o trabalho do dia-a-dia |
| **Staging** | Validar antes de publicar |
| **Production** | A versão que os utilizadores usam |

Development, Staging e Production têm uma aplicação cada.

## Criar uma pipeline

1. Abre **Pipelines** e clica em **New Pipeline**.
2. Escreve o nome em **Pipeline name**.
3. Escolhe como começar:
    - **Connect Application**: usa uma aplicação que já tens.
    - **Connect GitHub Repo**: conecta um repositório e cria uma aplicação nova.
4. Clica em **Create Pipeline**.

![Formulário Create Pipeline](../img/criar-pipeline.png){ width="745" loading="lazy" }

A primeira aplicação entra no stage **Development**.

## Adicionar aplicações aos outros stages

Num stage vazio, clica em **Add app**. Procura uma aplicação existente ou cria uma nova.

!!! note "Cada aplicação tem o seu plano"
    Uma pipeline com três stages usa três aplicações, e cada uma paga o [plano](../facturacao.md#planos) que escolheres.

## Promover

Promover leva a versão de um stage para o seguinte. O botão está no fundo do cartão da aplicação. Quando os dois stages têm a mesma versão, mostra **Up to date**.

1. Faz push e confirma a versão em Development.
2. Promove para Staging e testa.
3. Promove para Production quando estiver pronta.

Nada chega a Production sem alguém o promover.

!!! tip "Usa variáveis diferentes em cada stage"
    Cada aplicação tem as suas próprias [variáveis de ambiente](../configuracao/variaveis.md). Usa bases de dados separadas para não testares com dados reais.

## Mover ou remover uma aplicação

Abre o menu **...** no cartão da aplicação.

![Menu com as opções Move to Staging, Move to Production e Remove from pipeline](../img/mover-app.png){ width="228" loading="lazy" }

- **Move to** muda a aplicação de stage. Se o stage já tiver uma, aparece **Occupied**.
- **Remove from pipeline** tira a aplicação da pipeline.

## Problemas em produção?

Abre a aplicação de produção e faz [rollback](../deploys/rollback.md).
