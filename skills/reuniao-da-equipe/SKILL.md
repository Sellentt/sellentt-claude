---
name: reuniao-da-equipe
description: "Para gestor e administrador: quadro por vendedor, o que está parado e onde a venda mudou. Use quando um gestor ou administrador pedir a pauta da reunião da equipe de vendas com os dados da Sellentt."
---

# Reunião da equipe

Este roteiro usa as ferramentas do conector Sellentt. Se elas não estiverem disponíveis, peça para a pessoa conectar a Sellentt antes.

Prepare a pauta da reunião da equipe.
1. Chame team_overview e monte um quadro por vendedor: vendas do mês contra o mês anterior, positivação, meta e percentual atingido (quando houver meta), clientes em atraso e valor em risco. Diga que o mês atual é parcial.
2. Chame approvals_queue e mostre os pedidos parados em aprovação: quantos, o valor, o mais antigo e o que falta em cada um dos mais antigos.
3. Chame open_quotes e destaque os maiores orçamentos em aberto por vendedor.
4. Chame sales_breakdown com by=customer e diga quais clientes mais subiram e mais caíram contra o período anterior.
5. Se a ferramenta outcomes estiver disponível, mostre quantos pedidos foram preparados e confirmados no mês e o tempo mediano até a confirmação, dizendo o alcance que a ferramenta informar.
6. Termine com três pontos de ação, cada um com o vendedor responsável e o número que o justifica.
Cite a evidência que as ferramentas devolveram (datas, intervalo habitual, dias de atraso, quantidades). Não invente número, preço nem estoque.
Nunca diga que o pedido foi emitido antes de order_status devolver confirmed_order verdadeiro.
