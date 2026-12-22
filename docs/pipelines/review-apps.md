# Review apps

Uma review app é uma cópia temporária da aplicação, criada para cada pull request. A equipa testa as alterações num endereço próprio antes do merge.

## Como funcionam

- Cada pull request aberto no repositório recebe uma review app. Os que já estiverem abertos também, assim que activares.
- Usa o mesmo plano e as mesmas variáveis de ambiente da aplicação em **Development**.
- É apagada quando o pull request é fechado ou recebe merge.

!!! warning "As variáveis são partilhadas"
    Como a review app usa as variáveis de Development, também usa a mesma base de dados. Não ponhas credenciais de produção em Development.

## Configurar

1. Abre a pipeline.
2. No menu **...** de **Review apps**, escolhe **Configure review apps**.
3. Escolhe se queres apagar as review apps ao fim de um período, por exemplo 24 horas.
4. Clica em **Save changes**.

![Painel Configure Review Apps](../img/review-apps.png){ width="422" loading="lazy" }

O tempo de vida não pode ser prolongado. Quando termina, a review app é apagada, mesmo que o pull request continue aberto.

## Preço

Cada review app custa **10 MZN por cada 24 horas**. O valor sai da carteira do dono da pipeline quando a review app é criada e, depois, a cada 24 horas.

Se não houver saldo, a review app não é criada. Se uma cobrança seguinte falhar, é apagada.

## Desactivar

No menu **...**, escolhe **Disable review apps**. Para apagar só uma, abre o menu do seu cartão e escolhe **Delete review app**.
