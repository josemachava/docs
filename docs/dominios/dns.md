# Registos DNS e nameservers

## Gerir registos

Abre **Domains**, escolhe o domínio e entra em **DNS records**. Aqui podes adicionar, editar, apagar e filtrar registos.

![Tabela de registos DNS](../img/dns.png){ width="721" loading="lazy" }

### Adicionar um registo

1. Clica em **Add record**.
2. Escolhe o **Type**.
3. Em **Name**, escreve o subdomínio, como `www`, ou `@` para o domínio principal. A pré-visualização mostra o endereço completo.
4. Preenche **Value**. O **TTL** é opcional.
5. Clica em **Add record**.

![Formulário New DNS record](../img/novo-registo.png){ width="512" loading="lazy" }

!!! danger "Não apagues os registos NS e SOA"
    São eles que fazem o domínio funcionar. Se os apagares, o site e o email podem deixar de responder.

## Mudar os nameservers

Em **Nameservers**, escolhe quem responde pelo DNS do domínio:

- **Wolke DNS** (recomendado): os registos são geridos no separador **DNS records**.
- **Custom nameservers**: usa a Cloudflare ou outro fornecedor.

Clica em **Save nameservers** para aplicar.

!!! warning "Os registos do Wolke deixam de contar"
    Com nameservers próprios, os registos criados no Wolke deixam de ter efeito. Cria-os primeiro no novo fornecedor.
