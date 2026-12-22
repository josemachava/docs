# ![](../img/logos/express.svg){ .wk-logo-h1 } Express

Publica uma API ou aplicação Express no Wolke.

## Prepara o projecto

O `package.json` e o `server.js` ficam na raiz do repositório.

```
.
├── package.json
├── package-lock.json
└── server.js
```

Se ainda não tens um projecto, cria um:

```bash
mkdir minha-api && cd minha-api
npm init -y
npm install express
npm pkg set type=module scripts.start="node server.js"
```

```js title="server.js"
import express from "express";

const app = express();
const port = process.env.PORT || 3000;

app.set("trust proxy", 1);
app.use(express.json());

app.get("/", (req, res) => {
  res.json({ message: "Olá, Wolke!" });
});

app.get("/healthz", (req, res) => {
  res.json({ status: "ok" });
});

app.listen(port, "0.0.0.0", () => {
  console.log(`Servidor na porta ${port}`);
});
```

O código lê a porta da variável `PORT` e usa `3000` se ela não existir.

!!! warning "O script `start` é obrigatório"
    Confirma que o `package.json` tem o script `start`. Não uses `nodemon` em produção: serve apenas para desenvolvimento.

## Testa localmente

```bash
npm start
```

Abre `http://localhost:3000`. Faz commit do `package-lock.json` e acrescenta `node_modules` e `.env` ao `.gitignore`.

## Usas TypeScript?

Compila no build e corre o JavaScript gerado:

```json title="package.json"
{
  "scripts": {
    "build": "tsc",
    "start": "node dist/server.js"
  }
}
```

## Variáveis de ambiente

| Variável | Valor |
|---|---|
| `NODE_ENV` | `production` |
| `DATABASE_URL` | O endereço da tua base de dados, se usares uma |

## Faz o deploy

1. Clica em **New Application** e conecta o repositório.
2. Adiciona as [variáveis de ambiente](../configuracao/variaveis.md).
3. Escolhe o plano e clica em **Create Application**.
4. Confirma nos [logs](../deploys/logs.md) que o projecto foi detectado e que a aplicação arrancou.

## HTTPS e cookies

A aplicação corre atrás de um proxy. A linha `app.set("trust proxy", 1)` faz com que `req.protocol` e `req.ip` tenham os valores certos. Sem ela, os cookies com `secure: true` podem não ser enviados.

## Migrações

Define o comando da tua ferramenta em [Pre-Deploy Command](../configuracao/pre-deploy.md). Por exemplo, com o Prisma:

```bash
npx prisma migrate deploy
```

## Problemas comuns

| Problema | Solução |
|---|---|
| `Missing script: "start"` | Acrescenta o script `start` ao `package.json` |
| `Cannot find module` | Instala o pacote com `npm install` e faz commit do `package.json` e do `package-lock.json` |
| `Cannot use import statement outside a module` | Acrescenta `"type": "module"` ao `package.json` |
| O endereço devolve erro 502 | Confirma que a aplicação usa `process.env.PORT` e não escuta só em `localhost` |
