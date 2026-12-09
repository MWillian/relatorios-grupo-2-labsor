[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 7. SFTP restrito](07-sftp-restrito.md) · **8. Gateway, NAT e encaminhamento de portas** · [Próximo: 9. Testes integrados ➡](09-testes-integrados.md)

---

# 8. Gateway (`gw`): roteamento, NAT, encaminhamento de portas e Netplan das VMs

## 8.1 Conceitos

| Termo | Definição |
|:--|:--|
| **Gateway** (`gw`) | VM com duas placas: a **WAN** (`ens160`, rede da turma `10.26.2.0/24`) e a **LAN** (`ens192`, rede do grupo). Liga a rede interna ao resto do mundo. |
| **Encaminhamento de pacotes** (`ip_forward`) | Permite ao Linux **repassar pacotes entre as placas**, como um roteador. Vem desligado por padrão. |
| **NAT / `MASQUERADE`** | *Network Address Translation*: o `gw` troca o IP de **origem** dos pacotes da rede interna pelo **IP externo do `gw`**, para as VMs internas acessarem a internet. |
| **Encaminhamento de portas (DNAT)** | O inverso: o que chega a uma **porta do `gw`** é repassado a um **servidor interno**. Permite que o computador do aluno, pela VPN, alcance serviços que estão em IPs privados. |
| **Firewall (`FORWARD`)** | Decide quais pacotes o `gw` repassa. A política é **bloquear tudo (`DROP`)** e liberar só o necessário. |
| ***Backend*** | Servidor que só os outros servidores usam (`ldap`, `bd`, `ns2`): fica **somente na rede interna**, sem porta encaminhada. |

**Serviços publicados no IP externo do `gw` (`10.26.2.108`)**

| Porta no `gw` | Destino interno | Serviço |
|:--|:--|:--|
| 53 (UDP e TCP) | `ns1` — `192.168.26.34:53` | DNS |
| 80 | `www` — `192.168.26.36:80` | Web |
| 2222 | `www` — `192.168.26.36:22` | SFTP/SSH do `www` (a porta 22 do `gw` é o SSH do próprio `gw`) |
| 445 | `arquivos` — `192.168.26.38:445` | Samba |

`ldap`, `bd` e `ns2` **não têm porta encaminhada**: são acessíveis só de dentro da rede do grupo.

```mermaid
flowchart LR
    A["Computador do aluno<br/>(VPN)"] -->|"10.26.2.108:80"| GW
    A -->|":2222 / :445 / :53"| GW
    subgraph GW["gw — WAN 10.26.2.108 / LAN 192.168.26.33"]
      F["DNAT + firewall FORWARD"]
    end
    F -->|":80"| WWW["www 192.168.26.36"]
    F -->|":2222→22"| WWW
    F -->|":445"| ARQ["arquivos 192.168.26.38"]
    F -->|":53"| NS1["ns1 192.168.26.34"]
    NS2["ns2 · bd · ldap<br/>só rede interna"]
```

---

## 8.2 Configuração no `gw`

### 8.2.1 Encaminhamento de pacotes

```bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl net.ipv4.ip_forward
```

| Comando | Significado |
|:--|:--|
| `sysctl -w ...=1` | Liga o encaminhamento de pacotes agora |
| `sysctl net.ipv4.ip_forward` | **Confere** o valor atual |

Resultado verificado no `gw` em 09/12/2026:

```text
net.ipv4.ip_forward = 1
```

| Comando | O que mostra |
|:--|:--|
| `ip -br -4 addr` | Resume os endereços IPv4 das interfaces do `gw` |
| `ip route` | Mostra as rotas, incluindo a rota padrão pela interface externa |
| `sysctl net.ipv4.ip_forward` | Confirma que o encaminhamento de pacotes está ligado (`= 1`) |

<p align="center"><img src="../imagens/aula9/verificacoes_gw_pt_1.png" alt="Interfaces, rota padrão e encaminhamento de pacotes no `gw`" width="720"></p>

<p align="center"><em>Figura 8.1: Interfaces, rota padrão e encaminhamento de pacotes no `gw`</em></p>

> 🔎 **O que observar na figura:** As interfaces WAN e LAN, a rota padrão via `ens160` e `net.ipv4.ip_forward = 1`.

### 8.2.2 Regras do `iptables`

As regras reais do `gw` (saída completa do `iptables-save` no [Anexo E, seção E5](../anexos/anexo-e-clientes-e-servicos.md#e5-regras-do-gw-iptables-save)) e o que cada uma faz:

**Tabela `nat`**

```text
Chain PREROUTING (policy ACCEPT 42841 packets, 6733K bytes)
 pkts bytes target     prot opt in     out     source               destination         
    0     0 DNAT       udp  --  ens160 *       0.0.0.0/0            0.0.0.0/0            udp dpt:53 to:192.168.26.34
    0     0 DNAT       tcp  --  ens160 *       0.0.0.0/0            0.0.0.0/0            tcp dpt:53 to:192.168.26.34
    0     0 DNAT       tcp  --  ens160 *       0.0.0.0/0            0.0.0.0/0            tcp dpt:80 to:192.168.26.36
    0     0 DNAT       tcp  --  ens160 *       0.0.0.0/0            0.0.0.0/0            tcp dpt:2222 to:192.168.26.36:22
    0     0 DNAT       tcp  --  ens160 *       0.0.0.0/0            0.0.0.0/0            tcp dpt:445 to:192.168.26.38

Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination         

Chain OUTPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination         

Chain POSTROUTING (policy ACCEPT 3487 packets, 447K bytes)
 pkts bytes target     prot opt in     out     source               destination         
39262 6081K MASQUERADE  all  --  *      ens160  0.0.0.0/0            0.0.0.0/0           
    0     0 MASQUERADE  all  --  *      ens160  192.168.26.32/28     0.0.0.0/0
```

| Regra | Tabela / cadeia | O que faz |
|:--|:--|:--|
| `-A POSTROUTING -o ens160 -j MASQUERADE` | `nat` / `POSTROUTING` | **NAT de saída:** tudo que sai pela placa externa recebe o IP externo do `gw`. Atende as VMs internas e o próprio `gw` |
| `-A POSTROUTING -s 192.168.26.32/28 -o ens160 -j MASQUERADE` | `nat` / `POSTROUTING` | Mesma função, restrita à rede do grupo |
| `-A PREROUTING -i ens160 -p udp --dport 53 -j DNAT --to-destination 192.168.26.34` | `nat` / `PREROUTING` | **DNS (UDP)** que chega ao `gw` vai para o `ns1` |
| `-A PREROUTING -i ens160 -p tcp --dport 53 ...` | `nat` / `PREROUTING` | **DNS (TCP)**, usado em respostas grandes e transferências de zona; por isso a porta 53 tem **duas regras** |
| `-A PREROUTING -i ens160 -p tcp --dport 80 ... --to-destination 192.168.26.36` | `nat` / `PREROUTING` | **Web:** porta 80 do `gw` → `www` |
| `-A PREROUTING -i ens160 -p tcp --dport 2222 ... --to-destination 192.168.26.36:22` | `nat` / `PREROUTING` | **SSH/SFTP do `www`:** porta **2222** do `gw` → porta **22** do `www` |
| `-A PREROUTING -i ens160 -p tcp --dport 445 ... --to-destination 192.168.26.38` | `nat` / `PREROUTING` | **Samba:** porta 445 do `gw` → `arquivos` |

| Opção do `iptables` | Significado |
|:--|:--|
| `-t nat` | Usa a tabela de NAT |
| `-A <cadeia>` | **Acrescenta** (`-A`) a regra à cadeia |
| `PREROUTING` / `POSTROUTING` | Cadeias aplicadas **antes** do roteamento (entrada) e **depois** (saída) |
| `-i` / `-o` | Placa de entrada / de saída |
| `-p tcp` / `-p udp`, `--dport` | Protocolo e porta de **destino** |
| `-j DNAT --to-destination IP[:porta]` | Troca o destino do pacote (e, se indicada, a porta) |
| `-j MASQUERADE` | Troca a origem pelo IP da placa de saída |
| `-s 192.168.26.32/28` | Só pacotes originados na rede do grupo |

**Tabela `filter` (firewall)**

```text
Chain FORWARD (policy DROP 77 packets, 4196 bytes)
 pkts bytes target     prot opt in     out     source               destination         
 110K 9670K ACCEPT     all  --  ens192 ens160  0.0.0.0/0            0.0.0.0/0            ctstate NEW,ESTABLISHED
 285K  617M ACCEPT     all  --  ens160 ens192  0.0.0.0/0            0.0.0.0/0            ctstate RELATED,ESTABLISHED
 3103  413K ACCEPT     all  --  *      *       0.0.0.0/0            0.0.0.0/0            ctstate RELATED,ESTABLISHED
    0     0 ACCEPT     all  --  ens192 ens160  192.168.26.32/28     0.0.0.0/0           
    0     0 ACCEPT     all  --  ens160 ens192  0.0.0.0/0            0.0.0.0/0            ctstate DNAT
```

| Regra (em ordem) | O que faz |
|:--|:--|
| `-i ens192 -o ens160 --ctstate NEW,ESTABLISHED -j ACCEPT` | Libera as conexões **novas e em andamento da rede interna para fora** |
| `-i ens160 -o ens192 --ctstate RELATED,ESTABLISHED -j ACCEPT` | Libera as **respostas** que voltam de fora para dentro |
| `--ctstate RELATED,ESTABLISHED -j ACCEPT` (sem placa) | Regra geral de respostas de conexões já autorizadas |
| `-s 192.168.26.32/28 -i ens192 -o ens160 -j ACCEPT` | Libera a saída da rede do grupo |
| `-i ens160 -o ens192 --ctstate DNAT -j ACCEPT` | Libera **somente o que entrou por uma das portas encaminhadas** (o estado `DNAT` marca esses pacotes) |
| **Política `FORWARD DROP`** | **Todo o resto é bloqueado.** Portanto, de fora só passam as portas 53, 80, 2222 e 445; `ldap` (389) e `bd` (3306) ficam inalcançáveis |

`ctstate` (módulo `conntrack`) é o **estado da conexão**: `NEW` (primeiro pacote), `ESTABLISHED` (conexão em andamento), `RELATED` (conexão relacionada a outra) e `DNAT` (pacote cujo destino foi trocado por uma regra de encaminhamento).

| Comando | O que mostra |
|:--|:--|
| `sudo iptables -L FORWARD -n -v` | Mostra as regras de encaminhamento, seus contadores e a política `DROP` |
| `sudo iptables -t nat -L -n -v` | Mostra as regras NAT, incluindo `MASQUERADE` e os encaminhamentos DNAT das portas publicadas |

<p align="center"><img src="../imagens/aula9/verificacoes_gw_pt_2.png" alt="Regras de firewall e NAT do `gw`" width="720"></p>

<p align="center"><em>Figura 8.2: Regras de firewall e NAT do `gw`</em></p>

> 🔎 **O que observar na figura:** A política `FORWARD DROP`, as cinco regras DNAT (53/UDP, 53/TCP, 80, 2222 e 445) e as regras `MASQUERADE`.

---

## 8.3 Modificações no Netplan das VMs

**O que mudou.** No relatório da Aula 9 as VMs usavam a `ens160` com `dhcp4: true` e a `ens192` só com IP e DNS, sem rota. Na configuração final, nas VMs internas (`ns1`, `ns2`, `www`, `bd`, `arquivos`, `ldap`):

| Mudança | Antes | Depois |
|:--|:--|:--|
| `ens160` | `dhcp4: true` (rota e DNS vindos do DHCP) | `dhcp4: false` com **só o IP fixo** (sem rota e sem DNS) |
| Rota padrão | pela `ens160` | pela **`ens192`**, via `192.168.26.33` (o `gw`) |
| DNS | do DHCP | `192.168.26.34` e `192.168.26.35`, com o domínio de busca do grupo |

**Por que isso é obrigatório.** As conexões que chegam pelo encaminhamento de portas entram **pelo `gw`**, e a **resposta precisa voltar por ele**, para ele desfazer a troca de endereço. Se a VM tivesse rota pela `ens160`, a resposta sairia direto pela placa externa e a conexão quebraria.

**Arquivo:** `/etc/netplan/00-installer-config.yaml` (em cada VM). Exemplo real do `ns1`:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:            # WAN - rede da turma
      dhcp4: false
      addresses:
        - 10.26.2.109/24
    ens192:            # LAN - rede privada do grupo (Local Network)
      dhcp4: false
      addresses:
        - 192.168.26.34/28
      routes:
        - to: default
          via: 192.168.26.33
      nameservers:
        search: [grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

No `gw` ocorre o oposto: a `ens160` leva a **rota padrão da rede da turma** (`10.26.2.1`) e os DNS do laboratório (`172.20.0.10` e `.11`), e a `ens192` leva só o IP da LAN. Arquivo real do `gw`:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:            # WAN - rede da turma
      dhcp4: false
      addresses:
        - 10.26.2.108/24
      routes: 
        - to: default
          via: 10.26.2.1
      nameservers:
        addresses: [172.20.0.10, 172.20.0.11] 
    ens192:            # LAN - rede privada do grupo (Local Network)
      dhcp4: false
      addresses:
        - 192.168.26.33/28
      nameservers:
        search: [grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

Tabelas de rotas resultantes (`ip route`):

```text
# ns1
default via 192.168.26.33 dev ens192 proto static 
10.26.2.0/24 dev ens160 proto kernel scope link src 10.26.2.109 
192.168.26.32/28 dev ens192 proto kernel scope link src 192.168.26.34

# gw
default via 10.26.2.1 dev ens160 proto static 
10.26.2.0/24 dev ens160 proto kernel scope link src 10.26.2.108 
192.168.26.32/28 dev ens192 proto kernel scope link src 192.168.26.33
```

| VM | `ens160` (externa, sem rota) | `ens192` (LAN) | Rota padrão |
|:--|:--|:--|:--|
| `ns1` | `10.26.2.109/24` | `192.168.26.34/28` | via `192.168.26.33` |
| `ns2` | `10.26.2.110/24` | `192.168.26.35/28` | via `192.168.26.33` |
| `www` | `10.26.2.111/24` | `192.168.26.36/28` | via `192.168.26.33` |
| `bd` | `10.26.2.112/24` | `192.168.26.37/28` | via `192.168.26.33` |
| `arquivos` | `10.26.2.113/24` | `192.168.26.38/28` | via `192.168.26.33` |
| `gw` | `10.26.2.108/24` | `192.168.26.33/28` | via `10.26.2.1` (`ens160`) |

Os arquivos de todas as VMs estão no [Anexo D](../anexos/anexo-d-netplan.md#d1-estado-final-rede-atrás-do-gw).

> **Cuidado ao aplicar.** Depois que a `ens160` perde a rota, o SSH **direto** na VM pela rede externa deixa de funcionar para quem está em outra rede. Use o `gw` como ponte (`ssh -J administrador@10.26.2.108 administrador@192.168.26.34`) e `sudo netplan try`, que desfaz a alteração sozinho em 120 s se você não confirmar.

### Prova de que a saída para a internet funciona pelo `gw`

Cada VM interna alcança a internet pela rota padrão do `gw` e pelo NAT. Resultado de `ping -c 2 1.1.1.1` no `arquivos` (VM interna) e no próprio `gw`:

```text
# arquivos
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=53 time=40.5 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=53 time=40.0 ms

--- 1.1.1.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 40.048/40.284/40.520/0.236 ms

# gw
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=54 time=39.8 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=54 time=39.8 ms

--- 1.1.1.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 39.779/39.787/39.795/0.008 ms
```

O `ttl` da VM interna (53) é uma unidade menor que o do `gw` (54): o pacote atravessou **um salto a mais**, o próprio `gw`. O mesmo `ping` funcionou em todas as VMs coletadas (`ns1`, `ns2`, `www`, `bd`, `arquivos` e `gw`).

| Comando | O que mostra |
|:--|:--|
| `ip -c route` | Exibe a tabela de rotas com cores; a rota padrão da VM interna deve apontar para `192.168.26.33` |
| `ping -c 2 1.1.1.1` | Envia dois pacotes de teste ao IP público e informa se a VM alcança a internet |

<p align="center"><img src="../imagens/aula9/teste_vm_ns1_NAT.png" alt="Rota padrão pelo `gw` e teste de conectividade externa no `ns1`" width="720"></p>

<p align="center"><em>Figura 8.3: Rota pelo `gw` e conectividade externa no `ns1`</em></p>

> 🔎 **O que observar na figura:** A rota padrão via `192.168.26.33` e as duas respostas do `ping`, sem perda de pacotes.

---

## 8.4 DNS e o acesso externo

O DNS do grupo responde **com os IPs internos** (`192.168.26.x`) a quem o consulta; **não há visões (*views*)** separando rede interna e externa. Por isso, **de fora da rede do grupo (computador do aluno, pela VPN), os serviços são alcançados pelo IP externo do `gw` (`10.26.2.108`)** e pela porta encaminhada correspondente (tabela da seção 8.1).

---

## 8.5 Testes de encaminhamento de portas (do computador do aluno, pela VPN)

| # | Porta | Comando (no computador do aluno) | Resultado esperado |
|:--:|:--|:--|:--|
| 1 | 80 | `curl.exe -s http://10.26.2.108/` ou o navegador em `http://10.26.2.108/` | Página do site, com o aviso de conexão ao MariaDB |
| 2 | 2222 | `sftp -P 2222 matheus.nascimento@10.26.2.108` e `ssh -p 2222 matheus.nascimento@10.26.2.108` | Chega ao `www` (a porta 2222 do `gw` vai para a 22 do `www`) |
| 3 | 445 | `dir \\10.26.2.108\publico` (Windows) ou `smbclient -L //10.26.2.108 -N` | Lista de compartilhamentos do `arquivos` |
| 4 | 53 | `nslookup www.grupo2.bsi-26-2.maceio.lab 10.26.2.108` | Resposta do `ns1` pela porta 53 do `gw` |
| 5 | 2222 | `ssh -p 2222 novato@10.26.2.108` | Recusado (só SFTP) |
| 6 | — | `Test-NetConnection 10.26.2.108 -Port 389` e `-Port 3306` | **Sem conexão**: `ldap` e `bd` não são publicados |

| Opção | Significado |
|:--|:--|
| `sftp -P 2222` / `ssh -p 2222` | Escolhe a **porta** (`-P` maiúsculo no `sftp`, `-p` minúsculo no `ssh`) |
| `Test-NetConnection host -Port N` | Testa (no PowerShell) se a porta aceita conexão; `TcpTestSucceeded : False` indica porta fechada ou bloqueada |
| `curl.exe -s` | Silencioso, sem barra de progresso |

> 📸 **EVIDÊNCIA A INSERIR:** a saída de cada teste acima, executados no computador do aluno. No `gw`, os contadores de pacotes das regras `DNAT` (`iptables -t nat -L PREROUTING -n -v`) passam de `0` quando o teste funciona, e isso também serve de prova.

---

[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 7. SFTP restrito](07-sftp-restrito.md) · [Próximo: 9. Testes integrados ➡](09-testes-integrados.md)
