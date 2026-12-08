[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 7. SFTP restrito](07-sftp-restrito.md) · **8. Gateway, NAT e encaminhamento de portas** · [Próximo: 9. Testes integrados ➡](09-testes-integrados.md)

---

# 8. Gateway (`gw`): roteamento, NAT, encaminhamento de portas e netplan das VMs

> ⚠️ **STATUS — CONFERIR ANTES DE ENTREGAR.** Este módulo descreve a **fase em que a rede do grupo passa a ficar atrás do `gw`** (documento `projeto-final/migracao-vpn.md`, seção 6). Os relatórios das Aulas 9, 10 e 11 não trazem capturas dessa fase. Os comandos abaixo já estão com os **valores do Grupo 2**, mas **cada passo precisa ser executado/confirmado e acompanhado de evidência** (marcadas com 📸). Onde o grupo já executou, basta anexar as capturas; onde não executou, o procedimento serve de roteiro.

## 8.1 Conceitos

| Termo | Definição |
|:--|:--|
| **Gateway** (`gw`) | VM com duas placas: a **WAN** (`ens160`, rede externa `10.26.2.0/24`) e a **LAN** (`ens192`, rede do grupo). Liga a rede interna ao resto do mundo. |
| **Encaminhamento de pacotes** (`ip_forward`) | Permite ao Linux **repassar pacotes entre as placas**, como um roteador. Vem desligado por padrão. |
| **NAT / `MASQUERADE`** | *Network Address Translation*: o `gw` troca o IP de **origem** dos pacotes da rede interna pelo **IP externo do `gw`**, para as VMs internas acessarem a internet. |
| **Encaminhamento de portas (DNAT)** | O inverso: o que chega a uma **porta do `gw`** é repassado a um **servidor interno**. Permite que o computador do aluno, pela VPN, alcance serviços que estão em IPs privados. |
| **Firewall (`FORWARD`)** | Decide quais pacotes o `gw` repassa. A política passa a ser **bloquear tudo (`DROP`)** e liberar só o necessário. |
| ***Backend*** | Servidor que só os outros servidores usam (`ldap`, `bd`, `ns2`): fica **somente na rede interna**, sem porta encaminhada. |

**Quais serviços ficam publicados no IP externo do `gw` (`10.26.2.108`)**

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

## 8.2 Configuração no `gw` (fazer **primeiro**)

### 8.2.1 Ligar o encaminhamento de pacotes

```bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo nano /etc/sysctl.conf        # acrescentar a linha: net.ipv4.ip_forward=1
sudo sysctl net.ipv4.ip_forward   # deve mostrar "= 1"
```

| Comando | Significado |
|:--|:--|
| `sysctl -w ...=1` | Liga agora (some no *reboot*) |
| Linha em `/etc/sysctl.conf` | Faz o ajuste **persistir** após reiniciar |
| `sysctl net.ipv4.ip_forward` | **Confere** o valor atual |

### 8.2.2 NAT de saída

```bash
sudo iptables -t nat -A POSTROUTING -s 192.168.26.32/28 -o ens160 -j MASQUERADE
```

| Parte | Significado |
|:--|:--|
| `-t nat` | Usa a tabela de NAT |
| `-A POSTROUTING` | **Acrescenta** (`-A`) regra na cadeia aplicada **depois** do roteamento, na saída |
| `-s 192.168.26.32/28` | Só para pacotes **originados** na rede do Grupo 2 |
| `-o ens160` | Que saem pela placa **externa** |
| `-j MASQUERADE` | Troca a origem pelo IP da `ens160` (`10.26.2.108`) |

### 8.2.3 Encaminhamento de portas (DNAT)

```bash
sudo iptables -t nat -A PREROUTING -i ens160 -p udp --dport 53   -j DNAT --to-destination 192.168.26.34
sudo iptables -t nat -A PREROUTING -i ens160 -p tcp --dport 53   -j DNAT --to-destination 192.168.26.34
sudo iptables -t nat -A PREROUTING -i ens160 -p tcp --dport 80   -j DNAT --to-destination 192.168.26.36
sudo iptables -t nat -A PREROUTING -i ens160 -p tcp --dport 2222 -j DNAT --to-destination 192.168.26.36:22
sudo iptables -t nat -A PREROUTING -i ens160 -p tcp --dport 445  -j DNAT --to-destination 192.168.26.38
```

| Parte | Significado |
|:--|:--|
| `-A PREROUTING` | Cadeia aplicada **antes** do roteamento, na **entrada** do pacote |
| `-i ens160` | Só para o que **chega** pela placa externa |
| `-p tcp` / `-p udp` | Protocolo (o DNS usa **os dois**; por isso a porta 53 tem **duas regras**) |
| `--dport 80` | Porta de **destino** do pacote |
| `-j DNAT --to-destination IP[:porta]` | Troca o destino: o pacote passa a ir para o servidor interno (e, se indicada, outra porta — `2222` → `22`) |

### 8.2.4 Firewall (`FORWARD` com política `DROP`)

```bash
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A FORWARD -i ens192 -o ens160 -s 192.168.26.32/28 -j ACCEPT
sudo iptables -A FORWARD -i ens160 -o ens192 -m conntrack --ctstate DNAT -j ACCEPT
sudo iptables -P FORWARD DROP
```

| Regra | Efeito |
|:--|:--|
| `... --ctstate ESTABLISHED,RELATED -j ACCEPT` | Aceita as **respostas** de conexões já autorizadas |
| `-i ens192 -o ens160 -s 192.168.26.32/28` | Libera a **saída** da rede interna para fora |
| `-i ens160 -o ens192 --ctstate DNAT` | Libera **somente** o que entrou por uma das portas encaminhadas |
| `-P FORWARD DROP` | **Política padrão: bloquear** tudo o que não foi liberado acima. É a **última** regra, para não cortar o acesso durante a configuração |

**Conferir e tornar permanente**

```bash
sudo iptables -L FORWARD -n -v
sudo iptables -t nat -L -n -v
sudo netfilter-persistent save      # pacote iptables-persistent: regras sobrevivem ao reboot
```

> 📸 **EVIDÊNCIA A INSERIR:** `sysctl net.ipv4.ip_forward`, `iptables -t nat -L -n -v` (mostrando o `MASQUERADE` e as cinco regras de `DNAT`) e `iptables -L FORWARD -n -v` (mostrando a política `DROP`).

---

## 8.3 Modificações no Netplan das VMs

Nas VMs `ns1`, `ns2`, `www`, `bd`, `arquivos` e `ldap`, a **rota padrão passa a ser o `gw`**, e a `ens160` **mantém o IP**, mas fica **sem gateway, sem rotas e sem DNS**.

**Por que isso é obrigatório.** As conexões que chegam pelo encaminhamento de portas entram **pelo `gw`**, e a **resposta precisa voltar por ele**, para ele desfazer a troca de endereço. Se a VM tivesse uma rota para a VPN pela `ens160`, a resposta sairia direto pela placa externa e a conexão quebraria.

**Arquivo:** `/etc/netplan/00-installer-config.yaml` (em cada VM). Exemplo para o `ns1`, com as **diferenças em relação ao arquivo da primeira fase** marcadas:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:                          # rede externa: só o IP, sem rotas
      dhcp4: false                   # <- ALTERADO (antes: dhcp4: true)
      addresses:                     # <- ACRESCENTADO: IP fixo, o mesmo que a VM já usava
        - 10.26.2.109/24             # <- ACRESCENTADO
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.34/28
      routes:                        # <- ACRESCENTADO: rota padrão pelo gw
        - to: default                # <- ACRESCENTADO
          via: 192.168.26.33         # <- ACRESCENTADO: LAN do gw
      nameservers:
        addresses: [192.168.26.34, 192.168.26.35]
        search: [grupo2.bsi-26-2.maceio.lab]
```

| Mudança | Por quê |
|:--|:--|
| `ens160` sem DHCP, só com o IP fixo | Tira da `ens160` a rota padrão e o DNS que o DHCP entregava |
| `routes: to: default via 192.168.26.33` na `ens192` | A saída para a internet agora é **pelo `gw`** |
| `nameservers` só na `ens192` | O DNS é o `ns1`/`ns2` do grupo, pela rede interna |

**IPs de cada VM nesta fase**

| VM | `ens160` (externa, sem rota) | `ens192` (LAN) | Rota padrão |
|:--|:--|:--|:--|
| `ns1` | `10.26.2.109/24` | `192.168.26.34/28` | via `192.168.26.33` |
| `ns2` | `10.26.2.110/24` | `192.168.26.35/28` | via `192.168.26.33` |
| `www` | `10.26.2.111/24` | `192.168.26.36/28` | via `192.168.26.33` |
| `bd` | `10.26.2.112/24` | `192.168.26.37/28` | via `192.168.26.33` |
| `arquivos` | `10.26.2.113/24` | `192.168.26.38/28` | via `192.168.26.33` |
| `ldap` | `10.26.2.114/24` | `192.168.26.39/28` | via `192.168.26.33` |
| `gw` | `10.26.2.108/24` (**não alterar**) | `192.168.26.33/28` | pela `ens160` (rede externa) |

> **Cuidado.** Depois de aplicar, o SSH pela VPN **direto na VM deixa de funcionar** (a `ens160` não tem mais rota). Antes de aplicar, abra uma **segunda sessão** pelo `gw`, que serve de ponte (`-J`, *jump*):
>
> ```bash
> ssh -J administrador@10.26.2.108 administrador@192.168.26.34
> sudo netplan try        # na sessão pelo gw: aplica e desfaz sozinho em 120 s se você não confirmar com Enter
> ip -c route             # a rota padrão deve apontar para 192.168.26.33
> ping -c 2 1.1.1.1       # saída para a internet pelo NAT do gw
> ```

> 📸 **EVIDÊNCIA A INSERIR:** o arquivo do Netplan **depois** da modificação (de ao menos uma VM, de preferência de todas), `ip -c route` com a rota padrão pelo `gw` e o `ping -c 2 1.1.1.1` de uma VM interna.

Os arquivos completos estão no [Anexo D](../anexos/anexo-d-netplan.md#d2-fase-com-a-rede-atrás-do-gw).

---

## 8.4 DNS interno e externo (*views*)

Com a rede atrás do `gw`, o mesmo nome precisa devolver **IPs diferentes** conforme quem pergunta:

| Nome | Para a rede interna | Para quem está fora (VPN) |
|:--|:--|:--|
| `www`, `arquivos`, `ns1` | IP interno (`192.168.26.x`) | IP externo do `gw` (`10.26.2.108`) |
| `ldap`, `bd`, `ns2` | IP interno (`192.168.26.x`) | **Não existe** |

No BIND isso se faz com **visões** (`view`): cada visão tem a sua cópia da zona e o BIND a escolhe pelo IP de quem pergunta (`match-clients`). O procedimento detalhado, com os arquivos `db.grupo2.interna` e `db.grupo2.externa`, está na seção 6.5 de `projeto-final/migracao-vpn.md` do repositório da disciplina.

> ⚠️ **CONFERIR:** confirmar se o grupo implementou as *views* e, em caso afirmativo, copiar o `named.conf.local` e as duas zonas para o [Anexo C](../anexos/anexo-c-bind9.md).

---

## 8.5 Testes de encaminhamento de portas (do computador do aluno, pela VPN)

| # | Porta | Comando (no computador do aluno) | Resultado esperado |
|:--:|:--|:--|:--|
| 1 | 53 | `dig @10.26.2.108 www.grupo2.bsi-26-2.maceio.lab +short` | IP externo do `gw` (visão externa) |
| 2 | 80 | `curl -s http://10.26.2.108/ \| grep -o 'Conectado[^<]*'` ou o navegador em `http://10.26.2.108/` | Página do site, com o aviso de conexão ao MariaDB |
| 3 | 2222 | `sftp -P 2222 matheus.nascimento@10.26.2.108` e `ssh -p 2222 matheus.nascimento@10.26.2.108` | Chega ao `www` (a porta 2222 do `gw` vai para a 22 do `www`) |
| 4 | 445 | `smbclient -L //10.26.2.108 -N` ou o Explorador de Arquivos: `\\10.26.2.108\publico` | Lista de compartilhamentos do `arquivos` |
| 5 | — | `ssh -p 2222 novato@10.26.2.108` | Recusado (só SFTP) |
| 6 | — | `nc -vz 10.26.2.108 389` e `nc -vz 10.26.2.108 3306` | **Sem conexão**: `ldap` e `bd` não são publicados |

| Opção | Significado |
|:--|:--|
| `sftp -P 2222` / `ssh -p 2222` | Escolhe a **porta** (`-P` maiúsculo no `sftp`, `-p` minúsculo no `ssh`) |
| `nc -vz host porta` | Testa se a porta aceita conexão (`-v` detalhado, `-z` só verifica, sem enviar dados) |

> 📸 **EVIDÊNCIA A INSERIR:** uma captura para cada teste acima. O 6 prova que o *firewall* só expõe o necessário.

---

[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 7. SFTP restrito](07-sftp-restrito.md) · [Próximo: 9. Testes integrados ➡](09-testes-integrados.md)
