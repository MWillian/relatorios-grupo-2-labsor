# Relatório Técnico — Aula 09: Infraestrutura de DNS com BIND9

## 1\. Identificação

* **Título da Prática:** Prática de Laboratório — Aula 09: Implantação de Servidor DNS Autoritativo e Secundário com BIND9
* **Disciplina:** Laboratório de Sistemas Operacionais e Redes (LSOR) — BSI, IFAL Campus Maceió
* **Professor:** Me. Alaelson de Castro Jatobá Neto
* **Turma:** `bsi-26-2` (2026.2)
* **Grupo:** Grupo 2
* **Data:** 11/11/2026
* **Integrantes (Nome completo / Usuário / Matrícula):**  
  * Matheus Nascimento (`matheus.nascimento`). Matrícula: 2023002369;
  * José Duda (`jose.duda`). Matrícula: 2023002289;
  * Daniel Costa (`daniel.costa`). Matrícula: 2023000622;
  * Mateus Santos (`mateus.santos`). Matrícula: 2023002055.
  * Administrador (`administrador` — Conta de manutenção)

---

## 2\. Objetivo

Esta prática tem como objetivo implementar, configurar e validar a infraestrutura de resolução de nomes (DNS) autoritativa da rede privada do **Grupo 2** utilizando o **BIND9**.

A solução estabelece o servidor **`ns1`** (`192.168.26.34`) como DNS primário e o servidor **`ns2`** (`192.168.26.35`) como DNS secundário, garantindo redundância, notificação ativa de alterações e transferência de zona automática (*AXFR*). O ambiente permite a resolução direta e reversa dos nomes internos do domínio `grupo2.bsi-26-2.maceio.lab`, eliminação da dependência de tabelas estáticas `/etc/hosts` nas VMs clientes e encaminhamento (*forwarding*) de consultas externas para a internet.

---

## 3\. Ambiente

* **Hipervisor / Infraestrutura:** Ambiente virtualizado vSphere / VMware acessado via VPN
* **Sistema Operacional:** Ubuntu Server 26.04.1 LTS (Modo CLI)
* **Domínio Oficial (FQDN):** `grupo2.bsi-26-2.maceio.lab`
* **Sub-rede LAN Privada do Grupo:** `192.168.26.32/28` (Máscara: `255.255.255.240`, Broadcast: `192.168.26.47`)
* **Encaminhadores Externos (Forwarders):** `172.20.0.10`, `172.20.0.11`

&gt; ℹ️ **Nota sobre as Interfaces de Rede:** Todas as 7 VMs foram provisionadas originalmente com duas interfaces de rede: a **`ens160`** (WAN / Acesso externo via VPN para gerenciamento SSH) e a **`ens192`** (LAN interna do Grupo 2 em `192.168.26.32/28`).

### Tabela de Mapeamento de IPs e Serviços do Grupo 2

| Host (VM)      | Interface WAN (`ens160`) | Interface LAN (`ens192`) | FQDN Oficial                          | Função no Projeto                |
| -------------- | ------------------------ | ------------------------ | ------------------------------------- | -------------------------------- |
| **`gw`**       | `10.26.2.108/24`         | `192.168.26.33/28`       | `gw.grupo2.bsi-26-2.maceio.lab`       | Gateway / NAT / Roteamento       |
| **`ns1`**      | `10.26.2.109/24`         | `192.168.26.34/28`       | `ns1.grupo2.bsi-26-2.maceio.lab`      | **DNS Primário (BIND9)**         |
| **`ns2`**      | `10.26.2.110/24`         | `192.168.26.35/28`       | `ns2.grupo2.bsi-26-2.maceio.lab`      | **DNS Secundário (BIND9)**       |
| **`www`**      | `10.26.2.111/24`         | `192.168.26.36/28`       | `www.grupo2.bsi-26-2.maceio.lab`      | Servidor Web (Apache/PHP) / SFTP |
| **`bd`**       | `10.26.2.112/24`         | `192.168.26.37/28`       | `bd.grupo2.bsi-26-2.maceio.lab`       | Banco de Dados (MariaDB)         |
| **`arquivos`** | `10.26.2.113/24`         | `192.168.26.38/28`       | `arquivos.grupo2.bsi-26-2.maceio.lab` | Servidor de Arquivos (Samba)     |
| **`ldap`**     | `10.26.2.114/24`         | `192.168.26.39/28`       | `ldap.grupo2.bsi-26-2.maceio.lab`     | Diretório OpenLDAP               |

---

## 4\. Procedimento Passo a Passo

### 4.1\. Ajuste de Hostnames e Limpeza do `/etc/hosts`

Em todas as 7 VMs do grupo, atribuiu-se o hostname FQDN correspondente via `hostnamectl` e removeu-se do `/etc/hosts` os mapeamentos estáticos das demais máquinas, mantendo apenas o apontamento local de loopback.

```
# Exemplo executado na VM2 (ns1)
sudo hostnamectl set-hostname ns1.grupo2.bsi-26-2.maceio.lab

```

Conteúdo configurado no `/etc/hosts` da VM `ns1`:

```
127.0.0.1   localhost
127.0.1.1   ns1.grupo2.bsi-26-2.maceio.lab ns1

```

#### Evidências de Hostname e `/etc/hosts` por máquina:

##### 1\. Gateway (`gw`)

![Hostname GW](imagens/aula9/hostname-gw.png) *Figura 4.1.1: Hostname configurado no Gateway (gw).*

![/etc/hosts GW](imagens/aula9/etc_hosts_gw.png) *Figura 4.1.2: Arquivo /etc/hosts limpo no Gateway (gw).*

##### 2\. DNS Primário (`ns1`)

![Hostname NS1](imagens/aula9/hostname-ns1.png) *Figura 4.1.3: Hostname configurado no DNS Primário (ns1).*

![/etc/hosts NS1](imagens/aula9/etc_hosts_ns1.png) *Figura 4.1.4: Arquivo /etc/hosts limpo no DNS Primário (ns1).*

##### 3\. DNS Secundário (`ns2`)

![Hostname NS2](imagens/aula9/hostname-ns2.png) *Figura 4.1.5: Hostname configurado no DNS Secundário (ns2).*

![/etc/hosts NS2](imagens/aula9/etc_hosts_ns2.png) *Figura 4.1.6: Arquivo /etc/hosts limpo no DNS Secundário (ns2).*

##### 4\. Servidor Web / SFTP (`www`)

![Hostname WWW](imagens/aula9/hostname-www.png) *Figura 4.1.7: Hostname configurado no Servidor Web (www).*

![/etc/hosts WWW](imagens/aula9/etc_hosts_www.png) *Figura 4.1.8: Arquivo /etc/hosts limpo no Servidor Web (www).*

##### 5\. Banco de Dados (`bd`)

![Hostname BD](imagens/aula9/hostname-db.png) *Figura 4.1.9: Hostname configurado no Banco de Dados (bd).*

![/etc/hosts BD](imagens/aula9/etc_hosts_bd.png) *Figura 4.1.10: Arquivo /etc/hosts limpo no Banco de Dados (bd).*

##### 6\. Servidor de Arquivos (`arquivos`)

![Hostname Arquivos](imagens/aula9/hostname-arquivos.png) *Figura 4.1.11: Hostname configurado no Servidor de Arquivos (arquivos).*

![/etc/hosts Arquivos](imagens/aula9/etc_hosts_arquivos.png) *Figura 4.1.12: Arquivo /etc/hosts limpo no Servidor de Arquivos (arquivos).*

##### 7\. Servidor de Diretório (`ldap`)

![Hostname LDAP](imagens/aula9/hostname-ldap.png) *Figura 4.1.13: Hostname configurado no Servidor LDAP (ldap).*

![/etc/hosts LDAP](imagens/aula9/etc_hosts_ldap.png) *Figura 4.1.14: Arquivo /etc/hosts limpo no Servidor LDAP (ldap).*

---

### 4.2\. Configuração do Netplan nas VMs

&gt; 💡 **Sugestão do Professor &amp; Adequação da Topologia:**Durante o desenvolvimento, manteve-se a interface `ens160` (VPN) com DHCP para preservação da sessão SSH sem alteração de rota padrão. Nas VMs internas (`ns1`, `ns2`, `www`, `bd`, `arquivos`, `ldap`), a interface `ens192` foi configurada com o IP estático correspondente em `192.168.26.32/28` e os resolvedores DNS do grupo. Posteriormente, as placas externas de gerenciamento das VMs internas são desativadas para garantir o isolamento da rede privada conforme exigido no projeto.

Exemplo de `/etc/netplan/00-installer-config.yaml` em VM cliente (ex: `ns1`):

```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:          # Interface WAN / Gerenciamento SSH
      dhcp4: true
    ens192:          # Interface LAN privada do Grupo 2
      dhcp4: false
      addresses:
        - 192.168.26.34/28
      nameservers:
        search: [grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]

```

*Aplicação:* `sudo netplan apply`

#### Evidências do Netplan por máquina:

![Netplan GW](imagens/aula9/netplan_gw.png) *Figura 4.2.1: Configuração Netplan no Gateway (gw).*

![Netplan NS1](imagens/aula9/netplan_ns1.png) *Figura 4.2.2: Configuração Netplan no DNS Primário (ns1).*

![Netplan NS2](imagens/aula9/netplan_ns2.png) *Figura 4.2.3: Configuração Netplan no DNS Secundário (ns2).*

![Netplan WWW](imagens/aula9/netplan_www.png) *Figura 4.2.4: Configuração Netplan no Servidor Web (www).*

![Netplan BD](imagens/aula9/netplan_bd.png) *Figura 4.2.5: Configuração Netplan no Banco de Dados (bd).*

![Netplan Arquivos](imagens/aula9/netplan_arquivos.png) *Figura 4.2.6: Configuração Netplan no Servidor de Arquivos (arquivos).*

![Netplan LDAP](imagens/aula9/netplan_ldap.png) *Figura 4.2.7: Configuração Netplan no Servidor LDAP (ldap).*

---

### 4.3\. Configuração do Servidor DNS Primário (`ns1` — `192.168.26.34`)

#### Step 1: Instalação dos Pacotes

```
sudo apt-get update &amp;&amp; sudo apt-get install -y bind9 bind9-utils dnsutils

```

#### Step 2: Opções Globais (`/etc/bind/named.conf.options`)

Configurou-se a ACL de acesso restrita à sub-rede do grupo e os encaminhadores externos:

```
acl grupo { 192.168.26.32/28; localhost; };

options {
    directory "/var/cache/bind";
    listen-on-v6 { none; };

    allow-query     { grupo; };
    allow-recursion { grupo; };
    allow-transfer  { none; };

    forwarders { 172.20.0.10; 172.20.0.11; };
    dnssec-validation no;
};

```

![Arquivo named.conf.options no ns1](imagens/aula9/arquivo_named.conf.options_ns1.png)  
*Figura 4.3.1: Arquivo /etc/bind/named.conf.options configurado no ns1.*

#### Step 3: Declaração de Zonas (`/etc/bind/named.conf.local`)

Definiu-se o `ns1` como servidor primário (*primary*) com permissão de transferência e notificação para o `ns2` (`192.168.26.35`):

```
zone "grupo2.bsi-26-2.maceio.lab" {
    type primary;
    file "/etc/bind/db.grupo2";
    allow-transfer { 192.168.26.35; };
    also-notify    { 192.168.26.35; };
};

zone "26.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/db.192.168.26";
    allow-transfer { 192.168.26.35; };
    also-notify    { 192.168.26.35; };
};

```

![Arquivo named.conf.local no ns1](imagens/aula9/arquivo_named.conf.local_ns1.png)  
*Figura 4.3.2: Arquivo /etc/bind/named.conf.local configurado no ns1.*

#### Step 4: Arquivo da Zona Direta (`/etc/bind/db.grupo2`)

```
$TTL 3600
@       IN  SOA ns1.grupo2.bsi-26-2.maceio.lab. administrador.grupo2.bsi-26-2.maceio.lab. (
                2026112601  ; Serial (AAAAMMDDnn)
                3600        ; Refresh
                900         ; Retry
                604800      ; Expire
                300 )       ; Negative Cache TTL

        IN  NS      ns1.grupo2.bsi-26-2.maceio.lab.
        IN  NS      ns2.grupo2.bsi-26-2.maceio.lab.

gw       IN  A   192.168.26.33
ns1      IN  A   192.168.26.34
ns2      IN  A   192.168.26.35
www      IN  A   192.168.26.36
bd       IN  A   192.168.26.37
arquivos IN  A   192.168.26.38
ldap     IN  A   192.168.26.39

```

![Arquivo db.grupo2 no ns1](imagens/aula9/arquivo_db.grupo2.png) *Figura 4.3.3: Arquivo de zona direta /etc/bind/db.grupo2.*

#### Step 5: Arquivo da Zona Reversa (`/etc/bind/db.192.168.26`)

```
$TTL 3600
@       IN  SOA ns1.grupo2.bsi-26-2.maceio.lab. administrador.grupo2.bsi-26-2.maceio.lab. (
                2026112601 3600 900 604800 300 )

        IN  NS      ns1.grupo2.bsi-26-2.maceio.lab.
        IN  NS      ns2.grupo2.bsi-26-2.maceio.lab.

33      IN  PTR     gw.grupo2.bsi-26-2.maceio.lab.
34      IN  PTR     ns1.grupo2.bsi-26-2.maceio.lab.
35      IN  PTR     ns2.grupo2.bsi-26-2.maceio.lab.
36      IN  PTR     www.grupo2.bsi-26-2.maceio.lab.
37      IN  PTR     bd.grupo2.bsi-26-2.maceio.lab.
38      IN  PTR     arquivos.grupo2.bsi-26-2.maceio.lab.
39      IN  PTR     ldap.grupo2.bsi-26-2.maceio.lab.

```

![Arquivo db.192.168.26 no ns1](imagens/aula9/arquivo_db.192.168.26.png) *Figura 4.3.4: Arquivo de zona reversa /etc/bind/db.192.168.26.*

#### Step 6: Validação e Inicialização no `ns1`

```
sudo named-checkconf
sudo named-checkzone grupo2.bsi-26-2.maceio.lab /etc/bind/db.grupo2
sudo named-checkzone 26.168.192.in-addr.arpa /etc/bind/db.192.168.26
sudo systemctl restart named

```

![Validação e inicialização do named no ns1](imagens/aula9/validacao_inicializacao_named.png) *Figura 4.3.5: Validação da sintaxe das zonas com named-checkzone (OK) e reinicialização do serviço named.*

---

### 4.4\. Configuração do Servidor DNS Secundário (`ns2` — `192.168.26.35`)

#### Step 1: Instalação e Opções Globais

Após instalar o `bind9`, configurou-se o `/etc/bind/named.conf.options` com as mesmas ACLs e opções de encaminhamento do primário. O arquivo `/etc/bind/named.conf.local` declara as duas zonas como secundárias, usando o `ns1` (`192.168.26.34`) como servidor primário.

![Arquivos named.conf.options e named.conf.local no ns2](imagens/aula9/named.conf.option_e_.local_do_ns2.png)

*Figura 4.4.1: Configuração das opções globais e das zonas secundárias no `ns2`.*

#### Step 2: Declaração das Zonas Secundárias (`/etc/bind/named.conf.local`)

```
zone "grupo2.bsi-26-2.maceio.lab" {
    type secondary;
    primaries { 192.168.26.34; };
    file "/var/cache/bind/db.grupo2";
};

zone "26.168.192.in-addr.arpa" {
    type secondary;
    primaries { 192.168.26.34; };
    file "/var/cache/bind/db.192.168.26";
};

```

#### Step 3: Validação e Inicialização no `ns2`

```
sudo named-checkconf
sudo systemctl restart named

```

---

## 5\. Testes e Evidências de Funcionamento

Nesta seção são apresentadas as evidências de validação funcional do serviço DNS em rede com as capturas de tela dos testes realizados.

### 5.1\. Consulta Direta no DNS Primário (`ns1`)

Teste de consulta local no `ns1` confirmando a resolução do FQDN `www.grupo2.bsi-26-2.maceio.lab`.

![Consulta dig para www no ns1](imagens/aula9/comando_dig_para_www_no_ns1.png) *Figura 5.1: Comando dig para www.grupo2.bsi-26-2.maceio.lab executado no ns1 (retornando 192.168.26.36).*

### 5.2\. Consulta Direta no DNS Secundário (`ns2`)

Validação de resposta curta obtida diretamente do `ns2` (`192.168.26.35`).

![Consulta dig short no ns2](imagens/aula9/comando_dig_short_www_no_ns2.png) *Figura 5.2: Comando dig short para www no ns2 (retornando 192.168.26.36).*

### 5.3\. Resolução Autoritativa a partir de Cliente (`ldap`) com Flags

Consulta executada a partir do host `ldap` para o FQDN do servidor web, destacando as flags do cabeçalho DNS.

![Consulta dig do ldap para www exibindo flags](imagens/aula9/comando_dig_do_ldap_para_www_aparecendo_flags.png) *Figura 5.3: Consulta dig do host ldap para www exibindo as flags qr aa rd ra (com destaque para a resposta autoritativa aa).*

### 5.4\. Resolução por Nome Curto

Validação de resolução utilizando apenas o nome do host `ldap` através do sufixo de busca do Netplan.

![Consulta dig short ldap](imagens/aula9/comando_dig_short_ldap.png) *Figura 5.4: Comando dig +search +short ldap retornando 192.168.26.39.*

### 5.5\. Pesquisa Reversa (PTR)

Validação da conversão do IP `.39` de volta para o FQDN oficial.

![Pesquisa reversa para ldap](imagens/aula9/coamndo_dig_pesquisa_reversa_ldap.png) *Figura 5.5: Consulta reversa dig -x 192.168.26.39 +short retornando ldap.grupo2.bsi-26-2.maceio.lab..*

### 5.6\. Sincronismo do Registro SOA entre `ns1` e `ns2`

Verificação do serial da zona nos dois servidores DNS, confirmando a paridade.

![Comparação SOA entre ns1 e ns2](imagens/aula9/comando_dig_soa_resposta_identica_ns1_ns2.png) *Figura 5.6: Resposta idêntica do registro SOA no ns1 e ns2 exibindo o serial 2026112601.*

Na verificação final, depois da remoção do registro temporário, ambos os servidores responderam com o serial `2026112603`. As consultas também confirmaram a resolução direta nos dois servidores e a resolução reversa:

![Testes dig nos DNS primário e secundário](imagens/aula9/testes_dig_resolucao_nomes.png)

*Figura 5.6.1: Respostas de `ns1` e `ns2` para o registro A, consulta PTR e serial SOA final `2026112603`.*

### 5.7\. Teste de Tolerância a Falhas / Failover (Parada do `ns1`)

Suspensão do serviço BIND9 no `ns1` (`sudo systemctl stop named`) e realização de consulta no cliente.

![Failover com named desativado no ns1](imagens/aula9/comando_dig_com_named_do_ns1_desativado.png) *Figura 5.7: Resolução de nome mantida durante a parada do ns1, sendo atendida de forma transparente pelo secundário ns2.*

### 5.8\. Resolução Externa via Encaminhadores (Forwarders)

Teste de consulta para domínio externo (`google.com`).

![Resolução para Google via forwarders](imagens/aula9/comando_dig_para_google_retornando_ip_externo.png) *Figura 5.8: Consulta dig +short google.com retornando o IP público obtido via encaminhadores.*

Na consulta sem servidor explícito, `dig +short ifal.edu.br` retornou `190.15.108.53`. Já a consulta direta ao primário, `dig @192.168.26.34 +short ifal.edu.br`, expirou; portanto, o resultado pelo resolvedor padrão foi registrado, mas a resposta direta do `ns1` para esse domínio ainda precisa ser diagnosticada.

![Consulta de ifal.edu.br pelo resolvedor padrão](imagens/aula9/dig_para_ifal.edu.br.png)

*Figura 5.8.1: Consulta `dig +short ifal.edu.br`, com resposta `190.15.108.53`.*

---

### 5.9\. Teste Dinâmico de Atualização de Zona e Sincronismo AXFR

Demonstração da alteração dinâmica de registro no servidor primário (`ns1`), recarga do serviço, notificação automática (*NOTIFY*) e transferência de zona (*AXFR*) para o secundário (`ns2`).

#### Step 1: Adição do Registro Temporário no `ns1`

Inclusão da linha no arquivo de zona e alteração do serial para `2026112602`.

![Adicionando linha teste no db.grupo2](imagens/aula9/adicionando_linha_teste_db.grupo2.png) *Figura 5.9: Edição do arquivo db.grupo2 no ns1 incluindo o host teste e incrementando o serial SOA.*

#### Step 2: Recarga e Validação da Zona no `ns1`

Execução de `named-checkzone` e `rndc reload` no servidor `ns1`.

![Reiniciando zona com rndc no ns1](imagens/aula9/teste_db_grupo_2_reiniciando_rndc.png) *Figura 5.10: Validação de sintaxe e reload da zona grupo2.bsi-26-2.maceio.lab via rndc reload no ns1.*

#### Step 3: Verificação dos Logs de Transferência no `ns2`

Inspeção do log do sistema no servidor `ns2`, comprovando o recebimento da notificação e a transferência da nova zona.

![Logs de transferência no ns2](imagens/aula9/teste_db_grupo_2_journal_ctl.png) *Figura 5.11: Leitura do journalctl no ns2 exibindo a notificação do ns1 e o recebimento da nova zona com serial 2026112602.*

O registro adicional do journal mostra as transferências das zonas direta e reversa e as atualizações seguintes, incluindo o serial final `2026112603` após a remoção do host temporário.

![Log de transferências DNS no ns2](imagens/aula9/journalctl_named_do_ns2.png)

*Figura 5.11.1: Saída de `journalctl` no `ns2`, com notificações e transferências concluídas com sucesso.*

#### Step 4: Consulta do Registro no DNS Secundário

Consulta realizada a partir de uma VM cliente diretamente ao servidor `ns2`.

![Consulta dig do host teste no ns2](imagens/aula9/teste_db_grupo_2_dig_ldap_retornando_40.png) *Figura 5.12: Consulta com dig @192.168.26.35 teste.grupo2.bsi-26-2.maceio.lab +short retornando o IP 192.168.26.40.*

#### Step 5: Remoção do Registro e Atualização Final do Serial

Limpeza do host de teste no `ns1` e novo incremento do serial SOA para `2026112603`, garantindo a consistência final.

![Finalização do teste e incremento do serial](imagens/aula9/finalizacao_teste_db_novo_serial.png) *Figura 5.13: Remoção do host teste e incremento final do serial no ns1.*

### 5.10\. Exercícios de Conferência em Lote na Rede

#### 1\. Testes de Conectividade ICMP por Nome Curto

Validação do funcionamento da resolução por nome curto utilizando a diretiva do Netplan a partir das diversas VMs da rede.

![Ping de bd para gw](imagens/aula9/ping_c_db_gw.png) *Figura 5.14: Teste de conectividade ICMP de bd para gw por nome curto.*

![Ping de www para ns1](imagens/aula9/ping_c_www_ns1.png) *Figura 5.15: Teste de conectividade ICMP de www para ns1 por nome curto.*

![Ping de ldap para ns2](imagens/aula9/ping_c_ldap_ns2.png) *Figura 5.16: Teste de conectividade ICMP de ldap para ns2 por nome curto.*

![Ping de arquivos para ldap](imagens/aula9/ping_c_arquivos_ldap.png) *Figura 5.17: Teste de conectividade ICMP de arquivos para ldap por nome curto.*

#### 2\. Consultas DNS Diretas em Lote

Evidências de consultas diretas entre os diferentes nós da rede privada do Grupo 2.

![Consulta dig de bd para gw](imagens/aula9/dig_db_gw.png) *Figura 5.18: Resolução de nome direta executada de bd para gw.*

![Consulta dig de arquivos para ns1](imagens/aula9/dig_arquivos_ns1.png) *Figura 5.19: Resolução de nome direta executada de arquivos para ns1.*

![Consulta dig de ldap para ns2](imagens/aula9/dig_ldap_ns2.png) *Figura 5.20: Resolução de nome direta executada de ldap para ns2.*

![Consulta dig de ns2 para www](imagens/aula9/dig_ns2_www.png) *Figura 5.21: Resolução de nome direta executada de ns2 para www.*

![Consulta dig de arquivos para bd](imagens/aula9/dig_arquivos_bd.png) *Figura 5.22: Resolução de nome direta executada de arquivos para bd.*

![Consulta dig de ns1 para arquivos](imagens/aula9/dig_ns1_arquivos.png) *Figura 5.23: Resolução de nome direta executada de ns1 para arquivos.*

![Consulta dig de ns1 para ldap](imagens/aula9/dig_ns1_ldap.png) *Figura 5.24: Resolução de nome direta executada de ns1 para ldap.*

#### 3\. Consultas Reversas em Lote

Validação dos registros de ponteiro PTR da zona reversa `26.168.192.in-addr.arpa`.

![Pesquisa reversa de www para gw](imagens/aula9/dig_reverso_www_gw.png) *Figura 5.25: Consulta reversa realizada de www apontando para o IP 192.168.26.33 (gw).*

![Pesquisa reversa de bd para ns1](imagens/aula9/dig_reverso_bd_ns1.png) *Figura 5.26: Consulta reversa realizada de bd apontando para o IP 192.168.26.34 (ns1).*

![Pesquisa reversa de ldap para ns2](imagens/aula9/dig_short_ldap_ns2.png) *Figura 5.27: Consulta reversa realizada de ldap apontando para o IP 192.168.26.35 (ns2).*

![Pesquisa reversa de ns1 para ldap](imagens/aula9/dig_short_ns1_ldap.png) *Figura 5.28: Consulta reversa realizada de ns1 apontando para o IP 192.168.26.39 (ldap).*

### 5.11\. Fundamentação Teórica sobre o Serial do SOA

#### 1\. Por que o `ns2` mostra o mesmo serial do `ns1`?

A transferência de zona (*AXFR/IXFR*) replica o cabeçalho SOA (*Start of Authority*) na íntegra a partir do servidor primário para o secundário. A paridade dos números de serial entre `ns1` e `ns2` comprova que ambos os servidores estão sincronizados e distribuindo exatamente a mesma versão da base de dados de nomes do Grupo 2.

#### 2\. O que acontece se alterar a zona e esquecer de incrementar o serial?

O protocolo BIND9 utiliza o número de serial para controle de versão. Quando ocorre uma alteração no arquivo de zona do primário e o comando `rndc reload` é executado, o `ns1` envia uma notificação (*NOTIFY*) ao `ns2`. Ao receber a notificação, o `ns2` consulta o SOA do `ns1` e compara o número do serial com o seu próprio. Se o número for **igual ou menor**, o `ns2` entende que não há novidades e não transfere a zona. Isso gera uma inconsistência de resolução (*split-brain*): o `ns1` responde com os dados novos e o `ns2` continua respondendo com a versão antiga.

## 6\. Problemas e Soluções

1. **Alerta de Conflito de Rota Padrão no Netplan ao Aplicar `ens192`:**

  * *Problema:* Ao tentar adicionar uma rota `default via 192.168.26.33` na interface interna `ens192`, o Netplan gerou um aviso de conflito de rotas (*Problem encountered while validating default route consistency*) devido à rota padrão já existente na interface DHCP de gerenciamento `ens160`.
  * *Solução:* Mantiveram-se apenas as definições de `addresses` e `nameservers` na `ens192`, evitando duplicar a rota padrão durante a fase de desenvolvimento e preservando a estabilidade da conexão SSH via VPN.
2. **Comando `dig +short ldap` sem Retorno de Resposta:**
  * *Problema:* A execução direta de `dig +short ldap` não retornava o IP do host `ldap`.
  * *Solução:* Compreendeu-se que o utilitário `dig` não aplica a diretiva `search` do sistema operacional por padrão. Ao utilizar o parâmetro `dig +search +short ldap` ou o comando `nslookup ldap`, o sufixo `grupo2.bsi-26-2.maceio.lab` foi anexado automaticamente, retornando o IP `192.168.26.39`.
3. **Consulta externa direta ao `ns1` expira:**
   * *Problema:* `dig @192.168.26.34 +short ifal.edu.br` expirou, embora `dig +short ifal.edu.br` tenha retornado `190.15.108.53`.
   * *Ação pendente:* Verificar a conectividade do `ns1` com os encaminhadores e os logs do BIND; repetir a consulta direta depois do diagnóstico. A resposta pelo resolvedor padrão, sozinha, não comprova que o `ns1` respondeu.

---

## 7\. Conclusão

A realização desta prática permitiu consolidar a implantação de uma infraestrutura corporativa de DNS utilizando o BIND9 em ambiente Linux Ubuntu Server.

Foi possível validar a resolução interna, a redundância entre o DNS primário (`ns1`) e o secundário (`ns2`), a sincronização de zonas via AXFR e o mecanismo de failover. A resolução externa pelo resolvedor padrão retornou um endereço para `ifal.edu.br`, mas a consulta direta ao `ns1` expirou; portanto, o encaminhamento externo pelo primário permanece pendente de diagnóstico antes de considerar toda a configuração concluída.
