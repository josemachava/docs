# ![](img/logos/html.svg){ .wk-logo-h1 } Site estático

Publica um site feito em HTML, CSS e JavaScript, sem servidor nem build.

## Prepara o projecto

O Wolke reconhece o projecto como estático a partir de um `index.html` na raiz do repositório.

```
.
├── index.html
├── styles.css
└── script.js
```

```html title="index.html"
<!DOCTYPE html>
<html lang="pt">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>O meu site</title>
    <link rel="stylesheet" href="styles.css">
  </head>
  <body>
    <h1>Olá, Wolke!</h1>
  </body>
</html>
```

!!! warning "Tudo o que está no repositório pode ficar público"
    Não guardes ficheiros `.env`, chaves ou cópias de segurança no repositório de um site estático.

## Faz o deploy

1. Clica em **New Application** e conecta o repositório.
2. Escolhe a branch e o plano. O **Launch** chega para a maioria dos sites.
3. Clica em **Create Application**.

Nos logs deves ver `Detected: html (static)`.

![Logs de build de um site estático](img/logs-estatico.png){ width="721" loading="lazy" }

## O site não abre?

- Confirma que o ficheiro se chama `index.html`, em minúsculas, e está na raiz.
- Confirma que os caminhos usam as mesmas maiúsculas e minúsculas dos ficheiros. `Logo.png` e `logo.png` são ficheiros diferentes.

## A seguir

- [Conectar um domínio próprio](dominios/conectar.md)
- [Publicar a cada push](deploys/index.md#deploy-automatico)
