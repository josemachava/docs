# Equipa e acessos

Convida pessoas para cada aplicação e escolhe o que cada uma pode fazer.

## Convidar alguém

1. Abre a aplicação e entra em **Access**.
2. Clica em **Invite collaborator**.
3. Escreve um ou mais emails. Usa Enter ou vírgula para separar.
4. Escolhe o papel e confirma.

![Janela de convite com os papéis Admin, Developer e Viewer](img/convidar.png){ width="512" loading="lazy" }

A pessoa recebe um email com um link. O link é válido durante 7 dias e só funciona para o email convidado.

## Papéis

| Permissão | Owner | Admin | Developer | Viewer |
|---|:-:|:-:|:-:|:-:|
| Ver a aplicação, os deploys e os logs | Sim | Sim | Sim | Sim |
| Fazer deploy, rollback e promover | Sim | Sim | Sim | Não |
| Ler e alterar variáveis de ambiente | Sim | Sim | Sim | Não |
| Alterar definições e domínios próprios | Sim | Sim | Não | Não |
| Convidar e gerir colaboradores | Sim | Sim | Não | Não |
| Apagar a aplicação | Sim | Não | Não | Não |

!!! tip "Dá só o acesso necessário"
    Escolhe **Viewer** para quem só precisa de acompanhar, e **Developer** para quem publica código.
