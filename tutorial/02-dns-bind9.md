[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 1. Preparação](01-preparacao-e-rede.md) · **2. DNS (BIND9)** · [Próximo: 3. LDAP ➡](03-ldap.md)

---

# 2. DNS com BIND9 (`ns1` e `ns2`)

## 2.1 Conceitos

| Termo | Definição |
|:--|:--|
| **DNS** (*Domain Name System*) | Sistema que traduz **nomes** (`www.grupo2.bsi-26-2.maceio.lab`) em **endereços IP** (`192.168.26.36`) e o contrário. Usa a porta **53**, em **UDP** para consultas comuns e em **TCP** para transferências de zona. Definido nas RFCs 1034 e 1035. |
| **BIND9** | O servidor DNS usado neste projeto (**sim, o projeto usa o BIND9**). O programa se chama `named`, e seus arquivos ficam em `/etc/bind/`. |
| **Servidor autoritativo** | Servidor que é a "fonte oficial" de uma zona: responde com a flag `aa` (*authoritative answer*). |
| **Servidor primário** (`ns1`) | Guarda o arquivo original da zona. Toda alteração é feita nele. |
| **Servidor secundário** (`ns2`) | Recebe uma **cópia** da zona do primário por transferência (*AXFR*/*IXFR*). Responde no lugar do primário se ele cair (redundância). |
| **Zona direta** | Arquivo de nomes → IPs, com registros do tipo **A**. |
| **Zona reversa** | Arquivo de IPs → nomes, com registros do tipo **PTR**, no domínio especial `26.168.192.in-addr.arpa`. |
| **Registros** | **SOA** (dados e versão da zona), **NS** (quais servidores respondem pela zona), **A** (nome → IPv4), **PTR** (IP → nome). |
| **Serial do SOA** | Número de versão da zona, no formato `AAAAMMDDnn` (ano, mês, dia e contador do dia). **Precisa aumentar a cada alteração**, senão o secundário não atualiza. |
| **NOTIFY** | Aviso do primário ao secundário de que a zona mudou (`also-notify`). |
| **Forwarders** | Servidores para onde o BIND encaminha consultas de nomes que **não** são do grupo (ex.: `google.com`). |
| **ACL** | Lista nomeada de endereços usada para liberar ou bloquear consultas. |

**Como a resolução acontece no grupo**

```mermaid
flowchart LR
    VM["Qualquer VM<br/>(dig / ping)"] -->|"1. nome do grupo?"| NS1["ns1<br/>192.168.26.34<br/>(primário)"]
    VM -.->|"se o ns1 cair"| NS2["ns2<br/>192.168.26.35<br/>(secundário)"]
    NS1 -->|"2. nome externo?<br/>forwarders"| EXT["172.20.0.10 / .11"]
    NS1 ==>|"3. NOTIFY + transferência<br/>(só para o ns2)"| NS2
```

---

## 2.2 Servidor primário (`ns1` — `192.168.26.34`)

### Passo 1 — Instalar o BIND9

```bash
sudo apt-get update && sudo apt-get install -y bind9 bind9-utils dnsutils
```

| Parte | Função |
|:--|:--|
| `apt-get update` | Atualiza a lista de pacotes disponíveis |
| `&&` | Só executa o segundo comando se o primeiro der certo |
| `-y` | Responde "sim" automaticamente às perguntas do instalador |
| `bind9` | O servidor DNS (`named`) |
| `bind9-utils` | Ferramentas de verificação (`named-checkconf`, `named-checkzone`, `rndc`) |
| `dnsutils` | Ferramentas de consulta (`dig`, `nslookup`) |

### Passo 2 — Opções globais

**Arquivo:** `/etc/bind/named.conf.options` (no `ns1`).

**O que se pretende:** liberar consultas e recursão só para a rede do grupo, definir os encaminhadores externos e bloquear transferências de zona por padrão.

```bind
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

| Linha | O que faz |
|:--|:--|
| `acl grupo { ... }` | Cria a lista `grupo` com a sub-rede `192.168.26.32/28` e a própria máquina (`localhost`) |
| `directory "/var/cache/bind"` | Pasta de trabalho do BIND (onde ficam os arquivos temporários e as zonas do secundário) |
| `listen-on-v6 { none; }` | Não escuta em IPv6 (o projeto só usa IPv4) |
| `allow-query { grupo; }` | **Só a rede do grupo** pode consultar este servidor |
| `allow-recursion { grupo; }` | Só a rede do grupo pode pedir que o servidor busque nomes externos por ela |
| `allow-transfer { none; }` | **Ninguém** pode copiar as zonas — a exceção (o `ns2`) é aberta *dentro de cada zona*, no passo 3 |
| `forwarders { ... }` | Consultas de nomes de fora do grupo vão para os DNS do laboratório |
| `dnssec-validation no` | Desliga a validação DNSSEC (fora do escopo do projeto) |

<p align="center"><img src="../imagens/aula9/arquivo_named.conf.options_ns1.png" alt="Opções globais do BIND9 no `ns1`" width="720"></p>

<p align="center"><em>Figura 2.1: Opções globais do BIND9 no `ns1`</em></p>

> 🔎 **O que observar na figura:** O arquivo `named.conf.options` com a ACL `grupo` no topo e as linhas `allow-*` e `forwarders` dentro de `options`.


### Passo 3 — Declarar as zonas

**Arquivo:** `/etc/bind/named.conf.local` (no `ns1`).

**O que se pretende:** dizer ao BIND quais zonas ele é responsável, onde estão os arquivos e **para quem** ele transfere e avisa.

```bind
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

| Linha | O que faz |
|:--|:--|
| `zone "grupo2.bsi-26-2.maceio.lab"` | Zona **direta** do grupo |
| `zone "26.168.192.in-addr.arpa"` | Zona **reversa**. Os três primeiros números do IP aparecem *invertidos* (`192.168.26` → `26.168.192`) |
| `type primary` | Este servidor guarda o arquivo original |
| `file "..."` | Caminho do arquivo da zona |
| `allow-transfer { 192.168.26.35; }` | O `ns1` **transfere a zona só para o `ns2`** (IP `.35`) e para mais ninguém |
| `also-notify { 192.168.26.35; }` | Quando a zona muda, o `ns1` **avisa o `ns2`** para ele buscar a versão nova |

<p align="center"><img src="../imagens/aula9/arquivo_named.conf.local_ns1.png" alt="Declaração das zonas no `ns1`" width="720"></p>

<p align="center"><em>Figura 2.2: Declaração das zonas no `ns1`</em></p>

> 🔎 **O que observar na figura:** Os dois blocos `zone`, ambos `type primary`, e o IP do `ns2` em `allow-transfer` e `also-notify`.


### Passo 4 — Arquivo da zona direta

**Arquivo:** `/etc/bind/db.grupo2` (no `ns1`). **Arquivo completo:** [Anexo C](../anexos/anexo-c-bind9.md#c1-zona-direta--etcbinddbgrupo2).

```bind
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

| Elemento | Significado |
|:--|:--|
| `$TTL 3600` | Tempo (segundos) que outros servidores podem guardar a resposta em cache |
| `@` | Atalho para o nome da zona (`grupo2.bsi-26-2.maceio.lab.`) |
| `SOA ns1... administrador...` | Servidor primário e e-mail do responsável (o `@` do e-mail vira `.`) |
| `Serial 2026112601` | Versão da zona: 26/11/2026, alteração nº 01 |
| `Refresh 3600` | De quanto em quanto tempo o `ns2` confere se há zona nova |
| `Retry 900` | Se a conferência falhar, quando tentar de novo |
| `Expire 604800` | Depois de 7 dias sem falar com o primário, o `ns2` deixa de responder pela zona |
| `Negative Cache 300` | Quanto tempo vale a resposta "esse nome não existe" |
| `IN NS` | Quem responde pela zona: `ns1` e `ns2` |
| `IN A` | Nome → IP. O **ponto final** dos nomes completos é obrigatório; sem ele o BIND acrescenta o domínio de novo |

<p align="center"><img src="../imagens/aula9/arquivo_db.grupo2.png" alt="Arquivo da zona direta `db.grupo2`" width="720"></p>

<p align="center"><em>Figura 2.3: Arquivo da zona direta `db.grupo2`</em></p>

> 🔎 **O que observar na figura:** O SOA com o serial `2026112601`, as duas linhas NS e os sete registros A.


> **Estado atual.** Este é o conteúdo da primeira versão da zona. Depois dos testes de transferência (seção 2.5.8) e da inclusão do registro `cliente` (`192.168.26.40`, reservado ao cliente de testes previsto no modelo da disciplina), o serial atual da zona direta é `2026112604`. Os arquivos reais estão no [Anexo C](../anexos/anexo-c-bind9.md).

### Passo 5 — Arquivo da zona reversa

**Arquivo:** `/etc/bind/db.192.168.26` (no `ns1`). **Arquivo completo:** [Anexo C](../anexos/anexo-c-bind9.md#c2-zona-reversa--etcbinddb19216826).

Aqui só o último número do IP é usado como "nome", pois a zona já representa `192.168.26.x`:

```bind
33      IN  PTR     gw.grupo2.bsi-26-2.maceio.lab.
34      IN  PTR     ns1.grupo2.bsi-26-2.maceio.lab.
39      IN  PTR     ldap.grupo2.bsi-26-2.maceio.lab.
; ... (um PTR para cada VM; lista completa no Anexo C)
```

<p align="center"><img src="../imagens/aula9/arquivo_db.192.168.26.png" alt="Arquivo da zona reversa `db.192.168.26`" width="720"></p>

<p align="center"><em>Figura 2.4: Arquivo da zona reversa `db.192.168.26`</em></p>

> 🔎 **O que observar na figura:** O mesmo SOA/NS da zona direta e um PTR para cada VM, com o último octeto do IP à esquerda.


### Passo 6 — Validar e iniciar

```bash
sudo named-checkconf
sudo named-checkzone grupo2.bsi-26-2.maceio.lab /etc/bind/db.grupo2
sudo named-checkzone 26.168.192.in-addr.arpa /etc/bind/db.192.168.26
sudo systemctl restart named
```

| Comando | O que valida | Por que ele aparece mais de uma vez |
|:--|:--|:--|
| `named-checkconf` | A **sintaxe** dos arquivos `named.conf*` (opções e declarações de zona) | Roda uma vez: checa a configuração do servidor como um todo |
| `named-checkzone <zona> <arquivo>` | O **conteúdo** de um arquivo de zona (SOA, NS, A/PTR) | **Roda duas vezes porque são duas zonas** (direta e reversa); cada comando valida um arquivo. Imprime `OK` e o serial carregado |
| `systemctl restart named` | Reinicia o serviço para ler a configuração nova | Só depois das validações, para não derrubar o DNS com arquivo quebrado |

<p align="center"><img src="../imagens/aula9/validacao_inicializacao_named.png" alt="Validação e inicialização do `named`" width="720"></p>

<p align="center"><em>Figura 2.5: Validação e inicialização do `named`</em></p>

> 🔎 **O que observar na figura:** As linhas `zone ...: loaded serial ...` e `OK` de cada `named-checkzone`, e o `restart` sem mensagem de erro.


---

## 2.3 Servidor secundário (`ns2` — `192.168.26.35`)

O `ns2` usa o **mesmo `named.conf.options`** do `ns1`, mas **não tem arquivo de zona escrito à mão**: ele os recebe do primário.

**Arquivo:** `/etc/bind/named.conf.local` (no `ns2`).

```bind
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

| Linha | O que faz |
|:--|:--|
| `type secondary` | Esta zona é uma **cópia** |
| `primaries { 192.168.26.34; }` | Onde buscar a zona: no `ns1` |
| `file "/var/cache/bind/..."` | Onde o `ns2` **grava** a cópia recebida (pasta onde o BIND tem permissão de escrita) |

```bash
sudo named-checkconf
sudo systemctl restart named
```

Aqui há só o `named-checkconf`, e **não** o `named-checkzone`: o `ns2` não possui arquivo de zona editado por humanos para validar — o conteúdo vem validado do `ns1`.

<p align="center"><img src="../imagens/aula9/named.conf.option_e_.local_do_ns2.png" alt="`named.conf.options` e `named.conf.local` do `ns2`" width="720"></p>

<p align="center"><em>Figura 2.6: `named.conf.options` e `named.conf.local` do `ns2`</em></p>

> 🔎 **O que observar na figura:** As zonas com `type secondary` e `primaries` apontando para `192.168.26.34`.


---

## 2.4 DNS de todas as VMs

As VMs usam o `ns1` e o `ns2` como DNS pelo bloco `nameservers` do Netplan ([módulo 1, seção 1.4](01-preparacao-e-rede.md#14-endereçamento-com-netplan)). Isso é o que permite `ping www` por nome curto: o `search` completa o domínio e a consulta vai ao DNS do grupo.

---

## 2.5 Testes e como interpretá-los

### Entendendo o `dig` e suas opções

| Forma | O que faz |
|:--|:--|
| `dig <nome>` | Consulta o DNS configurado na VM e mostra a resposta **completa** (cabeçalho, pergunta, resposta) |
| `dig @192.168.26.35 <nome>` | O `@` escolhe **qual servidor perguntar** (aqui, direto o `ns2`), ignorando o DNS padrão da VM |
| `+short` | Mostra só o resultado (o IP ou o nome), sem o restante |
| `+search` | **Usa o domínio de busca** do Netplan. Sem ele, o `dig` **não** completa nomes curtos |
| `-x <IP>` | Consulta **reversa** (PTR): descobre o nome de um IP |
| `<zona> SOA` | Pede o registro SOA (inclui o serial) |

**Flags do cabeçalho da resposta** (linha `;; flags:`):

| Flag | Significado |
|:--|:--|
| `qr` | É uma resposta (*query response*) |
| `aa` | **Resposta autoritativa**: quem respondeu é dono da zona (não é cache nem encaminhamento) |
| `rd` | O cliente pediu recursão (*recursion desired*) |
| `ra` | O servidor **oferece** recursão (*recursion available*) |

### 2.5.1 Consulta direta no primário e no secundário

```bash
dig www.grupo2.bsi-26-2.maceio.lab                    # no ns1: resposta completa
dig @192.168.26.35 +short www.grupo2.bsi-26-2.maceio.lab    # direto no ns2: só o IP
```

**Resultado esperado:** `192.168.26.36` nos dois.

<p align="center"><img src="../imagens/aula9/comando_dig_para_www_no_ns1.png" alt="`dig` do nome `www` no `ns1`" width="720"></p>

<p align="center"><em>Figura 2.7: `dig` do nome `www` no `ns1`</em></p>

> 🔎 **O que observar na figura:** Na seção `ANSWER`, o registro A de `www` com o IP `192.168.26.36`.


<p align="center"><img src="../imagens/aula9/comando_dig_short_www_no_ns2.png" alt="`dig +short` direto no `ns2`" width="720"></p>

<p align="center"><em>Figura 2.8: `dig +short` direto no `ns2`</em></p>

> 🔎 **O que observar na figura:** Apenas o IP `192.168.26.36`: o secundário tem a mesma resposta do primário.


### 2.5.2 Flag `aa` consultando de outra VM

```bash
dig www.grupo2.bsi-26-2.maceio.lab        # executado no host ldap
```

**Por que aparece `aa`?** O servidor que respondeu (`ns1` ou `ns2`) é **autoritativo** para a zona do grupo; por isso a resposta vem com `aa`. Aparece também `ra`, porque o servidor aceita recursão para a rede do grupo (ACL `grupo`).

<p align="center"><img src="../imagens/aula9/comando_dig_do_ldap_para_www_aparecendo_flags.png" alt="`dig` a partir do `ldap` exibindo as flags" width="720"></p>

<p align="center"><em>Figura 2.9: `dig` a partir do `ldap` exibindo as flags</em></p>

> 🔎 **O que observar na figura:** A linha `;; flags: qr aa rd ra`, com destaque para `aa`.


### 2.5.3 Nome curto: por que `dig +short ldap` não responde e `dig +search +short ldap` responde

```bash
dig +short ldap              # sem resposta
dig +search +short ldap      # 192.168.26.39
```

**Explicação.** O `dig`, por padrão, **não aplica a diretiva `search`** do Netplan: ele pergunta literalmente pelo nome `ldap.`, que não existe na raiz do DNS. Com `+search`, ele acrescenta `grupo2.bsi-26-2.maceio.lab` e encontra o registro. Ferramentas como `ping` e `ssh` usam o *resolver* do sistema, que **já aplica** o `search` — por isso `ping ldap` funciona sem opção alguma.

<p align="center"><img src="../imagens/aula9/comando_dig_short_ldap.png" alt="`dig +search +short ldap`" width="720"></p>

<p align="center"><em>Figura 2.10: `dig +search +short ldap`</em></p>

> 🔎 **O que observar na figura:** Somente o IP `192.168.26.39`.


### 2.5.4 Consulta reversa

```bash
dig -x 192.168.26.39 +short
```

**Resultado esperado:** `ldap.grupo2.bsi-26-2.maceio.lab.` (com o ponto final). O `-x` monta sozinho o nome `39.26.168.192.in-addr.arpa` e consulta o PTR.

<p align="center"><img src="../imagens/aula9/coamndo_dig_pesquisa_reversa_ldap.png" alt="Consulta reversa do endereço do `ldap`" width="720"></p>

<p align="center"><em>Figura 2.11: Consulta reversa do endereço do `ldap`</em></p>

> 🔎 **O que observar na figura:** O nome `ldap.grupo2.bsi-26-2.maceio.lab.` devolvido.


### 2.5.5 Serial do SOA igual nos dois servidores

```bash
dig @192.168.26.34 grupo2.bsi-26-2.maceio.lab SOA +short
dig @192.168.26.35 grupo2.bsi-26-2.maceio.lab SOA +short
```

O serial idêntico (`2026112601` neste momento) comprova que a **transferência de zona** funcionou: o secundário recebeu exatamente a versão do primário.

<p align="center"><img src="../imagens/aula9/comando_dig_soa_resposta_identica_ns1_ns2.png" alt="SOA do `ns1` e do `ns2`" width="720"></p>

<p align="center"><em>Figura 2.12: SOA do `ns1` e do `ns2`</em></p>

> 🔎 **O que observar na figura:** As duas respostas com o mesmo serial.

<p align="center"><img src="../imagens/aula9/testes_dig_resolucao_nomes.png" alt="Respostas de `ns1` e `ns2` ao final dos testes" width="720"></p>

<p align="center"><em>Figura 2.13: Respostas de `ns1` e `ns2` ao final dos testes</em></p>

> 🔎 **O que observar na figura:** O registro A, a consulta PTR e o serial SOA final `2026112603` nos dois servidores.


### 2.5.6 Falha do primário (failover)

```bash
sudo systemctl stop named          # no ns1
dig www.grupo2.bsi-26-2.maceio.lab # em outra VM
```

A consulta continua funcionando: a VM tem **dois** DNS no Netplan e, como o primeiro não responde, usa o `ns2`. É a prova de **redundância**.

<p align="center"><img src="../imagens/aula9/comando_dig_com_named_do_ns1_desativado.png" alt="Consulta com o `named` do `ns1` parado" width="720"></p>

<p align="center"><em>Figura 2.14: Consulta com o `named` do `ns1` parado</em></p>

> 🔎 **O que observar na figura:** A resposta de `www` vem normalmente, atendida pelo `ns2`.


### 2.5.7 Resolução de nomes externos (encaminhamento para o laboratório)

```bash
dig +short google.com                          # via DNS padrão da VM
dig +short ifal.edu.br                         # resolvedor padrão
dig @127.0.0.1 +short ifal.edu.br              # direto no BIND do próprio servidor
dig @172.20.0.10 +short +time=3 +tries=1 ifal.edu.br   # direto no encaminhador do laboratório
```

| Opção | Significado |
|:--|:--|
| `@127.0.0.1` | Pergunta ao BIND **local** (o `ns1` ou o `ns2`), ignorando o resolvedor da VM |
| `+time=3 +tries=1` | Espera no máximo 3 s e faz **uma** tentativa (evita que o teste fique pendurado) |

**Resultado verificado em 09/12/2026, no `ns1` e no `ns2`:**

```text
$ dig @172.20.0.10 +short +time=3 +tries=1 ifal.edu.br
190.15.108.53

$ dig @127.0.0.1 +short +time=3 +tries=1 ifal.edu.br
190.15.108.53

$ dig @127.0.0.1 +short www.grupo2.bsi-26-2.maceio.lab
192.168.26.36
```

**Por que os dois primeiros comandos (encaminhador e BIND local) devolvem o mesmo IP?** O BIND local não conhece `ifal.edu.br`; ele **encaminha** a pergunta aos `forwarders` (`172.20.0.10` e `.11`) e devolve a resposta. A igualdade mostra que o encaminhamento funciona. O terceiro comando mostra que o mesmo servidor responde **como autoritativo** pelo nome do grupo.

**Por que o `ping` para os encaminhadores falha, mas o `dig` funciona?** Os DNS do laboratório respondem a consultas **UDP/53**, mas **não respondem a ICMP** (`ping`): o `ping -c 2 172.20.0.10` mostra `100% packet loss` nos dois servidores, e o `dig` ao mesmo endereço devolve a resposta normalmente. Em redes de laboratório é comum bloquear ICMP; **o teste correto de um servidor DNS é a consulta DNS**, não o `ping`.

```text
$ ping -c 2 -W 2 172.20.0.10
PING 172.20.0.10 (172.20.0.10) 56(84) bytes of data.

--- 172.20.0.10 ping statistics ---
2 packets transmitted, 0 received, 100% packet loss, time 1020ms
```

> **Histórico.** Na primeira fase (Aula 9), a consulta `dig @192.168.26.34 +short ifal.edu.br` expirou (*timeout*), enquanto `dig +short ifal.edu.br` pelo resolvedor padrão respondia por outro caminho. Com a rede final (rota padrão pelo `gw` e NAT), a consulta direta ao `ns1` passou a funcionar, como mostrado acima.

<p align="center"><img src="../imagens/aula9/comando_dig_para_google_retornando_ip_externo.png" alt="Consulta de `google.com`" width="720"></p>

<p align="center"><em>Figura 2.15: Consulta de `google.com`</em></p>

> 🔎 **O que observar na figura:** Um IP público devolvido, via encaminhadores.


<p align="center"><img src="../imagens/aula9/dig_para_ifal.edu.br.png" alt="Consulta `dig +short ifal.edu.br`" width="720"></p>

<p align="center"><em>Figura 2.16: Consulta `dig +short ifal.edu.br`</em></p>

> 🔎 **O que observar na figura:** A resposta `190.15.108.53` pelo resolvedor padrão.


### 2.5.8 Atualização de zona e transferência para o secundário

Este teste mostra, ponta a ponta, o que o `serial` faz.

**Passo 1 — acrescentar um registro de teste** em `/etc/bind/db.grupo2` (no `ns1`) e **aumentar o serial** para `2026112602`:

```bind
teste    IN  A   192.168.26.40
```

**Passo 2 — validar e recarregar apenas a zona**

```bash
sudo named-checkzone grupo2.bsi-26-2.maceio.lab /etc/bind/db.grupo2
sudo rndc reload grupo2.bsi-26-2.maceio.lab
```

`rndc reload <zona>` manda o BIND reler **só aquela zona**, sem reiniciar o serviço inteiro. Ao recarregar, o `ns1` envia o **NOTIFY** ao `ns2`.

**Passo 3 — ver a transferência no `ns2`**

```bash
sudo journalctl -u named --since "5 minutes ago"
```

O log deve mostrar o recebimento da notificação e a transferência com o serial `2026112602`.

**Passo 4 — consultar o novo registro direto no `ns2`**

```bash
dig @192.168.26.35 teste.grupo2.bsi-26-2.maceio.lab +short     # 192.168.26.40
```

**Passo 5 — remover o registro de teste** e aumentar o serial novamente (`2026112603`), para a limpeza também chegar ao `ns2`.

<p align="center"><img src="../imagens/aula9/adicionando_linha_teste_db.grupo2.png" alt="Registro de teste acrescentado ao arquivo da zona" width="720"></p>

<p align="center"><em>Figura 2.17: Registro de teste acrescentado ao arquivo da zona</em></p>

> 🔎 **O que observar na figura:** A linha `teste IN A 192.168.26.40` e o serial alterado para `2026112602`.


<p align="center"><img src="../imagens/aula9/teste_db_grupo_2_reiniciando_rndc.png" alt="Validação e recarga da zona" width="720"></p>

<p align="center"><em>Figura 2.18: Validação e recarga da zona</em></p>

> 🔎 **O que observar na figura:** O `named-checkzone` com `OK` e o `rndc reload` concluído.


<p align="center"><img src="../imagens/aula9/teste_db_grupo_2_journal_ctl.png" alt="Log do `ns2` mostrando a notificação e a transferência" width="720"></p>

<p align="center"><em>Figura 2.19: Log do `ns2` mostrando a notificação e a transferência</em></p>

> 🔎 **O que observar na figura:** As linhas de `notify` recebido do `ns1` e `transferred serial 2026112602`.

<p align="center"><img src="../imagens/aula9/journalctl_named_do_ns2.png" alt="`journalctl` do `ns2` com as transferências concluídas" width="720"></p>

<p align="center"><em>Figura 2.20: `journalctl` do `ns2` com as transferências concluídas</em></p>

> 🔎 **O que observar na figura:** As notificações e transferências das zonas direta e reversa, incluindo o serial final `2026112603`.


<p align="center"><img src="../imagens/aula9/teste_db_grupo_2_dig_ldap_retornando_40.png" alt="Consulta do registro de teste direto no `ns2`" width="720"></p>

<p align="center"><em>Figura 2.21: Consulta do registro de teste direto no `ns2`</em></p>

> 🔎 **O que observar na figura:** O IP `192.168.26.40` para `teste`.


<p align="center"><img src="../imagens/aula9/finalizacao_teste_db_novo_serial.png" alt="Remoção do registro de teste" width="720"></p>

<p align="center"><em>Figura 2.22: Remoção do registro de teste</em></p>

> 🔎 **O que observar na figura:** A linha `teste` removida e o serial final `2026112603`.


### 2.5.9 Conferência em lote (conectividade e consultas entre as VMs)

Os testes abaixo foram feitos entre as VMs do grupo, em três blocos: **`ping` por nome curto** (prova que o `search` do Netplan e o DNS funcionam juntos), **`dig` direto** (prova que cada servidor responde pelos nomes das outras VMs) e **`dig -x`** (prova que as zonas reversas estão completas). Cada figura mostra o comando e a resposta.

<p align="center"><img src="../imagens/aula9/ping_c_db_gw.png" alt="`ping` de `bd` para `gw` por nome curto" width="720"></p>

<p align="center"><em>Figura 2.23: `ping` de `bd` para `gw` por nome curto</em></p>

> 🔎 **O que observar na figura:** Resposta do host `gw.grupo2...` com o IP `192.168.26.33`.


<p align="center"><img src="../imagens/aula9/ping_c_www_ns1.png" alt="`ping` de `www` para `ns1`" width="720"></p>

<p align="center"><em>Figura 2.24: `ping` de `www` para `ns1`</em></p>

> 🔎 **O que observar na figura:** Resposta com o IP `192.168.26.34`.


<p align="center"><img src="../imagens/aula9/ping_c_ldap_ns2.png" alt="`ping` de `ldap` para `ns2`" width="720"></p>

<p align="center"><em>Figura 2.25: `ping` de `ldap` para `ns2`</em></p>

> 🔎 **O que observar na figura:** Resposta com o IP `192.168.26.35`.


<p align="center"><img src="../imagens/aula9/ping_c_arquivos_ldap.png" alt="`ping` de `arquivos` para `ldap`" width="720"></p>

<p align="center"><em>Figura 2.26: `ping` de `arquivos` para `ldap`</em></p>

> 🔎 **O que observar na figura:** Resposta com o IP `192.168.26.39`.


<p align="center"><img src="../imagens/aula9/dig_db_gw.png" alt="`dig` de `bd` para `gw`" width="720"></p>

<p align="center"><em>Figura 2.27: `dig` de `bd` para `gw`</em></p>

> 🔎 **O que observar na figura:** O IP `192.168.26.33` na seção `ANSWER`.


<p align="center"><img src="../imagens/aula9/dig_arquivos_ns1.png" alt="`dig` de `arquivos` para `ns1`" width="720"></p>

<p align="center"><em>Figura 2.28: `dig` de `arquivos` para `ns1`</em></p>

> 🔎 **O que observar na figura:** O IP `192.168.26.34`.


<p align="center"><img src="../imagens/aula9/dig_ldap_ns2.png" alt="`dig` de `ldap` para `ns2`" width="720"></p>

<p align="center"><em>Figura 2.29: `dig` de `ldap` para `ns2`</em></p>

> 🔎 **O que observar na figura:** O IP `192.168.26.35`.


<p align="center"><img src="../imagens/aula9/dig_ns2_www.png" alt="`dig` de `ns2` para `www`" width="720"></p>

<p align="center"><em>Figura 2.30: `dig` de `ns2` para `www`</em></p>

> 🔎 **O que observar na figura:** O IP `192.168.26.36`.


<p align="center"><img src="../imagens/aula9/dig_arquivos_bd.png" alt="`dig` de `arquivos` para `bd`" width="720"></p>

<p align="center"><em>Figura 2.31: `dig` de `arquivos` para `bd`</em></p>

> 🔎 **O que observar na figura:** O IP `192.168.26.37`.


<p align="center"><img src="../imagens/aula9/dig_ns1_arquivos.png" alt="`dig` de `ns1` para `arquivos`" width="720"></p>

<p align="center"><em>Figura 2.32: `dig` de `ns1` para `arquivos`</em></p>

> 🔎 **O que observar na figura:** O IP `192.168.26.38`.


<p align="center"><img src="../imagens/aula9/dig_ns1_ldap.png" alt="`dig` de `ns1` para `ldap`" width="720"></p>

<p align="center"><em>Figura 2.33: `dig` de `ns1` para `ldap`</em></p>

> 🔎 **O que observar na figura:** O IP `192.168.26.39`.


<p align="center"><img src="../imagens/aula9/dig_reverso_www_gw.png" alt="Consulta reversa do `gw` a partir do `www`" width="720"></p>

<p align="center"><em>Figura 2.34: Consulta reversa do `gw` a partir do `www`</em></p>

> 🔎 **O que observar na figura:** O nome `gw.grupo2...` para `192.168.26.33`.


<p align="center"><img src="../imagens/aula9/dig_reverso_bd_ns1.png" alt="Consulta reversa do `ns1` a partir do `bd`" width="720"></p>

<p align="center"><em>Figura 2.35: Consulta reversa do `ns1` a partir do `bd`</em></p>

> 🔎 **O que observar na figura:** O nome `ns1.grupo2...` para `192.168.26.34`.


<p align="center"><img src="../imagens/aula9/dig_short_ldap_ns2.png" alt="Consulta reversa do `ns2` a partir do `ldap`" width="720"></p>

<p align="center"><em>Figura 2.36: Consulta reversa do `ns2` a partir do `ldap`</em></p>

> 🔎 **O que observar na figura:** O nome `ns2.grupo2...` para `192.168.26.35`.


<p align="center"><img src="../imagens/aula9/dig_short_ns1_ldap.png" alt="Consulta reversa do `ldap` a partir do `ns1`" width="720"></p>

<p align="center"><em>Figura 2.37: Consulta reversa do `ldap` a partir do `ns1`</em></p>

> 🔎 **O que observar na figura:** O nome `ldap.grupo2...` para `192.168.26.39`.


### 2.5.10 Perguntas de fundamentação

**Por que o `ns2` mostra o mesmo serial do `ns1`?** A transferência de zona (AXFR/IXFR) copia o SOA inteiro do primário. Serial igual = mesma versão da base nos dois servidores.

**O que acontece se alterar a zona e esquecer de aumentar o serial?** O `ns1` envia o NOTIFY, o `ns2` consulta o SOA do primário e compara os seriais. Se o do primário for **igual ou menor**, o `ns2` entende que não há novidade e **não transfere**. O resultado é uma inconsistência: o `ns1` responde com os dados novos e o `ns2` continua com os antigos.

---

[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 1. Preparação](01-preparacao-e-rede.md) · [Próximo: 3. LDAP ➡](03-ldap.md)
