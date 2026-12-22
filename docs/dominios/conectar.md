# Conectar um domínio próprio

Usa o teu domínio numa aplicação Wolke, quer o tenhas comprado aqui ou noutro sítio. A aplicação continua disponível no endereço `onwolke.app`.

## 1. Adiciona o domínio à aplicação

1. Abre a aplicação e entra em **Settings**.
2. Na secção **Domains**, clica em **Add domain**.
3. Escreve o domínio completo, como `www.exemplo.com`, e confirma.

![Janela Add domain](../img/adicionar-dominio.png){ width="512" loading="lazy" }

## 2. Copia o DNS target

O domínio aparece na lista com o seu **DNS TARGET**. Cada domínio tem um valor diferente, por isso copia o da linha certa.

![Lista de domínios com os respectivos DNS targets](../img/dominios-app.png){ width="721" loading="lazy" }

## 3. Cria o registo DNS

| Domínio | Tipo | Nome | Valor |
|---|---|---|---|
| `www.exemplo.com` | `CNAME` | `www` | O DNS target |
| `app.exemplo.com` | `CNAME` | `app` | O DNS target |
| `exemplo.com` | `ALIAS` | `@` | O DNS target |

=== "Domínio comprado no Wolke"

    1. Abre **Domains**, escolhe o domínio e entra em **DNS records**.
    2. Clica em **Add record**.
    3. Escolhe o tipo e preenche **Name** e **Value**.
    4. Clica em **Add record**.

=== "Domínio de outro fornecedor"

    Abre a gestão de DNS do teu fornecedor e cria o mesmo registo. Alguns fornecedores não têm `ALIAS`. Nesse caso, usa um subdomínio como `www` e redirecciona o domínio principal para ele.

## 4. Confirma

As alterações de DNS demoram normalmente alguns minutos. Verifica com:

```bash
dig +short www.exemplo.com CNAME
```

O resultado deve ser o teu DNS target. Depois abre o domínio no browser.

## A aplicação responde com erro?

Algumas frameworks só aceitam os domínios que conhecem. No Django, acrescenta o novo domínio a `ALLOWED_HOSTS` e a `CSRF_TRUSTED_ORIGINS`. No Laravel, actualiza `APP_URL`.
