# 🛠️ IA como Criadora de Ferramentas: Economizando Tokens com Scripts Determinísticos

> [!TIP]
> **Ideia central:** Em vez de pagar em tokens para que um agente de IA execute trabalho braçal arquivo por arquivo, **use a IA uma única vez para construir a ferramenta** (em Bash + Python) que resolve o problema de forma determinística, instantânea e reutilizável em qualquer projeto.

---

## 📋 Índice

1. [O Problema Real: Trabalho Repetitivo vs. Uso Inteligente de Tokens](#1-o-problema-real-trabalho-repetitivo-vs-uso-inteligente-de-tokens)
2. [Estudo de Caso: Conversor Universal de Links em Markdown](#2-estudo-de-caso-conversor-universal-de-links-em-markdown)
   - [2.1. Por que Bash + Python supera `sed` puro?](#21-por-que-bash--python-supera-sed-puro)
   - [2.2. Requisitos Mínimos de uma Boa Ferramenta Gerada por IA](#22-requisitos-mínimos-de-uma-boa-ferramenta-gerada-por-ia)
3. [Comparativo de Eficiência (ROI em Tokens e Confiabilidade)](#3-comparativo-de-eficiência-roi-em-tokens-e-confiabilidade)
4. [Montando sua Biblioteca de Automação (`scripts/`)](#4-montando-sua-biblioteca-de-automação-scripts)
5. [Método Prático: Como Transformar Uma Demanda Repetitiva em Ferramenta](#5-método-prático-como-transformar-uma-demanda-repetitiva-em-ferramenta)
6. [Leituras Complementares](#6-leituras-complementares)

---

## 1. O Problema Real: Trabalho Repetitivo vs. Uso Inteligente de Tokens

Recentemente, surgiu uma necessidade prática em um repositório com dezenas de documentos Markdown: diversos links internos haviam sido escritos com **caminhos ancorados na raiz** (`/docs/...`, `/crates/...`) ou **URIs locais** (`file:///...`). Eles funcionavam no editor Linux local, mas **quebravam** a navegabilidade ao publicar no **GitHub / Forgejo** ou ao clonar o projeto em **Windows**.

A abordagem mais cômoda seria abrir o chat e pedir:

> *"IA, percorra todos os `.md` do repositório e reescreva os links usando `../`, `../../`, `../../../` conforme a pasta de cada arquivo."*

Essa escolha custaria caro em **três frentes**:
1. **Desperdício brutal de tokens:** A IA precisaria ler dezenas de arquivos inteiros na entrada e reemitir centenas de linhas modificadas na saída (onde cada token gerado custa muito mais caro).
2. **Risco probabilístico:** Um LLM é estocástico; em 150+ links espalhados por 30 arquivos, basta errar um `../` ou alterar um link dentro de um bloco de exemplo para introduzir regressão silenciosa.
3. **Zero reutilização:** Na semana seguinte, ao adicionar novos documentos ou abrir outro repositório, você teria que gastar a mesma cota de tokens tudo de novo.

```mermaid
flowchart LR
    subgraph Manual ["❌ Abordagem Braçal (Gasto Recorrente)"]
        M1["Prompt para editar 30+ arquivos .md"] --> M2["Leitura + Reescrita massiva em tokens"]
        M2 --> M3["Risco de erro de contagem ../"]
        M3 --> M4["Descartável: precisa pagar de novo amanhã"]
    end

    subgraph Toolmaker ["✅ Abordagem Criadora de Ferramentas (Investimento Único)"]
        T1["Você define os passos e casos de borda"] --> T2["IA gera script CLI (.sh + .py) + testes"]
        T2 --> T3["Execução local determinística em ms (0 tokens)"]
        T3 --> T4["Reutilizável em qualquer SO e pipeline CI/CD"]
    end
```

---

## 2. Estudo de Caso: Conversor Universal de Links em Markdown

Em vez de mandar o agente editar arquivo por arquivo, a estratégia inteligente foi **estruturar o algoritmo mentalmente** e pedir à IA apenas a implementação da ferramenta: um script reutilizável que recebe um arquivo ou pasta, percorre os documentos Markdown recursivamente, calcula os níveis de diretório de cada arquivo e converte os links para **caminhos relativos POSIX** (`../`, `./`), compatíveis com Linux, macOS, Windows, GitHub e Forgejo.

### 2.1. Por que Bash + Python supera `sed` puro?

Embora `find` + `sed` resolva substituições estáticas simples, calcular profundidade dinâmica de diretórios e proteger o contexto sintático do Markdown exige lógica estruturada:

| Desafio Técnico | `sed` Puro (Frágil) | Wrapper `.sh` + Motor Python 3 (Robusto) |
| :--- | :--- | :--- |
| **Profundidade variável (`../` vs `../../../`)** | Difícil calcular dinamicamente por arquivo | `os.path.relpath(destino, pasta_do_arquivo)` resolve em 1 linha |
| **Portabilidade de separadores** | Depende de regex escapada | Normaliza sempre para `/` (POSIX), válido até no Windows |
| **Blocos de código (` ``` ` / ` ```` `) e `` `inline` ``** | Altera exemplos didáticos por acidente | Ignora trechos protegidos antes de substituir |
| **Links externos (`https://`) e âncoras (`#L10`)** | Alto risco de corromper URLs | Separa `#âncora`, preserva `https://` e `file://` externos ao repo |
| **Simulação segura antes de gravar** | Exige gambiarras manuais | Suporte nativo a `--dry-run` (`-n`), `--verbose` e `--strict` no CI |

### 2.2. Requisitos Mínimos de uma Boa Ferramenta Gerada por IA

Sempre que pedir a um agente que crie um utilitário de linha de comando, exija estes quatro pilares de produção:

1. **Interface amigável (`--help` e alvo flexível):** Aceitar tanto um único arquivo quanto uma pasta inteira (`./scripts/devops/convert-relative-path.sh docs/`).
2. **Modo de simulação (`--dry-run`):** Permitir inspecionar o relatório antes de alterar arquivos no repositório.
3. **Auditoria de integridade (`--strict`):** Falhar com código de saída `1` se algum link apontar para um destino inexistente, transformando o utilitário em um *gate* automático de CI/CD.
4. **Testes unitários junto com o script:** Garantir (`unittest` / `pytest`) que âncoras, blocos de código e casos extremos continuem funcionando após futuras melhorias.

```bash
# 1. Simular a conversão em toda uma pasta antes de aplicar
./scripts/devops/convert-relative-path.sh docs/business/use-cases/ --dry-run --verbose

# 2. Aplicar conversão definitiva apenas nos documentos desejados
./scripts/devops/convert-relative-path.sh docs/architecture/deployment/deploy-122.md

# 3. Validar em pipeline CI se restou algum link quebrado
./scripts/devops/convert-relative-path.sh docs/ --dry-run --strict
```

---

## 3. Comparativo de Eficiência (ROI em Tokens e Confiabilidade)

| Critério | Pedir à IA para Executar a Tarefa | Pedir à IA para Criar a Ferramenta |
| :--- | :--- | :--- |
| **Consumo de tokens** | Alto e linear ao número de arquivos | **Baixo e fixo** (pago uma única vez na criação) |
| **Velocidade de execução** | Dezenas de segundos ou minutos de *inference* | **Milissegundos** em CPU local |
| **Consistência** | Probabilística (pode variar entre execuções) | **100% determinística** e verificada por testes |
| **Reuso em outros projetos** | Nulo | **Total** (basta copiar ou versionar em `scripts/`) |
| **Foco do modelo de IA** | Desperdiçado em trabalho mecânico | **Livre para arquitetura, modelagem e bugs complexos** |

> [!IMPORTANT]
> **Regra de ouro de alocação cognitiva:** Reserve a janela de contexto e os modelos mais capazes para decisões arquiteturais, revisão crítica de código, segurança e modelagem de domínio, nunca para *find-and-replace* em lote.

---

## 4. Montando sua Biblioteca de Automação (`scripts/`)

Com o tempo, essa prática forma um **arsenal próprio de ferramentas de engenharia** em `.sh` e Python (muitas delas criadas em minutos com apoio da IA e versionadas no projeto):

* **Conversão universal de links Markdown:** Normalização de caminhos relativos com verificação estrita de destinos.
* **Renderização em lote de diagramas:** Conversão automática de fontes `.puml` (PlantUML) e `.mmd` (Mermaid) para `.svg` e `.pdf` sempre que um diagrama muda.
* **Extratores e índices de documentação:** Scripts que leem títulos H1 e metadados para montar sumários e catálogos automaticamente.
* **Parsers de logs e geradores de relatórios:** Consolidação de logs de build, testes ou servidores em relatórios Markdown/HTML padronizados, evitando colar megabytes de logs crus no prompt.
* **Suítes de testes automatizados (Malha Fechada):** Testes unitários, cenários BDD (Gherkin) e testes E2E (Playwright) criados com apoio da IA e executados localmente em segundos sem consumir um único token adicional a cada rodada.

---

## 5. Método Prático: Como Transformar Uma Demanda Repetitiva em Ferramenta

Na próxima vez em que estiver prestes a pedir uma tarefa mecânica repetitiva a um agente, aplique este roteiro de 4 passos:

1. **Reconheça o padrão mecânico:** A regra da tarefa pode ser descrita de forma objetiva (caminhos, regex, AST, planilhas, JSON/YAML, logs)? Se sim, cabe um script.
2. **Desenhe o algoritmo antes do prompt:** Liste os passos esperados, formatos aceitos e casos que **não** devem ser alterados (ex.: blocos de código, links externos).
3. **Peça a ferramenta + testes (não o trabalho manual):** Solicite wrapper `.sh` + script Python sem dependências externas + modo `--dry-run` + `unittest`.
4. **Cataloge e evolua:** Salve o utilitário na sua pasta `scripts/` e, quando surgir um novo caso de borda, atualize o script em vez de voltar ao trabalho manual.

---

## 6. Leituras Complementares

Para aprofundar outras técnicas de uso inteligente de agentes de IA com alto retorno técnico e mínimo desperdício de contexto:

* **[Engenharia de Contexto com Linguagens Densas](./dica-economizar-tokens.md):** Como usar PlantUML, Mermaid, Gherkin, YAML, OpenAPI e ADRs para substituir prosa prolixa e elevar a precisão dos modelos.
* **[Implementação em Fatia Vertical (VSA: *Vertical Slice Architecture*)](../011_implementacao_fatia_vertical.md):** Como entregar funcionalidades completas de ponta a ponta sem gerar código anêmico em massa.
* **[Orquestração e Economia na Família Gemini 4](./Gemini-family.md):** Quando acionar modelos rápidos vs. modelos de raciocínio profundo conforme a complexidade da tarefa.
