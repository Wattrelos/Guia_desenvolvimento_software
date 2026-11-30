# 🛡️ Guia Prático de Security Rules no Cloudflare (Plano Free)

> [!TIP]
> **Onde configurar no painel atual da Cloudflare:**  
> Acesse seu domínio no dashboard e vá em **Security > Security rules** (menu que unificou os antigos *WAF > Custom rules* e *Rate limiting rules*).  
> No **plano gratuito (Free)**, você tem direito a **5 Custom Rules** e **1 Rate Limiting Rule**, avaliadas **de cima para baixo**.

---

## 📋 Índice

1. [Pré-requisitos Antes de Criar Regras](#1-pré-requisitos-antes-de-criar-regras)
2. [Ordem Recomendada das Regras (Visão Geral)](#2-ordem-recomendada-das-regras-visão-geral)
3. [Custom Rules (5 Regras Disponíveis no Plano Free)](#3-custom-rules-5-regras-disponíveis-no-plano-free)
   - [Regra 1: Allowlist Temporária / IP de Testes (`Skip`)](#regra-1-allowlist-temporária--ip-de-testes-skip)
   - [Regra 2: Bloquear Varreduras, Credenciais e Scanners de CMS (`Block`)](#regra-2-bloquear-varreduras-credenciais-e-scanners-de-cms-block)
   - [Regra 3: Desafiar Tráfego Estrangeiro sem Afetar Bots Oficiais e `.well-known` (`Managed Challenge`)](#regra-3-desafiar-tráfego-estrangeiro-sem-afetar-bots-oficiais-e-well-known-managed-challenge)
   - [Regra 4 (Opcional): Blindar Subdomínios Internos (`Block`)](#regra-4-opcional-blindar-subdomínios-internos-block)
4. [Rate Limiting Rule (1 Regra Gratuita): Protegendo `POST /api/auth`](#4-rate-limiting-rule-1-regra-gratuita-protegendo-post-apiauth)
5. [Correções Aplicadas em Relação ao Rascunho Anterior](#5-correções-aplicadas-em-relação-ao-rascunho-anterior)
6. [Checklist de Validação Após o Deploy](#6-checklist-de-validação-após-o-deploy)

---

## 1. Pré-requisitos Antes de Criar Regras

1. **Proxy laranja ativo (`Proxied`):** em **DNS > Records**, os registros `A`, `AAAA` ou `CNAME` protegidos precisam estar com a nuvem laranja ativada. Registros em cinza (*DNS only*) vão direto para o servidor e ignoram as *Security rules*.
2. **Proteção na origem:** bloqueie as portas `80`/`443` do servidor para aceitar apenas IPs da Cloudflare (veja [bloqueando-portas.md](../bloqueando-portas.md) e [saved-traffic-cost.md](../saved-traffic-cost.md)), impedindo que atacantes acessem o IP real da VPS.
3. **Para colar expressões manualmente:** ao clicar em **Create rule > Custom rule**, clique em **Edit expression** abaixo do construtor visual para colar o código diretamente.

---

## 2. Ordem Recomendada das Regras (Visão Geral)

As *Custom Rules* são executadas **sequencialmente de cima para baixo**. Uma regra com ação **Skip** interrompe a avaliação das regras seguintes (quando marcada a opção *All remaining custom rules*):

```text
[1] IP de Testes / Admin (Skip)         ──► Se for seu IP autorizado, pula todas as regras abaixo
        │ (não deu match)
        ▼
[2] Varreduras e Credenciais (Block)    ──► Bloqueia /.env, /.git, /wp-*, backups etc. na borda
        │ (não deu match)
        ▼
[3] Estrangeiros exceto Bots e .well-known (Managed Challenge)
        │                               ──► Desafia apenas quem é != BR E não é bot oficial/.well-known
        │ (passou / é do BR ou bot oficial)
        ▼
[4] (Opcional) Subdomínios Internos (Block) ─► Restringe prometheus.* / grafana.*
        │
        ▼
[Rate Limiting Rule] POST /api/auth     ──► Bloqueia brute-force por IP sem quebrar chamadas JSON
```

---

## 3. Custom Rules (5 Regras Disponíveis no Plano Free)

### Regra 1: Allowlist Temporária / IP de Testes (`Skip`)

Evita que você bloqueie a si mesmo ao testar endpoints, rodar scanners autorizados ou depurar a aplicação.

* **Rule name:** `Allowlist IP Administrativo / Testes`
* **Expression:**
  ```text
  (ip.src eq 203.0.113.10)
  ```
  *(Substitua `203.0.113.10` pelo seu IP público IPv4 ou IPv6 real. Se houver mais de um IP, use `(ip.src in {203.0.113.10 198.51.100.25})`.)*
* **Action:** **Skip**
* **WAF components to skip:** marque **All remaining custom rules** (e, apenas durante testes controlados, *All rate limiting rules*).

> [!WARNING]
> **Cuidado com IP residencial dinâmico:** se a sua operadora trocar seu IP, outra pessoa herdará o IP antigo e passará pela regra. Para uso contínuo em produção, prefira remover/desativar essa regra após os testes e usar **Cloudflare Zero Trust (Access / Tunnel)** para acessos administrativos.

---

### Regra 2: Bloquear Varreduras, Credenciais e Scanners de CMS (`Block`)

Encerra varreduras automatizadas diretamente na borda da Cloudflare (status `403`, zero consumo de CPU ou banda na sua VPS). A regra abaixo usa `lower(...)` para impedir evasão por maiúsculas (`/.ENV`, `/WP-Admin`) e combina `starts_with` / `ends_with` para evitar falsos positivos em URLs normais:

* **Rule name:** `Bloquear Varreduras, Credenciais e CMS`
* **Expression:**
  ```text
  (starts_with(lower(http.request.uri.path), "/.env")) or
  (starts_with(lower(http.request.uri.path), "/.git")) or
  (starts_with(lower(http.request.uri.path), "/.svn")) or
  (starts_with(lower(http.request.uri.path), "/.aws")) or
  (starts_with(lower(http.request.uri.path), "/.htpasswd")) or
  (starts_with(lower(http.request.uri.path), "/mcp")) or
  (starts_with(lower(http.request.uri.path), "/wp-")) or
  (starts_with(lower(http.request.uri.path), "/xmlrpc.php")) or
  (starts_with(lower(http.request.uri.path), "/phpmyadmin")) or
  (starts_with(lower(http.request.uri.path), "/administrator")) or
  (starts_with(lower(http.request.uri.path), "/social")) or
  (lower(http.request.uri.path) contains "config.php") or
  (lower(http.request.uri.path) in {"/firebase-key.json" "/firebase-adminsdk.json" "/keyfile.json" "/key.json" "/service-account.json"}) or
  (ends_with(lower(http.request.uri.path), ".pem")) or
  (ends_with(lower(http.request.uri.path), ".bak")) or
  (ends_with(lower(http.request.uri.path), ".old")) or
  (ends_with(lower(http.request.uri.path), ".sql"))
  ```
* **Action:** **Block**

> [!NOTE]
> **Ajuste fino conforme o seu projeto:**
> * Remova `/wp-` e `/xmlrpc.php` caso algum subdomínio da mesma zona utilize WordPress de verdade.
> * Remova `/social` ou `/mcp` se você tiver rotas públicas reais que comecem exatamente com esses prefixos.

---

### Regra 3: Desafiar Tráfego Estrangeiro sem Afetar Bots Oficiais e `.well-known` (`Managed Challenge`)

Em vez de gastar uma regra extra de `Skip` (que no plano Free possui restrições de escopo e ainda pularia regras abaixo dela), **invertemos a exceção diretamente na regra de desafio** pela Lei de De Morgan: só recebe desafio quem vem de fora do Brasil **E não é** bot verificado **E não está** acessando `/.well-known/`.

* **Rule name:** `Desafiar Trafego Estrangeiro (exceto Bots e .well-known)`
* **Expression:**
  ```text
  (ip.src.country ne "BR") and (not cf.client.bot) and (not starts_with(lower(http.request.uri.path), "/.well-known/"))
  ```
  *(Se o seu sistema também receber **webhooks externos** de gateways como Stripe, PayPal ou GitHub fora do Brasil, basta encadear `and (not starts_with(lower(http.request.uri.path), "/api/webhooks/"))`, validando a assinatura HMAC no backend.)*
* **Action:** **Managed Challenge**

> [!TIP]
> **Por que essa abordagem é melhor que usar `Skip`?**
> 1. **Economiza 1 Custom Rule** no limite de 5 regras do plano Free.
> 2. **Não pula regras posteriores por acidente:** a Regra 4 (subdomínios internos) continua protegendo `prometheus.*` e `grafana.*` mesmo contra acessos em `/.well-known/` ou bots.
> 3. **Sem falsificação de `User-Agent`:** `cf.client.bot` é validado pela própria Cloudflare via DNS reverso, e `/.well-known/` garante leitura de [security-txt.md](./security-txt.md) e renovação de certificados ACME (Let's Encrypt).

> [!WARNING]
> **Nunca remova `(ip.src.country ne "BR") and` dessa expressão!**  
> Se você usar apenas `(not cf.client.bot) and (not starts_with(lower(http.request.uri.path), "/.well-known/"))`, estará aplicando `Managed Challenge` para **todos os visitantes humanos do Brasil também**.

---

### Regra 4 (Opcional): Blindar Subdomínios Internos (`Block`)

Se você expõe ferramentas de observabilidade ou administração como `prometheus.agsonhos.com.br` ou `grafana.agsonhos.com.br` (alvos frequentes de varredura nos logs), não deixe esses subdomínios abertos para a internet inteira:

* **Rule name:** `Restringir Subdominios Internos de Observabilidade`
* **Expression:**
  ```text
  (http.host in {"prometheus.agsonhos.com.br" "grafana.agsonhos.com.br"})
  ```
* **Action:** **Block** *(ou **Managed Challenge**, caso precise acessar de IPs variados sem VPN; a solução definitiva é colocá-los atrás do **Cloudflare Zero Trust Access** ou **Cloudflare Tunnel**, liberando acesso por login corporativo antes de chegar ao servidor)*.

---

## 4. Rate Limiting Rule (1 Regra Gratuita): Protegendo `POST /api/auth`

> [!CAUTION]
> **Por que NÃO usar `Managed Challenge` diretamente em `POST /api/auth`?**  
> O *Managed Challenge* devolve uma página HTML/JS interativa para navegadores. Se o seu frontend (React/Vue/SPA), aplicativo móvel ou cliente HTTP envia um `POST` via `fetch()`/`axios` esperando JSON, o desafio intercepta o `POST` com HTTP `403` + HTML e **quebra o login legítimo**.

A forma correta no plano gratuito é usar a **1 Rate Limiting Rule** em **Security > Security rules > Rate limiting rules**:

* **Rule name:** `Rate Limit Login POST /api/auth`
* **Expression:**
  ```text
  ((http.host eq "agsonhos.com.br" or ends_with(http.host, ".agsonhos.com.br")) and lower(http.request.uri.path) eq "/api/auth" and http.request.method eq "POST")
  ```
* **With the same characteristics:** `IP`
* **When rate exceeds:** `10` requests in `10 seconds` *(no plano Free, a janela fixa disponível é de 10 segundos)*
* **Then take action:** **Block**
* **For duration:** `10 seconds` *(duração máxima no plano Free; combine com bloqueio progressivo no Redis na aplicação, conforme [reagir-payloads-grandes.md](../reagir-payloads-grandes.md))*

> [!TIP]
> Se quiser desafio humano no login sem quebrar sua API JSON, aplique **Cloudflare Turnstile** no formulário da página web (e valide o token no backend dentro de `POST /api/auth`), ou aplique `Managed Challenge` apenas no `GET /login` (a página HTML).

---

## 5. Correções Aplicadas em Relação ao Rascunho Anterior

| Item do Rascunho | Problema Identificado | Correção Aplicada |
| :--- | :--- | :--- |
| **Filtro 0 (`ip.src`)** | Estava sem ação definida e sem ordem explícita. | Definido como **Regra 1** com ação **Skip → All remaining custom rules** e alerta para IPs dinâmicos. |
| **Filtro 1 (País + Bots)** | Nome dizia *"Liberar Bots"*, mas a expressão invertida aplicava `Managed Challenge` em estrangeiros; risco de quebrar webhooks/ACME. | Consolidado na **Regra 3 (`Managed Challenge`)** combinando `(ip.src.country ne "BR") and (not cf.client.bot) and (not starts_with(lower(http.request.uri.path), "/.well-known/"))` — sem gastar regra extra de `Skip`. |
| **Filtro 2 (Scanners)** | `starts_with(http.request.uri.path, "social")` nunca dava match (faltava `/`); faltava `lower(...)` (bypass por maiúsculas); `contains "/mcp"` e `".pem"` geravam falsos positivos. | Adicionado `lower(...)`, corrigido `"/social"`, trocado para `starts_with`/`ends_with` e incluídos alvos reais de credenciais (`/.aws`, `.bak`, `.sql`, `/firebase-key.json`, etc.). |
| **Filtro 3 (`POST /api/auth`)** | `Managed Challenge` em `POST` de API JSON quebra `fetch()`/apps móveis; `ends_with(http.host, "agsonhos.com.br")` sem `.` antes aceitaria sufixos colados. | Movido para a **Rate Limiting Rule** gratuita (ação `Block` em rajadas) e ajustado para `http.host eq "agsonhos.com.br" or ends_with(http.host, ".agsonhos.com.br")`. |

---

## 6. Checklist de Validação Após o Deploy

- [ ] **Ordem das regras conferida:** `Skip (IP)` → `Block (Scanners)` → `Managed Challenge (ne BR and not bot and not .well-known)` → `Block (Subdomínios Internos)`.
- [ ] **Login testado:** testar `POST /api/auth` pelo navegador/app confirmando que o fluxo normal retorna `200`/`401` da sua API e que rajadas acima do limite recebem `429`/`403` da borda.
- [ ] **Bot Fight Mode revisado:** se estiver ativo em **Security > Settings / Bots**, verifique em **Security > Analytics / Events** se nenhuma integração ou script legítimo seu está sendo bloqueado por engano.
- [ ] **Monitoramento nos primeiros dias:** acompanhe **Security > Events** para identificar eventuais falsos positivos e ajustar exceções antes de endurecer regras adicionais.
