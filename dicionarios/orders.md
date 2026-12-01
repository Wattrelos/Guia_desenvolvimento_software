# Orders

## Compras Recorrentes

> Para a interface de um e-commerce (especialmente no histórico de pedidos), nenhum dos dois é o padrão mais usado. O termo ideal e universal na indústria é "Buy it again" (ou "Buy again").
Se o foco for refazer um pedido inteiro de uma só vez, a opção mais comum é "Reorder".

### Termos padrão para a interface (UI/UX)

As grandes plataformas de comércio eletrônico evitam palavras formais ou ambíguas nos botões de ação para facilitar a conversão.
• Buy it again / Buy again. É o padrão ouro usado pela Amazon, Mercado Livre ("Comprar novamente") e Shopify para itens individuais dentro do histórico de pedidos.
• Reorder. É muito utilizado quando o cliente deseja repetir um pedido completo com múltiplos itens, sendo o padrão em apps de delivery, supermercados e compras recorrentes (B2B).
• Order again. Funciona como uma variação direta e amigável de Reorder, muito presente em plataformas de alimentação e varejo rápido.

### Onde Repurchase e Rebuy entram no e-commerce

Embora não sejam a melhor escolha para o texto do botão do cliente, eles têm lugares específicos no projeto:
• Repurchase (Métricas e Negócios). É o termo correto para relatórios gerenciais, bancos de dados ou reuniões de marketing, como em Repurchase Rate (taxa de recompra) ou Repurchase Behavior.
• Rebuy (Código e Variáveis internas). Pode aparecer no código-fonte ou em rotas internas (como /order/rebuy ou uma função rebuyItem()), pois é curto e fácil de ler para desenvolvedores, embora reorder ainda seja mais comum.

### Resumo para aplicação


| Local no sistema | Termo recomendado | Tradução sugerida (PT-BR) |
|---|---|---|
| Botão em um produto específico | Buy it again ou Buy again | Comprar novamente |
| Botão para o pedido inteiro | Reorder | Refazer pedido / Pedir novamente |
| Nome de rota, método ou caso de uso | reorder ou rebuy | Recompra |
| Relatórios e analytics | Repurchase | Recompra |


