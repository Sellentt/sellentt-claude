# Sellentt para o Claude

## Versão 6.0.2

Organize a próxima visita, identifique recompras em atraso e descubra em quais linhas a venda cresceu enquanto o número de lojas compradoras caiu. Os 13 roteiros usam o conector Sellentt existente. A disponibilidade das 17 ferramentas depende da conta e das permissões da empresa.

No Claude e no Claude Code, as análises da equipe são agregadas. Você pode investigar produtos, categorias e lojas e preparar uma conversa sobre uma única carteira que indicar. O conector não entrega rankings, notas ou comparações entre pessoas.

**Para começar**, abra uma conversa no Claude com a Sellentt conectada e peça “Confira minha empresa, meu perfil e as análises disponíveis. Quais categorias cresceram em vendas e perderam compradores no último mês fechado?”

A análise de carteira depende da configuração da empresa, do perfil e das permissões de venda e de carteira. Sem essa opção, os roteiros continuam usando as consultas habituais. A versão do conector e a disponibilidade da análise podem ser conferidas pela ferramenta `whoami`.

## Instalar pelo catálogo da Sellentt

**No Claude**, abra [Personalizar](https://claude.ai/customize) → **Plugins** → **Adicionar** → **Adicionar marketplace** → **Adicionar de um repositório**. Informe `Sellentt/sellentt-claude`, confira a origem no GitHub e selecione o plugin **Sellentt** para instalar. A organização precisa permitir catálogos externos. [Orientações do Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude).

**No Claude Code**, execute este comando na sessão interativa.

```text
/plugin install sellentt --marketplace Sellentt/sellentt-claude
```

Se você já usa o plugin, confira primeiro os roteiros disponíveis. Se já houver um conector da Sellentt, mantenha a conexão existente e evite cadastrar o mesmo endereço duas vezes. Para a primeira autorização, entre na Sellentt, confira a empresa e o perfil e aprove o acesso. No Claude Code, use `/mcp` para conferir a conexão.

O repositório é o catálogo mantido pela própria Sellentt. A instalação por esse caminho independe da listagem no diretório público da Anthropic.

## Quatro roteiros para todos os perfis

- **Agenda do dia** · Quem procurar hoje e por quê, pela recompra em atraso.
- **Preparar o contato com um cliente** · Histórico, cesta sugerida e uma abordagem para falar com o cliente.
- **Fechar pedido de recompra** · Da cesta sugerida ao pedido conferido no painel, com o recibo no final.
- **Revisão de mix de uma loja** · Investiga itens recorrentes, linhas ausentes e oportunidades de expansão na própria carteira.

## Nove roteiros adicionais para gestão e administração

- **Reunião da equipe** · Reúne os totais da equipe, as linhas que perderam compradores e os documentos pendentes.
- **Raio-x da carteira** · Para gestor e administrador: onde a receita está em risco e o que mudou no mix.
- **Destravar pedidos** · Para gestor e administrador: aprovações e orçamentos parados, por idade e valor.
- **Reunião com representante** · Seleciona até cinco lojas da carteira indicada e propõe uma pergunta sobre recompra ou mix para cada loja.
- **Radar de contradições** · Investiga se a alta de vendas esconde redução da base compradora ou da frequência de compra.
- **Dependência de grandes contas** · Separa a variação nas maiores contas atuais da mudança no restante do recorte, mantendo as mesmas contas na comparação.
- **Trajetória de um produto ou categoria** · Examina a evolução recente de um produto ou categoria e sua participação nas vendas por item.
- **Ritmo comercial por representante** · Examina a cadência de cada loja da carteira escolhida e confere os pedidos recentes antes do contato.
- **Revisão dos combinados comerciais** · Revisa uma lista de contas combinada com um representante e identifica evidências posteriores de pedidos, pendências e pontos ainda sem comprovação.

## Da descoberta à reunião

1. **Direção** — “Quais categorias venderam mais para menos lojas? Quantas carteiras comparáveis perderam compradores? O que vale conferir primeiro?”
2. **Gestão** — “Na categoria que investigamos, separe até cinco lojas do representante escolhido que continuaram ativas e deixaram de comprar a linha. Monte uma pauta com evidência e próxima pergunta.”
3. **Representante** — “Na minha carteira, quais lojas têm mix curto e poderiam experimentar outra categoria? Confira as compras de cada uma antes de sugerir uma abordagem.”
4. **Revisão** — “Retome a pauta que forneci e separe compra pontual, continuidade e casos sem evidência suficiente.”

A V6 analisa seis meses fechados até a competência escolhida e, quando disponíveis, os dois meses completos seguintes. Usa a carteira atual com vínculo único e as compras positivas do BI do respectivo vendedor. Não abate devoluções. A comparação por segmento é feita na mesma carteira. O texto de uma skill local não concede acesso aos dados de terceiros. As permissões são verificadas pelo servidor.

A pauta é uma sugestão para revisão. O usuário escolhe o que compartilhar. Uma venda não comprova uma visita ou a execução de uma orientação. A retrospectiva automática reconstrói prioridades pelo histórico. Para rever acordos específicos, forneça a lista e as datas na conversa. Nenhum desses roteiros envia mensagens ou inicia acompanhamento automático.

## Requisitos

Uma conta ativa na Sellentt, em uma empresa com o módulo do conector habilitado. Na primeira vez o Claude abre o painel da Sellentt para você entrar e aprovar a conexão.

## Como funciona o pedido

Quando você pede uma preparação, a Sellentt salva uma prévia temporária e devolve um link de conferência. Você tem até 12 horas para confirmar um pedido e 15 minutos para confirmar uma tarefa ou um cadastro de cliente. Confira preço, estoque e condições no painel. O pedido só existe depois da sua confirmação.

## Dados utilizados

O plugin se comunica apenas com o conector declarado em `.mcp.json`. Ele envia à Sellentt os parâmetros necessários para cada consulta ou prévia. O Claude recebe os resultados autorizados, que podem incluir nomes de lojas, produtos, datas, quantidades e valores. A Sellentt registra o uso das ferramentas. Consulte o [aviso de privacidade](docs/privacidade.md) para conhecer os dados, a retenção e o canal de exclusão.

## Suporte

Fale com o suporte da Sellentt pelos canais de atendimento do seu contrato ou em suporte@sellentt.com.br.

## Documentação

- [Como conectar e usar](docs/como-usar.md) · [English](docs/en/getting-started.md)
- [Aviso de privacidade do conector](docs/privacidade.md) · [English](docs/en/privacy.md)
