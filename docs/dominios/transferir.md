# Transferir um domínio

## Trazer um domínio para o Wolke

A transferência acrescenta 1 ano à data de expiração actual.

1. No teu fornecedor actual, desbloqueia o domínio.
2. Pede o código de transferência (auth/EPP).
3. No Wolke, abre **Domains** e clica em **Transfer Domain**.
4. Escreve o domínio e o código e confirma a morada do titular.
5. Revê o total e clica em **Transfer domain**.

O valor sai da carteira. Se o registo recusar a transferência, o valor completo é devolvido.

## Levar um domínio para outro fornecedor

1. Abre o domínio e entra em **Transfer**.
2. Clica em **Unlock domain**.
3. Clica em **Show transfer code** e copia o código.
4. Começa a transferência no novo fornecedor com esse código.

!!! danger "Guarda bem o código"
    O código autoriza a transferência do domínio. Partilha-o apenas com o novo fornecedor.

!!! warning "Prepara o DNS primeiro"
    Quando o domínio sai do Wolke, os registos DNS alojados aqui deixam de funcionar. Cria-os no novo fornecedor antes de transferires.

## Porque foi recusada?

- O domínio ainda está bloqueado.
- O código está errado.
- O domínio foi registado ou transferido há menos de 60 dias. Os registos bloqueiam transferências nesse período.
