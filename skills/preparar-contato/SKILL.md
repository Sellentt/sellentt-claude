---
name: preparar-contato
description: "Histórico, cesta sugerida e uma abordagem para falar com o cliente. Use quando a pessoa for falar com um cliente e quiser o histórico, a cesta sugerida e uma abordagem, com os dados da Sellentt."
---

# Preparar o contato com um cliente

Este roteiro usa as ferramentas do conector Sellentt. Se elas não estiverem disponíveis, peça para a pessoa conectar a Sellentt antes.

Quero me preparar para falar com um cliente.
Cliente: "o cliente que a pessoa informou". Se for um nome, use customers_search para achar o store_id; se houver mais de um resultado, pergunte qual é antes de continuar.
1. Chame customer_brief com o store_id.
2. Resuma a cadência (última compra, intervalo habitual, atraso) e os últimos pedidos.
3. Sugira uma abordagem curta para a conversa, baseada só nesses dados.
4. Mostre a cesta sugerida com a quantidade habitual e o último preço pago de cada item, o valor estimado da cesta e as condições do último pedido, e avise quais itens estão inativos. Diga que o último preço é histórico e que preço e estoque de hoje são conferidos no painel.
Cite a evidência que as ferramentas devolveram (datas, intervalo habitual, dias de atraso, quantidades). Não invente número, preço nem estoque.
Nunca diga que o pedido foi emitido antes de order_status devolver confirmed_order verdadeiro.
