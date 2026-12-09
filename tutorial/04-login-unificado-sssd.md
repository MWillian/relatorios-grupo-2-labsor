[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 3. LDAP](03-ldap.md) · **4. Login unificado (SSSD)** · [Próximo: 5. Samba ➡](05-samba.md)

---

# 4. Login unificado com SSSD (todas as VMs)

## 4.1 Conceitos: como o Linux encontra um usuário

Programas como `ssh`, `sudo`, `ls` e o Samba **não leem o `/etc/passwd` diretamente**. Eles fazem duas perguntas diferentes ao sistema:

| Pergunta | Mecanismo | Quem pergunta |
|:--|:--|:--|
| **Quem é** `jose.duda`? (UID, grupos, home, shell) | **NSS** (*Name Service Switch*) | `id`, `getent`, `ls -l` (para mostrar o nome do dono) |
| **A senha confere?** A conta pode entrar? | **PAM** (*Pluggable Authentication Modules*) | `ssh`, `login`, `sudo` |

Trocando a **fonte** das respostas — de arquivos locais para o LDAP —, todos os programas passam a usar as contas do diretório sem precisar ser alterados. O **SSSD** (*System Security Services Daemon*) é o serviço que faz essa ponte: recebe as perguntas do NSS e do PAM, consulta o LDAP, guarda as respostas em **cache** e as devolve.

```mermaid
flowchart LR
    S["ssh jose.duda@www"] --> N["NSS e PAM<br/>(na VM www)"]
    N --> X["SSSD<br/>(com cache)"]
    X -->|"1. onde está ldap.grupo2...?"| DNS["ns1 / ns2"]
    X -->|"2. busca a conta e faz o bind<br/>com a senha digitada"| L["ldap<br/>192.168.26.39"]
```

**Quem é "cliente" aqui?** Neste módulo, **cada VM que precisa reconhecer os usuários do LDAP é cliente do diretório**: `gw`, `ns1`, `ns2`, `www`, `bd` e `arquivos`. A VM `ldap` é o servidor; as demais configuram o SSSD para consultá-la. Uma vez configurado o cliente, **todo programa daquela VM** (SSH, `sudo`, Samba, Apache) passa a enxergar as contas do LDAP.

---

## 4.2 Remover as contas locais dos integrantes

**Por que fazer isso antes.** No `/etc/nsswitch.conf`, a ordem é `passwd: files systemd sss`: o sistema consulta **primeiro os arquivos locais** e só depois o SSSD (a fonte `systemd` trata contas dinâmicas do sistema). Se existisse uma conta local `matheus.nascimento` (da etapa anterior da disciplina) com outro UID e outra senha, ela **esconderia** a conta do LDAP.

**O que foi feito** (em cada VM, como `administrador`):

```bash
for u in matheus.nascimento jose.duda mateus.santos daniel.costa; do
  sudo deluser --remove-home "$u"
done
getent passwd | awk -F: '$3 >= 1000 && $3 < 60000 {print $1, $3}'
```

| Parte | Significado |
|:--|:--|
| `for u in ...; do ... done` | Repete o comando para cada login da lista |
| `deluser --remove-home` | Apaga a conta e **também a pasta pessoal** (`/home/<login>`) |
| `getent passwd` | Lista todas as contas conhecidas pelo NSS |
| `awk -F: '$3 >= 1000 && $3 < 60000 {print $1, $3}'` | Filtra as contas "de gente" (UID entre 1000 e 59999) e mostra login e UID. O `-F:` define `:` como separador dos campos |

**Resultado esperado:** só sobra `administrador`, que é o **superusuário local** e não pode ser removido (ver [módulo 1, seção 1.2](01-preparacao-e-rede.md#12-o-superusuário-administrador)).

<p align="center"><img src="../imagens/aula10/remocao_usuario_local.png" alt="Remoção das contas locais dos integrantes" width="720"></p>

<p align="center"><em>Figura 4.1: Remoção das contas locais dos integrantes</em></p>

> 🔎 **O que observar na figura:** O laço `for` com `deluser --remove-home` executado.


<p align="center"><img src="../imagens/aula10/saida_remocao_usuarios_locais_gw.png" alt="Verificação das contas no `gw` após a remoção" width="720"></p>

<p align="center"><em>Figura 4.2: Verificação das contas no `gw` após a remoção</em></p>

> 🔎 **O que observar na figura:** A listagem mostra apenas a conta `administrador`.


---

## 4.3 Configurar o SSSD nos clientes

### Passo 1 — Instalar os pacotes

```bash
sudo apt-get install -y sssd-ldap libnss-sss libpam-sss ldap-utils sssd-tools
```

| Pacote | Função |
|:--|:--|
| `sssd-ldap` | O serviço SSSD com o provedor LDAP |
| `libnss-sss` | Módulo NSS: responde "quem é" através do SSSD |
| `libpam-sss` | Módulo PAM: confere a senha através do SSSD |
| `ldap-utils`, `sssd-tools` | Ferramentas de teste e diagnóstico |

### Passo 2 — Criar o `sssd.conf`

**Arquivo:** `/etc/sssd/sssd.conf` (em cada VM cliente). **Versão completa:** [Anexo E](../anexos/anexo-e-clientes-e-servicos.md#e1-etcsssdsssdconf).

```ini
[sssd]
services = nss, pam
domains = grupo2

[domain/grupo2]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldap://ldap.grupo2.bsi-26-2.maceio.lab
ldap_search_base = dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
cache_credentials = true
ldap_auth_disable_tls_never_use_in_production = true
ldap_id_use_start_tls = false
```

| Linha | O que faz |
|:--|:--|
| `services = nss, pam` | O SSSD atende as duas perguntas: "quem é" (nss) e "a senha confere" (pam) |
| `domains = grupo2` | Qual bloco `[domain/...]` usar |
| `id_provider = ldap` | Usuários e grupos (NSS) vêm do LDAP |
| `auth_provider = ldap` | A senha (PAM) é conferida com um *bind* no LDAP |
| `ldap_uri` | Servidor LDAP, **pelo nome do DNS** (por isso o módulo 2 vem antes) |
| `ldap_search_base` | Onde procurar na árvore: a base do grupo |
| `cache_credentials = true` | Guarda a última senha válida: o login continua se o `ldap` ficar fora do ar por pouco tempo |
| `ldap_auth_disable_tls_never_use_in_production` | **Libera o *bind* sem TLS.** Sem esta linha, o SSSD **recusa** a autenticação por falta de criptografia |
| `ldap_id_use_start_tls = false` | Não tenta iniciar TLS (o servidor do laboratório não tem certificado) |

> **Segurança.** Sem TLS, a senha trafega em texto puro na porta 389 **dentro da rede interna do grupo**. Isso é aceitável no laboratório e **não deve ser usado em produção**.

<p align="center"><img src="../imagens/aula10/conteudo_arquivo_sssd.conf_vm_www.png" alt="`sssd.conf` na VM `www`" width="720"></p>

<p align="center"><em>Figura 4.3: `sssd.conf` na VM `www`</em></p>

> 🔎 **O que observar na figura:** As linhas `ldap_uri` e `ldap_search_base` apontando para o diretório do Grupo 2, e as duas linhas de desativação do TLS.


### Passo 3 — Permissão, reinício e criação da pasta pessoal

```bash
sudo chmod 600 /etc/sssd/sssd.conf
sudo systemctl restart sssd
sudo pam-auth-update --enable mkhomedir
```

| Comando | Para que serve |
|:--|:--|
| `chmod 600` | Só o dono (`root`) lê e escreve o arquivo. **O SSSD se recusa a iniciar** se o arquivo tiver outra permissão, pois ele pode conter dados sensíveis |
| `systemctl restart sssd` | Reinicia o serviço para ler a configuração nova |
| `pam-auth-update --enable mkhomedir` | Liga o módulo PAM `pam_mkhomedir`, que **cria `/home/<login>` no primeiro login**. Os usuários do LDAP não têm pasta pessoal pré-criada |

<p align="center"><img src="../imagens/aula10/comandos_reinicializacao_sssd.png" alt="Comandos de reinício do SSSD" width="720"></p>

<p align="center"><em>Figura 4.4: Comandos de reinício do SSSD</em></p>

> 🔎 **O que observar na figura:** `restart sssd` sem erro e a ativação do `mkhomedir`.


---

## 4.4 `sudo` para o grupo do LDAP e login por senha no SSH

### Regra de `sudo`

```bash
echo '%lsor-g2 ALL=(ALL:ALL) ALL' | sudo tee /etc/sudoers.d/lsor-g2
sudo chmod 440 /etc/sudoers.d/lsor-g2
sudo visudo -c
```

**Onde fica:** `/etc/sudoers.d/lsor-g2`. Arquivos dentro de `/etc/sudoers.d/` são lidos junto com o `/etc/sudoers`, o que permite acrescentar regras **sem editar o arquivo principal**.

**Explicação da regra `%lsor-g2 ALL=(ALL:ALL) ALL`:**

| Trecho | Significado |
|:--|:--|
| `%lsor-g2` | O `%` indica que é um **grupo**: vale para todo membro de `lsor-g2` (que o SSSD obtém do LDAP) |
| `ALL` (1º, antes do `=`) | Em **quais máquinas** a regra vale: todas |
| `(ALL:ALL)` | **Como quem** o comando pode ser executado: qualquer usuário (antes do `:`) e qualquer grupo (depois do `:`) |
| `ALL` (último) | **Quais comandos** podem ser executados: todos |

Em resumo: **qualquer integrante do grupo `lsor-g2` pode executar qualquer comando como qualquer usuário (inclusive `root`), digitando a própria senha.**

| Comando | Para que serve |
|:--|:--|
| `tee /etc/sudoers.d/lsor-g2` | Grava o arquivo como `root` (o `>` simples não funcionaria, pois o redirecionamento rodaria sem privilégio) |
| `chmod 440` | Leitura apenas para `root` e grupo; o `sudo` exige essa permissão |
| `visudo -c` | **Valida a sintaxe** de todos os arquivos do `sudo`. Um erro aqui pode bloquear o `sudo` na VM, por isso se valida antes de sair |

<p align="center"><img src="../imagens/aula10/comando_mudanca_permissao_lsor-g2.png" alt="Criação e validação da regra de `sudo`" width="720"></p>

<p align="center"><em>Figura 4.5: Criação e validação da regra de `sudo`</em></p>

> 🔎 **O que observar na figura:** A linha `%lsor-g2 ALL=(ALL:ALL) ALL` gravada e o `visudo -c` indicando que os arquivos estão `parsed OK`.


### Login por senha no SSH

```bash
echo 'PasswordAuthentication yes' | sudo tee /etc/ssh/sshd_config.d/50-senha.conf
sudo sshd -t && sudo systemctl restart ssh
```

| Parte | Significado |
|:--|:--|
| `/etc/ssh/sshd_config.d/50-senha.conf` | Arquivo extra de configuração do servidor SSH; os arquivos dessa pasta são lidos junto com o `sshd_config` |
| `PasswordAuthentication yes` | Aceita login **por senha** (necessário porque as contas do LDAP não têm chave SSH cadastrada) |
| `sshd -t` | **Testa** a configuração sem reiniciar. Imprime nada se estiver tudo certo |
| `&&` | Só reinicia o SSH se o teste passar; assim um erro de sintaxe não derruba o acesso remoto |

<p align="center"><img src="../imagens/aula10/comando_ativacao_autenticacao_por_senha.png" alt="Habilitação da autenticação por senha no SSH" width="720"></p>

<p align="center"><em>Figura 4.6: Habilitação da autenticação por senha no SSH</em></p>

> 🔎 **O que observar na figura:** O arquivo `50-senha.conf` criado, `sshd -t` sem saída (válido) e o `restart ssh`.


---

## 4.5 Testes do login unificado

### 4.5.1 Verificação nas VMs

Em cada VM cliente:

```bash
getent passwd matheus.nascimento    # a conta aparece, vinda do SSSD
id matheus.nascimento               # grupo lsor-g2 (10000)
grep matheus.nascimento /etc/passwd # NÃO aparece: a conta não é local
```

A terceira linha é a **prova** de que a conta vem do LDAP e não de um arquivo local: o `getent` a encontra, o `grep` no `/etc/passwd` não.

Resultado verificado em **09/12/2026** nas VMs `gw`, `ns1`, `ns2`, `www`, `bd` e `arquivos` (a saída é igual nas seis; abaixo, a do `www`):

```text
$ getent passwd matheus.nascimento
matheus.nascimento:*:10001:10000:Matheus Nascimento:/home/matheus.nascimento:/bin/bash

$ id matheus.nascimento
uid=10001(matheus.nascimento) gid=10000(lsor-g2) groups=10000(lsor-g2)

$ grep -c matheus.nascimento /etc/passwd
0

$ systemctl is-active sssd
active

$ md5sum /etc/sssd/sssd.conf      # o mesmo resultado nas seis VMs
39aa82b01de3901b9dc259ae623bb421  /etc/sssd/sssd.conf
```

| Linha | O que prova |
|:--|:--|
| `getent passwd ...` devolve UID `10001`, GID `10000` | O NSS encontra a conta **através do SSSD**, vinda do LDAP |
| `id ...` mostra o grupo `lsor-g2` | O grupo também vem do LDAP |
| `grep -c ...` devolve `0` | A conta **não existe** no `/etc/passwd`: não é local |
| `is-active sssd` → `active` | O serviço está em execução |
| Mesmo `md5sum` nas seis VMs | O `sssd.conf` é **idêntico** em todas (configuração padronizada) |

| Comando | O que faz |
|:--|:--|
| `getent passwd matheus.nascimento` | Consulta a conta pelo NSS, que a obtém do LDAP por meio do SSSD |
| `id matheus.nascimento` | Mostra o UID, o GID e os grupos associados à conta |
| `grep '^matheus.nascimento:' /etc/passwd` | Verifica se a conta está cadastrada localmente; a ausência de saída confirma que não está |

<p align="center"><img src="../imagens/aula9/teste_getent_usuario_gw.png" alt="Consulta da conta LDAP no `gw` usando NSS e SSSD" width="720"></p>

<p align="center"><em>Figura 4.10: Consulta da conta LDAP no `gw`</em></p>

> 🔎 **O que observar na figura:** UID `10001`, GID `10000` e grupo `lsor-g2`; a busca em `/etc/passwd` não encontra uma conta local.

| Comando | O que faz |
|:--|:--|
| `getent passwd matheus.nascimento` | Confirma que o NSS encontra a conta LDAP também no `ns1` |
| `id matheus.nascimento` | Confirma que o sistema resolve o mesmo UID e o mesmo grupo `lsor-g2` |
| `grep '^matheus.nascimento:' /etc/passwd` | Confirma que a conta não foi criada localmente no `ns1` |

<p align="center"><img src="../imagens/aula9/teste_getent_usuario_ns1.png" alt="Consulta da conta LDAP no `ns1` usando NSS e SSSD" width="720"></p>

<p align="center"><em>Figura 4.11: Consulta da conta LDAP no `ns1`</em></p>

> 🔎 **O que observar na figura:** A mesma identidade (UID `10001`, GID `10000`) é resolvida no `ns1`, sem cadastro local em `/etc/passwd`.

As capturas abaixo, da Aula 10, registram as mesmas verificações no momento em que foram feitas:

<p align="center"><img src="../imagens/aula10/prints_exigencias_vm_ns1.png" alt="Verificações do SSSD no `ns1`" width="720"></p>

<p align="center"><em>Figura 4.7: Verificações do SSSD no `ns1`</em></p>

> 🔎 **O que observar na figura:** O `getent passwd` e o `id` de integrantes do LDAP, e o `grep` sem resultado no `/etc/passwd`.


<p align="center"><img src="../imagens/aula10/prints_exigencias_vm_www.png" alt="Verificações do SSSD no `www`" width="720"></p>

<p align="center"><em>Figura 4.8: Verificações do SSSD no `www`</em></p>

> 🔎 **O que observar na figura:** O mesmo conjunto de verificações.


<p align="center"><img src="../imagens/aula10/prints_exigencias_vm_arquivos.png" alt="Verificações do SSSD, `sudo` e consultas no `arquivos`" width="720"></p>

<p align="center"><em>Figura 4.9: Verificações do SSSD, `sudo` e consultas no `arquivos`</em></p>

> 🔎 **O que observar na figura:** O `sssd.conf`, a regra de `sudo` e as consultas de usuários.


### 4.5.2 Login por SSH com a mesma identidade em várias VMs

```bash
ssh matheus.nascimento@www.grupo2.bsi-26-2.maceio.lab
ssh jose.duda@bd.grupo2.bsi-26-2.maceio.lab
```

No **primeiro login**, o `pam_mkhomedir` cria a pasta pessoal (mensagem *Creating directory '/home/...'*).

<p align="center"><img src="../imagens/aula10/acesso_ssh_vm_www_usuario_matheus.png" alt="Login SSH de `matheus.nascimento` no `www`" width="720"></p>

<p align="center"><em>Figura 4.12: Login SSH de `matheus.nascimento` no `www`</em></p>

> 🔎 **O que observar na figura:** O prompt `matheus.nascimento@www`, entrando com a senha do LDAP.


<p align="center"><img src="../imagens/aula10/acesso_vm_bd_usuario_jose_duda.png" alt="Login SSH de `jose.duda` no `bd`" width="720"></p>

<p align="center"><em>Figura 4.13: Login SSH de `jose.duda` no `bd`</em></p>

> 🔎 **O que observar na figura:** A mensagem de criação do diretório pessoal no primeiro acesso.


### 4.5.3 O que o usuário do LDAP pode e não pode fazer

Os integrantes são usuários comuns que ganham poder administrativo **só** por meio do `sudo`. O quadro mostra o comportamento esperado e o que deve ser registrado na apresentação:

| Ação do integrante (`matheus.nascimento`) | Sem `sudo` | Com `sudo` |
|:--|:--|:--|
| Abrir sessão SSH em `www`, `bd` e `arquivos` com a **mesma senha** | ✅ Permitido | — |
| Ler e gravar na própria pasta `/home/matheus.nascimento` | ✅ Permitido | — |
| Ler `/etc/shadow` (`cat /etc/shadow`) | ❌ `Permission denied` | ✅ `sudo cat /etc/shadow` |
| Listar a pasta do superusuário (`ls /root`) | ❌ `Permission denied` | ✅ `sudo ls /root` |
| Reiniciar um serviço (`systemctl restart named`) | ❌ Pede autenticação / negado | ✅ `sudo systemctl restart named` |
| Ver quais comandos o `sudo` permite (`sudo -l`) | — | ✅ Mostra `(ALL : ALL) ALL` |

**Ao contrário, o `novato`** consegue autenticar, mas **não obtém terminal** (shell `/usr/sbin/nologin`) e **não pertence a `lsor-g2`**, portanto não tem `sudo` ([seção 4.5.4](#454-restrição-da-conta-novato)).

> 📸 **EVIDÊNCIA A INSERIR:** uma captura, como `matheus.nascimento`, de `cat /etc/shadow` (negado) seguido de `sudo cat /etc/shadow | head -1` (permitido), e de `sudo -l`.

<p align="center"><img src="../imagens/aula10/deslogando_da_vm.png" alt="Verificação de UID, grupo LDAP e permissões de `sudo` na sessão SSH" width="720"></p>

<p align="center"><em>Figura 4.14: Verificação de UID, grupo LDAP e permissões de `sudo` na sessão SSH</em></p>

> 🔎 **O que observar na figura:** A saída de `id` (UID 10001, grupo `lsor-g2`) e do teste de `sudo`.


### 4.5.4 Restrição da conta `novato`

O `novato` tem `loginShell: /usr/sbin/nologin`. A autenticação funciona (a senha confere), mas o sistema encerra a sessão em seguida com a mensagem de que a conta não está disponível — **é o comportamento pretendido**, pois essa conta só deve usar SFTP ([módulo 7](07-sftp-restrito.md)).

<p align="center"><img src="../imagens/aula10/tentativa_login_usuario_novato_negado.png" alt="Tentativa de login interativo do `novato`" width="720"></p>

<p align="center"><em>Figura 4.15: Tentativa de login interativo do `novato`</em></p>

> 🔎 **O que observar na figura:** A mensagem *This account is currently not available* e o encerramento da conexão.


### 4.5.5 Troca de senha centralizada

A senha de `matheus.nascimento` foi trocada **uma vez**, no LDAP, com `ldappasswd` ([módulo 3, seção 3.5.3](03-ldap.md#353-trocar-a-senha-de-um-usuário-ldappasswd)). Em seguida, o login com a senha nova foi testado em **duas VMs diferentes** (`www` e `arquivos`), sem nenhuma alteração nelas.

<p align="center"><img src="../imagens/aula10/print_exigencia_troca_de_senha_ldap.png" alt="Alteração da senha no diretório LDAP" width="720"></p>

<p align="center"><em>Figura 4.16: Alteração da senha no diretório LDAP</em></p>

> 🔎 **O que observar na figura:** O comando `ldappasswd` e a entrada de senha oculta (nenhuma senha exibida).


<p align="center"><img src="../imagens/aula10/acesso_ssh_apos_mudanca_de_senha.png" alt="Login no `www` após a troca de senha" width="720"></p>

<p align="center"><em>Figura 4.17: Login no `www` após a troca de senha</em></p>

> 🔎 **O que observar na figura:** Acesso aceito com a senha nova.


<p align="center"><img src="../imagens/aula10/acesso_ssh_apos_mudanca_de_senha_2.png" alt="Login no `arquivos` após a troca de senha" width="720"></p>

<p align="center"><em>Figura 4.18: Login no `arquivos` após a troca de senha</em></p>

> 🔎 **O que observar na figura:** Acesso aceito com a mesma senha nova.


---

## 4.6 Problemas comuns

| Sintoma | Causa provável | Como resolver |
|:--|:--|:--|
| Conta local "esconde" a do LDAP | NSS lê `files` antes de `sss` | Remover a conta local (seção 4.2) |
| SSSD não inicia | `sssd.conf` com permissão diferente de `600` | `sudo chmod 600 /etc/sssd/sssd.conf` |
| Login recusado mesmo com a senha certa | Falta a linha que libera o *bind* sem TLS | Conferir `ldap_auth_disable_tls_never_use_in_production = true` |
| Usuário removido/alterado no LDAP continua aparecendo | Cache do SSSD | `sudo sss_cache -E && sudo systemctl restart sssd` |
| `ssh` pede senha e recusa para conta do LDAP | `PasswordAuthentication` desligado | Seção 4.4 |

---

[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 3. LDAP](03-ldap.md) · [Próximo: 5. Samba ➡](05-samba.md)
