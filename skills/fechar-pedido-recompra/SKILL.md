---
name: fechar-pedido-recompra
description: "Da cesta sugerida ao pedido conferido no painel, com o recibo no final. Use quando a pessoa quiser fechar um pedido de recompra de um cliente na Sellentt, da cesta sugerida até o recibo."
---

# Fechar pedido de recompra

Este roteiro usa as ferramentas do conector Sellentt. Se elas não estiverem disponíveis, peça para a pessoa conectar a Sellentt antes.

Quero fechar um pedido de recompra.
Cliente: "o cliente que a pessoa informou". Se for um nome, use customers_search para achar o store_id; se houver mais de um resultado, pergunte qual é antes de continuar.
1. Chame customer_brief e mostre a cesta sugerida com as quantidades, o último preço pago e as condições do último pedido.
2. Confirme comigo os itens e as quantidades antes de preparar. Não prepare sem a minha confirmação.
3. Chame prepare_order com o store_id, os itens confirmados e um request_id (UUID) novo. Se a ferramenta recusar algum produto ou o cliente, diga quais e pergunte como seguir.
4. Informe o valor estimado e as condições sugeridas, deixando claro que são do histórico e que o valor real é o que o painel calcular. Passe o link de conferência (url_painel) e explique que eu preciso abrir com a minha conta, conferir preço, estoque e condições e confirmar no painel.
5. Quando eu disser que confirmei, chame order_status com o action_id e informe o número do pedido e a situação dele (status, aprovação pendente, integração).
Cite a evidência que as ferramentas devolveram (datas, intervalo habitual, dias de atraso, quantidades). Não invente número, preço nem estoque.
Nunca diga que o pedido foi emitido antes de order_status devolver confirmed_order verdadeiro.
