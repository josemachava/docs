# O teu primeiro deploy

Conecta um repositório do GitHub, escolhe um plano e o Wolke põe a tua aplicação online com um endereço `onwolke.app`.

## Antes de começar

- Uma [conta Wolke](conta.md)
- Um repositório no GitHub, público ou privado
- [Saldo na carteira](facturacao.md) para o plano que vais escolher

## 1. Cria a aplicação

No painel, abre **Applications** e clica em **New Application**.

![Lista de aplicações com o botão New Application](img/apps.png){ width="981" loading="lazy" }

## 2. Conecta o repositório

1. Se ainda não conectaste o GitHub, conecta-o e autoriza o acesso aos teus repositórios. Quando estiver pronto, aparece **GitHub Connected**.
2. Escolhe a tua conta ou organização na lista.
3. Escreve o nome do repositório e selecciona-o nos resultados.

![Pesquisa de repositórios no formulário New Application](img/nova-app-repo.png){ width="745" loading="lazy" }

!!! tip "O repositório não aparece?"
    Confirma que escolheste a conta certa e que deste ao Wolke acesso a esse repositório no GitHub.

## 3. Configura

![Formulário com nome, branch, variáveis e plano](img/nova-app.png){ width="745" loading="lazy" }

| Campo | O que faz |
|---|---|
| **Application name** | Nome da aplicação. Faz parte do endereço `onwolke.app`. |
| **Branch** | A branch que o Wolke usa para o deploy. |
| **Enable Automatic Deploys** | Faz um novo deploy a cada push para essa branch. |
| **Add Environment Variables** | [Variáveis de ambiente](configuracao/variaveis.md) da aplicação. |
| **Add Pre-Deploy Command** | [Comando](configuracao/pre-deploy.md) que corre antes de a aplicação arrancar, como migrações. |

## 4. Escolhe o plano

Selecciona **Launch**, **Grow** ou **Scale**. O custo mensal aparece em **Est. cost**, ao lado do botão. Vê a [comparação de planos](facturacao.md#planos).

![Plano Launch seleccionado e custo estimado de 350 MZN](img/plano.png){ width="745" loading="lazy" }

## 5. Faz o deploy

Clica em **Create Application**. O valor do plano é debitado da tua carteira e o build começa.

O Wolke detecta a linguagem e a framework a partir dos ficheiros do repositório. Acompanha tudo nos [logs](deploys/logs.md). Quando o deploy ficar **live**, abre o endereço que aparece no topo da página da aplicação.

## Próximos passos

- [Conectar um domínio próprio](dominios/conectar.md)
- [Criar uma pipeline](pipelines/index.md) com desenvolvimento, staging e produção
- [Convidar a tua equipa](equipa.md)
