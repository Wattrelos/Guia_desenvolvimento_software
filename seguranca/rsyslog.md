# 📜 Rsyslog no Debian: Coleta de Logs com UFW, Fail2ban e Centralização Segura

> [!TIP]
> **Resumo Arquitetural:**  
> Enquanto o **UFW** e o **Fail2ban** executam o bloqueio na rede, o **`rsyslog`** atua como o barramento de transporte, filtragem e gravação de logs em texto plano (`/var/log/`). Nas versões atuais do Debian (**12 Bookworm / 13 Trixie+**), ele deixou de vir pré-instalado por causa do `systemd-journald`, entendê-lo evita falhas silenciosas em ferramentas que esperam arquivos como `/var/log/auth.log` e `/var/log/ufw.log`.

---

## 📋 Índice

1. [Como Rsyslog, UFW, Fail2ban e Journald Trabalham Juntos](#1-como-rsyslog-ufw-fail2ban-e-journald-trabalham-juntos)
2. [Instalação e Ativação no Debian](#2-instalação-e-ativação-no-debian)
3. [Configuração Local e Filtros Customizados (UFW)](#3-configuração-local-e-filtros-customizados-ufw)
4. [Integração com o Fail2ban (`auth.log` vs. `systemd`)](#4-integração-com-o-fail2ban-authlog-vs-systemd)
5. [Rotação de Logs (`logrotate`) e Proteção de Disco](#5-rotação-de-logs-logrotate-e-proteção-de-disco)
6. [Centralização Remota (Servidor e Cliente) com Segurança](#6-centralização-remota-servidor-e-cliente-com-segurança)
7. [Validação, Teste Ponta a Ponta e Próximos Passos](#7-validação-teste-ponta-a-ponta-e-próximos-passos)

---

## 1. Como Rsyslog, UFW, Fail2ban e Journald Trabalham Juntos

```mermaid
flowchart LR
    K["🐧 Kernel (netfilter / nftables)<br/>[UFW BLOCK] / [UFW ALLOW]"] --> J["📒 systemd-journald<br/>(Buffer binário / Socket)"]
    SSH["🔐 Serviços (sshd, sudo, nginx)"] --> J
    J --> R["📜 rsyslogd<br/>(/etc/rsyslog.d/*.conf)"]
    R --> UFWLog["📄 /var/log/ufw.log"]
    R --> AuthLog["📄 /var/log/auth.log"]
    R --> SysLog["📄 /var/log/syslog"]
    AuthLog --> F2B["🛡️ Fail2ban<br/>(Bane IP no firewall)"]
    R -.->|"TCP / TLS (6514)"| Remoto["🏢 Servidor Central de Logs"]
```

* **UFW (*Uncomplicated Firewall*):** quando o registro de pacotes está ativo, o kernel (*netfilter/iptables/nftables*) emite mensagens com o prefixo `[UFW BLOCK]` ou `[UFW ALLOW]`. O `rsyslog` intercepta essas linhas (normalmente via `/etc/rsyslog.d/20-ufw.conf`) e grava em `/var/log/ufw.log`.
* **Fail2ban:** monitora tentativas de invasão (como força bruta em SSH) e aplica banimentos temporários no firewall. Ele pode gravar seus próprios eventos em `/var/log/fail2ban.log` ou enviá-los ao `rsyslog` via `logtarget = SYSLOG`.
* **`systemd-journald` vs. `/var/log/auth.log`:** no Debian 12+, serviços como o `sshd` gravam apenas no `journald` por padrão. Sem o `rsyslog` instalado, arquivos tradicionais como `/var/log/auth.log` e `/var/log/syslog` **não existem**, o que quebra jails do Fail2ban configuradas para ler arquivos texto (a menos que você use `backend = systemd`).

### Resumo de Responsabilidades

| Ferramenta | Papel no Sistema | Relação com os Logs |
| :--- | :--- | :--- |
| **UFW** | Gerencia regras de firewall | Emite alertas `[UFW BLOCK]` / `[UFW ALLOW]` via kernel. |
| **systemd-journald** | Coletor nativo do systemd | Armazena logs binários em memória/disco e alimenta o `rsyslog`. |
| **rsyslog** | Roteador e gravador de logs | Lê do `journald`/sockets, filtra e grava em `/var/log/` ou envia pela rede. |
| **Fail2ban** | Prevenção ativa de intrusões | Lê `/var/log/auth.log` (ou `journald`) e bane IPs reincidentes. |

---

## 2. Instalação e Ativação no Debian

Execute os comandos abaixo com privilégios de `sudo` ou `root`:

```bash
# 1. Atualizar índice de pacotes e instalar o rsyslog
sudo apt update && sudo apt install rsyslog -y

# 2. Habilitar na inicialização e iniciar o serviço imediatamente
sudo systemctl enable --now rsyslog

# 3. Conferir se o daemon está ativo sem erros
sudo systemctl status rsyslog
```

Assim que iniciado, o `rsyslog` passa a consumir eventos do `systemd-journald` e a gerar automaticamente os arquivos padrão em `/var/log/` (como `/var/log/syslog` e `/var/log/auth.log`).

---

## 3. Configuração Local e Filtros Customizados (UFW)

O arquivo principal fica em `/etc/rsyslog.conf`, mas a boa prática no Debian é manter regras isoladas em `/etc/rsyslog.d/` com prefixos numéricos (ex.: `10-`, `20-`, `90-`), pois **os arquivos são carregados em ordem alfabética/numérica**.

* **Sintaxe clássica (facility.severidade):**
  ```text
  auth,authpriv.*    /var/log/auth.log
  ```
* **Ativando o log do UFW (nível recomendado `low` ou `medium`):**
  ```bash
  sudo ufw logging low
  ```
  *(Evite `high` ou `full` em VPS de produção sem necessidade: varreduras constantes podem gerar milhares de linhas por minuto e saturar o disco.)*

* **Filtro customizado em `/etc/rsyslog.d/10-ufw-bloqueios.conf`:**  
  Por começar com `10-`, essa regra roda **antes** do padrão `20-ufw.conf` e isola apenas os bloqueios em um arquivo dedicado:
  ```text
  :msg, contains, "[UFW BLOCK]" /var/log/ufw-bloqueios.log
  & stop
  ```
  > [!NOTE]
  > A diretiva moderna **`& stop`** (RainerScript) substitui o antigo `~` (depreciado) e impede que a mesma linha seja gravada em duplicidade no `/var/log/syslog` e no `/var/log/ufw.log`.

---

## 4. Integração com o Fail2ban (`auth.log` vs. `systemd`)

Ao configurar `/etc/fail2ban/jail.local` no Debian 12+, você tem duas opções claras:

1. **Usando `rsyslog` + arquivos tradicionais (recomendado quando você já audita `/var/log/auth.log`):**
   ```ini
   [sshd]
   enabled = true
   port    = ssh
   logpath = /var/log/auth.log
   backend = auto
   ```
2. **Lendo direto do `systemd-journald` (dispensa `/var/log/auth.log`):**
   ```ini
   [sshd]
   enabled = true
   backend = systemd
   ```
   *(Requer o pacote `python3-systemd` instalado.)*

Se quiser também que os alertas do próprio Fail2ban passem pelo pipeline do `rsyslog` (para filtragem ou envio remoto), ajuste em `/etc/fail2ban/fail2ban.local`:

```ini
[Definition]
logtarget = SYSLOG
syslogsocket = auto
```

---

## 5. Rotação de Logs (`logrotate`) e Proteção de Disco

Arquivos novos criados por regras customizadas (como `/var/log/ufw-bloqueios.log`) **não** são rotacionados automaticamente se não constarem no `logrotate`. Sem rotação, uma onda de *port scan* pode lotar a partição `/var/log/`.

Crie `/etc/logrotate.d/ufw-bloqueios`:

```text
/var/log/ufw-bloqueios.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root adm
    postrotate
        /usr/lib/rsyslog/rsyslog-rotate
    endscript
}
```

Teste a configuração em modo simulação (`--debug`) sem alterar arquivos reais:

```bash
sudo logrotate -d /etc/logrotate.d/ufw-bloqueios
```

---

## 6. Centralização Remota (Servidor e Cliente) com Segurança

Caso queira enviar logs desta VPS para um servidor central (SIEM / coletor interno):

### No Servidor Central (Recepção)
Edite `/etc/rsyslog.conf` (ou crie `/etc/rsyslog.d/00-server.conf`) e habilite apenas o protocolo necessário:

```text
# TCP (confiável, preferível ao UDP para evitar perda de logs)
module(load="imtcp")
input(type="imtcp" port="514")

# UDP (opcional, sem garantia de entrega)
# module(load="imudp")
# input(type="imudp" port="514")
```

### No Cliente (Envio)
Crie `/etc/rsyslog.d/90-remoto.conf` apontando para o servidor central (`@` = UDP, `@@` = TCP):

```text
*.* @@192.168.1.100:514
```

> [!CAUTION]
> **Nunca exponha a porta `514` (TCP/UDP) diretamente na internet pública:**  
> O protocolo syslog tradicional trafega em **texto claro** (sem criptografia nem autenticação). Em redes externas/VPS, faça o transporte sempre por **VPN (WireGuard / Tailscale)**, restrinja a origem no UFW (`sudo ufw allow from 192.168.1.0/24 to any port 514 proto tcp`), ou configure **TLS mútuo na porta `6514`** (`rsyslog-gnutls`).  
> Para cenários conteinerizados ou observabilidade moderna (JSON + Loki + Grafana), considere evoluir para a arquitetura descrita em [stack-de-coleta-de-logs.md](./stack-de-coleta-de-logs.md).

---

## 7. Validação, Teste Ponta a Ponta e Próximos Passos

Sempre valide a sintaxe antes de reiniciar o serviço, evitando interromper o registro de logs do sistema:

```bash
# 1. Validar sintaxe de /etc/rsyslog.conf e /etc/rsyslog.d/*.conf
sudo rsyslogd -N1

# 2. Aplicar alterações
sudo systemctl restart rsyslog

# 3. Enviar uma mensagem de teste via syslog e confirmar gravação
logger -t teste-rsyslog "Validacao do pipeline de logs OK"
sudo grep "teste-rsyslog" /var/log/syslog
```

* **Leituras relacionadas:** [bloqueando-portas.md](./bloqueando-portas.md) e [stack-de-coleta-de-logs.md](./stack-de-coleta-de-logs.md).
