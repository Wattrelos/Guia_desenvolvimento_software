# Estudo de Caso: Performance, Legado Corporativo e o Choque de Realidade na Engenharia de Software
### *Análise Arquitetural da Loja Oficial Canon Brasil: Da Crítica Superficial aos Desafios Reais de Modernização Sem Derrubar a Operação*

---

> [!IMPORTANT]
> **Nota de Isenção e Propósito Pedagógico (Disclaimer)**
>
> Este estudo **não tem como objetivo difamar, desmerecer ou criticar** o trabalho da equipe de engenharia e tecnologia da Canon. Seu propósito é estritamente educacional e analítico: aplicar os conceitos da disciplina de **Desenvolvimento de Software com Ênfase em Performance e Otimização de Sistemas** em um cenário corporativo real.
>
> A escolha da loja virtual oficial da Canon (`canon.com.br`) decorre do fato de o autor ser cliente e usuário frequente da marca e da plataforma, reconhecendo tanto suas qualidades, **layout bem construído, funcional, seguro e com excelente otimização de SEO**, quanto os gargalos de desempenho típicos de ecossistemas legados globais de grande porte.
>
> **Regra de ouro para o aluno:** *antes de "atirar pedras" em qualquer sistema lento, coloque-se na cadeira do desenvolvedor que precisa mantê-lo faturando 24 horas por dia.*
>
> Para fundamentação legal completa (*Fair Use*, Lei nº 9.610/98 e Lei nº 9.279/96), consulte o [disclaimer.md](../disclaimer.md) deste repositório.

---

> 📌 **Tese Central deste Estudo:**
> **Falar e criticar na arquibancada (ou com o DevTools aberto) é fácil; fazer acontecer em produção é onde mora o choque de realidade do desenvolvedor.**
> Todo engenheiro de software júnior consegue apontar que uma página demora para carregar ou que um cookie está grande demais. O verdadeiro desafio da engenharia sênior começa quando você descobre que não pode simplesmente "reescrever tudo em um fim de semana" sem quebrar regras fiscais, integrações de ERP, antifraude, SEO orgânico e o faturamento de uma multinacional.

---

## 🧭 Sumário Executivo

1. [O Olhar de Fora (A Crítica Fácil): Diagnóstico dos Sintomas](#1-o-olhar-de-fora-a-crítica-fácil-diagnóstico-dos-sintomas)
2. [Guia de Sobrevivência do Usuário: Contornando os Sintomas na Prática](#2-guia-de-sobrevivência-do-usuário-contornando-os-sintomas-na-prática)
3. [O Choque de Realidade: Por Que "Só Reescrever" Quebra a Empresa](#3-o-choque-de-realidade-por-que-só-reescrever-quebra-a-empresa)
4. [Caminhos Reais de Modernização (Arquitetura Passo a Passo)](#4-caminhos-reais-de-modernização-arquitetura-passo-a-passo)
5. [Estratégia de Rollout: O Brasil como Laboratório Global](#5-estratégia-de-rollout-o-brasil-como-laboratório-global)
6. [Checklist do Engenheiro: Da Crítica à Solução](#6-checklist-do-engenheiro-da-crítica-à-solução)

---

## 1. O Olhar de Fora (A Crítica Fácil): Diagnóstico dos Sintomas

Quando um usuário ou estudante de programação acessa a loja oficial da Canon e abre a aba *Network* do navegador, alguns sintomas de lentidão e instabilidade ficam evidentes rapidamente. A partir de sinais públicos de navegação, é possível mapear quatro causas técnicas principais:

### 1.1. Plataforma Monolítica Legada (IBM WebSphere / HCL Commerce)
Diferente de aplicações modernas baseadas em *Single Page Applications* (como Angular ou React) ou frontends desacoplados com cache na borda, a loja opera sobre uma arquitetura corporativa tradicional baseada em Java, identificável por padrões clássicos de URLs do **IBM WebSphere Commerce** (atual **HCL Commerce**), como `CategoryDisplay` e `MyProductsView`, acompanhados de parâmetros de loja e catálogo (`storeId=11801`, `catalogId`).

Nessa arquitetura tradicional acoplada ao servidor (*Server-Side Monolith*):
* Quase toda navegação exige que o servidor remoto receba a requisição, consulte o banco de dados/serviços internos, monte o HTML completo e devolva a página inteira do zero.
* O resultado direto é um **TTFB (*Time to First Byte*) elevado**, dando a sensação de que o site "pensa" antes de começar a responder a cada clique.

### 1.2. Latência Geográfica de Servidores no Exterior
A operação digital da Canon Brasil é integrada à infraestrutura da matriz americana (`cusa.canon.com`). Quando servidores de aplicação ou bancos de dados residem nos Estados Unidos sem uma camada agressiva de cache local no Brasil para páginas de catálogo:
* Cada clique precisa atravessar milhares de quilômetros pela rede (ida e volta entre Brasil e EUA).
* Mesmo que o processamento no servidor dure 200 ms, a latência física de rede (*RTT*) somada a múltiplas idas e vindas (*handshakes* TLS, redirecionamentos e requisições subsequentes) degrada severamente a percepção de velocidade.

### 1.3. Conflito de Cookies, Sessão e WAF (Erro `400 Bad Request`)
O ecossistema combina rastreadores de marketing, cookies de sessão complexos da plataforma e regras rígidas de segurança no **WAF (*Web Application Firewall*)**.
* Conforme o usuário navega por várias categorias ou realiza login, o volume de dados armazenados em cookies cresce continuamente.
* Em determinado momento, o tamanho total dos cabeçalhos HTTP enviados pelo navegador em **toda** requisição ultrapassa o limite aceito pelo servidor web ou pelo WAF (comumente entre 8 KB e 16 KB, dependendo da configuração).
* Quando esse teto é atingido, ocorrem travamentos no carrinho, invalidações inesperadas e respostas **`400 Bad Request`** (ou erros equivalentes de cabeçalho excessivo).

### 1.4. Peso de Scripts de Terceiros na Thread Principal
Além do tempo de resposta do servidor (*backend*), a página carrega diversas bibliotecas simultâneas de rastreamento, análise de comportamento, marketing e gerenciamento de consentimento/privacidade.
* Como o JavaScript executa na *main thread* do navegador, o excesso de scripts competindo por CPU atrasa a interatividade visual (impactando métricas como **INP**, *Interaction to Next Paint* e **TBT**, *Total Blocking Time*), especialmente em dispositivos móveis intermediários.

### Fluxo Atual Simplificado da Requisição

```mermaid
sequenceDiagram
    actor User as "Cliente (Brasil)"
    participant WAF as "WAF / Edge"
    participant Monolith as "HCL Commerce (EUA)"
    participant Core as "ERP, Fiscal e Estoque"

    User->>WAF: "GET CategoryDisplay (cookies acumulados)"
    alt "Cabeçalhos excedem limite do WAF/Servidor"
        WAF-->>User: "400 Bad Request (Sessão ou Carrinho travado)"
    else "Requisição aceita"
        WAF->>Monolith: "Encaminha requisição pelos EUA"
        Monolith->>Core: "Consulta catálogo, preço e sessão sequencial"
        Core-->>Monolith: "Dados transacionais"
        Monolith-->>WAF: "Monta HTML inteiro no servidor"
        WAF-->>User: "Resposta com TTFB alto + mais scripts/cookies"
    end
```

---

## 2. Guia de Sobrevivência do Usuário: Contornando os Sintomas na Prática

Enquanto a arquitetura não passa por modernização estrutural, quem utiliza a loja no dia a dia pode adotar três medidas práticas para evitar bloqueios durante uma compra:

* **Navegue em aba anônima:** como o acúmulo de cookies derruba a sessão e dispara erros no servidor, iniciar uma compra em janela anônima garante cabeçalhos HTTP limpos e leves desde o primeiro clique.
* **Evite abrir muitas abas simultâneas:** plataformas legadas desse perfil frequentemente aplicam controle sequencial de sessão no servidor (*session locking*). Abrir cinco ou seis abas de produtos ao mesmo tempo pode gerar disputa de lock na mesma sessão, travando o carrinho ou invalidando o login atual.
* **Limpe apenas os cookies da loja se houver erro após o login:** caso o site pare de responder ou retorne erro `400 Bad Request` depois da autenticação, apagar exclusivamente os cookies do domínio `canon.com.br` nas configurações do navegador costuma restaurar o acesso de imediato sem afetar outros sites.

---

## 3. O Choque de Realidade: Por Que "Só Reescrever" Quebra a Empresa

> [!WARNING]
> **Onde a Teoria de Sala de Aula Encontra a Produção:**
> Para quem olha apenas o navegador, a resposta parece óbvia: *"É só jogar tudo fora e fazer um site novo em Next.js ou Angular!"*. Na engenharia corporativa, essa ingenuidade é o caminho mais curto para o desastre financeiro.

A tabela abaixo ilustra a diferença brutal entre **criticar o sintoma** e **assumir a responsabilidade pela mudança**:

| Dimensão | A Visão da Arquibancada ("Crítica Fácil") | O Choque de Realidade do Desenvolvedor |
| :--- | :--- | :--- |
| **Stack & Frontend** | *"É só trocar Java legado por React/Angular que fica instantâneo."* | O HTML está acoplado há anos a tags JSP/servlets do HCL Commerce que chamam regras de negócio síncronas dentro do servidor. |
| **Sessão & Abas** | *"Por que não libera concorrência nas abas?"* | O *session locking* existe para impedir condições de corrida no carrinho, uso duplicado de cupons e inconsistência de reserva de estoque. |
| **SEO & Tráfego** | *"SEO é só colocar umas meta tags."* | A loja atual ranqueia muito bem no Google. Mudar URLs (`CategoryDisplay`) ou renderizar tela em branco via JS pode derrubar o tráfego orgânico da noite para o dia. |
| **Cookies & Scripts** | *"Deleta os scripts de tracking e pronto."* | Metade desses scripts pertence a contratos de mídia, antifraude, atribuição de vendas (ROAS) e compliance legal (LGPD). Removê-los exige acordo com múltiplas áreas. |
| **Regras de Negócio** | *"É só um CRUD de produtos e carrinho."* | Envolve ERP global, cálculo tributário brasileiro (ICMS/ST), antifraude bancário, notas fiscais e estoque sincronizado com a matriz. |

### Os 6 Grilhões que Impedem uma Mudança "Simples"

1. **Acoplamento Histórico com ERP, Fiscal e Antifraude:** Em plataformas como o HCL Commerce, décadas de regras críticas foram tecidas dentro do mesmo núcleo. Extrair isso sem perder um centavo ou gerar erro tributário é como trocar as turbinas de um avião em pleno voo.
2. **A Armadilha do *Big Bang Rewrite*:** A história da engenharia de software é repleta de grandes varejistas que tentaram reescrever todo o e-commerce do zero em paralelo ("quando ficar pronto a gente vira a chave"). O resultado clássico é atraso de anos, estouro de orçamento e um sistema novo que nasce sem metade dos casos de borda que o legado já tratava.
3. **Blindagem de Receita Orgânica (SEO):** O site atual é bonito, seguro e **muito bem indexado**. Um desenvolvedor descuidado que quebre a semântica do HTML, perca dados estruturados (`Schema.org`) ou esqueça redirecionamentos `301` destrói o canal de aquisição mais barato da empresa.
4. **Governança Multinacional e Compliance:** Uma filial não altera livremente a arquitetura de um domínio ligado à matriz (`cusa.canon.com`). Há auditorias de segurança (PCI-DSS, proteção contra fraudes), políticas globais de WAF, times em fusos horários distintos (Brasil, EUA, Japão) e janelas restritas de deploy.
5. **Concorrência de Prioridades (Manter o Negócio Vivo):** Enquanto o cliente reclama da lentidão, o time de tecnologia precisa entregar campanhas de Black Friday, lançamentos de produtos, ajustes fiscais do governo e patches de segurança no sistema atual.
6. **Cuidado com o *Resume-Driven Development* (RDD):** Muitas críticas sugerem tecnologias da moda apenas por preferência pessoal, ignorando custo operacional, equipe disponível para sustentar o novo stack e retorno sobre investimento (veja mais em [Resume-Driven Development](../boas-praticas/resume-Driven-Development.md)).

---

## 4. Caminhos Reais de Modernização (Arquitetura Passo a Passo)

Para um desenvolvedor ou arquiteto que assume o desafio real de modernizar uma vitrine legada **sem derrubar a operação**, a engenharia madura rejeita reescritas totais e adota evolução incremental em quatro frentes combinadas:

### 4.1. Desacoplamento Gradual com Arquitetura Headless (*Strangler Fig Pattern*)

Em vez do *Big Bang Rewrite*, aplica-se o padrão **Strangler Fig** (Figueira Estranguladora): a nova arquitetura cresce ao redor do legado, assumindo rotas aos poucos até que o núcleo antigo possa ser aposentado com segurança.

* **Nova camada de apresentação (apenas onde dói mais):** cria-se um frontend moderno com renderização híbrida (SSR/SSG/ISR) exclusivamente para as páginas de maior tráfego e leitura, **Home, Categorias e Detalhes de Produto (PDP)**.
* **Preservação inicial do núcleo transacional:** o **Carrinho, Checkout e Área do Cliente** continuam temporariamente no HCL Commerce, onde o antifraude, o cálculo de frete/impostos e a integração com o ERP já estão validados em produção.
* **O choque de realidade dessa etapa:** fazer o usuário navegar pelo frontend novo e, ao clicar em "Comprar", cair no checkout legado **sem perder o login nem o carrinho**. Isso exige compartilhamento cuidadoso de tokens/sessão entre domínios ou subdomínios, além de coerência visual para o usuário não sentir que mudou de site.

```mermaid
flowchart LR
    User["Navegador do Cliente"] --> Edge["Edge Router / CDN (Brasil)"]
    Edge -->|"/home, /categorias, /produto"| NewFE["Novo Frontend Headless (SSR/ISR + Cache Local)"]
    Edge -->|"/carrinho, /checkout, /minha-conta"| Legacy["HCL Commerce Legado (EUA)"]
    NewFE --> BFF["BFF / Anti-Corruption Layer"]
    BFF -->|"Sincronização e Catálogo"| Legacy
    Legacy --> ERP["ERP Global, Fiscal e Antifraude"]
```

### 4.2. Blindagem e Evolução do SEO

Como a loja atual já tem autoridade orgânica consolidada, a migração do frontend precisa tratar o SEO como requisito não-funcional de alta criticidade:

* **Renderização no Servidor (SSR / SSG):** o novo frontend deve entregar o HTML montado já na primeira resposta aos robôs de busca, evitando páginas em branco dependentes de hidratação client-side pura.
* **Mapeamento rigoroso de URLs e Metadados:** toda rota antiga (`CategoryDisplay`, parâmetros de ID) precisa de mapeamento completo com redirecionamentos permanentes **`HTTP 301`** para as novas URLs amigáveis, mantendo *canonical tags*, metadados e dados estruturados (**Schema.org** para produto, preço, disponibilidade e avaliações).
* **O choque de realidade dessa etapa:** um único padrão de URL esquecido no redirect `301` ou uma variação no HTML renderizado pode derrubar o posicionamento orgânico conquistado durante anos, gerando cobrança imediata da diretoria comercial.

### 4.3. Estratégia Agressiva de Cache na Borda (*Edge Caching*)

Para eliminar a penalidade dos milhares de quilômetros entre o Brasil e os EUA sem precisar migrar bancos de dados globais de país no primeiro dia, a chave está na **CDN com pontos de presença locais**:

* **Cache de HTML dinâmico na borda:** páginas de catálogo e vitrine são cacheadas em servidores da CDN no Brasil, respondendo em dezenas de milissegundos sem acionar o servidor Java nos Estados Unidos a cada visita.
* **Invalidação orientada a eventos:** quando um preço muda ou o estoque zera no ERP, um evento dispara a limpeza seletiva do cache (*Cache Tag / Surrogate-Key Purge*) apenas daquela página de produto específica.
* **O choque de realidade dessa etapa:** cachear páginas com preço e disponibilidade é uma faca de dois gumes. Se o cache ficar desatualizado por minutos após uma mudança de preço ou esgotamento de item, o cliente vê um valor na vitrine e outro no carrinho, o que no Brasil gera risco jurídico imediato (Código de Defesa do Consumidor). Por isso, frequentemente separa-se o **HTML estático/cacheável** (fotos, descrição, especificações) de um micro-bloco dinâmico de **preço e estoque em tempo real** (via *Edge Side Includes* ou chamada leve de API).

### 4.4. Saneamento de Sessão, Cookies e Scripts de Terceiros

Resolver os erros `400 Bad Request` e a lentidão na tela exige higiene arquitetural e negociação entre áreas:

* **Domínios sem cookies (*Cookieless Domains*) para ativos estáticos:** servir imagens, fontes, CSS e bundles JS em um domínio dedicado que não recebe cookies de sessão evita que o navegador reenvie vários kilobytes de cabeçalhos inúteis em dezenas de requisições por página.
* **Enxugamento dos cookies de sessão:** armazenar estado pesado no servidor (ex: Redis/sessão distribuída) mantendo no navegador apenas um identificador opaco e curto impede o estouro de limites do WAF.
* **Isolamento de scripts via Web Workers / Tagging Server-Side:** mover ferramentas de análise, pixels e chats para execução em segundo plano (como *Web Workers* via ferramentas no estilo Partytown) ou para **Server-Side Tagging** libera a *main thread* do dispositivo do usuário.
* **O choque de realidade dessa etapa:** você não pode simplesmente deletar o script de marketing ou o gerenciador de consentimento LGPD por conta própria. É necessário provar com métricas (conversão, taxa de rejeição, Core Web Vitals) que mover o rastreamento para o lado do servidor ou adiar a execução preserva os dados de negócio enquanto recupera a velocidade.

---

## 5. Estratégia de Rollout: O Brasil como Laboratório Global

> 💡 **Como Grandes Multinacionais Resolvem Esse Dilema:**
> Em engenharia de software e gestão de produto corporativo, testar uma nova arquitetura primeiro em uma operação local recebe o nome de **Rollout Regionalizado (Piloto em Mercado Isolado)** combinado com **Arquitetura Multi-Tenant**.

Validar a modernização no Brasil antes de escalar para o ecossistema global traz vantagens estratégicas enormes, mas também esconde armadilhas arquiteturais se o código for mal desenhado desde o primeiro dia.

### 5.1. Por Que o Mercado Brasileiro é o Laboratório Ideal

* **Raio de explosão controlado (*Blast Radius*):** se ocorrer um erro crítico na nova vitrine durante a transição, o impacto financeiro e reputacional fica restrito a uma operação regional, preservando os mercados de maior volume global (como Estados Unidos ou Japão).
* **Teste de fogo fiscal e de meios de pagamento:** o Brasil possui um dos cenários tributários e financeiros mais exigentes do planeta, cálculo de ICMS e Substituição Tributária (ST), validação de CPF/CNPJ, Pix instantâneo, parcelamento sem juros em múltiplas adquirentes e antifraude rigoroso. Se a nova arquitetura suportar as regras brasileiras com fluidez, estará preparada para praticamente qualquer outro país.
* **Salto imediato de percepção de valor:** justamente porque o usuário brasileiro sofre mais com a latência até os servidores nos EUA, colocar cache de borda e frontend desacoplado no Brasil produz o maior ganho percentual de velocidade e conversão possível.

### 5.2. Como Estruturar o Piloto para Escalar Globalmente (Sem Virar "Puxadinho")

Para que a solução brasileira não vire código descartável quando a matriz decidir expandir para América Latina, Europa ou Ásia, o desenvolvedor precisa projetar a base pensando em escala desde o início:

1. **Núcleo Agnóstico e Extensível (*Core* vs. *Plugins Locais*):**
   O motor principal de e-commerce (exibição de catálogo, busca, composição de página, contratos de carrinho) deve ser único e global. Regras específicas de cada país, cálculo de impostos, validação de documentos (`CPF` vs. `SSN` vs. `VAT`) e gateways de pagamento, devem ficar isoladas atrás de interfaces e adaptadores plugáveis (veja [Arquitetura de Referência e Ports & Adapters](../003_arquitetura_de_referencia.md)).
2. **Camada BFF (*Backend for Frontend*) como Camada Anticorrupção (ACL):**
   Em vez de o novo frontend consumir diretamente as respostas verbosas e legadas do HCL Commerce ou do ERP, cria-se um **BFF** intermediário. Esse BFF traduz o dialeto do legado para contratos JSON limpos, versionados e padronizados. Quando outro país entrar na plataforma, o frontend permanece o mesmo; apenas os adaptadores do BFF se conectam às particularidades daquela região.
3. **Internacionalização (*i18n*) e Localização Nativas:**
   Desde o primeiro commit do piloto brasileiro, moedas, formatos de data, casas decimais, fuso horário e textos de interface precisam vir de configuração e dicionários de localização, nunca chumbados no código (*hardcoded* em português ou `R$`).
4. **Desdobramento em Ondas com *Feature Flags* e *Multi-Tenancy*:**
   Com uma única base de código atendendo múltiplos países (*multi-tenant* por região/loja), a expansão segue via deploy gradual (*Canary* / *Blue-Green*), ligando capacidades específicas por meio de **Feature Flags** (ex: `enable_pix`, `tax_engine_br`, `legacy_checkout_bridge`) sem criar forks de repositório por país.

```mermaid
flowchart TB
    subgraph "Camada Global Única (Multi-Tenant)"
        FE["Frontend Headless Global (i18n nativo + Feature Flags)"]
        BFF["Camada BFF / Anti-Corruption Layer"]
        FE --> BFF
    end

    subgraph "Plugins / Adaptadores Regionais"
        BR["Tenant BR: ICMS/ST, Pix, CPF, Frete Correios/Transportadora"]
        US["Tenant US: Sales Tax por Estado, SSN/ZIP, Gateways US"]
    end

    BFF --> BR
    BFF --> US
    BR --> HCL["Núcleo Legado / ERP Global (HCL Commerce)"]
    US --> HCL
```

### 5.3. O Maior Risco Oculto: Desenvolvimento em Paralelo (*Dual-Run*) e Deriva de Regras

O ponto onde muitos projetos regionais fracassam não é a tecnologia do novo frontend, mas a **governança durante a convivência de dois sistemas vivos**:

* Enquanto o time local constrói a nova vitrine desacoplada para o Brasil, o time global continua alterando o HCL Commerce legado, lançando campanhas sazonais, mudando regras de promoção, corrigindo brechas de segurança e alterando campos no ERP.
* Se não houver **contratos de API versionados**, **sincronização contínua de regras** e **governança clara entre matriz e filial**, o sistema novo corre o risco de nascer já desatualizado em relação ao negócio global (*feature drift*), obrigando a equipe a apagar incêndios em dois códigos ao mesmo tempo.

---

## 6. Checklist do Engenheiro: Da Crítica à Solução

Antes de julgar qualquer software lento ou propor uma "solução mágica", passe por este roteiro de pensamento de engenharia:

* [ ] **Separei sintoma de causa raiz?** *(A lentidão está na latência de rede/TTFB, no processamento do servidor legado, no bloqueio de thread por scripts ou no tamanho dos cookies?)*
* [ ] **Identifiquei os ativos que não podem quebrar?** *(O SEO atual gera receita orgânica? Quais URLs precisam de `301`? Quais integrações fiscais/ERP são inegociáveis?)*
* [ ] **Evitei o *Big Bang Rewrite*?** *(Consigo isolar primeiro as páginas de leitura/catálogo via *Strangler Fig* mantendo o checkout seguro enquanto migro por partes?)*
* [ ] **Garanti consistência onde o cache pode falhar?** *(Como preço e estoque são invalidados na CDN quando o ERP atualiza um item?)*
* [ ] **Pensei nas restrições organizacionais, não só nas técnicas?** *(Negociei com Marketing/Compliance o impacto dos scripts de terceiros e alinhei a governança com o time global?)*

---

### 🔗 Conexões com Outros Módulos do Guia
* [001, Engenharia de Requisitos](../001_engenharia_de_requisitos.md): como formalizar Requisitos Não-Funcionais (TTFB, disponibilidade, SEO) e Regras de Negócio (fiscais e transacionais) antes de propor mudanças.
* [002, Decisões Arquiteturais e ADRs](../002_decisoes_arquiteturais_e_adrs.md): como registrar *trade-offs* reais de infraestrutura e estratégias de *fallback*.
* [003, Arquitetura de Referência](../003_arquitetura_de_referencia.md): aplicação prática de Portas, Adaptadores e Camada Anticorrupção para isolar legados.
* [Desenvolvimento em Fatias Verticais](../boas-praticas/desenvolvimento-em-fatias-verticais.md): como entregar valor incremental em produção sem cair em reescritas intermináveis.
