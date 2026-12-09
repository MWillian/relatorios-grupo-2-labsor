# Infraestrutura de Serviços de Rede com Login Unificado: DNS, LDAP, Samba, Aplicação Web e SFTP em Ambiente Virtualizado

**Projeto Final — Laboratório de Sistemas Operacionais e Redes (LSOR) · Grupo 2 · Turma `bsi-26-2` (2026.2)**

**Navegação:** [1. Identificação](#1-identificação) · [2. Objetivos](#2-objetivos) · [3. Metodologia](#3-metodologia) · [4. Ambiente](#4-ambiente) · [5. Implementação](#5-implementação-tutorial-por-serviço) · [6. Testes](#6-testes-e-evidências) · [7. Problemas e soluções](#7-problemas-e-soluções) · [8. Considerações finais](#8-considerações-finais) · [Anexos](#anexos) · [Referências](#referências)

---

## 1. Identificação

* **Título do projeto:** Infraestrutura de Serviços de Rede com Login Unificado: DNS, LDAP, Samba, Aplicação Web e SFTP em Ambiente Virtualizado
* **Disciplina:** Laboratório de Sistemas Operacionais e Redes (LSOR) — BSI, IFAL Campus Maceió
* **Professor:** Me. Alaelson de Castro Jatobá Neto
* **Turma:** `bsi-26-2` (2026.2)
* **Grupo:** Grupo 2
* **Período das práticas:** 26/11/2026 a 30/11/2026
* **Integrantes:**
  * Matheus Nascimento (`matheus.nascimento`) — Matrícula: 2023002369
  * José Pedro Costa Duda (`jose.duda`) — Matrícula: 2023002289
  * Daniel Costa Alencar (`daniel.costa`) — Matrícula: 2023000622
  * Mateus Alves dos Santos (`mateus.santos`) — Matrícula: 2023002055
* **Superusuário local:** `administrador` (conta presente em todas as VMs; ver [módulo 1, seção 1.2](tutorial/01-preparacao-e-rede.md#12-o-superusuário-administrador))

---

## 2. Objetivos

### 2.1 Objetivo geral

Implementar uma infraestrutura de serviços de rede para uma pequena organização, em máquinas virtuais interligadas na rede privada `192.168.26.32/28`, com **autenticação centralizada (login unificado)**, utilizando as ferramentas **BIND9** (DNS), **OpenLDAP** (diretório de usuários), **SSSD** (integração das VMs ao diretório), **Samba** (compartilhamento de arquivos), **MariaDB** e **Apache/PHP** (aplicação web em duas camadas), **OpenSSH/SFTP** (transferência restrita de arquivos) e **iptables** (gateway, NAT e encaminhamento de portas).

### 2.2 Objetivos específicos

1. Configurar um DNS autoritativo com servidor **primário e secundário** (BIND9), com zonas direta e reversa, transferência de zona restrita ao secundário e encaminhamento de consultas externas.
2. Criar um **diretório LDAP** (OpenLDAP) com unidades organizacionais, usuários e grupos POSIX (RFC 2307).
3. Integrar as VMs ao diretório com **SSSD e PAM**, centralizando login, diretório pessoal e `sudo`, de modo que cada integrante tenha **uma única conta e senha** em todos os servidores.
4. Compartilhar pastas por **Samba**, com permissões definidas pelo grupo do LDAP, e comparar o acesso por conta local com o acesso por conta unificada.
5. Montar uma **aplicação web em duas camadas** (Apache + PHP no `www`, MariaDB no `bd`), publicada por SFTP e com área administrativa autenticada no LDAP.
6. Restringir o usuário `novato` a **SFTP em uma pasta isolada** (*chroot*), sem terminal.
7. Colocar a rede do grupo atrás de um **gateway** com NAT, encaminhamento de portas e firewall, publicando apenas os serviços necessários.
8. **Testar cada serviço** e documentar o procedimento e as evidências em forma de tutorial.

---

## 3. Metodologia

### 3.1 Abordagem

O projeto foi desenvolvido de forma **incremental e em camadas**: cada serviço só é configurado depois que o anterior foi testado, porque há dependências entre eles. A prática foi documentada em três relatórios de aula (Aulas 9, 10 e 11), e este documento os reúne em um **tutorial modular**, um módulo por serviço.

```mermaid
flowchart LR
    A["1. Preparação<br/>hostnames e rede"] --> B["2. DNS<br/>BIND9"]
    B --> C["3. LDAP<br/>usuários e grupos"]
    C --> D["4. Login unificado<br/>SSSD, PAM, sudo"]
    D --> E["5. Samba"]
    D --> F["6. Banco e web"]
    D --> G["7. SFTP restrito"]
    E --> H["8. Gateway, NAT<br/>e portas"]
    F --> H
    G --> H
    H --> I["9. Testes<br/>integrados"]
```

| Passo | Serviço | Depende de | Módulo |
|:--:|:--|:--|:--|
| 1 | Preparação: hostnames, `/etc/hosts` e Netplan | — | [1](tutorial/01-preparacao-e-rede.md) |
| 2 | DNS primário e secundário | Passo 1 | [2](tutorial/02-dns-bind9.md) |
| 3 | Servidor LDAP | DNS (o LDAP é acessado por nome) | [3](tutorial/03-ldap.md) |
| 4 | Login unificado nas VMs | LDAP | [4](tutorial/04-login-unificado-sssd.md) |
| 5 | Servidor de arquivos (Samba) | Login unificado | [5](tutorial/05-samba.md) |
| 6 | Banco de dados e servidor web | Login unificado | [6](tutorial/06-banco-de-dados-e-web.md) |
| 7 | SFTP restrito | Login unificado | [7](tutorial/07-sftp-restrito.md) |
| 8 | Gateway, NAT e encaminhamento de portas | Todos os serviços testados | [8](tutorial/08-gateway-nat-encaminhamento.md) |
| 9 | Testes integrados | Todos | [9](tutorial/09-testes-integrados.md) |

**Como cada módulo está escrito.** Todos seguem a mesma estrutura: (1) conceitos do serviço; (2) o que será feito e **por quê**; (3) **arquivo alterado, com a localização** (caminho completo); (4) o comando ou a configuração, **com explicação de cada parte e de cada opção**; (5) validação; (6) testes com a interpretação do resultado; (7) problemas encontrados. Arquivos grandes ficam nos [anexos](#anexos), em Markdown.

### 3.2 Requisitos do projeto

#### Servidores

| Quantidade | Servidores | Função |
|:--:|:--|:--|
| **7 VMs** | `gw`, `ns1`, `ns2`, `www`, `bd`, `arquivos`, `ldap` | Uma VM por função (ver [tabela do ambiente](#4-ambiente)) |
| 1 | `cliente` (`192.168.26.40`) | Cliente de testes. ⚠️ **CONFERIR:** o enunciado de migração diz que o cliente de testes é o computador do aluno na VPN, mas o IP `.40` aparece na zona DNS de teste e no banco; confirmar se existe uma VM `cliente` e ajustar este item |

#### Usuários e grupos

| Conta | Onde existe | Grupo | Função |
|:--|:--|:--|:--|
| `matheus.nascimento`, `jose.duda`, `mateus.santos`, `daniel.costa` | LDAP | `lsor-g2` (GID 10000) | Integrantes: SSH, `sudo`, Samba, `/admin` do site, envio do site por SFTP |
| `novato` | LDAP | `sftpusers` (GID 10001) | **Só SFTP**, numa pasta isolada; sem terminal e sem `sudo` |
| `administrador` | **Local**, em todas as VMs | `sudo` | **Superusuário** de manutenção; não depende do LDAP |
| `cn=admin` | Servidor LDAP | — | Administra o diretório (cria e altera entradas) |
| `siteapp` | MariaDB | — | Conta da aplicação: só entra a partir do `www` e só no banco `projeto` |

Total: **5 contas no LDAP** (4 integrantes + `novato`), **2 grupos POSIX** e **1 superusuário local**. Os critérios de cada conta estão no [módulo 3](tutorial/03-ldap.md#critérios-de-cada-usuário).

#### Rede e topologia

* **Endereçamento:** sub-rede privada `192.168.26.32/28` (14 endereços utilizáveis), domínio `grupo2.bsi-26-2.maceio.lab`; cada VM tem IP fixo na LAN do grupo.
* **Topologia (física/virtual): estrela.** Todas as VMs se ligam a um mesmo comutador virtual (segmento da LAN do grupo); o `gw` é o ponto de saída para a rede externa.
* **Topologia lógica:** uma única **rede IP `/28`** (um domínio de *broadcast*), em que as VMs se comunicam diretamente entre si, com o `gw` como rota padrão para tudo o que está fora da sub-rede.
* **Arquitetura de camadas de aplicação:** **duas camadas** na aplicação web (apresentação e lógica em `www`; dados em `bd`), apoiadas por **serviços de infraestrutura** compartilhados (DNS, LDAP) usados por todos os demais.
* **Serviços publicados fora da rede interna** (fase do `gw`): DNS (53), web (80), SFTP/SSH do `www` (2222) e Samba (445). `ldap`, `bd` e `ns2` ficam **somente na rede interna**.

```mermaid
flowchart TB
    EXT["Rede externa 10.26.2.0/24<br/>(VPN e internet)"]
    GW["gw<br/>WAN 10.26.2.108 / LAN 192.168.26.33"]
    EXT --- GW
    SW(("comutador virtual<br/>192.168.26.32/28"))
    GW --- SW
    SW --- NS1["ns1 .34<br/>DNS primário"]
    SW --- NS2["ns2 .35<br/>DNS secundário"]
    SW --- WWW["www .36<br/>Apache + PHP + SFTP"]
    SW --- BD["bd .37<br/>MariaDB"]
    SW --- ARQ["arquivos .38<br/>Samba"]
    SW --- LDAP["ldap .39<br/>OpenLDAP"]
```

```mermaid
flowchart LR
    U["Integrante<br/>uma conta e uma senha"] --> SSH["SSH e sudo<br/>em todas as VMs"]
    U --> ARQ["arquivos<br/>pasta do grupo (Samba)"]
    U --> WWW["www<br/>SFTP e área /admin"]
    SSH --> LDAP["ldap — 192.168.26.39<br/>dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab"]
    ARQ --> LDAP
    WWW --> LDAP
```

### 3.3 Coleta de evidências

Para cada serviço, o tutorial registra **comando, saída e interpretação**. As capturas de tela são inseridas com **largura padronizada** (720 px) e uma legenda, seguida de **"O que observar na figura"** e, quando necessário, da explicação do que o comando faz.

---

## 4. Ambiente

* **Infraestrutura:** VMs do Grupo 2 em ambiente virtualizado vSphere/VMware (servidor do LabRedes), acessadas por **VPN** e SSH.
* **Sistema operacional:** Ubuntu Server (modo texto, sem interface gráfica). Os registros divergem: a Aula 9 indica **22.04 LTS** e as capturas das Aulas 10 e 11 mostram **26.04.1 LTS**.
  > ⚠️ **CONFERIR:** rodar `lsb_release -a` em cada VM e registrar a versão real na tabela abaixo.
* **Domínio:** `grupo2.bsi-26-2.maceio.lab`
* **Rede interna:** `192.168.26.32/28` (máscara `255.255.255.240`, *broadcast* `192.168.26.47`)
* **Rede externa:** `10.26.2.0/24` (gerenciamento por SSH e acesso pela VPN)
* **Placas de rede (todas as VMs):** `ens160` (externa) e `ens192` (LAN do grupo)
* **Encaminhadores DNS externos:** `172.20.0.10` e `172.20.0.11`
* **Base LDAP:** `dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab`
* **Superusuário local:** `administrador`

### 4.1 Características das máquinas virtuais

| VM | Função | `ens160` (externa) | `ens192` (LAN) | FQDN | SO | RAM | vCPU | Disco |
|:--|:--|:--|:--|:--|:--|:--|:--|:--|
| `gw` | Gateway, NAT e firewall | `10.26.2.108/24` | `192.168.26.33/28` | `gw.grupo2.bsi-26-2.maceio.lab` | **[PREENCHER]** | **[PREENCHER]** | **[PREENCHER]** | **[PREENCHER]** |
| `ns1` | DNS primário (BIND9) | `10.26.2.109/24` | `192.168.26.34/28` | `ns1.grupo2.bsi-26-2.maceio.lab` | **[PREENCHER]** | **[PREENCHER]** | **[PREENCHER]** | **[PREENCHER]** |
| `ns2` | DNS secundário (BIND9) | `10.26.2.110/24` | `192.168.26.35/28` | `ns2.grupo2.bsi-26-2.maceio.lab` | **[PREENCHER]** | **[PREENCHER]** | **[PREENCHER]** | **[PREENCHER]** |
| `www` | Apache, PHP, aplicação e SFTP | `10.26.2.111/24` | `192.168.26.36/28` | `www.grupo2.bsi-26-2.maceio.lab` | **[PREENCHER]** | **[PREENCHER]** | **[PREENCHER]** | **[PREENCHER]** |
| `bd` | MariaDB | `10.26.2.112/24` | `192.168.26.37/28` | `bd.grupo2.bsi-26-2.maceio.lab` | **[PREENCHER]** | **[PREENCHER]** | **[PREENCHER]** | **[PREENCHER]** |
| `arquivos` | Samba | `10.26.2.113/24` | `192.168.26.38/28` | `arquivos.grupo2.bsi-26-2.maceio.lab` | **[PREENCHER]** | **[PREENCHER]** | **[PREENCHER]** | **[PREENCHER]** |
| `ldap` | OpenLDAP | `10.26.2.114/24` | `192.168.26.39/28` | `ldap.grupo2.bsi-26-2.maceio.lab` | **[PREENCHER]** | **[PREENCHER]** | **[PREENCHER]** | **[PREENCHER]** |

**Como obter os valores que faltam** (executar em cada VM e anexar uma captura):

```bash
lsb_release -d        # sistema operacional e versão
free -h               # memória RAM total (linha Mem:)
nproc                 # número de vCPUs
df -h /               # tamanho e uso do disco
uname -r              # versão do kernel
```

> Os dados de RAM, vCPU e disco **não constam em nenhum dos relatórios** nem no repositório da disciplina; por isso estão marcados para preenchimento em vez de estimados.

### 4.2 Versões dos serviços

| Serviço | Pacote | Onde |
|:--|:--|:--|
| DNS | `bind9` | `ns1`, `ns2` |
| Diretório | `slapd`, `ldap-utils` | `ldap` |
| Login unificado | `sssd-ldap`, `libnss-sss`, `libpam-sss` | `gw`, `ns1`, `ns2`, `www`, `bd`, `arquivos` |
| Arquivos | `samba`, `smbclient` | `arquivos` |
| Banco | `mariadb-server` | `bd` |
| Web | `apache2`, `php`, `libapache2-mod-php`, `php-mysql` | `www` |

> ⚠️ **CONFERIR:** preencher as versões (`apt policy <pacote>` ou `<programa> -V`) se o professor pedir.

---

## 5. Implementação (tutorial por serviço)

Cada módulo é independente, traz a explicação do serviço e os comandos passo a passo, e tem links de navegação (anterior, índice e próximo) no topo e no fim.

| Módulo | Conteúdo | Arquivos de apoio |
|:--|:--|:--|
| [**1. Preparação e rede**](tutorial/01-preparacao-e-rede.md) | Superusuário `administrador`, hostnames, `/etc/hosts`, Netplan | [Anexo D — Netplan](anexos/anexo-d-netplan.md) |
| [**2. DNS (BIND9)**](tutorial/02-dns-bind9.md) | Conceitos, `ns1`/`ns2`, zonas, validação, testes com `dig` (flags, `+search`, `+short`, `-x`), failover, transferência de zona | [Anexo C — BIND9](anexos/anexo-c-bind9.md) |
| [**3. LDAP**](tutorial/03-ldap.md) | O que é LDAP, `objectClass`, LDIF, critérios de cada usuário, `ldapadd`, `ldapsearch`, `ldapmodify`, **remoção de usuário**, `ldappasswd` | [Anexo A — LDIF](anexos/anexo-a-ldif.md) |
| [**4. Login unificado (SSSD)**](tutorial/04-login-unificado-sssd.md) | NSS, PAM, SSSD, remoção das contas locais, `sssd.conf`, `sudo` (`ALL=(ALL:ALL) ALL` explicado), SSH, o que cada usuário pode e não pode fazer | [Anexo E — Clientes e serviços](anexos/anexo-e-clientes-e-servicos.md) |
| [**5. Samba**](tutorial/05-samba.md) | O que é compartilhamento de arquivos (SMB), antes/depois do `smb.conf`, permissões e setgid, testes, **Explorador do Windows** | [Anexo E](anexos/anexo-e-clientes-e-servicos.md#e2-etcsambasmbconf) |
| [**6. Banco de dados e web**](tutorial/06-banco-de-dados-e-web.md) | MariaDB, **estrutura do banco**, usuário `siteapp`, Apache, PHP, *virtual host*, LDAP em `/admin`, **acesso pelo navegador no host** | [Anexo B — Banco](anexos/anexo-b-banco-de-dados.md), [Anexo E](anexos/anexo-e-clientes-e-servicos.md#e3-virtual-host-do-apache) |
| [**7. SFTP restrito**](tutorial/07-sftp-restrito.md) | *chroot*, `Match Group`, `internal-sftp`, permissões da raiz do *chroot* | [Anexo E](anexos/anexo-e-clientes-e-servicos.md#e4-regra-de-sftp-restrito-no-sshd_config) |
| [**8. Gateway, NAT e portas**](tutorial/08-gateway-nat-encaminhamento.md) | `ip_forward`, `MASQUERADE`, **encaminhamento de portas (DNAT)**, firewall, **modificações no Netplan**, *views* de DNS | [Anexo D](anexos/anexo-d-netplan.md#d2-fase-com-a-rede-atrás-do-gw), [Anexo E](anexos/anexo-e-clientes-e-servicos.md#e5-regras-do-gw-iptables) |
| [**9. Testes integrados**](tutorial/09-testes-integrados.md) | Os 14 testes da apresentação e a situação de cada evidência | — |

---

## 6. Testes e evidências

Os testes de cada serviço estão no final do respectivo módulo, com a **interpretação** do resultado. O [módulo 9](tutorial/09-testes-integrados.md) reúne os 14 testes exigidos para a apresentação e indica o que já tem evidência e o que ainda precisa ser registrado.

---

## 7. Problemas e soluções

1. **Conflito de rota padrão ao configurar o Netplan.**
   A `ens160` (DHCP) já fornecia uma rota padrão; acrescentar outra na `ens192` gerou aviso de conflito. *Solução:* manter na `ens192` só `addresses` e `nameservers` na primeira fase. Na fase do `gw`, a rota padrão passa para o `gw` e a `ens160` perde a rota ([módulo 1](tutorial/01-preparacao-e-rede.md#14-endereçamento-com-netplan) e [módulo 8](tutorial/08-gateway-nat-encaminhamento.md#83-modificações-no-netplan-das-vms)).

2. **`dig +short ldap` não retornava resposta.**
   O `dig` não aplica o domínio de busca por padrão. *Solução:* `dig +search +short ldap` ou o FQDN ([módulo 2, seção 2.5.3](tutorial/02-dns-bind9.md#253-nome-curto-por-que-dig-short-ldap-não-responde-e-dig-search-short-ldap-responde)).

3. **Consulta externa direta ao `ns1` expira.**
   `dig @192.168.26.34 +short ifal.edu.br` expirou, embora `dig +short ifal.edu.br` pelo resolvedor padrão tenha respondido. *Situação:* **pendente** de diagnóstico (conectividade do `ns1` com os encaminhadores e logs do BIND). Ver [módulo 2, seção 2.5.7](tutorial/02-dns-bind9.md#257-resolução-de-nomes-externos-e-por-que-dois-comandos-dão-resultados-diferentes).

4. **Contas locais com o mesmo login das contas LDAP.**
   A conta local prevalece sobre o SSSD (`files` vem antes de `sss`). *Solução:* remover as contas locais dos integrantes, mantendo o superusuário `administrador` ([módulo 4](tutorial/04-login-unificado-sssd.md#42-remover-as-contas-locais-dos-integrantes)).

5. **SSSD exige permissões e TLS explícitos.**
   `sssd.conf` deve ter `chmod 600` e, sem TLS, o *bind* precisa ser liberado por opção explícita ([módulo 4](tutorial/04-login-unificado-sssd.md#43-configurar-o-sssd-nos-clientes)).

6. **Senhas do Samba são separadas.**
   O Samba guarda um *hash* próprio; cada integrante precisa de `smbpasswd -a`, com a mesma senha do LDAP ([módulo 5](tutorial/05-samba.md#54-etapa-2--samba-com-login-unificado)).

7. **Restrição de origem do MariaDB.**
   A primeira tentativa (do próprio `bd`) deu erro de transporte `115`, que não comprova nada. A tentativa a partir do `arquivos` retornou o erro `1130` (host não autorizado), o que confirma a restrição ([módulo 6, seção 6.2.6](tutorial/06-banco-de-dados-e-web.md#626-teste-de-restrição-por-origem)).

8. **Comandos SFTP em uma única linha.**
   `ls; cd /etc` gerou `Invalid command`; os comandos devem ser digitados um por vez ([módulo 7](tutorial/07-sftp-restrito.md#73-testes)).

9. **Versões do Ubuntu divergentes nos registros** (22.04 × 26.04.1). *Ação:* confirmar com `lsb_release -a` e registrar na [tabela do ambiente](#41-características-das-máquinas-virtuais).

> **Segurança:** as capturas e arquivos publicados não devem expor senhas, *hashes* LDAP, credenciais do MariaDB ou o conteúdo de `config.php`. A autenticação LDAP **sem TLS** usada no laboratório deve ser substituída por TLS em produção.

---

## 8. Considerações finais

O projeto integrou os serviços principais de uma rede corporativa pequena e mostrou, na prática, o valor do **login unificado**: uma conta e uma senha, guardadas no OpenLDAP, passaram a valer no SSH e no `sudo` de todas as VMs, no Samba, no envio do site por SFTP e na área administrativa do site. O BIND9 deu resolução direta e reversa com redundância; o MariaDB e o Apache/PHP formaram uma aplicação em duas camadas; e o `novato` ficou restrito ao SFTP em uma pasta isolada.

### Pontos fortes (prós)

* **Gestão centralizada de contas:** criar, alterar a senha ou remover um usuário no LDAP vale para todas as VMs, sem repetir o trabalho em cada servidor.
* **Redundância de DNS:** o `ns2` responde sozinho quando o `ns1` cai, e o serial do SOA garante a sincronização.
* **Princípio do menor privilégio:** `siteapp` com apenas quatro operações e só a partir do `www`; `config.php` fora da pasta pública; `novato` preso ao *chroot* e sem terminal; `sudo` só para o grupo `lsor-g2`.
* **Separação em camadas:** aplicação e banco em VMs diferentes; serviços de *backend* (`ldap`, `bd`, `ns2`) sem exposição externa.
* **Documentação reproduzível:** cada passo tem comando, explicação, arquivo e teste, com os arquivos grandes em anexos.

### Limitações (contras)

* **LDAP sem TLS:** a senha trafega em texto puro na porta 389, dentro da rede interna. Em produção, seria obrigatório usar TLS (LDAPS/StartTLS).
* **Ponto único de falha no diretório:** só há **um** servidor LDAP; se cair, só o cache do SSSD mantém logins recentes. O `administrador` local é o acesso de reserva.
* **Senha do Samba separada do LDAP:** exige `smbpasswd` para cada usuário, com o risco de senhas diferentes entre os dois sistemas. A integração completa (esquema do Samba no LDAP) ficou fora do escopo.
* **HTTP sem HTTPS** no site e autenticação *Basic* na área `/admin`: as credenciais não são cifradas na rede.
* **Autenticação por senha no SSH** (sem chaves) e `PasswordAuthentication` ligado em todas as VMs.
* **Consulta externa direta ao `ns1`** ainda sem diagnóstico (item 3 de [Problemas](#7-problemas-e-soluções)).
* **Ausência de monitoramento e de *backup*** do LDAP e do banco de dados.

### Trabalhos futuros

TLS no LDAP, HTTPS no Apache, chaves SSH, Samba com contas integradas ao LDAP, DNSSEC, firewall com registro (*log*) no `gw` e *backup* agendado (`cron`) do banco e do diretório — itens bônus indicados no enunciado da disciplina.

---

## Anexos

| Anexo | Conteúdo |
|:--|:--|
| [A — LDIF](anexos/anexo-a-ldif.md) | `grupo2.ldif` (sem senhas), LDIFs de inclusão e remoção de membro, remoção de usuário |
| [B — Banco de dados](anexos/anexo-b-banco-de-dados.md) | `mariadb-secure-installation`, `criar-banco.sql`, comandos de estrutura |
| [C — BIND9](anexos/anexo-c-bind9.md) | `named.conf.options`, `named.conf.local` (primário e secundário), zonas direta e reversa |
| [D — Netplan](anexos/anexo-d-netplan.md) | Arquivo de cada VM, antes e depois do `gw` |
| [E — Clientes e serviços](anexos/anexo-e-clientes-e-servicos.md) | `sssd.conf`, `sudoers`, SSH, `smb.conf`, *virtual host*, `sshd_config`, `iptables` |

Relatórios originais das aulas (mantidos como registro histórico): [Aula 9](Aula_9.md) · [Aula 10](Aula_10.md) · [Aula 11](Aula_11.md).

---

## Referências

1. INTERNET SYSTEMS CONSORTIUM. **BIND 9 Administrator Reference Manual**. <https://bind9.readthedocs.io/>
2. MOCKAPETRIS, P. **RFC 1034** e **RFC 1035** — Domain Names. IETF, 1987.
3. SERMERSHEIM, J. **RFC 4511 — Lightweight Directory Access Protocol (LDAP): The Protocol**. IETF, 2006.
4. HOWARD, L. **RFC 2307 — An Approach for Using LDAP as a Network Information Service**. IETF, 1998.
5. OPENLDAP FOUNDATION. **OpenLDAP Software Administrator's Guide**. <https://www.openldap.org/doc/admin26/>
6. CANONICAL. **How to set up SSSD with LDAP**. <https://documentation.ubuntu.com/server/how-to/sssd/with-ldap>
7. SSSD PROJECT. **sssd-ldap(5)**. <https://manpages.ubuntu.com/manpages/noble/man5/sssd-ldap.5.html>
8. CANONICAL. **Set up Samba as a file server**. <https://ubuntu.com/server/docs/how-to/samba/file-server/>
9. OPENBSD PROJECT. **sshd_config(5)** — `Match`, `ChrootDirectory`, `ForceCommand`. <https://man.openbsd.org/sshd_config>
10. APACHE SOFTWARE FOUNDATION. **Apache HTTP Server 2.4 — Virtual Hosts** e **mod_authnz_ldap**. <https://httpd.apache.org/docs/2.4/>
11. MARIADB FOUNDATION. **Configuring MariaDB for Remote Client Access**. <https://mariadb.com/kb/en/configuring-mariadb-for-remote-client-access/>
12. NETFILTER PROJECT. **iptables-extensions(8)** — `MASQUERADE`, `DNAT`. <https://ipset.netfilter.org/iptables-extensions.man.html>
13. CANONICAL. **Configuring networks (Netplan)**. <https://ubuntu.com/server/docs/configuring-networks>
14. KUROSE, J. F.; ROSS, K. W. **Redes de Computadores e a Internet**. 8. ed. Pearson, 2022.
