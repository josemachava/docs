# Variáveis de ambiente

Usa variáveis de ambiente para guardar credenciais e configurações fora do código. Os valores são encriptados.

## Adicionar uma variável

1. Abre a aplicação e entra em **Settings**.
2. Em **Environment Variables**, clica em **Add variable**.
3. Preenche o nome e o valor e guarda.

Também podes definir variáveis ao criar a aplicação, com **Add Environment Variables**.

## Adicionar várias de uma vez

Clica em **Raw editor** e cola o conteúdo do teu ficheiro `.env`, ou um objecto JSON com valores em texto. Termina com **Update variables**.

![Raw Editor com os separadores ENV e JSON](../img/raw-editor.png){ width="672" loading="lazy" }

=== "ENV"

    ```env
    APP_ENV=production
    DATABASE_URL="postgresql://user:password@host:5432/db"
    ```

=== "JSON"

    ```json
    {
      "APP_ENV": "production",
      "DATABASE_URL": "postgresql://user:password@host:5432/db"
    }
    ```

!!! tip "Confirma que a alteração foi aplicada"
    Depois de guardares, vê em **Overview** se começou um novo deploy. Se não começou, usa [**Deploy now**](../deploys/index.md#deploy-manual).

## Boas práticas

- Nunca faças commit do ficheiro `.env`.
- Usa valores diferentes em desenvolvimento, staging e produção.
- Dá o papel **Developer** só a quem pode ver as variáveis. Vê [Equipa e acessos](../equipa.md).
