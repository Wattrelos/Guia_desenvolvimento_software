# Armadilhas de Requisitos: Da Dissonância Cognitiva à Matriz de Viabilidade
### *Por Que Projetos Caros Nascem Errados Antes da Primeira Linha de Código, e Como Evitar o Desperdício Unindo Descoberta em Campo, Foco no Usuário e Critérios Objetivos de Priorização*

---

> [!NOTE]
> **Tese Central deste Guia:**
> O maior desperdício na engenharia de software não acontece por um `if` mal escrito ou por uma escolha imperfeita de framework, mas por **construir com perfeição técnica um sistema que o usuário real não precisa, não consegue pagar ou não consegue acessar**.
>
> Este material complementa [001. Engenharia de Requisitos](../001_engenharia_de_requisitos.md) e [Elicitação e Refinamento de Requisitos](../engenharia-requisitos/como-obter-requisitos-de-cliente.md), focando nos **vieses cognitivos, armadilhas de escopo e filtros práticos de viabilidade**.

---

## 🧭 Sumário Executivo

1. [Dissonância Cognitiva: O Caso Clássico do "Bolsa Família no iPad"](#1-dissonância-cognitiva-o-caso-clássico-do-bolsa-família-no-ipad)
2. [A Anatomia do Desperdício: Armadilhas de Negócio vs. Armadilhas Técnicas](#2-a-anatomia-do-desperdício-armadilhas-de-negócio-vs-armadilhas-técnicas)
3. [O Princípio "Menos é Mais": Escopo Enxuto e Clareza de UX](#3-o-princípio-menos-é-mais-escopo-enxuto-e-clareza-de-ux)
4. [Descoberta em Campo: Requisitos Não Nascem em Sala de Reunião](#4-descoberta-em-campo-requisitos-não-nascem-em-sala-de-reunião)
5. [Ferramentas de Filtragem e Priorização (Matriz, TELOS e MoSCoW)](#5-ferramentas-de-filtragem-e-priorização-matriz-telos-e-moscow)
6. [Checklist Anti-Armadilhas Antes de Escrever Código](#6-checklist-anti-armadilhas-antes-de-escrever-código)

---

## 1. Dissonância Cognitiva: O Caso Clássico do "Bolsa Família no iPad"

Imagine a seguinte cena de levantamento de requisitos: um gestor encomenda ***"um aplicativo nativo exclusivo e altamente sofisticado para iPad, destinado aos beneficiários do Bolsa Família"***.

À primeira vista, o pedido parece apenas uma preferência de plataforma. Na prática, ele ilustra uma **dissonância cognitiva severa** entre quem encomenda o produto e quem vai utilizá-lo no dia a dia.

### 1.1. Por Que a Dissonância Acontece?
Na Engenharia de Requisitos e no design de produtos, o sucesso de um sistema depende do alinhamento entre **funcionalidade**, **plataforma** e **realidade material do usuário**. Nesse cenário emblemático, há um choque direto entre dois mundos:

* **Perfil real do público-alvo:** os beneficiários do programa são famílias em situação de vulnerabilidade socioeconômica. O acesso digital desse grupo ocorre majoritariamente por **smartphones Android de entrada**, com pouco armazenamento livre, telas menores e planos de dados móveis limitados ou pré-pagos;
* **Plataforma exigida no pedido:** o iPad é um dispositivo de alto custo associado a um público de maior poder aquisitivo. Investir meses de engenharia em uma versão dedicada para iPadOS não atende à necessidade real da base de usuários;
* **Inviabilidade de negócio:** quem encomendou o software projetou uma solução técnica a partir do próprio cotidiano e poder de compra, ignorando completamente os dados reais de uso.

### 1.2. O Efeito na Engenharia de Software
Na prática profissional, esse episódio resume dois erros fatais de levantamento de requisitos:
* **Viés do Stakeholder (Falso Consenso):** o solicitante assume que o usuário final pensa, navega e possui o mesmo hardware e conectividade que ele, ignorando pesquisas de persona e telemetria de acesso;
* **Desperdício Estrutural de Recursos:** priorizar um nicho inexistente dentro do público-alvo drena orçamento e atrasa entregas vitais, como um aplicativo Android leve, uma aplicação web responsiva tolerante a conexões lentas ou fluxos acessíveis com baixo consumo de dados.

---

## 2. A Anatomia do Desperdício: Armadilhas de Negócio vs. Armadilhas Técnicas

O desperdício no desenvolvimento de software raramente nasce de má-fé; ele brota de falhas de comunicação, vieses cognitivos e escolhas desconectadas de valor mensurável. Tanto o lado do negócio quanto o time técnico caem em armadilhas previsíveis quando substituem validação real por suposições.

### 2.1. Armadilhas do Stakeholder (Lado do Negócio)

* **Síndrome do "Eu-Usuário" (Viés de Projeção):** o cliente exige recursos moldados ao seu gosto ou equipamento pessoal, por exemplo, desenhar painéis densos otimizados para monitores ultrawide quando 90% da operação acontece em celulares na rua.
* ***Feature Creep* (Inchaço de Funcionalidades):** novas ideias são empilhadas continuamente no backlog sem que nada seja removido ou repriorizado, gerando um sistema caro, atrasado e repleto de recursos com taxa de uso próxima de zero.
* **Cópia Cega da Concorrência (*Cargo Cult Product*):** o solicitante exige uma funcionalidade apenas porque o concorrente anunciou algo parecido, sem verificar se aquilo resolve uma dor real do seu próprio cliente.
* **Requisitos de Vaidade:** foco em efeitos visuais chamativos ou relatórios executivos complexos que impressionam em apresentações de diretoria, mas não aumentam conversão, retenção nem eficiência operacional.

### 2.2. Armadilhas do Desenvolvedor (Lado Técnico)

* ***Overengineering* (Superengenharia):** construir arquitetura distribuída com microsserviços, barramento de eventos e múltiplas camadas de abstração para um sistema interno que atende cinquenta usuários por dia.
* ***Resume-Driven Development* (RDD):** escolher tecnologias complexas ou da moda apenas para aprender ou enriquecer o currículo, elevando drasticamente a curva de aprendizado e o custo de manutenção da empresa (veja o artigo dedicado em [resume-Driven-Development.md](./resume-Driven-Development.md)).
* **Otimização Prematura:** gastar semanas lapidando milissegundos de uma consulta SQL ou escrevendo cache complexo antes mesmo de validar com usuários reais se aquela tela continuará existindo na próxima versão.
* **Síndrome do "Não Foi Inventado Aqui" (*Not Invented Here, NIH*):** insistir em programar do zero componentes comoditizados (como motores próprios de autenticação, filas ou geradores de PDF) em vez de adotar soluções consolidadas e auditadas de mercado.

### 2.3. Mapa Resumo: Armadilha × Antídoto Prático

| Origem | Armadilha Clássica | Consequência Direta | Antídoto de Engenharia |
| :--- | :--- | :--- | :--- |
| **Negócio** | Viés de Projeção ("Eu-Usuário") | Produto incompatível com o dispositivo/contexto real | Pesquisa de campo, dados de acesso e *personas* baseadas em evidência. |
| **Negócio** | *Feature Creep* e Vaidade | Orçamento estourado e alta complexidade acidental | MVP enxuto, critérios de aceite mensuráveis e priorização **MoSCoW**. |
| **Técnica** | *Overengineering* e RDD | Custo alto de infraestrutura e manutenção lenta | Arquitetura evolutiva proporcional ao problema e entregas em [Fatias Verticais](./desenvolvimento-em-fatias-verticais.md). |
| **Técnica** | Otimização Prematura / NIH | Meses perdidos antes de validar valor de negócio | Construir primeiro o simples testável; otimizar apenas gargalos medidos. |

> [!TIP]
> **Filtros Antes da Primeira Linha de Código:**
> 1. **Validação de Hipóteses (MVP):** teste a proposta de valor com o mínimo viável antes de investir em plataformas secundárias ou automações pesadas.
> 2. **Matriz de Impacto vs. Esforço:** cruze retorno de negócio com custo real de engenharia.
> 3. **Critérios de Aceite Mensuráveis:** se ninguém consegue explicar como o sucesso de uma funcionalidade será medido após o lançamento, ela ainda não está pronta para entrar na sprint.

---

## 3. O Princípio "Menos é Mais": Escopo Enxuto e Clareza de UX

O princípio **"menos é mais"** é uma diretriz central tanto na Engenharia de Requisitos quanto no design de **UX/UI**. Cortar o excesso reduz custo de construção, diminui a superfície de bugs e torna o sistema compreensível no primeiro contato.

### 3.1. Na Engenharia de Requisitos (Foco no Escopo e Valor)
* **Combate ao Desperdício (Princípio YAGNI):** *You Aren't Gonna Need It* ("Você Não Vai Precisar Disso") orienta as equipes a não implementarem funcionalidades especulativas "por precaução". Todo requisito adicional cobra imposto composto em análise, código, testes, segurança e manutenção futura.
* **Redução de Ambiguidade e Pontos de Falha:** escopos menores e bem delimitados reduzem interpretações divergentes entre negócio e engenharia. Sistemas enxutos têm menos acoplamento e chegam mais cedo à produção.
* **Foco no *Core Business*:** ao podar recursos secundários, o produto resolve o problema central logo nas primeiras entregas, permitindo aprender com usuários reais antes de comprometer todo o orçamento.

### 3.2. No UX/UI Design (Foco na Experiência e Clareza)
* **Menor Carga Cognitiva (Lei de Hick):** o tempo que uma pessoa leva para tomar uma decisão cresce logaritmicamente com o número de opções disponíveis. Telas limpas e objetivas reduzem paralisia de escolha e erros de preenchimento.
* **Hierarquia Visual Clara:** remover botões secundários e ruído decorativo faz a ação principal saltar aos olhos sem esforço de leitura.
* **Acessibilidade e Performance em Redes Modestas:** interfaces leves carregam rápido em conexões 3G/4G instáveis, consomem menos bateria/memória e funcionam com conforto em telas pequenas.

### 3.3. O Limite do "Menos é Mais": Quando Cortar Demais Atrapalha
Aplicar minimalismo não significa entregar um sistema capado ou misterioso, trata-se de **equilíbrio entre simplicidade e suficiência**:
* **Minimalismo vs. Omissão:** esconder ações essenciais em menus ocultos ou remover rótulos explicativos apenas para deixar a tela "esteticamente limpa" destrói a usabilidade. O usuário precisa entender imediatamente o que cada controle faz e quais serão as consequências.
* **Domínios de Alta Complexidade:** sistemas médicos, fiscais, bancários ou industriais exigem alta densidade informacional e regras estritas. Nesses cenários, "menos é mais" significa **organizar a informação com clareza e divulgação progressiva**, jamais suprimir dados críticos para a tomada de decisão.

---

## 4. Descoberta em Campo: Requisitos Não Nascem em Sala de Reunião

> [!IMPORTANT]
> **Erro Clássico de Levantamento:**
> Fazer engenharia de requisitos trancado em uma sala de reunião captura apenas **o que as pessoas acreditam que fazem (ou gostariam de fazer)**, raramente **como o trabalho realmente acontece** sob pressão, interrupções e limitações de hardware.

```mermaid
flowchart LR
    subgraph "Ilusão da Sala de Reunião"
        M1["Gestor descreve o processo ideal"] --> M2["Analista anota apenas o Caminho Feliz"]
        M2 --> M3["Sistema ignora exceções e restrições reais"]
    end

    subgraph "Realidade no Gemba (Campo)"
        G1["Observação direta (Job Shadowing)"] --> G2["Descobre planilhas paralelas, atalhos e hardware real"]
        G2 --> G3["Especificação aderente à operação e com ROI"]
    end
```

### 4.1. Ir ao *"Gemba"* (Acompanhar a Operação Real)
Na cultura enxuta (*Lean*), **Gemba** é o "lugar real" onde o valor é produzido e os problemas acontecem (o balcão da loja, o centro de distribuição, a recepção da clínica, o celular do cidadão).
* **Observação Direta (*Job Shadowing*):** acompanhar o usuário operando o processo atual revela planilhas paralelas de controle, anotações em papel, cópias manuais entre telas e gargalos operacionais que ele esqueceria de citar em uma entrevista formal.
* **Captura de Exceções à Regra:** na sala de reunião, o gestor descreve o "caminho feliz". No campo, o analista descobre estornos parciais, quedas de internet no meio do atendimento, erros de digitação frequentes e urgências reais que o software precisa suportar.

### 4.2. Descoberta de Mercado e Usuário (*Discovery*)
Antes de redigir especificações detalhadas, valide o contexto externo:
* **Mapeamento Real do Público-Alvo:** levantar faixa etária, letramento digital, modelos reais de aparelho e qualidade de internet evita anomalias como o caso do *"Bolsa Família no iPad"*.
* ***Benchmarking* Crítico:** analisar soluções já existentes mostra padrões consolidados de usabilidade e evita reinventar fluxos que o mercado já validou (ou já reprovou).

### 4.3. Estudo de Viabilidade Econômica, Técnica e Legal
Um requisito só merece existir quando se sustenta financeiramente e operacionalmente:
* **Retorno sobre Investimento (ROI):** o custo total de construir e manter a funcionalidade ao longo do tempo deve ser inferior ao ganho financeiro ou à economia operacional gerada.
* **Conformidade e Capacidade:** verificar se o prazo é factível, se o time domina a tecnologia necessária e se o requisito respeita legislações como **LGPD** e normas fiscais/regulatórias.

### 4.4. De "Tirador de Pedidos" a Consultor Estratégico
O engenheiro de requisitos moderno não atua como um garçom que anota solicitações sem questionar:
* **Questionar o *Porquê* Antes do *Como*:** diante de um pedido complexo, investigar qual problema real se deseja resolver frequentemente revela alternativas 5x mais simples e baratas.
* **Descoberta Contínua (*Continuous Discovery*):** o entendimento do problema não termina no início do projeto; ele evolui em ciclos curtos com protótipos navegáveis, testes rápidos com usuários reais e ajustes iterativos.

---

## 5. Ferramentas de Filtragem e Priorização (Matriz, TELOS e MoSCoW)

Para transformar discussões subjetivas ("eu acho que precisa") em decisões objetivas de produto e engenharia, utilize três ferramentas complementares:

### 5.1. Matriz de Viabilidade (Valor de Negócio vs. Esforço Técnico)
A equipe (negócio + engenharia) atribui notas de **1 a 5** em dois eixos para cada requisito candidato:
* **Eixo Vertical: Valor e Viabilidade de Negócio:** impacto financeiro, economia de tempo operacional, aderência ao público-alvo e alinhamento estratégico.
* **Eixo Horizontal: Esforço e Complexidade Técnica:** tempo de implementação, complexidade arquitetural, custo contínuo de infraestrutura e riscos legais/operacionais.

Ao cruzar os eixos, cada item cai em um dos quatro quadrantes:

| Quadrante | Perfil do Requisito | Ação Recomendada |
| :--- | :--- | :--- |
| **Ganhos Rápidos (*Quick Wins*)** | **Alto Valor + Baixo Esforço** | **Executar imediatamente.** Prioridade máxima do MVP por entregar alto retorno com baixo risco. |
| **Projetos Estratégicos** | **Alto Valor + Alto Esforço** | **Fatiar e planejar.** Essenciais no médio prazo, mas devem ser quebrados em entregas incrementais menores. |
| **Preenchimento (*Fill-ins*)** | **Baixo Valor + Baixo Esforço** | **Fazer apenas se houver folga.** Melhorias cosméticas ou conveniências que não alteram o resultado central. |
| **Descarte (*Time Sinks*)** | **Baixo Valor + Alto Esforço** | **Eliminar do escopo.** Armadilhas clássicas (como o *"app de iPad para o Bolsa Família"*) que drenam orçamento sem retorno. |

### 5.2. Framework **TELOS** para Requisitos Críticos
Quando um item cai na zona de dúvida (especialmente em *Projetos Estratégicos*), aplique a auditoria de cinco dimensões **TELOS**:

* **T. Técnica:** a equipe domina a tecnologia e a infraestrutura exigidas ou enfrentará curva de aprendizado arriscada?
* **E. Econômica:** o retorno financeiro ou a redução de custos paga o desenvolvimento e a manutenção em prazo aceitável?
* **L. Legal:** o requisito atende integralmente às leis vigentes (LGPD, regras tributárias, trabalhistas e normas setoriais)?
* **O. Operacional:** os usuários reais possuem os aparelhos, conectividade e treinamento necessários para operar o recurso na rotina diária?
* **S. Cronograma (*Schedule*):** é possível entregar o escopo dentro da janela comercial ou regulatória exigida sem sacrificar qualidade e segurança?

### 5.3. Priorização **MoSCoW** para Conter o *Feature Creep*
Para evitar que o cliente classifique *tudo* como "urgente", negocie cada entrega usando as quatro categorias do método **MoSCoW**:

| Categoria | Significado | Regra de Governança no Escopo |
| :--- | :--- | :--- |
| **M: *Must have*** | Obrigatório | Sem isso, o sistema não pode ir ao ar com segurança ou não resolve o problema central. |
| **S: *Should have*** | Importante | Agrega alto valor, mas existem alternativas temporárias caso falte tempo na entrega inicial. |
| **C: *Could have*** | Desejável | Melhorias bem-vindas que entram apenas se os itens *Must* e *Should* estiverem garantidos. |
| **W: *Won't have (this time)*** | Fora desta entrega | Acordo explícito do que **não** será construído agora, blindando o time contra *Feature Creep*. |

---

## 6. Checklist Anti-Armadilhas Antes de Escrever Código

Antes de aprovar um novo requisito para desenvolvimento, passe o pedido por estas seis perguntas de segurança:

* [ ] **Aderência ao Usuário Real:** validamos qual hardware, conectividade e contexto real o usuário final possui (evitando o viés "Eu-Usuário")?
* [ ] **Evidência de Campo:** o fluxo foi observado na prática (*Gemba* / protótipo) ou nasceu apenas de suposições em sala de reunião?
* [ ] **Proporcionalidade Técnica:** a solução proposta é proporcional ao tamanho atual do problema ou há sinais de *Overengineering* / *RDD*?
* [ ] **Clareza de Valor (Matriz + MoSCoW):** o requisito está classificado quanto a impacto vs. esforço e possui prioridade explícita?
* [ ] **Viabilidade TELOS:** as dimensões Técnica, Econômica, Legal, Operacional e de Prazo (*Schedule*) foram checadas?
* [ ] **Métrica de Sucesso:** sabemos exatamente como medir, após o lançamento, se o requisito gerou o resultado esperado?

---

### 🔗 Leituras Relacionadas no Repositório
* [001. Engenharia de Requisitos](../001_engenharia_de_requisitos.md), Tríade RF, RNF e Regras de Negócio.
* [Elicitação e Refinamento de Requisitos](../engenharia-requisitos/como-obter-requisitos-de-cliente.md), Como sair do pedido vago para a especificação técnica precisa.
* [Resume-Driven Development (RDD)](./resume-Driven-Development.md), O impacto de escolhas tecnológicas movidas por currículo.
* [Desenvolvimento em Fatias Verticais](./desenvolvimento-em-fatias-verticais.md), Como fatiar Projetos Estratégicos em entregas incrementais de baixo risco.
* [002, Decisões Arquiteturais e ADRs](../002_decisoes_arquiteturais_e_adrs.md), Registro formal de decisões e restrições reais de infraestrutura.
