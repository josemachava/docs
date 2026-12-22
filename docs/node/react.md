# ![](../img/logos/react.svg){ .wk-logo-h1 } React

Publica uma aplicação React, criada com o Vite, no Wolke.

!!! note "Usas Next.js?"
    Segue o [guia de Next.js](nextjs.md).

## Prepara o projecto

Se ainda não tens um projecto, cria um:

```bash
npm create vite@latest minha-app -- --template react
cd minha-app
npm install
```

O build do React gera ficheiros estáticos na pasta `dist`. Para os servir, instala o `serve`:

```bash
npm install serve
```

Acrescenta o script `start` ao `package.json`:

```json title="package.json"
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "start": "serve -s dist -l tcp://0.0.0.0:${PORT:-3000}"
  }
}
```

O script lê a porta da variável `PORT` e usa `3000` se ela não existir. A opção `-s` devolve o `index.html` em todas as rotas, para o React Router funcionar quando alguém abre um link directo.

!!! warning "Não uses `vite` nem `vite preview` em produção"
    São servidores para desenvolvimento e para testar o build no teu computador.

## Testa localmente

```bash
npm run build
npm start
```

Abre `http://localhost:3000`. Faz commit do `package-lock.json`. Não faças commit de `node_modules` nem de `dist`.

## Variáveis de ambiente

O Vite só expõe ao código as variáveis com o prefixo `VITE_`:

```env
VITE_API_URL=https://api.exemplo.com
```

```js
const apiUrl = import.meta.env.VITE_API_URL;
```

!!! danger "Não ponhas segredos em variáveis `VITE_`"
    Os valores são copiados para o JavaScript que o browser recebe. Guarda as chaves privadas numa API.

As variáveis são lidas durante o build. Depois de mudares uma, faz um [novo deploy](../deploys/index.md#deploy-manual).

## Faz o deploy

1. Clica em **New Application** e conecta o repositório.
2. Adiciona as [variáveis de ambiente](../configuracao/variaveis.md).
3. Escolhe o plano. O **Launch** chega para a maioria dos projectos.
4. Clica em **Create Application** e acompanha os [logs](../deploys/logs.md).

## Conectar a uma API

Se a API está noutro domínio, autoriza nela o endereço da aplicação React. Vê o exemplo de CORS no [guia de FastAPI](../python/fastapi.md#cors).

## Problemas comuns

| Problema | Solução |
|---|---|
| Página em branco | Abre a consola do browser e confirma o valor de `base` no `vite.config.js` |
| Um link directo dá 404 | Confirma que o script `start` tem a opção `-s` |
| `import.meta.env.VITE_...` é `undefined` | Confirma o prefixo e faz um novo deploy |
| `serve: not found` | Instala o `serve` em `dependencies` e não em `devDependencies` |
| O pedido à API é bloqueado por CORS | Autoriza o endereço da aplicação na API |
