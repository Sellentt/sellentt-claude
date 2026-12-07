---
name: raio-x-da-carteira
description: "Para gestor e administrador: onde a receita está em risco e o que mudou no mix. Use quando um gestor ou administrador quiser saber onde a receita da carteira está em risco e o que mudou no mix, com os dados da Sellentt."
---

# Raio-x da carteira

Este roteiro usa as ferramentas do conector Sellentt. Se elas não estiverem disponíveis, peça para a pessoa conectar a Sellentt antes.

Faça um raio-x da carteira do meu recorte.
1. Chame team_overview e diga, por vendedor, a carteira, a positivação, os clientes em atraso e sumidos e o valor em risco. Ordene pelo valor em risco.
2. Chame repurchase_agenda e liste os clientes em atraso mais relevantes, com a última compra, o intervalo habitual e os dias de atraso.
3. Chame sales_breakdown com by=customer e mostre quem mais caiu e quem mais subiu contra o período anterior.
4. Chame sales_breakdown com by=category (ou by=product, se eu pedir) e explique o que mudou no mix.
5. Feche com onde a receita está em risco (valor e clientes) e com as três ações de maior efeito.
Valor em risco é a compra média mensal dos clientes em atraso e sumidos: apresente assim, não como perda certa.
Cite a evidência que as ferramentas devolveram (datas, intervalo habitual, dias de atraso, quantidades). Não invente número, preço nem estoque.
Nunca diga que o pedido foi emitido antes de order_status devolver confirmed_order verdadeiro.
