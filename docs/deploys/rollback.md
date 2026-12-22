# Rollback

Se uma versão nova tiver problemas, volta a uma versão anterior. O Wolke reutiliza a imagem que já existe, por isso não há um novo build.

## Fazer rollback

1. Abre a aplicação e entra em **Overview**.
2. Em **Deployment History**, procura a versão que queres recuperar. Tem de estar no estado **deployed**.
3. Clica em **rollback**.
4. Confirma o commit e clica em **Rollback**.

![Janela de confirmação do rollback](../img/rollback.png){ width="512" loading="lazy" }

O rollback aparece no topo do histórico como um novo deploy **live**. A versão que estava online passa a **deployed**, por isso podes voltar a ela da mesma forma.

## O que o rollback não faz

- **Não altera o código no GitHub.** Corrige ou reverte o commit antes do próximo deploy. Com o deploy automático activo, o próximo push publica outra vez o que está na branch.
- **Não desfaz migrações.** A base de dados fica como está. Confirma que a versão anterior funciona com o esquema actual.

```bash
git revert <commit>
git push origin main
```

## Quem pode fazer rollback

O dono da aplicação e os papéis **Admin** e **Developer**. Vê [Equipa e acessos](../equipa.md).
