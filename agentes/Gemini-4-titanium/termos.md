# Divulgação Controlada, Embargos e Ética em Pré-Lançamentos de Tecnologia
### *Glossário Prático de Contratos (NDA e Trusted Tester), Embargo Escalonado e Estratégias de Divulgação Coordenada*

---

> [!NOTE]
> **Propósito deste Guia:**
> Este documento sistematiza os termos jurídicos, editoriais e estratégicos utilizados em **programas de acesso antecipado**, **testes fechados (*Trusted Tester*)** e **lançamentos escalonados** na indústria de tecnologia. O objetivo é capacitar desenvolvedores, educadores e criadores de conteúdo técnico a comunicar novidades com pioneirismo e clareza **sem violar confidencialidade, propriedade intelectual ou acordos de embargo**.
>
> Para a base jurídica geral de propriedade intelectual e *Fair Use* adotada neste repositório, consulte também o [disclaimer.md](../../disclaimer.md).

---

## 🧭 Sumário Executivo

1. [O Que é Embargo (*Press Embargo*) e Como Funciona](#1-o-que-é-embargo-press-embargo-e-como-funciona)
2. [Divulgação Controlada e Embargo Escalonado (*Tiered Embargo*)](#2-divulgação-controlada-e-embargo-escalonado-tiered-embargo)
3. [Anatomia das Exceções em Contratos de Acesso Antecipado (NDA)](#3-anatomia-das-exceções-em-contratos-de-acesso-antecipado-nda)
4. [Ética Editorial, Exclusividade Negociada e Matriz Zona Verde vs. Zona Vermelha](#4-ética-editorial-exclusividade-negociada-e-matriz-zona-verde-vs-zona-vermelha)
5. [Estudo de Caso: Do Codinome ao Lançamento Comercial por Ondas](#5-estudo-de-caso-do-codinome-ao-lançamento-comercial-por-ondas)
6. [Checklist Pré-Publicação para Criadores e Engenheiros](#6-checklist-pré-publicação-para-criadores-e-engenheiros)
7. [Referências e Documentos Relacionados](#7-referências-e-documentos-relacionados)

---

## 1. O Que é Embargo (*Press Embargo*) e Como Funciona

Um **embargo** (*press embargo*) é um acordo de confidencialidade temporária com **data e hora marcadas** para que determinada informação possa ser tornada pública. Ele não impede a publicação definitivamente; ele sincroniza o momento em que todas as partes autorizadas liberam o conteúdo.

### 1.1. Mecânica do Embargo
* **Acesso antecipado (*Early Access*):** empresas, institutos de pesquisa ou órgãos públicos enviam materiais, protótipos ou documentação antes do anúncio oficial para que jornalistas, analistas e testadores tenham tempo hábil de estudar o tema e preparar conteúdos aprofundados.
* **Proibição temporária:** ao aceitar o material, o destinatário compromete-se a não publicar, comentar ou vazar qualquer detalhe antes do horário estipulado (geralmente especificado com fuso horário exato, como UTC ou BRT).
* **Quebra de embargo (*Embargo Break*):** divulgar informações antes do prazo combinado rompe a relação de confiança com a fonte, podendo acarretar exclusão permanente de futuros envios antecipados e, quando atrelado a contrato formal (NDA), responsabilização jurídica.

### 1.2. Exemplos Clássicos por Setor
* **Tecnologia e jogos:** análises (*reviews*) de novos smartphones, placas de vídeo, modelos de IA ou consoles entregues dias antes da abertura de vendas.
* **Ciência e mercado financeiro:** artigos revisados por pares e balanços trimestrais enviados à imprensa especializada horas antes da abertura das bolsas ou da coletiva oficial.
* **Setor público:** discursos e relatórios econômicos entregues previamente às redações para cobertura precisa no instante do pronunciamento.

```mermaid
flowchart LR
    A["1. Convite e NDA\n(Acesso Fechado)"] --> B["2. Fase Teaser / Preview\n(Apenas Zona Verde Liberada)"]
    B --> C["3. Levantamento do Embargo\n(Embargo Lift / Data e Hora)"]
    C --> D["4. Cobertura Completa\n(Reviews, Benchmarks e Arquitetura)"]
    D --> E["5. General Availability\n(Lançamento Comercial Aberto)"]
```

---

## 2. Divulgação Controlada e Embargo Escalonado (*Tiered Embargo*)

Quando um acordo libera **apenas detalhes parciais** (como a existência da iniciativa, seu público-alvo ou um nome provisório) enquanto mantém arquitetura, desempenho e cronograma sob sigilo, utiliza-se o modelo de **embargo escalonado** (*tiered embargo* ou *phased embargo*) ou **divulgação controlada** (*controlled disclosure*).

### Glossário Operacional de Comunicação e Imprensa

| Termo | Tradução / Equivalente | O Que Significa na Prática |
| :--- | :--- | :--- |
| **Tiered / Phased Embargo** | Embargo escalonado | O acordo define datas e níveis diferentes por categoria de informação. Ex.: hoje libera-se o conceito e o público-alvo; detalhes técnicos e métricas só caem semanas depois. |
| **Teaser / Authorized Preview** | Anúncio *teaser* / Prévia autorizada | Exceção controlada que permite comentar o básico para aquecer o mercado e gerar curiosidade sem expor o produto final. |
| **Working Title / Codename** | Nome de trabalho / Codinome | Identificador provisório usado em desenvolvimento. Sinaliza explicitamente que o nome comercial definitivo ainda pode mudar até o lançamento. |
| **On the record vs. Under embargo** | Público vs. Sob embargo | Separação explícita no mesmo briefing entre trechos já liberados para citação (*on the record*) e trechos ainda travados (*under embargo*). |
| **Cleared for immediate release** | Liberado para divulgação imediata | Cláusula objetiva que lista os tópicos isentos de espera, em contraste direto com itens marcados como *"Embargoed until..."*. |
| **Coverage Guidelines** | Guia de cobertura | Roteiro prático (muito comum em tecnologia e games) detalhando o que pode ser abordado na prévia (*preview*) e o que fica restrito à análise completa (*review*). |

---

## 3. Anatomia das Exceções em Contratos de Acesso Antecipado (NDA)

Em contratos corporativos de tecnologia e programas fechados de validação, como *Trusted Tester Programs* ou acordos de confidencialidade (**NDA**, *Non-Disclosure Agreement*) com ressalvas, a autorização para mencionar publicamente um codinome ou perfil de público-alvo é redigida como uma **exceção de divulgação limitada** (*Limited Disclosure Exception* ou *Permitted Disclosures*).

### 3.1. Os Quatro Pilares da Cláusula de Exceção

1. **Informações Permitidas (*Permitted Disclosures*):** o contrato enumera de forma taxativa os únicos fatos que saem do sigilo (por exemplo, a existência de um projeto sob determinado codinome e o perfil geral do público-alvo). Tudo o que não estiver listado continua protegido.
2. **Ressalva de Nome Provisório (*Subject to Change*):** documentos corporativos costumam exigir que qualquer menção a um título em desenvolvimento deixe claro que se trata de codinome ou nome preliminar, sujeito a alteração antes da disponibilidade comercial.
3. **Escopo de Confidencialidade (*Scope of Confidentiality*):** todo o restante, arquitetura interna, *benchmarks*, capturas de tela, limitações, custos de operação ou falhas descobertas, permanece estritamente classificado como *Confidential Information* até o fim do embargo ou por prazo indeterminado.
4. **Direito de Revisão Prévia (*Pre-publication Review*):** em programas restritos a especialistas e profissionais certificados, o acordo pode exigir que artigos, aulas ou postagens passem por validação prévia da equipe gestora para assegurar que os limites da exceção não foram ultrapassados.

### 3.2. Boas Práticas ao Comentar um Projeto em Fase Fechada

* **Não extrapole o público-alvo:** se a exceção permite citar o perfil geral dos participantes (ex.: profissionais certificados ou operadores experientes), evite revelar critérios internos de seleção, volume de convidados ou detalhes operacionais do programa.
* **Explicite o status experimental:** empregue expressões como *"projeto em fase de testes"*, *"acesso antecipado"* ou *"codinome provisório"* ao citar o título, evitando apresentá-lo como produto final já lançado no mercado.
* **Separe o fato público da experiência de uso:** nunca misture informações liberadas na exceção com impressões pessoais de uso (velocidade, precisão, comportamento de interface ou recursos específicos) enquanto o embargo técnico estiver ativo.

---

## 4. Ética Editorial, Exclusividade Negociada e Matriz Zona Verde vs. Zona Vermelha

> [!TIP]
> **O Equilíbrio da Divulgação Coordenada (*Coordinated Rollout*):**
> Quando criadores, educadores ou jornalistas alinham limites com o fornecedor antes de publicar, estabelece-se uma relação de ganha-ganha: o comunicador conquista **pioneirismo com informação verificada**, e a equipe de produto obtém **engajamento orgânico seguro** sem comprometer sua estratégia de lançamento.

### 4.1. Mapeando a Fronteira: Zona Verde vs. Zona Vermelha

Antes de redigir um artigo, gravar um vídeo ou publicar uma aula sobre qualquer iniciativa em pré-lançamento, recomenda-se classificar cada dado em duas colunas objetivas:

| Zona Verde *(Liberado / On the Record)* | Zona Vermelha *(Restrito / Under Embargo)* |
| :--- | :--- |
| Existência geral do projeto ou iniciativa (se autorizado) | Arquitetura interna, pesos, parâmetros e infraestrutura |
| Nome provisório / codinome com ressalva *subject to change* | Capturas de tela, vídeos da interface e *prompts* internos |
| Proposta de valor e problema que o projeto busca resolver | *Benchmarks*, métricas de latência e comparações de desempenho |
| Perfil geral do público-alvo contemplado | Bugs, falhas de versão beta e limitações não publicadas |
| Contexto educacional ou conceitual alinhado ao guia de cobertura | Datas exatas de lançamento, preços e critérios internos de seleção |

### 4.2. Protocolo Prático para Manter a Confiança

1. **Confirme o escopo por escrito:** antes de publicar, valide com a fonte exatamente o que está na Zona Verde e na Zona Vermelha.
2. **Use a transparência a seu favor:** informe à audiência que se trata de uma prévia autorizada ou de um projeto em amadurecimento. Isso protege a credibilidade do autor caso nomes ou escopos mudem até a versão final.
3. **Submeta trechos sensíveis quando houver dúvida:** encaminhar apenas o parágrafo específico para checagem rápida evita ruídos jurídicos e consolida reputação profissional.
4. **Foque no impacto, não no segredo:** para despertar interesse legítimo sem expor detalhes protegidos, explore a dor real do mercado que a solução endereça e o perfil de quem se beneficia dela.

### 4.3. Benefícios Bilaterais do Alinhamento
* **Para quem comunica (*Pioneirismo seguro*):** publica primeiro com respaldo oficial e preserva o acesso a futuros programas fechados.
* **Para quem desenvolve (*Termômetro de mercado*):** reações e perguntas técnicas da comunidade funcionam como validação prévia de posicionamento antes do lançamento geral (*hype* controlado).

---

## 5. Estudo de Caso: Do Codinome ao Lançamento Comercial por Ondas

A lógica de divulgação escalonada aparece com clareza na evolução recente de nomenclaturas de modelos de IA, onde se observa a transição de sufixos funcionais (como *Flash* e *Pro* em gerações anteriores) para famílias estruturadas por **elementos químicos**, como **Hydrogen**, **Neon**, **Carbon** e o legado **Argon** (detalhados em [Gemini-family.md](../Gemini-family.md)).

### 5.1. Evolução de Nomenclatura e Liberação Gradual
* **Substituição funcional com clareza de papel:** o **Gemini 4 Hydrogen** assumiu o espaço de modelo ágil e econômico de uso diário (antes ocupado pela linha *Flash*), otimizado para velocidade e fluxos rotineiros com agentes.
* **Abertura progressiva de modelos de fronteira:** modelos de alta capacidade voltados à engenharia complexa e cibersegurança (como o **Gemini 4 Carbon**, associado inicialmente a programas controlados de defesa cibernética) costumam passar primeiro por ambientes de validação rigorosa antes da liberação ampliada para desenvolvedores, planos **Google AI Pro/Ultra** e ecossistemas como o **Google Antigravity**.
* **Papel estratégico de codinomes em pré-lançamento:** em cenários hipotéticos ou programas fechados, adotar um elemento químico como codinome de trabalho, por exemplo, **Titanium** (metáfora de alta resistência estrutural aliada à leveza, explorada conceitualmente em [Gemini-4-Titanium.md](./Gemini-4-Titanium.md) e [identidade-visual.md](./identidade-visual.md)), permite alinhar expectativas com especialistas que já operam agentes em produção antes da definição de um nome comercial definitivo.

### 5.2. Por Que Essa Estratégia Funciona na Indústria
1. **Segmentação por maturidade técnica:** restringir a fase inicial a operadores experientes gera *feedbacks* profundos sobre orquestração de agentes, segurança e confiabilidade antes da escala comercial.
2. **Continuidade cognitiva de marca:** ao preservar a metáfora da tabela periódica ou de famílias temáticas, a comunidade compreende intuitivamente onde o futuro integrante se posiciona, entre leveza/velocidade (**Hydrogen**), equilíbrio (**Neon**) e fronteira pesada (**Carbon**), mesmo enquanto o título ainda é provisório.

---

## 6. Checklist Pré-Publicação para Criadores e Engenheiros

Antes de publicar qualquer texto, aula, vídeo ou postagem em rede social sobre um projeto em acesso antecipado, confirme os cinco pontos abaixo:

* [ ] **Verificação de Acordo:** li as cláusulas de *Permitted Disclosures* e *Coverage Guidelines* aplicáveis ao programa?
* [ ] **Separação de Zonas:** todo o rascunho permanece estritamente dentro da **Zona Verde**, sem vazamento de métricas, telas ou falhas da **Zona Vermelha**?
* [ ] **Ressalva de Status:** deixei explícito para o leitor quando um nome é provisório (*codename / subject to change*) ou quando se trata de exercício conceitual/fase de testes?
* [ ] **Separação entre Fato e Opinião de Uso:** evitei misturar fatos públicos permitidos com impressões subjetivas de performance obtidas sob sigilo?
* [ ] **Validação em Caso de Dúvida:** submeti eventuais trechos limítrofes para revisão prévia antes de apertar "Publicar"?

---

## 7. Referências e Documentos Relacionados

* **Documentação Oficial de Modelos:** [Google DeepMind, Gemini Models](https://deepmind.google/models/gemini/)
* **Guia da Família Ativa:** [Gemini-family.md](../Gemini-family.md)
* **Ensaios Conceituais Relacionados:** [Gemini-4-Titanium.md](./Gemini-4-Titanium.md) e [identidade-visual.md](./identidade-visual.md)
* **Conformidade e Fair Use do Repositório:** [disclaimer.md](../../disclaimer.md)
