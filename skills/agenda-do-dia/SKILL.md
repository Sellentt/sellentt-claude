---
name: agenda-do-dia
description: "Quem procurar hoje e por quê, pela recompra em atraso. Use quando a pessoa pedir a agenda de contatos do dia, quem procurar hoje ou quais clientes estão atrasados na recompra na Sellentt."
---

# Agenda do dia

Este roteiro usa as ferramentas do conector Sellentt. Se elas não estiverem disponíveis, peça para a pessoa conectar a Sellentt antes.

Monte a minha agenda de contatos de hoje.
1. Chame repurchase_agenda.
2. Liste primeiro os clientes em atraso (due) e depois os sumidos (lapsed), dizendo para cada um o motivo: última compra, intervalo habitual e dias de atraso.
3. Feche com o resumo do recorte (quantos em atraso, sumidos, em dia e sem histórico suficiente).
4. Ofereça abrir o resumo de um cliente com customer_brief.
Cite a evidência que as ferramentas devolveram (datas, intervalo habitual, dias de atraso, quantidades). Não invente número, preço nem estoque.
Nunca diga que o pedido foi emitido antes de order_status devolver confirmed_order verdadeiro.
