# Sellentt para o Claude

## Versão 6.0.0

Converse sobre sua carteira, investigue mudanças no mix e prepare a reunião comercial com os dados que seu perfil pode consultar. A versão 6 mantém o conector Sellentt, a autenticação e as 17 ferramentas. São 13 roteiros, sete deles novos.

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

- **Reunião da equipe** · Examina o quadro de vendas por representante, as pendências e as mudanças na equipe.
- **Raio-x da carteira** · Para gestor e administrador: onde a receita está em risco e o que mudou no mix.
- **Destravar pedidos** · Para gestor e administrador: aprovações e orçamentos parados, por idade e valor.
- **Reunião com representante** · Prepara a pauta individual de um gestor ou administrador com positivação, recompra e perguntas sobre mix.
- **Radar de contradições** · Investiga se a alta de vendas esconde redução da base compradora ou da frequência de compra.
- **Dependência de grandes contas** · Separa a variação nas maiores contas atuais da mudança no restante do recorte, mantendo as mesmas contas na comparação.
- **Trajetória de um produto ou categoria** · Examina a evolução recente de um produto ou categoria e sua participação nas vendas por item.
- **Ritmo comercial por representante** · Mostra o desenvolvimento das carteiras e permite comparar o ritmo de pedidos com as vendas do BI.
- **Revisão dos combinados comerciais** · Revisa uma lista de contas combinada com um representante e identifica evidências posteriores de pedidos, pendências e pontos ainda sem comprovação.

## Da descoberta à reunião

1. **Direção** — “Quais categorias perderam distribuição em várias carteiras? Onde a perda ficou concentrada? Mostre os números e a hipótese que preciso conferir.”
2. **Gestão** — “Na categoria que investigamos, separe até cinco lojas do representante escolhido que continuaram ativas e deixaram de comprar a linha. Monte uma pauta com evidência e próxima pergunta.”
3. **Representante** — “Na minha carteira, quais lojas têm mix curto e poderiam experimentar outra categoria? Confira as compras de cada uma antes de sugerir uma abordagem.”
4. **Revisão** — “Retome a pauta que forneci e separe compra pontual, continuidade e casos sem evidência suficiente.”

A V6 analisa seis meses fechados até a competência escolhida e, quando disponíveis, os dois meses completos seguintes. Usa a carteira atual com vínculo único e as compras positivas do BI do respectivo vendedor. Não abate devoluções. A comparação por segmento é feita na mesma carteira. O texto de uma skill local não concede acesso aos dados de terceiros. As permissões são verificadas pelo servidor.

A pauta é uma sugestão para revisão. O usuário escolhe o que compartilhar. Uma venda não comprova uma visita ou a execução de uma orientação. A retrospectiva automática reconstrói prioridades pelo histórico. Para rever acordos específicos, forneça a lista e as datas na conversa. Nenhum desses roteiros envia mensagens ou inicia acompanhamento automático.

## Requisitos

Uma conta ativa na Sellentt, em uma empresa com o módulo do conector habilitado. Na primeira vez o Claude abre o painel da Sellentt para você entrar e aprovar a conexão.

## Como funciona o pedido

Nenhuma skill grava pedido, tarefa ou cliente. O Claude prepara a cesta e devolve um link e você confere preço, estoque e condições no painel da Sellentt e confirma. O pedido só existe depois dessa confirmação.

## Suporte

Fale com o suporte da Sellentt pelos canais de atendimento do seu contrato ou em suporte@sellentt.com.br.

## Documentação

- [Como conectar e usar](docs/como-usar.md) · [English](docs/en/getting-started.md)
- [Aviso de privacidade do conector](docs/privacidade.md) · [English](docs/en/privacy.md)
