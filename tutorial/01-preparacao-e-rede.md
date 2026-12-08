[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · **1. Preparação e rede** · [Próximo: 2. DNS ➡](02-dns-bind9.md)

---

# 1. Preparação das VMs e da rede

## 1.1 O que será feito e por quê

Antes de instalar qualquer serviço, cada uma das VMs do Grupo 2 precisa de **identidade** (um nome) e de **endereço** (um IP fixo na rede interna). Sem isso, o DNS (módulo 2) não tem o que publicar, e o LDAP, o Samba e o site (módulos 3 a 7) não conseguem se localizar pelo nome.

| Etapa | O que muda | Onde está o arquivo | Seção |
|:--|:--|:--|:--:|
| Conta de superusuário | Confirmar que o `administrador` existe em todas as VMs | `/etc/passwd`, `/etc/shadow` | [1.2](#12-o-superusuário-administrador) |
| Hostname | Cada VM recebe o nome FQDN do seu serviço | `/etc/hostname`, `/etc/hosts` | [1.3](#13-hostnames-e-etchosts) |
| Rede interna | A placa `ens192` recebe o IP fixo da LAN do grupo | `/etc/netplan/00-installer-config.yaml` | [1.4](#14-endereçamento-com-netplan) |

Os IPs e nomes de todas as VMs estão na [tabela do ambiente](../projeto-final.md#4-ambiente).

---

## 1.2 O superusuário `administrador`

**O que é.** `administrador` é a conta local com privilégios de superusuário (pode usar `sudo`) que existe em **todas** as VMs do grupo. Ela não vem do LDAP.

**Como ela chegou às VMs.** As VMs do LabRedes são entregues já com essa conta, com a mesma senha da Etapa 1 do laboratório (conforme o documento `projeto-final/migracao-vpn.md` do repositório da disciplina, seção 4: *"o usuário `administrador` e a senha são os mesmos da Etapa 1"*). Para conferir em qualquer VM:

```bash
getent passwd administrador     # mostra a linha da conta, vinda de /etc/passwd
id administrador                # mostra UID e os grupos (deve incluir "sudo")
```

> ⚠️ **CONFERIR:** rodar os dois comandos acima em cada uma das 7 VMs e anexar uma captura (basta uma por VM, ou uma única captura de um `for` com `ssh`).

**Por que ela está em todas as VMs.** Existem três motivos, que valem a pena explicar na apresentação:

1. **Acesso antes do LDAP existir.** Todo o trabalho dos módulos 1 e 2 (rede e DNS) foi feito entrando por SSH como `administrador`, porque os usuários dos integrantes só passam a existir no módulo 3.
2. **Acesso se o LDAP ou o DNS caírem.** O Linux procura usuários primeiro nos arquivos locais (`files`) e só depois no SSSD (`sss`), conforme a linha `passwd: files sss` do `/etc/nsswitch.conf`. Como o `administrador` está em `/etc/passwd`, o login dele funciona mesmo que o servidor `ldap` esteja desligado.
3. **Evitar conflito com as contas do LDAP.** O `administrador` não tem o mesmo nome de nenhum integrante, então não "esconde" nenhuma conta do diretório (ver [módulo 4, seção 4.1](04-login-unificado-sssd.md#42-remover-as-contas-locais-dos-integrantes)).

> **Terminologia.** Neste relatório a conta é chamada de **superusuário `administrador`**. O termo *contingência* não é usado, porque a conta não é só reserva: ela é a conta de administração do sistema durante todo o projeto.

---

## 1.3 Hostnames e `/etc/hosts`

**Objetivo.** Dar a cada VM o nome FQDN (*Fully Qualified Domain Name*, nome completo com domínio) do seu serviço, e deixar que o DNS — e não um arquivo copiado à mão em cada máquina — responda pelos nomes das *outras* VMs.

**Arquivos alterados**

| Arquivo | Onde fica | Para que serve |
|:--|:--|:--|
| `/etc/hostname` | em cada VM | Guarda o nome da própria máquina (alterado pelo `hostnamectl`) |
| `/etc/hosts` | em cada VM | Tabela estática nome → IP, consultada *antes* do DNS (`hosts: files dns` no `/etc/nsswitch.conf`) |

**Passo 1 — definir o hostname** (exemplo para a VM `ns1`; repetir em cada VM com o seu nome):

```bash
sudo hostnamectl set-hostname ns1.grupo2.bsi-26-2.maceio.lab
```

O comando `hostnamectl set-hostname` grava o nome em `/etc/hostname` e o aplica na hora, sem reiniciar. Foi usado o FQDN completo (e não só `ns1`) porque o domínio do grupo é parte da identidade da máquina nos testes de DNS.

**Passo 2 — limpar o `/etc/hosts`.** Antes do DNS, o `/etc/hosts` continha uma linha para cada VM do grupo. Agora o DNS faz esse papel, então **foram removidas todas as linhas das outras máquinas** e ficaram só o *loopback* e a linha `127.0.1.1` com o nome da própria VM:

```bash
sudo nano /etc/hosts
```

Conteúdo final no `ns1`:

```text
127.0.0.1   localhost
127.0.1.1   ns1.grupo2.bsi-26-2.maceio.lab ns1
```

| Linha | Significado |
|:--|:--|
| `127.0.0.1 localhost` | A própria máquina, pelo nome `localhost` |
| `127.0.1.1 <FQDN> <nome curto>` | Convenção do Debian/Ubuntu: a máquina se resolve pelo próprio nome sem precisar de rede |

**Por que remover as outras linhas?** Se `ns1` tivesse no `/etc/hosts` um IP antigo para `www`, o sistema responderia com ele e **nunca perguntaria ao DNS**. Qualquer erro no DNS ficaria escondido, e uma alteração de IP na zona não valeria para essa VM.

**Verificação**

```bash
hostname -f        # nome completo: ns1.grupo2.bsi-26-2.maceio.lab
cat /etc/hosts     # só as duas linhas acima
```

### Evidências por VM

<p align="center"><img src="../imagens/aula9/hostname-gw.png" alt="Hostname do `gw`" width="720"></p>

<p align="center"><em>Figura 1.1: Hostname do `gw`</em></p>

> 🔎 **O que observar na figura:** Na saída do comando, o nome completo `gw.grupo2.bsi-26-2.maceio.lab`.


<p align="center"><img src="../imagens/aula9/etc_hosts_gw.png" alt="`/etc/hosts` do `gw`" width="720"></p>

<p align="center"><em>Figura 1.2: `/etc/hosts` do `gw`</em></p>

> 🔎 **O que observar na figura:** Somente as linhas de `localhost` e `127.0.1.1`; nenhuma outra VM listada.


<p align="center"><img src="../imagens/aula9/hostname-ns1.png" alt="Hostname do `ns1`" width="720"></p>

<p align="center"><em>Figura 1.3: Hostname do `ns1`</em></p>

> 🔎 **O que observar na figura:** O FQDN do DNS primário.


<p align="center"><img src="../imagens/aula9/etc_hosts_ns1.png" alt="`/etc/hosts` do `ns1`" width="720"></p>

<p align="center"><em>Figura 1.4: `/etc/hosts` do `ns1`</em></p>

> 🔎 **O que observar na figura:** Somente `localhost` e `127.0.1.1`.


<p align="center"><img src="../imagens/aula9/hostname-ns2.png" alt="Hostname do `ns2`" width="720"></p>

<p align="center"><em>Figura 1.5: Hostname do `ns2`</em></p>

> 🔎 **O que observar na figura:** O FQDN do DNS secundário.


<p align="center"><img src="../imagens/aula9/etc_hosts_ns2.png" alt="`/etc/hosts` do `ns2`" width="720"></p>

<p align="center"><em>Figura 1.6: `/etc/hosts` do `ns2`</em></p>

> 🔎 **O que observar na figura:** Somente `localhost` e `127.0.1.1`.


<p align="center"><img src="../imagens/aula9/hostname-www.png" alt="Hostname do `www`" width="720"></p>

<p align="center"><em>Figura 1.7: Hostname do `www`</em></p>

> 🔎 **O que observar na figura:** O FQDN do servidor web.


<p align="center"><img src="../imagens/aula9/etc_hosts_www.png" alt="`/etc/hosts` do `www`" width="720"></p>

<p align="center"><em>Figura 1.8: `/etc/hosts` do `www`</em></p>

> 🔎 **O que observar na figura:** Somente `localhost` e `127.0.1.1`.


<p align="center"><img src="../imagens/aula9/hostname-db.png" alt="Hostname do `bd`" width="720"></p>

<p align="center"><em>Figura 1.9: Hostname do `bd`</em></p>

> 🔎 **O que observar na figura:** O FQDN do banco de dados.


<p align="center"><img src="../imagens/aula9/etc_hosts_bd.png" alt="`/etc/hosts` do `bd`" width="720"></p>

<p align="center"><em>Figura 1.10: `/etc/hosts` do `bd`</em></p>

> 🔎 **O que observar na figura:** Somente `localhost` e `127.0.1.1`.


<p align="center"><img src="../imagens/aula9/hostname-arquivos.png" alt="Hostname do servidor `arquivos`" width="720"></p>

<p align="center"><em>Figura 1.11: Hostname do servidor `arquivos`</em></p>

> 🔎 **O que observar na figura:** O FQDN do servidor Samba.


<p align="center"><img src="../imagens/aula9/etc_hosts_arquivos.png" alt="`/etc/hosts` do servidor `arquivos`" width="720"></p>

<p align="center"><em>Figura 1.12: `/etc/hosts` do servidor `arquivos`</em></p>

> 🔎 **O que observar na figura:** Somente `localhost` e `127.0.1.1`.


<p align="center"><img src="../imagens/aula9/hostname-ldap.png" alt="Hostname do `ldap`" width="720"></p>

<p align="center"><em>Figura 1.13: Hostname do `ldap`</em></p>

> 🔎 **O que observar na figura:** O FQDN do servidor de diretório.


<p align="center"><img src="../imagens/aula9/etc_hosts_ldap.png" alt="`/etc/hosts` do `ldap`" width="720"></p>

<p align="center"><em>Figura 1.14: `/etc/hosts` do `ldap`</em></p>

> 🔎 **O que observar na figura:** Somente `localhost` e `127.0.1.1`.


---

## 1.4 Endereçamento com Netplan

**O que é o Netplan.** É a ferramenta do Ubuntu Server que lê arquivos **YAML** e configura as placas de rede (por baixo, usa o `systemd-networkd`, indicado na linha `renderer: networkd`). YAML é um formato em que **a indentação (espaços, nunca *tab*) faz parte da sintaxe**.

**Onde fica o arquivo.** `/etc/netplan/00-installer-config.yaml`, em cada VM.

**As duas placas de rede.** Todas as VMs têm duas interfaces:

| Interface | Rede | Uso | Mexemos nela? |
|:--|:--|:--|:--|
| `ens160` | Externa (`10.26.2.0/24`, acesso pela VPN) | Gerenciamento por SSH | **Não.** Fica como veio (DHCP), para não perder o acesso à VM |
| `ens192` | Interna do grupo (`192.168.26.32/28`) | Comunicação entre as VMs e serviços | **Sim.** Recebe o IP fixo e o DNS do grupo |

**Como era e como ficou.** O arquivo já trazia o bloco da `ens160`. O trabalho foi **acrescentar o bloco da `ens192`** (as linhas marcadas com `# <- ACRESCENTADO`). Exemplo completo para o `ns1`:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:                     # rede externa / gerenciamento: não alterada
      dhcp4: true
    ens192:                     # <- ACRESCENTADO: LAN do Grupo 2
      dhcp4: false              # <- ACRESCENTADO: IP fixo, sem DHCP
      addresses:                # <- ACRESCENTADO
        - 192.168.26.34/28      # <- ACRESCENTADO: IP da VM + máscara /28
      nameservers:              # <- ACRESCENTADO
        search: [grupo2.bsi-26-2.maceio.lab]     # domínio de busca
        addresses: [192.168.26.34, 192.168.26.35] # ns1 e ns2
```

| Linha | O que faz |
|:--|:--|
| `version: 2` | Versão da sintaxe do Netplan |
| `renderer: networkd` | Quem aplica a configuração no sistema |
| `dhcp4: false` | A `ens192` não pede IP a um servidor DHCP; usa o IP escrito abaixo |
| `addresses: - 192.168.26.34/28` | IP da VM e tamanho da rede. `/28` = máscara `255.255.255.240` = 16 endereços (14 utilizáveis) |
| `nameservers.addresses` | Servidores DNS que a VM consulta: `ns1` e `ns2` do grupo |
| `nameservers.search` | **Domínio de busca**: ao digitar `ping www`, o sistema tenta `www.grupo2.bsi-26-2.maceio.lab` |

**IP de cada VM na `ens192`** (a única linha que muda entre os arquivos é `addresses`; os arquivos completos estão no [Anexo D](../anexos/anexo-d-netplan.md)):

| VM | IP da `ens192` |
|:--|:--|
| `gw` | `192.168.26.33/28` |
| `ns1` | `192.168.26.34/28` |
| `ns2` | `192.168.26.35/28` |
| `www` | `192.168.26.36/28` |
| `bd` | `192.168.26.37/28` |
| `arquivos` | `192.168.26.38/28` |
| `ldap` | `192.168.26.39/28` |

**Aplicar a configuração**

```bash
sudo netplan try      # aplica e desfaz sozinho em 120 s se você não confirmar com Enter (mais seguro por SSH)
sudo netplan apply    # aplica de forma definitiva
ip -c -4 a            # confere: a ens192 deve mostrar o IP escolhido
```

**Verificação**

```bash
ip -c -4 a                    # a ens192 aparece com 192.168.26.x/28
ping -c 2 192.168.26.34       # teste de rede interna por IP (antes de existir DNS)
```

### Evidências por VM

<p align="center"><img src="../imagens/aula9/netplan_gw.png" alt="Configuração de rede do `gw`" width="720"></p>

<p align="center"><em>Figura 1.15: Configuração de rede do `gw`</em></p>

> 🔎 **O que observar na figura:** O bloco `ens192` com o IP `192.168.26.33/28`.


<p align="center"><img src="../imagens/aula9/netplan_ns1.png" alt="Configuração de rede do `ns1`" width="720"></p>

<p align="center"><em>Figura 1.16: Configuração de rede do `ns1`</em></p>

> 🔎 **O que observar na figura:** O bloco `ens192` com `192.168.26.34/28` e os `nameservers`.


<p align="center"><img src="../imagens/aula9/netplan_ns2.png" alt="Configuração de rede do `ns2`" width="720"></p>

<p align="center"><em>Figura 1.17: Configuração de rede do `ns2`</em></p>

> 🔎 **O que observar na figura:** O bloco `ens192` com `192.168.26.35/28`.


<p align="center"><img src="../imagens/aula9/netplan_www.png" alt="Configuração de rede do `www`" width="720"></p>

<p align="center"><em>Figura 1.18: Configuração de rede do `www`</em></p>

> 🔎 **O que observar na figura:** O bloco `ens192` com `192.168.26.36/28`.


<p align="center"><img src="../imagens/aula9/netplan_bd.png" alt="Configuração de rede do `bd`" width="720"></p>

<p align="center"><em>Figura 1.19: Configuração de rede do `bd`</em></p>

> 🔎 **O que observar na figura:** O bloco `ens192` com `192.168.26.37/28`.


<p align="center"><img src="../imagens/aula9/netplan_arquivos.png" alt="Configuração de rede do servidor `arquivos`" width="720"></p>

<p align="center"><em>Figura 1.20: Configuração de rede do servidor `arquivos`</em></p>

> 🔎 **O que observar na figura:** O bloco `ens192` com `192.168.26.38/28`.


<p align="center"><img src="../imagens/aula9/netplan_ldap.png" alt="Configuração de rede do `ldap`" width="720"></p>

<p align="center"><em>Figura 1.21: Configuração de rede do `ldap`</em></p>

> 🔎 **O que observar na figura:** O bloco `ens192` com `192.168.26.39/28`.


### Problema encontrado: rota padrão duplicada

Ao tentar acrescentar `routes: - to: default via: 192.168.26.33` na `ens192`, o Netplan avisou sobre conflito (*Problem encountered while validating default route consistency*), porque a `ens160` (DHCP) **já fornecia uma rota padrão**. Uma VM com duas rotas padrão pode mandar as respostas do SSH por outra placa e derrubar a conexão.

**Solução adotada na primeira fase:** manter na `ens192` apenas `addresses` e `nameservers`, sem rota padrão, preservando o SSH pela VPN. **Na fase de rede atrás do `gw`**, a rota padrão passa para o `gw` e a `ens160` perde a rota — essa alteração do Netplan está documentada no [módulo 8](08-gateway-nat-encaminhamento.md#83-modificações-no-netplan-das-vms).

---

[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [Próximo: 2. DNS ➡](02-dns-bind9.md)
