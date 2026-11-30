# 🛡️ IDOR (Insecure Direct Object Reference) e BOLA

> [!WARNING]
> **Classificação Crítica (OWASP):**  
> O **IDOR** (*Referência Direta Insegura a Objetos*) integra o topo do **OWASP Top 10** na categoria **A01:2021 – Broken Access Control** (Controle de Acesso Quebrado) e aparece como **API1:2023 – Broken Object Level Authorization (BOLA)** no *OWASP API Security Top 10*.

O IDOR ocorre quando uma aplicação aceita um identificador fornecido pelo cliente (ID numérico, UUID, nome de arquivo ou chave de registro) para acessar ou modificar um objeto no servidor **sem verificar se o usuário autenticado tem permissão sobre aquele recurso específico**.

---

## 📋 Índice

1. [Como Funciona na Prática](#1-como-funciona-na-prática)
2. [Principais Tipos de Impacto](#2-principais-tipos-de-impacto)
3. [Onde a Falha Costuma Aparecer](#3-onde-a-falha-costuma-aparecer)
4. [Código Vulnerável vs. Código Seguro](#4-código-vulnerável-vs-código-seguro)
5. [Estratégias de Prevenção em Profundidade](#5-estratégias-de-prevenção-em-profundidade)
6. [Checklist de Auditoria e Testes](#6-checklist-de-auditoria-e-testes)

---

## 1. Como Funciona na Prática

Imagine que você faz login em uma loja virtual e acessa os detalhes do seu pedido pelo endereço:

```text
https://lojaexemplo.com/pedidos/1045
```

Se o backend apenas lê o parâmetro `1045` da URL e busca no banco sem validar quem é o dono do pedido, basta o atacante alterar o número na URL para:

```text
https://lojaexemplo.com/pedidos/1046
```

Ao pressionar Enter, o servidor devolve os dados pessoais, endereço e itens da compra de **outro cliente**.

```mermaid
sequenceDiagram
    autonumber
    actor Atacante as 👤 Atacante (Logado como User A, id=10)
    participant API as 🌐 Backend / API
    participant DB as 🗄️ Banco de Dados

    Note over Atacante,DB: ❌ Fluxo Vulnerável (Sem validação de posse)
    Atacante->>API: GET /api/pedidos/1046 (Token do User A)
    API->>DB: SELECT * FROM pedidos WHERE id = 1046
    DB-->>API: Pedido #1046 (pertence ao User B, id=25)
    API-->>Atacante: 200 OK (Vaza dados do User B)

    Note over Atacante,DB: ✅ Fluxo Seguro (Escopo por sujeito autenticado)
    Atacante->>API: GET /api/pedidos/1046 (Token do User A)
    API->>DB: SELECT * FROM pedidos WHERE id = 1046 AND cliente_id = 10
    DB-->>API: Nenhum registro encontrado
    API-->>Atacante: 404 Not Found (Não confirma nem vaza o recurso)
```

---

## 2. Principais Tipos de Impacto

* **Movimentação Horizontal:** um usuário comum acessa, edita ou exclui dados pertencentes a outro usuário do mesmo nível de privilégio (ex.: ver faturas, mensagens, endereços ou cancelar pedidos de terceiros).
* **Escalação Vertical de Privilégios:** um usuário comum manipula um identificador para atingir funções ou registros administrativos (ex.: trocar `perfil_id=2` para `perfil_id=1` no cadastro ou acessar um relatório interno de auditoria).
* **Vazamento *Cross-Tenant* (Sistemas SaaS Multitenant):** quando a aplicação filtra apenas por `id` e esquece de restringir pelo `tenant_id` da sessão, permitindo que uma empresa leia dados financeiros ou clientes de outra empresa hospedada no mesmo banco.
* **Exposição de Arquivos Estáticos e Documentos:** URLs previsíveis para PDFs, notas fiscais ou exportações (ex.: `/storage/faturas/fatura_1046.pdf`), permitindo raspagem em massa (*scraping*) por simples iteração numérica.

---

## 3. Onde a Falha Costuma Aparecer

| Superfície | Exemplo Típico de Ataque | Por que acontece? |
| :--- | :--- | :--- |
| **Parâmetros de URL / Query** | `GET /api/faturas/1046` ou `?conta_id=88` | O roteador injeta o ID direto na consulta sem checar propriedade. |
| **Corpo da Requisição (JSON/Form)** | `POST /api/transferencias` com `{"conta_origem_id": 99}` | O backend confia no `user_id` ou `conta_id` enviado no JSON em vez de extrair da sessão/JWT. |
| **Operações em Lote / GraphQL** | `{"ids": [1045, 1046, 1047]}` | A API valida permissão apenas no primeiro item ou no endpoint raiz, mas não em cada objeto retornado. |
| **Cabeçalhos e Cookies** | Cookie `user_id=10` ou header `X-Account-Id: 99` | Identificadores de sessão armazenados sem assinatura criptográfica (HMAC) ou usados diretamente como autorização. |

---

## 4. Código Vulnerável vs. Código Seguro

### 4.1. Na Camada de Persistência (SQL / Repositório)

```php
<?php
// ❌ VULNERÁVEL: busca apenas pelo ID enviado pelo cliente
$pedido = $pdo->prepare('SELECT * FROM pedidos WHERE id = :id');
$pedido->execute(['id' => $request->getParam('id')]);
```

```php
<?php
// ✅ SEGURO: o ID do usuário autenticado vem da sessão/JWT validado no servidor
$usuarioId = $authContext->usuarioId(); // Nunca de $_GET / $_POST / JSON!

$stmt = $pdo->prepare(
    'SELECT * FROM pedidos WHERE id = :id AND cliente_id = :cliente_id AND tenant_id = :tenant_id'
);
$stmt->execute([
    'id'         => $request->getParam('id'),
    'cliente_id' => $usuarioId,
    'tenant_id'  => $authContext->tenantId(),
]);
```

### 4.2. Na Camada de Aplicação (UseCase / Policy)

Quando administradores ou operadores também precisam acessar o recurso, a regra de posse ou papel (*RBAC/ABAC*) deve ficar explícita no **Caso de Uso**:

```php
<?php
// ✅ SEGURO: verificação explícita de autorização antes de retornar ou mutar
$pedido = $this->pedidoRepository->buscarPorId($pedidoId, $authContext->tenantId());

if ($pedido === null) {
    throw new RecursoNaoEncontradoException('Pedido não encontrado.');
}

if (!$pedido->pertenceAoCliente($authContext->usuarioId()) && !$authContext->ehAdmin()) {
    // Retornar 404 (ou 403 conforme política da API) após checagem no servidor
    throw new RecursoNaoEncontradoException('Pedido não encontrado.');
}
```

> [!NOTE]
> Em rotas administrativas, não confie em URLs escondidas como única proteção, combine a checagem de autorização no backend com as demais camadas descritas em [ofuscamento-rotas-admin.md](./ofuscamento-rotas-admin.md).

---

## 5. Estratégias de Prevenção em Profundidade

1. **Valide autorização no servidor em todo endpoint (regra inegociável):** nunca confie em campos ocultos de formulário, `user_id` no JSON ou verificações feitas apenas no frontend. Sempre derive o sujeito autenticado a partir do token/sessão validado no servidor.
2. **Aplique escopo de dono/tenant diretamente no repositório:** exija `tenant_id` e/ou `owner_id` na assinatura dos métodos de consulta (`buscarPorId($id, $tenantId)`), tornando estruturalmente difícil escrever uma query desprotegida.
3. **Retorne `404 Not Found` quando apropriado para evitar enumeração:** devolver `403 Forbidden` para IDs de terceiros confirma ao atacante que o registro `1046` existe; devolver `404` para recursos privados fora do escopo do usuário reduz o vazamento de informação.
4. **Use UUIDv4 / ULID como camada complementar (nunca isolada):** trocar IDs sequenciais (`1045`, `1046`) por UUIDs dificulta a enumeração por força bruta, mas **não corrige IDOR**, se o UUID vazar em logs, URLs compartilhadas ou listagens, um endpoint sem checagem de posse continua vulnerável.
5. **Proteja downloads e arquivos com rotas autenticadas:** em vez de servir `/uploads/fatura_1046.pdf` direto pelo Nginx, entregue o arquivo via endpoint autenticado (ou *presigned URL* de curta duração gerada após checar a posse).
6. **Referências indiretas por sessão (quando necessário):** em fluxos específicos, exponha índices temporários vinculados à sessão do usuário (ex.: `item_1`, `item_2`) mapeados no servidor para os IDs reais do banco.

---

## 6. Checklist de Auditoria e Testes

Antes de aprovar um Pull Request que manipule recursos por ID:

- [ ] **Origem da identidade:** o ID do usuário/tenant logado vem exclusivamente da sessão ou JWT validado (nunca do corpo JSON, query string ou header customizado)?
- [ ] **Cobertura de todos os verbos HTTP:** a verificação de posse existe não só no `GET`, mas também em `PUT`, `PATCH`, `DELETE` e ações de estado (ex.: `/pedidos/{id}/cancelar`)?
- [ ] **Operações em lote e relacionamentos:** ao adicionar um `cupom_id`, `endereco_id` ou `arquivo_id` a um pedido, o sistema verifica se esse item filho também pertence ao usuário/tenant?
- [ ] **Teste negativo automatizado:** existe ao menos um teste garantindo que `UsuarioB` tentando ler, alterar ou excluir um recurso de `UsuarioA` recebe `403`/`404` sem alterar o banco?
- [ ] **Sem enumeração de IDs sensíveis:** os endpoints públicos/autenticados usam UUID/ULID ou impedem enumeração previsível quando expostos externamente?
