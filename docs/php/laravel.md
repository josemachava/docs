# ![](../img/logos/laravel.svg){ .wk-logo-h1 } Laravel

Publica uma aplicação Laravel no Wolke.

## Prepara o projecto

Usa a estrutura normal do Laravel, com `artisan` e `composer.json` na raiz do repositório.

- Faz commit do `composer.lock`, para cada deploy instalar as mesmas versões.
- Não faças commit do `.env` nem da pasta `vendor`.

## Gera a chave da aplicação

```bash
php artisan key:generate --show
```

Copia o resultado completo, incluindo o prefixo `base64:`.

## Variáveis de ambiente

| Variável | Valor |
|---|---|
| `APP_ENV` | `production` |
| `APP_DEBUG` | `false` |
| `APP_KEY` | A chave que geraste |
| `APP_URL` | `https://minha-app.onwolke.app` |
| `LOG_CHANNEL` | `stderr` |
| `DB_CONNECTION` | `pgsql` ou `mysql` |
| `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | Os dados da tua base de dados |

Com `LOG_CHANNEL=stderr`, os erros aparecem nos [logs do Wolke](../deploys/logs.md).

!!! danger "Desliga o modo debug"
    Com `APP_DEBUG=true`, uma página de erro pode mostrar credenciais a qualquer visitante.

## Faz o deploy

1. Clica em **New Application** e conecta o repositório.
2. Abre o **Raw editor** e cola as variáveis de ambiente.
3. Em **Add Pre-Deploy Command**, escreve:

    ```bash
    php artisan migrate --force
    ```

4. Escolhe o plano e clica em **Create Application**.
5. Confirma nos logs que a framework foi detectada e que a aplicação arrancou.

## HTTPS

A aplicação corre atrás de um proxy. Se os links ou os assets aparecerem com `http://`, confia no proxy:

=== "Laravel 11 ou mais recente"

    ```php title="bootstrap/app.php"
    ->withMiddleware(function (Middleware $middleware) {
        $middleware->trustProxies(at: '*');
    })
    ```

=== "Laravel 10"

    ```php title="app/Http/Middleware/TrustProxies.php"
    protected $proxies = '*';
    ```

## Ficheiros e sessões

O disco da aplicação é temporário. Guarda os uploads num serviço compatível com S3 e as sessões na base de dados ou em Redis.

## Problemas comuns

| Erro | Solução |
|---|---|
| `No application encryption key has been specified` | Define `APP_KEY` |
| Erro 500 sem detalhes | Vê os logs, com `LOG_CHANNEL=stderr` |
| `could not find driver` | Confirma `DB_CONNECTION` e o tipo da tua base de dados |
| Erro 419 ao enviar formulários | Confirma `APP_URL` e que o formulário tem `@csrf` |
