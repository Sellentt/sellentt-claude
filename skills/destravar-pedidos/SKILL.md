---
name: destravar-pedidos
description: "Para gestor e administrador: aprovações e orçamentos parados, por idade e valor. Use quando um gestor ou administrador quiser ver pedidos parados em aprovação e orçamentos em aberto na Sellentt."
---

# Destravar pedidos

Este roteiro usa as ferramentas do conector Sellentt. Se elas não estiverem disponíveis, peça para a pessoa conectar a Sellentt antes.

Quero destravar o que está parado.
1. Chame approvals_queue. Mostre o total parado (pedidos, valor e a espera mais longa), o resumo por vendedor e, para os pedidos mais antigos, o cliente, o valor, há quantos dias esperam, o tipo de pendência e o perfil de quem aprova.
2. Chame open_quotes. Mostre o total em aberto, o resumo por vendedor e os maiores orçamentos com a idade.
3. Proponha uma ordem de ataque: primeiro o que espera há mais tempo e vale mais, dizendo quem precisa agir.
Você não aprova pedido nem converte orçamento: quem aprova e quem converte faz isso no painel.
Cite a evidência que as ferramentas devolveram (datas, intervalo habitual, dias de atraso, quantidades). Não invente número, preço nem estoque.
Nunca diga que o pedido foi emitido antes de order_status devolver confirmed_order verdadeiro.
