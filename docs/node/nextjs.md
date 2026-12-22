---
title: Next.js
description: Como publicar uma aplicação Next.js no Wolke, com preços em meticais e pagamento por M-Pesa.
---

# ![](../img/logos/nextjs.svg){ .wk-logo-h1 } Next.js

Publica uma aplicação Next.js no Wolke a partir do GitHub.

## Prepara o projecto

Se ainda não tens um projecto, cria um:

```bash
npx create-next-app@latest minha-app
cd minha-app
```

O `package.json` tem de incluir os scripts `build` e `start`:

```json title="package.json"
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}
```

Faz commit do ficheiro de lock (`package-lock.json`, `yarn.lock` ou `pnpm-lock.yaml`) e confirma que o build passa localmente:

```bash
npm run build
```

## Faz o deploy

1. Clica em **New Application** e conecta o repositório.
2. Adiciona as [variáveis de ambiente](../configuracao/variaveis.md).
3. Escolhe o plano. Para aplicações com muito SSR, considera o **Scale**.
4. Clica em **Create Application** e acompanha os [logs](../deploys/logs.md).

## Variáveis de ambiente

```env
NEXT_PUBLIC_API_URL=https://api.exemplo.com
DATABASE_URL=postgresql://user:password@host:5432/db
```

!!! warning "`NEXT_PUBLIC_` é público"
    As variáveis com este prefixo ficam visíveis no browser. Nunca as uses para segredos. Como são incluídas durante o build, faz um novo deploy depois de as mudares.

## Migrações

Com o Prisma, define este [Pre-Deploy Command](../configuracao/pre-deploy.md):

```bash
npx prisma migrate deploy
```

## Problemas comuns

| Problema | Solução |
|---|---|
| O build falha com falta de memória | Usa um plano com mais RAM |
| Uma variável aparece como `undefined` no browser | Usa o prefixo `NEXT_PUBLIC_` e faz um novo deploy |
| O build passa localmente mas falha no Wolke | Confirma que o ficheiro de lock está no repositório |
