[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 2. DNS](02-dns-bind9.md) · **3. LDAP** · [Próximo: 4. Login unificado ➡](04-login-unificado-sssd.md)

---

# 3. Diretório de usuários com OpenLDAP (`ldap` — `192.168.26.39`)

## 3.1 Conceitos

### O que é LDAP e para que serve neste projeto

**LDAP** (*Lightweight Directory Access Protocol*) é um **protocolo de acesso a diretórios**: define como um cliente **consulta e altera** uma base de dados organizada em árvore, pela rede. Escuta na porta **389/TCP** (a variante cifrada, LDAPS, usa a **636/TCP**) e é definido na **RFC 4511**.

**LDAP é um protocolo de autenticação?** Não exatamente. O LDAP é um protocolo de *consulta a um diretório*. A autenticação aparece porque o protocolo tem uma operação chamada **bind**, em que o cliente envia um DN (identificação) e uma senha, e o servidor diz se confere. É esse *bind* que permite usar o diretório como **fonte central de contas e senhas**: em vez de cada VM guardar seus usuários, todas perguntam ao LDAP.

**Por que usamos?** O objetivo do projeto é o **login unificado**: cada integrante tem **uma conta e uma senha**, guardadas num só lugar, e usa a mesma identidade em SSH, Samba, SFTP e na área administrativa do site.

| Termo | Definição |
|:--|:--|
| **Diretório** | Banco de dados em árvore, otimizado para muitas leituras e poucas escritas; guarda pessoas, grupos e recursos. Diferente do MariaDB (tabelas, módulo 6). |
| **OpenLDAP / `slapd`** | Implementação livre do LDAP; o servidor se chama `slapd`. As ferramentas de linha de comando são `ldapadd`, `ldapsearch`, `ldapmodify`, `ldapdelete`, `ldappasswd` e `ldapwhoami`. |
| **Entrada** | Um nó da árvore (um usuário, um grupo ou uma unidade organizacional). Equivale a uma linha de tabela. |
| **Atributo** | Um campo da entrada (`uid: matheus.nascimento`). |
| **DN** (*Distinguished Name*) | O "endereço" completo e único de uma entrada, lido da folha para a raiz: `uid=jose.duda,ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab`. |
| **Base** | A raiz da árvore: `dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab` (o domínio DNS do grupo, escrito como componentes `dc`). |
| **OU** (*Organizational Unit*) | "Pasta" da árvore para agrupar entradas: `ou=usuarios` e `ou=grupos`. |
| **Esquema** (*schema*) | Define quais classes e atributos existem. O esquema da **RFC 2307** cria `posixAccount` e `posixGroup`, equivalentes ao `/etc/passwd` e ao `/etc/group`. |
| **`objectClass`** | Declara **de que tipo** é a entrada e, portanto, **quais atributos ela deve (MUST) ou pode (MAY) ter**. Uma entrada pode ter várias classes. |
| **LDIF** (*LDAP Data Interchange Format*) | Formato de **texto** para descrever entradas e alterações do LDAP. É o que se entrega ao `ldapadd` e ao `ldapmodify`. |

### A árvore do Grupo 2

```mermaid
flowchart TB
    R["dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab<br/>(base)"]
    R --> U["ou=usuarios"]
    R --> G["ou=grupos"]
    U --> U1["uid=matheus.nascimento"]
    U --> U2["uid=jose.duda"]
    U --> U3["uid=mateus.santos"]
    U --> U4["uid=daniel.costa"]
    U --> U5["uid=novato"]
    G --> G1["cn=lsor-g2<br/>gidNumber 10000"]
    G --> G2["cn=sftpusers<br/>gidNumber 10001"]
```

### As classes de objeto usadas

| `objectClass` | Onde é usada | Atributos obrigatórios (MUST) | Papel |
|:--|:--|:--|:--|
| `organizationalUnit` | `ou=usuarios`, `ou=grupos` | `ou` | Cria as "pastas" da árvore |
| `posixGroup` | `lsor-g2`, `sftpusers` | `cn`, `gidNumber` | Grupo no padrão Linux; os membros ficam em `memberUid` (**o login**, não o DN) |
| `inetOrgPerson` | cada usuário | `cn`, `sn` | Dados de **pessoa**: nome (`cn`), sobrenome (`sn`), e-mail (`mail`) |
| `posixAccount` | cada usuário | `uid`, `cn`, `uidNumber`, `gidNumber`, `homeDirectory` | **Conta Linux**: UID, GID principal, home e shell (`loginShell`) |
| `shadowAccount` | cada usuário | `uid` | Permite atributos de validade de senha (como o `/etc/shadow`) |

---

## 3.2 Instalação do OpenLDAP

**Onde:** VM `ldap`.

```bash
sudo apt-get update
sudo apt-get install -y slapd ldap-utils
sudo dpkg-reconfigure slapd
```

| Comando | O que faz |
|:--|:--|
| `slapd` | O servidor LDAP |
| `ldap-utils` | Ferramentas de linha de comando (`ldapadd`, `ldapsearch`...) |
| `dpkg-reconfigure slapd` | Reabre o **assistente** de configuração. O instalador cria um diretório genérico; o assistente o refaz com o **nosso domínio** |

**Respostas dadas ao assistente**

| Pergunta | Resposta | Por quê |
|:--|:--|:--|
| *Omit OpenLDAP server configuration?* | **No** | Queremos configurar |
| *DNS domain name* | `grupo2.bsi-26-2.maceio.lab` | Gera a base `dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab` |
| *Organization name* | `LSOR Grupo 2` | Nome da organização (descritivo) |
| *Administrator password* e *Confirm* | senha definida pelo grupo (não publicada) | Senha do `cn=admin` do diretório |
| *Move old database?* | **Yes** | Move o banco genérico anterior, em vez de misturar |

<p align="center"><img src="../imagens/aula10/pergunta1_reconfiguracao_ldap.png" alt="Assistente: não omitir a configuração" width="720"></p>

<p align="center"><em>Figura 3.1: Assistente: não omitir a configuração</em></p>

> 🔎 **O que observar na figura:** A opção **No** selecionada.


<p align="center"><img src="../imagens/aula10/pergunta2_reconfiguracao_ldap.png" alt="Assistente: domínio DNS" width="720"></p>

<p align="center"><em>Figura 3.2: Assistente: domínio DNS</em></p>

> 🔎 **O que observar na figura:** O domínio `grupo2.bsi-26-2.maceio.lab`.


<p align="center"><img src="../imagens/aula10/pergunta3_reconfiguracao_ldap.png" alt="Assistente: organização" width="720"></p>

<p align="center"><em>Figura 3.3: Assistente: organização</em></p>

> 🔎 **O que observar na figura:** O nome `LSOR Grupo 2`.


<p align="center"><img src="../imagens/aula10/pergunta4_reconfiguracao_ldap.png" alt="Assistente: senha administrativa" width="720"></p>

<p align="center"><em>Figura 3.4: Assistente: senha administrativa</em></p>

> 🔎 **O que observar na figura:** Campo da senha (o valor não é exibido).


<p align="center"><img src="../imagens/aula10/pergunta5_reconfiguracao_ldap.png" alt="Assistente: confirmação da senha" width="720"></p>

<p align="center"><em>Figura 3.5: Assistente: confirmação da senha</em></p>

> 🔎 **O que observar na figura:** Campo de confirmação (valor não exibido).


<p align="center"><img src="../imagens/aula10/pergunta6_reconfiguracao_ldap.png" alt="Assistente: mover a base anterior" width="720"></p>

<p align="center"><em>Figura 3.6: Assistente: mover a base anterior</em></p>

> 🔎 **O que observar na figura:** A opção **Yes**.


<p align="center"><img src="../imagens/aula10/saída_reconfiguracao_ldap.png" alt="Saída da configuração do diretório" width="720"></p>

<p align="center"><em>Figura 3.7: Saída da configuração do diretório</em></p>

> 🔎 **O que observar na figura:** A base `dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab` confirmada na saída da consulta.


**Conferir a base e a conta administradora**

```bash
sudo slapcat | head -20
ldapwhoami -x -H ldap://localhost -D cn=admin,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab -W
```

| Comando / opção | Significado |
|:--|:--|
| `slapcat` | Lê o banco **direto do disco** (só como root) e mostra tudo em LDIF; `head -20` limita a 20 linhas |
| `ldapwhoami` | Pergunta ao servidor "quem sou eu?" depois do *bind*; serve para testar uma senha |
| `-x` | Autenticação **simples** (DN + senha), sem SASL |
| `-H ldap://localhost` | URI do servidor |
| `-D <DN>` | DN com o qual fazer o *bind* |
| `-W` | Pede a senha no terminal (não aparece na linha de comando) |

---

## 3.3 O arquivo LDIF do projeto

**Arquivo:** `grupo2.ldif` (criado na VM `ldap`, em qualquer pasta, por exemplo no home do `administrador`). O arquivo **completo, sem as linhas `userPassword`**, está no [Anexo A](../anexos/anexo-a-ldif.md).

### Como ler um LDIF

- Cada **entrada** começa com `dn:` e termina em uma **linha em branco**.
- A **ordem importa**: o "pai" precisa existir antes do "filho". Por isso `ou=usuarios` e `ou=grupos` vêm antes dos usuários e grupos.
- Atributos repetidos (como `objectClass` e `memberUid`) são válidos e significam "vários valores".

### As unidades organizacionais

```ldif
dn: ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
objectClass: organizationalUnit
ou: usuarios

dn: ou=grupos,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
objectClass: organizationalUnit
ou: grupos
```

### Os grupos

```ldif
dn: cn=lsor-g2,ou=grupos,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
objectClass: posixGroup
cn: lsor-g2
gidNumber: 10000
memberUid: matheus.nascimento
memberUid: jose.duda
memberUid: mateus.santos
memberUid: daniel.costa

dn: cn=sftpusers,ou=grupos,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
objectClass: posixGroup
cn: sftpusers
gidNumber: 10001
memberUid: novato
```

| Grupo | `gidNumber` | Membros | Para que serve (nos próximos módulos) |
|:--|:--:|:--|:--|
| `lsor-g2` | 10000 | os 4 integrantes | `sudo` nas VMs ([módulo 4](04-login-unificado-sssd.md)), pasta `grupo2` do Samba ([módulo 5](05-samba.md)) e área `/admin` do site ([módulo 6](06-banco-de-dados-e-web.md)) |
| `sftpusers` | 10001 | `novato` | Usuário preso ao SFTP ([módulo 7](07-sftp-restrito.md)) |

### Um usuário, campo a campo

```ldif
dn: uid=matheus.nascimento,ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
uid: matheus.nascimento
cn: Matheus Nascimento
sn: Nascimento
mail: matheus.nascimento@grupo2.bsi-26-2.maceio.lab
uidNumber: 10001
gidNumber: 10000
homeDirectory: /home/matheus.nascimento
loginShell: /bin/bash
userPassword: {SSHA}...        # hash gerado com slappasswd; omitido neste relatório
```

| Atributo | Valor | Origem (classe) | O que significa |
|:--|:--|:--|:--|
| `uid` | `matheus.nascimento` | `posixAccount` | **Login** do usuário (padrão `nome.sobrenome`) |
| `cn` | `Matheus Nascimento` | `inetOrgPerson` | Nome completo |
| `sn` | `Nascimento` | `inetOrgPerson` | Sobrenome (obrigatório nessa classe) |
| `mail` | `...@grupo2.bsi-26-2.maceio.lab` | `inetOrgPerson` | E-mail institucional do grupo |
| `uidNumber` | `10001` | `posixAccount` | **UID** numérico. É o que o Linux grava como "dono" dos arquivos |
| `gidNumber` | `10000` | `posixAccount` | **Grupo principal** = `lsor-g2` |
| `homeDirectory` | `/home/matheus.nascimento` | `posixAccount` | Pasta pessoal; criada no primeiro login (`mkhomedir`, [módulo 4](04-login-unificado-sssd.md)) |
| `loginShell` | `/bin/bash` | `posixAccount` | Terminal do usuário |
| `userPassword` | `{SSHA}...` | `posixAccount` | **Hash** da senha. O prefixo `{SSHA}` indica o algoritmo (SHA-1 com *salt*) |

### Critérios de cada usuário

Estes são os critérios que valem para **todas** as contas do diretório. Saber isso evita dúvida quando o login for usado no `www` ([módulo 6](06-banco-de-dados-e-web.md)), no Samba ([módulo 5](05-samba.md)) e no SFTP ([módulo 7](07-sftp-restrito.md)).

| Usuário | `uid` (login) | `uidNumber` | `gidNumber` | `loginShell` | Grupos | Papel |
|:--|:--|:--:|:--:|:--|:--|:--|
| Matheus Nascimento | `matheus.nascimento` | 10001 | 10000 | `/bin/bash` | `lsor-g2` | Integrante |
| José Duda | `jose.duda` | 10002 | 10000 | `/bin/bash` | `lsor-g2` | Integrante |
| Mateus Santos | `mateus.santos` | 10003 | 10000 | `/bin/bash` | `lsor-g2` | Integrante |
| Daniel Costa | `daniel.costa` | 10004 | 10000 | `/bin/bash` | `lsor-g2` | Integrante |
| Novato | `novato` | 10100 | 10001 | `/usr/sbin/nologin` | `sftpusers` | Só SFTP |

**Regras adotadas**

1. **Login** no formato `nome.sobrenome`, sem acentos.
2. **`uidNumber` a partir de 10001** para integrantes e **10100** para o `novato`. Os números começam acima de 10000 para **não colidir** com as contas locais (que começam em 1000) nem com as contas de sistema (abaixo de 1000). Como o UID é o dono real dos arquivos, ele **precisa ser o mesmo em todas as VMs**; o LDAP garante isso.
3. **Grupo principal** dos integrantes = `lsor-g2` (10000); o do `novato` = `sftpusers` (10001).
4. **`loginShell`**: `/bin/bash` para quem faz login; **`/usr/sbin/nologin` para o `novato`**, que impede abrir terminal mesmo com a senha correta.
5. **Senha nunca em texto puro** no LDIF: é gerada com `slappasswd`, que devolve o hash `{SSHA}`:

   ```bash
   slappasswd -s 'SenhaDoUsuario'        # imprime o hash para colar em userPassword
   ```

   A opção `-s` informa a senha na linha de comando; use somente em ambiente de laboratório. Sem `-s`, o comando a pede de forma oculta.

6. **Membros de grupo** são listados por **login** em `memberUid` (padrão RFC 2307), e não por DN. Isso importa no Apache: a configuração do `/admin` usa `AuthLDAPGroupAttribute memberUid` ([módulo 6](06-banco-de-dados-e-web.md#64-virtual-host-e-autenticação-ldap-em-admin)).

---

## 3.4 Carregar o LDIF e consultar

### Carregar (`ldapadd`)

```bash
ldapadd -x -D cn=admin,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab -W -f grupo2.ldif
```

| Opção | Significado |
|:--|:--|
| `ldapadd` | Adiciona entradas novas ao diretório |
| `-x` | Autenticação simples |
| `-D cn=admin,...` | Faz o *bind* como administrador do diretório (só ele pode criar entradas) |
| `-W` | Pede a senha do `cn=admin` |
| `-f grupo2.ldif` | Lê as entradas do arquivo |

Se o arquivo contiver uma entrada que já existe, o comando para com `Already exists`.

<p align="center"><img src="../imagens/aula10/comando_ldapadd.png" alt="Inclusão das entradas no diretório" width="720"></p>

<p align="center"><em>Figura 3.8: Inclusão das entradas no diretório</em></p>

> 🔎 **O que observar na figura:** Uma linha `adding new entry "..."` para cada entrada do LDIF (OUs, grupos e usuários).


### Consultar (`ldapsearch`)

```bash
# 1. Toda a árvore
ldapsearch -x -LLL -H ldap://ldap.grupo2.bsi-26-2.maceio.lab \
  -b dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab

# 2. Só as contas Linux, com os campos que o sistema usa
ldapsearch -x -LLL -H ldap://ldap.grupo2.bsi-26-2.maceio.lab \
  -b dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab "(objectClass=posixAccount)" uid uidNumber gidNumber loginShell

# 3. Membros do grupo lsor-g2
ldapsearch -x -LLL -H ldap://ldap -b ou=grupos,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab "(cn=lsor-g2)" memberUid
```

| Opção / argumento | Significado |
|:--|:--|
| `-LLL` | Saída em LDIF puro, sem comentários nem versão |
| `-H <URI>` | Servidor, pelo **nome** do DNS (por isso o DNS precisa estar certo) |
| `-b <base>` | Ponto da árvore onde a busca começa |
| `"(objectClass=posixAccount)"` | **Filtro**: só entradas dessa classe |
| `uid uidNumber ...` (no final) | Lista dos atributos a mostrar; sem ela, mostra todos |

<p align="center"><img src="../imagens/aula10/consulta_ldapsearch_geral.png" alt="Consulta geral da árvore" width="720"></p>

<p align="center"><em>Figura 3.9: Consulta geral da árvore</em></p>

> 🔎 **O que observar na figura:** Todas as entradas: as duas OUs, os dois grupos e os usuários.


<p align="center"><img src="../imagens/aula10/consulta1_ldapsearch_contas_posix.png" alt="Consulta das contas POSIX" width="720"></p>

<p align="center"><em>Figura 3.10: Consulta das contas POSIX</em></p>

> 🔎 **O que observar na figura:** Para cada usuário, apenas `uid`, `uidNumber`, `gidNumber` e `loginShell` (filtro por `posixAccount`).


<p align="center"><img src="../imagens/aula10/consulta2_ldapsearch_membros_grupo.png" alt="Membros do grupo `lsor-g2`" width="720"></p>

<p align="center"><em>Figura 3.11: Membros do grupo `lsor-g2`</em></p>

> 🔎 **O que observar na figura:** As linhas `memberUid` dos quatro integrantes.


<p align="center"><img src="../imagens/aula10/consulta_teste_conta_matheus.nascimento.png" alt="Atributos da conta `matheus.nascimento`" width="720"></p>

<p align="center"><em>Figura 3.12: Atributos da conta `matheus.nascimento`</em></p>

> 🔎 **O que observar na figura:** Todos os atributos da conta, **sem** o `userPassword` visível.


### Testar a senha de um usuário (`ldapwhoami`)

```bash
ldapwhoami -x -H ldap://ldap -D uid=jose.duda,ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab -W
```

Aqui o *bind* é feito **com a conta do próprio usuário**. Se a senha estiver certa, o servidor devolve `dn:uid=jose.duda,...`; se errada, `Invalid credentials (49)`. É exatamente isto que o SSSD fará a cada login ([módulo 4](04-login-unificado-sssd.md)).

<p align="center"><img src="../imagens/aula10/saida_lista_ldap_e_ldapwhoami.png" alt="Listagem de contas e `ldapwhoami`" width="720"></p>

<p align="center"><em>Figura 3.13: Listagem de contas e `ldapwhoami`</em></p>

> 🔎 **O que observar na figura:** A lista de usuários e, ao final, a resposta `dn:` do *bind*.


<p align="center"><img src="../imagens/aula10/consulta_usuario_jose_duda_ldapwhoami.png" alt="Autenticação de `jose.duda` com `ldapwhoami`" width="720"></p>

<p align="center"><em>Figura 3.14: Autenticação de `jose.duda` com `ldapwhoami`</em></p>

> 🔎 **O que observar na figura:** A linha `dn:uid=jose.duda,ou=usuarios,...` devolvida pelo servidor.


---

## 3.5 Alterar o diretório depois de criado

### 3.5.1 Acrescentar um usuário e incluí-lo em um grupo

Foi demonstrado com a conta `cicrano.souza`. Primeiro, o usuário entra com `ldapadd` (mesmo formato de entrada da seção 3.3). Depois, a inclusão no grupo é uma **alteração** de uma entrada existente, feita com `ldapmodify` e um LDIF que diz o que mudar:

```ldif
dn: cn=lsor-g2,ou=grupos,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
changetype: modify
add: memberUid
memberUid: cicrano.souza
```

| Linha | Significado |
|:--|:--|
| `dn:` | **Qual** entrada alterar (o grupo `lsor-g2`) |
| `changetype: modify` | O tipo de operação: alterar uma entrada existente |
| `add: memberUid` | A ação: **acrescentar** um valor ao atributo `memberUid` |
| `memberUid: cicrano.souza` | O valor acrescentado |

```bash
ldapmodify -x -D cn=admin,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab -W -f adicionar-membro-cicrano.ldif
```

<p align="center"><img src="../imagens/aula10/saida_cadastro_novo_usuario.png" alt="Cadastro de um usuário adicional" width="720"></p>

<p align="center"><em>Figura 3.15: Cadastro de um usuário adicional</em></p>

> 🔎 **O que observar na figura:** A saída de `adding new entry "uid=cicrano.souza,..."`.


<p align="center"><img src="../imagens/aula10/conteudo_arquivo_adicionar_membro_cicrano.png" alt="Conteúdo do LDIF de alteração do grupo" width="720"></p>

<p align="center"><em>Figura 3.16: Conteúdo do LDIF de alteração do grupo</em></p>

> 🔎 **O que observar na figura:** As linhas `changetype: modify`, `add: memberUid` e `memberUid: cicrano.souza`.


<p align="center"><img src="../imagens/aula10/saida_ldapmodify_usuario_cicrano.png" alt="Resultado do `ldapmodify`" width="720"></p>

<p align="center"><em>Figura 3.17: Resultado do `ldapmodify`</em></p>

> 🔎 **O que observar na figura:** A linha `modifying entry "cn=lsor-g2,..."`.


<p align="center"><img src="../imagens/aula10/consulta_ldapsearch_exibindo_usuario_cicrano.png" alt="Consulta confirmando a conta adicional" width="720"></p>

<p align="center"><em>Figura 3.18: Consulta confirmando a conta adicional</em></p>

> 🔎 **O que observar na figura:** A entrada `cicrano.souza` no resultado do `ldapsearch`.


### 3.5.2 Remover um usuário

A remoção completa tem **duas etapas**, porque o usuário existe em dois lugares: na lista de membros do grupo e como entrada própria.

**Etapa 1 — tirar o usuário do grupo** (LDIF `remover-membro-cicrano.ldif`):

```ldif
dn: cn=lsor-g2,ou=grupos,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
changetype: modify
delete: memberUid
memberUid: cicrano.souza
```

```bash
ldapmodify -x -D cn=admin,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab -W -f remover-membro-cicrano.ldif
```

`delete: memberUid` remove **apenas o valor** indicado (`cicrano.souza`) da lista, sem apagar o grupo nem os outros membros.

**Etapa 2 — apagar a entrada do usuário**

```bash
ldapdelete -x -D cn=admin,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab -W \
  "uid=cicrano.souza,ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab"
```

O `ldapdelete` recebe o **DN completo** da entrada a apagar (não apaga entradas que ainda tenham filhos).

| Comando | O que faz |
|:--|:--|
| `touch remover-membro-cicrano.ldif` | Cria o arquivo LDIF vazio que será preenchido com a alteração do grupo |
| `nano remover-membro-cicrano.ldif` | Abre o arquivo no editor para inserir a operação de remoção do membro |
| `ldapmodify ... -f remover-membro-cicrano.ldif` | Aplica a alteração que remove `cicrano.souza` do grupo `lsor-g2` |
| `ldapdelete ... "uid=cicrano.souza,..."` | Apaga a entrada individual do usuário usando seu DN completo |

<p align="center"><img src="../imagens/aula10/remocao_usuario_cicrano_ldap.png" alt="Remoção de `cicrano.souza` do grupo e da árvore LDAP" width="720"></p>

<p align="center"><em>Figura 3.19: Remoção de `cicrano.souza` do grupo e da árvore LDAP</em></p>

> 🔎 **O que observar na figura:** A aplicação do `ldapmodify` ao grupo e a execução do `ldapdelete` para remover a entrada do usuário.

**Conferir**

```bash
ldapsearch -x -LLL -H ldap://ldap -b dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab "(uid=cicrano.souza)"   # nenhuma entrada
ldapsearch -x -LLL -H ldap://ldap -b ou=grupos,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab "(cn=lsor-g2)" memberUid   # sem cicrano.souza
```

| Comando | O que confirma |
|:--|:--|
| `ldapsearch ... "(uid=cicrano.souza)"` | Consulta a entrada pelo atributo `uid`; nenhum resultado confirma que ela foi removida |
| `ldapsearch ... "(cn=lsor-g2)" memberUid` | Consulta os membros do grupo `lsor-g2`; `cicrano.souza` não deve aparecer |

<p align="center"><img src="../imagens/aula10/conferindo_remocao_usuario_cicrano_ldap.png" alt="Consultas LDAP após a remoção de `cicrano.souza`" width="720"></p>

<p align="center"><em>Figura 3.20: Consultas LDAP após a remoção de `cicrano.souza`</em></p>

> 🔎 **O que observar na figura:** A primeira consulta não retorna a entrada do usuário e a lista do grupo contém apenas os membros restantes.

> **Atenção:** o SSSD guarda **cache** (módulo 4). Em cada VM, depois de remover o usuário, limpe o cache com `sudo sss_cache -E` para que o `getent passwd cicrano.souza` deixe de responder.

### 3.5.3 Trocar a senha de um usuário (`ldappasswd`)

```bash
ldappasswd -x -H ldap://ldap -D cn=admin,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab -W -S \
  "uid=matheus.nascimento,ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab"
```

| Opção | Significado |
|:--|:--|
| `ldappasswd` | Altera a senha de uma entrada, gerando o hash no servidor |
| `-D ... -W` | Faz o *bind* como administrador (que tem permissão de trocar a senha de outros) e pede a senha dele |
| `-S` | Pede a **nova** senha do usuário de forma oculta |
| último argumento | O DN do usuário que terá a senha alterada |

A nova senha vale **em todas as VMs imediatamente**, porque todas consultam o mesmo diretório. Esse teste está no [módulo 4, seção 4.5](04-login-unificado-sssd.md#455-troca-de-senha-centralizada).

---

[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 2. DNS](02-dns-bind9.md) · [Próximo: 4. Login unificado ➡](04-login-unificado-sssd.md)
