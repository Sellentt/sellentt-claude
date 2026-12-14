# Sellentt no Claude: como conectar e usar

Com o conector da Sellentt, você conversa com o Claude sobre a sua operação comercial: quem procurar hoje, como está a equipe, o que está parado. O Claude consulta a Sellentt com a sua conta e só enxerga o que o seu perfil já enxerga.

## Quem pode usar

Usuários ativos da Sellentt em empresas com o módulo do conector habilitado. O que cada perfil vê:

| Perfil | Alcance |
| --- | --- |
| Vendedor | A própria carteira |
| Gestor ou supervisor | A equipe (vendedores vinculados ou regiões) |
| Administrador | A empresa inteira |

Para habilitar o módulo na sua empresa, fale com o suporte da Sellentt.

## Como conectar

1. No Claude, abra **Configurações** → **Conectores** e procure por **Sellentt** (ou adicione um conector personalizado com o endereço `https://mcp.sellentt.com.br/mcp`).
2. Clique em **Conectar**. O painel da Sellentt abre para você entrar com a sua conta.
3. Confira a empresa e as permissões e aprove.

A conexão fica ativa sem você precisar entrar de novo a cada conversa. Ela é encerrada se você trocar a senha, encerrar as sessões da conta ou desconectar no Claude.

## O que pedir

- "Monte a minha agenda de contatos de hoje."
- "Quero me preparar para falar com o cliente Mercado Central."
- "Feche um pedido de recompra para o cliente 1234."
- "Prepare a pauta da reunião da equipe."
- "Onde a receita da carteira está em risco?"
- "Quais pedidos estão parados em aprovação?"
- "O que subiu e o que caiu nas vendas por produto nos últimos 30 dias?"

## Análise de carteira na versão 6

Pergunte “Quais categorias têm menos compradores apesar do crescimento de vendas?” ou “Quais clientes da minha carteira continuam comprando, mas reduziram o mix?”. Na análise ampliada, a Sellentt separa inatividade de perda de categoria, identifica a recorrência e acompanha uma segunda compra. Para uma reunião individual, peça até cinco casos de um único representante.

O proprietário e a direção só acessam o conjunto concedido à conta. O gestor vê sua equipe ou região. O vendedor vê somente a própria carteira. As comparações de segmento ficam na mesma carteira e exigem pelo menos dez outras lojas elegíveis. Lojas sem histórico observado precisam de qualificação antes de um contato.

Peça o mês fechado desejado entre os seis mais recentes. O sistema considera os seis meses terminados naquele mês e, para retrospectiva, até dois meses completos posteriores. A base ampliada usa as compras positivas do BI do vendedor de cada loja com vínculo atual único, sem abater devoluções. Os totais podem diferir dos relatórios gerais. Uma competência incompleta ou uma lista parcial não prova que um item deixou de ser comprado.

A função depende de habilitação por empresa e das permissões da conexão. Peça ao Claude para verificar `whoami`. O retorno `analise_carteira=6` indica disponibilidade. Se a função não estiver ativa, as consultas habituais permanecem disponíveis conforme o perfil.

## Ferramentas

| Ferramenta | O que faz |
| --- | --- |
| Quem sou eu nesta conexão | Mostra empresa, perfil, alcance e ferramentas liberadas |
| Agenda de recompra | Clientes que passaram do intervalo habitual de compra, com a evidência e o valor em risco |
| Resumo do cliente | Cadência, últimos pedidos, cesta sugerida, último preço pago e condições do último pedido |
| Buscar clientes | Acha um cliente da sua carteira por nome ou código |
| Pedidos do período | Pedidos digitados, com situação, pendências de aprovação e integração |
| Resumo de vendas | Vendas, pedidos e compradores por mês no recorte autorizado |
| Visão da equipe | Totais de vendas, positivação, carteira em atraso, valor em risco e meta da equipe. Também permite localizar uma carteira pelo nome completo, em consulta separada |
| Pedidos em aprovação | Pedidos parados em aprovação, há quantos dias e o que falta |
| Orçamentos em aberto | Orçamentos ainda não convertidos, por idade e valor |
| Vendas por dimensão | Vendas por cliente, produto, categoria ou UF contra o período anterior |
| Política comercial e Explicar configuração | Explicam as regras comerciais da empresa (administrador) |
| Preparar pedido | Monta a cesta e devolve o link de conferência no painel |
| Preparar tarefa e Preparar cadastro de cliente | Deixam a tarefa ou o cadastro prontos para você confirmar no painel |
| Recibo do pedido | Diz se a preparação virou pedido e em que situação ele está |
| Resultado das preparações | Quantas preparações viraram pedido e em quanto tempo |

## Como preparar uma reunião

No Claude e no Claude Code, use os totais da equipe para localizar uma perda de distribuição. Depois peça uma pauta com até cinco clientes de uma única carteira escolhida por você. Indique o código da carteira ou o nome completo do representante. A busca pelo nome devolve somente o código de uma correspondência única. Com homônimos, lista incompleta ou cem ou mais representantes, informe o código que aparece na Sellentt.

As análises priorizam lojas, produtos e documentos. Os roteiros não comparam pessoas nem atribuem notas. Um cliente sem compra pode ter sido visitado. Verifique o histórico do pedido antes de sugerir o próximo contato.

## Como confirmar uma prévia

O conector salva uma prévia na Sellentt. Você pode confirmar um pedido em até 12 horas ou uma tarefa ou cadastro em até 15 minutos. Esses prazos limitam a confirmação. O [aviso de privacidade](privacidade.md) explica a retenção dos registros.

1. O Claude monta a cesta e devolve um link.
2. Você abre o link com a sua conta no painel da Sellentt. O cliente, os itens e, quando possível, as condições do último pedido já vêm preenchidos.
3. Você confere preço, estoque e condições e confirma.
4. Só então o pedido existe. O Claude mostra o número e a situação quando você pedir o recibo.

O valor que o Claude menciona antes da conferência é uma estimativa pelo último preço pago. O valor do pedido é o que o painel calcular.

## Dados e privacidade

- O Claude recebe só o que as ferramentas devolvem: nomes de clientes pessoa jurídica, cidade e UF, datas, quantidades e valores. Telefone, e-mail e documento de clientes não são enviados.
- O conector não guarda a sua senha nem o seu token de acesso da Sellentt.
- Cada chamada confere de novo se a sua conta está ativa e qual é o seu alcance.
- O conector não lê o histórico das suas conversas, a memória ou os arquivos do Claude.

## Limites

- Cada empresa tem um limite mensal de chamadas. Ao atingir, o conector avisa e volta no dia 1º.
- A agenda de recompra considera os últimos 365 dias e precisa de pelo menos três dias de compra para calcular o intervalo do cliente.
- A confirmação do pedido é feita no painel web da Sellentt.

## Suporte

Fale com o suporte da Sellentt pelos canais de atendimento do seu contrato ou em suporte@sellentt.com.br.

## Privacidade

Veja o [aviso de privacidade do conector](privacidade.md) e a [política de privacidade da Sellentt](https://sellentt.com.br/legal/politica-de-privacidade/).

English version: [en/getting-started.md](en/getting-started.md).
