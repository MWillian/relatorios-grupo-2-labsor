[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 4. Login unificado](04-login-unificado-sssd.md) · **5. Samba** · [Próximo: 6. Banco de dados e web ➡](06-banco-de-dados-e-web.md)

---

# 5. Compartilhamento de arquivos com Samba (`arquivos` — `192.168.26.38`)

## 5.1 Conceitos: o que é compartilhamento de arquivos e como funciona

**Compartilhamento de arquivos** é oferecer uma pasta de um servidor para outras máquinas pela rede, de modo que elas a usem como se fosse uma pasta local. No Windows, é o que acontece ao abrir `\\servidor\pasta` no Explorador de Arquivos.

| Termo | Definição |
|:--|:--|
| **SMB** (*Server Message Block*) | Protocolo de compartilhamento de arquivos usado pelo Windows. Porta **445/TCP**. Versões: SMB1 (antiga e insegura, também chamada CIFS), SMB2 e SMB3 (com criptografia). |
| **Samba** | Implementação livre do SMB para Linux. Permite que um servidor Linux compartilhe pastas com Windows, Linux e macOS. |
| **`smbd`** | O programa servidor do Samba, que atende os clientes na porta 445. |
| **Compartilhamento** (*share*) | Uma pasta do servidor oferecida com um nome. No `smb.conf`, cada compartilhamento é uma seção entre colchetes: `[grupo2]`. |
| **`smb.conf`** | Arquivo de configuração: `[global]` vale para o servidor todo; as demais seções são os compartilhamentos. |
| **`smbclient`** | Cliente de linha de comando, parecido com um cliente FTP. |
| **`smbpasswd`** | Cadastra uma conta no banco de senhas **do próprio Samba**. |

**Por que o Samba tem uma senha própria?** No SMB, a senha nunca trafega: o cliente prova que a conhece respondendo a um desafio calculado com um *hash* específico do Windows (o *NT hash*). O `/etc/shadow` e o LDAP do projeto guardam outro tipo de *hash*, que não serve para esse cálculo. Por isso o Samba mantém um banco próprio (`/var/lib/samba/private/passdb.tdb`), preenchido com `smbpasswd -a`.

**Como o acesso funciona, de ponta a ponta**

```mermaid
flowchart LR
    C["Cliente<br/>(Windows ou smbclient)"] -->|"1. conecta na porta 445<br/>e prova a senha"| S["smbd<br/>no arquivos"]
    S -->|"2. senha confere?<br/>passdb.tdb do Samba"| P[("banco de senhas<br/>do Samba")]
    S -->|"3. quem é matheus.nascimento?<br/>NSS → SSSD"| L["ldap<br/>(UID 10001, grupo lsor-g2)"]
    S -->|"4. autorização: valid users = @lsor-g2<br/>+ permissões da pasta no disco"| D[("/srv/arquivos/grupo2")]
```

1. O cliente se conecta e se autentica; o Samba confere a senha no **seu** banco.
2. O Samba pergunta ao sistema **quem é** aquele usuário. Pelo NSS/SSSD ([módulo 4](04-login-unificado-sssd.md)), a resposta vem do LDAP: UID 10001 e grupo `lsor-g2`.
3. A autorização usa **dois níveis**: a regra do compartilhamento (`valid users = @lsor-g2`) **e** as permissões do Linux na pasta (grupo `lsor-g2`, bit setgid).
4. O arquivo gravado pertence ao **mesmo UID e GID** que a conta tem em todas as VMs — o benefício do login unificado.

---

## 5.2 A prática em duas etapas: sem e com login unificado

A prática foi feita em **duas etapas**, para mostrar a diferença que o login unificado faz.

| | Etapa 1 — Sem login unificado | Etapa 2 — Com login unificado (**configuração final**) |
|:--|:--|:--|
| Quem acessa | `visitante`, conta **local** criada só no `arquivos` | Os integrantes, pelo **grupo `lsor-g2` do LDAP** |
| Origem da conta | `/etc/passwd` do `arquivos` | LDAP, via SSSD |
| A conta existe nas outras VMs? | **Não** | **Sim**, com o mesmo UID e grupo |
| Compartilhamento | `[local]` → `/srv/arquivos/local` | `[publico]` e `[grupo2]` |
| Problema / ganho | Uma conta e uma senha a mais **por pessoa e por servidor** | Uma conta única; permissões pelo grupo |

### Instalação e cópia de segurança do arquivo original

```bash
sudo apt-get install -y samba smbclient
sudo ss -tlnp | grep -E ':(139|445)\s'
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.original
```

| Comando | Significado |
|:--|:--|
| `samba`, `smbclient` | O servidor e o cliente |
| `ss -tlnp` | Lista portas TCP em escuta: `-t` TCP, `-l` escutando, `-n` números (sem resolver nomes), `-p` mostra o programa |
| `grep -E ':(139\|445)\s'` | Filtra as linhas das portas 139 e 445 (as do SMB) |
| `cp ... smb.conf.original` | **Guarda o arquivo de fábrica**, para poder voltar atrás |

---

## 5.3 Etapa 1 — Samba com conta local

### Como era no começo

Antes da etapa 1 não havia compartilhamento algum: o `smb.conf` era o de fábrica (guardado em `smb.conf.original`).

### O que foi alterado

**Passo 1 — criar a conta local e a pasta**

```bash
sudo adduser --shell /usr/sbin/nologin --gecos "" visitante
sudo mkdir -p /srv/arquivos/local
sudo chown visitante:visitante /srv/arquivos/local
sudo chmod 770 /srv/arquivos/local
```

| Comando | Significado |
|:--|:--|
| `adduser --shell /usr/sbin/nologin` | Cria o usuário **sem terminal**: ele só serve para o Samba |
| `--gecos ""` | Não pergunta nome completo e outros dados |
| `mkdir -p` | Cria a pasta (e as intermediárias, se faltarem) |
| `chown visitante:visitante` | Define dono e grupo |
| `chmod 770` | Dono e grupo: leitura, escrita e acesso; **outros: nada** |

<p align="center"><img src="../imagens/aula10/criacao_de_usuario_visitante_para_samba_sem_login_unificado.png" alt="Criação da conta local `visitante` e da pasta" width="720"></p>

<p align="center"><em>Figura 5.1: Criação da conta local `visitante` e da pasta</em></p>

> 🔎 **O que observar na figura:** A conta criada e a pasta `/srv/arquivos/local` com dono `visitante`.


**Passo 2 — cadastrar a conta no banco do Samba**

```bash
sudo smbpasswd -a visitante
sudo pdbedit -L
```

`smbpasswd -a` **adiciona** a conta ao banco do Samba e pede a senha dela. O `pdbedit -L` **lista** as contas desse banco.

<p align="center"><img src="../imagens/aula10/adicao_de_usuario_visitante_no_samba_sem_login_unificado.png" alt="Cadastro de `visitante` no Samba" width="720"></p>

<p align="center"><em>Figura 5.2: Cadastro de `visitante` no Samba</em></p>

> 🔎 **O que observar na figura:** A confirmação `Added user visitante`.


**Passo 3 — escrever o `smb.conf`**

**Arquivo:** `/etc/samba/smb.conf`. **Versão completa das duas etapas:** [Anexo E](../anexos/anexo-e-clientes-e-servicos.md#e2-etcsambasmbconf).

```ini
[global]
   workgroup = LSOR
   server string = Arquivos do Grupo 2
   server role = standalone server
   map to guest = Bad User
   log file = /var/log/samba/log.%m
   max log size = 1000

[local]
   path = /srv/arquivos/local
   valid users = visitante
   read only = no
```

| Linha | Significado |
|:--|:--|
| `workgroup = LSOR` | Nome do grupo de trabalho SMB |
| `server string` | Descrição que aparece na rede |
| `server role = standalone server` | Servidor independente, **sem domínio** Windows |
| `map to guest = Bad User` | Quem digitar um usuário **inexistente** é tratado como convidado (usado no `[publico]` da etapa 2) |
| `log file = ... %m` | Um arquivo de log por máquina cliente (`%m`) |
| `[local]` | Define o compartilhamento chamado `local` |
| `path` | A pasta do servidor que é oferecida |
| `valid users = visitante` | **Só esta conta** entra |
| `read only = no` | Permite gravar |

<p align="center"><img src="../imagens/aula10/conteudo_arquivo_smb.conf_sem_login_unificado.png" alt="`smb.conf` da etapa 1" width="720"></p>

<p align="center"><em>Figura 5.3: `smb.conf` da etapa 1</em></p>

> 🔎 **O que observar na figura:** A seção `[global]` e a seção `[local]` com `valid users = visitante`.


**Passo 4 — validar e reiniciar**

```bash
testparm -s
sudo systemctl restart smbd
```

`testparm` **valida a sintaxe** do `smb.conf` e mostra a configuração efetiva (`-s` = sem esperar o Enter); só depois se reinicia o `smbd`.

<p align="center"><img src="../imagens/aula10/comando_testparm_sem_erros_sem_login_unificado.png" alt="Validação com `testparm`" width="720"></p>

<p align="center"><em>Figura 5.4: Validação com `testparm`</em></p>

> 🔎 **O que observar na figura:** A mensagem `Loaded services file OK` e o compartilhamento `[local]` listado.


### Teste e o problema que ele revela

```bash
smbclient -L //arquivos -U visitante
smbclient //arquivos/local -U visitante -c 'put /etc/hostname teste.txt; ls'
ssh matheus.nascimento@www 'id visitante'
```

O `visitante` acessa e grava no `[local]`. Mas, **em outra VM**, `id visitante` responde *no such user*: **a conta só existe no `arquivos`**. Para cada pessoa seria preciso criar uma conta e uma senha em **cada servidor** que ela usasse.

<p align="center"><img src="../imagens/aula10/teste_samba_vm_bd_sem_login_unificado.png" alt="Teste da etapa 1" width="720"></p>

<p align="center"><em>Figura 5.5: Teste da etapa 1</em></p>

> 🔎 **O que observar na figura:** O acesso de `visitante` ao `[local]` com gravação, e `id visitante` falhando em outra VM.


---

## 5.4 Etapa 2 — Samba com login unificado

### Como era e como ficou

| | Antes (etapa 1) | Depois (etapa 2) |
|:--|:--|:--|
| Seções de compartilhamento | `[local]` | `[publico]` e `[grupo2]` |
| Controle de acesso | `valid users = visitante` (usuário) | `valid users = @lsor-g2` (**grupo do LDAP**) |
| Pastas | `/srv/arquivos/local` | `/srv/arquivos/publico` e `/srv/arquivos/grupo2` |
| Conta de acesso | local, só no `arquivos` | do LDAP, igual em todas as VMs |
| `[global]` | — | **não mudou** |

### Passo 1 — criar as pastas e as permissões

```bash
sudo mkdir -p /srv/arquivos/publico /srv/arquivos/grupo2
sudo chown root:lsor-g2 /srv/arquivos/publico /srv/arquivos/grupo2
sudo chmod 2775 /srv/arquivos/publico
sudo chmod 2770 /srv/arquivos/grupo2
ls -ld /srv/arquivos/*
```

| Comando | Significado |
|:--|:--|
| `chown root:lsor-g2` | Dono `root`, **grupo `lsor-g2`** — o grupo existe aqui porque o SSSD o traz do LDAP |
| `chmod 2775` (`publico`) | O `2` inicial é o bit **setgid**; `775` = dono e grupo com tudo, **outros só leem e entram** |
| `chmod 2770` (`grupo2`) | `770` = **outros sem acesso nenhum** |
| `ls -ld` | Mostra a permissão da própria pasta (`-d`), em formato longo (`-l`) |

O **bit setgid** faz todo arquivo criado dentro da pasta **herdar o grupo `lsor-g2`**, em vez do grupo principal de quem o criou. Na saída do `ls -ld`, ele aparece como um `s` no lugar do `x` do grupo (`drwxrws---`).

<p align="center"><img src="../imagens/aula10/criacao_pastas_login_unificado.png" alt="Criação das pastas e permissões" width="720"></p>

<p align="center"><em>Figura 5.6: Criação das pastas e permissões</em></p>

> 🔎 **O que observar na figura:** O `ls -ld` com `drwxrwsr-x` em `publico` e `drwxrws---` em `grupo2`, ambos com grupo `lsor-g2`.


### Passo 2 — trocar `[local]` pelos compartilhamentos do projeto

```ini
[publico]
   path = /srv/arquivos/publico
   read only = yes
   guest ok = yes
   write list = @lsor-g2

[grupo2]
   path = /srv/arquivos/grupo2
   valid users = @lsor-g2
   read only = no
   force group = lsor-g2
   create mask = 0660
   directory mask = 2770
```

| Opção | Função |
|:--|:--|
| `@lsor-g2` | O `@` indica **grupo**: o Samba pergunta ao sistema quem é membro, e o SSSD responde com o LDAP |
| `guest ok = yes` (+ `map to guest = Bad User`) | No `[publico]`, **quem não tem conta entra como convidado**, só para **ler** |
| `read only = yes` + `write list = @lsor-g2` | O `[publico]` é só leitura para todos, **exceto** o grupo, que pode gravar |
| `valid users = @lsor-g2` | O `[grupo2]` só aceita membros do grupo |
| `force group = lsor-g2` | Arquivos novos ficam com o grupo `lsor-g2` |
| `create mask = 0660` | Arquivos novos: leitura e escrita para dono e grupo |
| `directory mask = 2770` | Pastas novas: igual, mantendo o setgid |

<p align="center"><img src="../imagens/aula10/arquivo_smb.conf_login_unificado.png" alt="`smb.conf` da etapa 2" width="720"></p>

<p align="center"><em>Figura 5.7: `smb.conf` da etapa 2</em></p>

> 🔎 **O que observar na figura:** As seções `[publico]` e `[grupo2]` no lugar de `[local]`.


### Passo 3 — cadastrar os integrantes no Samba e validar

```bash
sudo smbpasswd -a matheus.nascimento
sudo smbpasswd -a jose.duda
sudo smbpasswd -a mateus.santos
sudo smbpasswd -a daniel.costa
sudo smbpasswd -a novato          # para o teste de acesso negado
testparm -s && sudo systemctl restart smbd
```

Cada integrante é cadastrado **com a mesma senha do LDAP**. O `smbpasswd -a` só aceita o nome porque o SSSD já faz o sistema enxergar a conta do LDAP (se der *Failed to add entry*, o `arquivos` ainda não enxerga o diretório — [módulo 4](04-login-unificado-sssd.md)). O `novato` é cadastrado **de propósito**, apenas para provar que ele é **negado** no `[grupo2]`.

### Passo 4 — remover a conta da etapa 1

```bash
sudo smbpasswd -x visitante      # tira do banco do Samba
sudo deluser --remove-home visitante
sudo rm -r /srv/arquivos/local
```

A conta `visitante` e a pasta `local` **não fazem parte da configuração final**; por isso são removidas.

<p align="center"><img src="../imagens/aula10/cadastro_integrantes_smb_e_testparm.png" alt="Cadastro das contas no Samba e `testparm`" width="720"></p>

<p align="center"><em>Figura 5.8: Cadastro das contas no Samba e `testparm`</em></p>

> 🔎 **O que observar na figura:** Uma confirmação `Added user ...` para cada conta e o `testparm` sem erros.


<p align="center"><img src="../imagens/aula10/testparm_e_pdbedit.png" alt="Configuração efetiva (`testparm -s`) e contas do Samba (`pdbedit -L`)" width="720"></p>

<p align="center"><em>Figura 5.9: Configuração efetiva (`testparm -s`) e contas do Samba (`pdbedit -L`)</em></p>

> 🔎 **O que observar na figura:** As seções `[publico]` e `[grupo2]` e a lista de contas cadastradas.


---

## 5.5 Testes da etapa 2 — o que cada conta pode e não pode

```bash
smbclient -L //arquivos -N
smbclient //arquivos/publico -N -c 'ls'
smbclient //arquivos/grupo2 -U matheus.nascimento -c 'put /etc/hostname teste-smb.txt; ls'
smbclient //arquivos/grupo2 -U novato -c 'ls'
ssh matheus.nascimento@arquivos 'ls -l /srv/arquivos/grupo2'
```

| Opção do `smbclient` | Significado |
|:--|:--|
| `-L //arquivos` | **Lista** os compartilhamentos do servidor |
| `-N` | **Sem senha** (acesso como convidado) |
| `-U <usuário>` | Autentica com esse usuário (pede a senha) |
| `-c '<comandos>'` | Executa os comandos do cliente e sai (`put` envia um arquivo, `ls` lista) |

| Quem | O que tenta | Resultado esperado | Por quê |
|:--|:--|:--|:--|
| Convidado (sem conta) | Listar `publico` | ✅ Lista | `guest ok = yes` |
| Convidado | Gravar em `publico` | ❌ Negado | `read only = yes`; só `@lsor-g2` grava |
| `matheus.nascimento` (grupo `lsor-g2`) | Gravar em `grupo2` | ✅ Grava | `valid users = @lsor-g2` |
| `novato` (fora de `lsor-g2`) | Listar `grupo2` | ❌ `NT_STATUS_ACCESS_DENIED` | Não está em `valid users` |
| Qualquer um | Listar `grupo2` com senha errada | ❌ `NT_STATUS_LOGON_FAILURE` | Senha não confere no banco do Samba |

**O arquivo gravado** deve pertencer a `matheus.nascimento` e ao grupo `lsor-g2` (`ls -l /srv/arquivos/grupo2`), os mesmos UID e GID que a conta tem em todas as VMs.

**Resultado verificado em 09/12/2026 no `arquivos`**, depois do envio do arquivo `teste-smb.txt` pelo `smbclient`:

```text
$ ls -ld /srv/arquivos/*
drwxrws--- 2 root lsor-g2 4096 Nov 30 16:53 /srv/arquivos/grupo2
drwxrwsr-x 2 root lsor-g2 4096 Nov 30 16:42 /srv/arquivos/publico

$ ls -l /srv/arquivos/grupo2
total 4
-rw-rw----+ 1 matheus.nascimento lsor-g2 30 Nov 30 16:53 teste-smb.txt
```

| O que se vê | Significado |
|:--|:--|
| `drwxrws---  root  lsor-g2  .../grupo2` | Pasta com **setgid** (`s`), dono `root`, grupo `lsor-g2`; **outros sem acesso** |
| `drwxrwsr-x  root  lsor-g2  .../publico` | Igual, mas **outros podem ler e entrar** (`r-x`) |
| `-rw-rw----+  matheus.nascimento  lsor-g2  teste-smb.txt` | O arquivo enviado pertence a **`matheus.nascimento`** (UID 10001) e ao grupo **`lsor-g2`** (herdado do setgid): os mesmos UID e GID que a conta tem em todas as VMs |
| O `+` ao final das permissões | O arquivo tem **ACL estendida** (visível com `getfacl`), além das permissões comuns |

Contas cadastradas no Samba e portas em escuta:

```text
$ pdbedit -L | cut -d: -f1
jose.duda
mateus.santos
matheus.nascimento
daniel.costa
novato

$ ss -tlnp | grep -E ':(139|445)\s'
LISTEN 0      50           0.0.0.0:139       0.0.0.0:*    users:(("smbd",pid=60498,fd=32))                        
LISTEN 0      50           0.0.0.0:445       0.0.0.0:*    users:(("smbd",pid=60498,fd=31))                        
LISTEN 0      50              [::]:139          [::]:*    users:(("smbd",pid=60498,fd=30))                        
LISTEN 0      50              [::]:445          [::]:*    users:(("smbd",pid=60498,fd=29))
```

O `smbd` escuta nas portas **139** e **445**; as cinco contas são as quatro dos integrantes e o `novato` (cadastrado para o teste de acesso negado).

Configuração efetiva (`testparm -s`) do `arquivos`:

```ini
# Global parameters
[global]
	log file = /var/log/samba/log.%m
	map to guest = Bad User
	max log size = 1000
	server role = standalone server
	server string = Arquivos do Grupo 2
	workgroup = LSOR
	idmap config * : backend = tdb


[publico]
	guest ok = Yes
	path = /srv/arquivos/publico
	write list = @lsor-g2


[grupo2]
	create mask = 0660
	directory mask = 02770
	force group = lsor-g2
	path = /srv/arquivos/grupo2
	read only = No
	valid users = @lsor-g2
```

O `testparm -s` mostra também valores que o Samba assume por padrão (por exemplo, `read only = Yes` no `[publico]`, que por isso não aparece escrito, e `directory mask = 02770`, que é o `2770` do arquivo com o bit setgid).


<p align="center"><img src="../imagens/aula10/testes_vm_bd_samba_login_unificado.png" alt="Testes do Samba a partir do `bd`" width="720"></p>

<p align="center"><em>Figura 5.10: Testes do Samba a partir do `bd`</em></p>

> 🔎 **O que observar na figura:** O acesso ao `publico`, a gravação no `grupo2` e a recusa a uma conta fora do grupo.


<p align="center"><img src="../imagens/aula10/testes_dmbclient_vm_arquivos.png" alt="Testes com `smbclient` no servidor `arquivos`" width="720"></p>

<p align="center"><em>Figura 5.11: Testes com `smbclient` no servidor `arquivos`</em></p>

> 🔎 **O que observar na figura:** O `publico` listado sem senha, o `grupo2` acessado por `matheus.nascimento` e `NT_STATUS_ACCESS_DENIED` para `novato`.


### 5.5.1 Teste pelo Explorador de Arquivos do Windows

> 📸 **EVIDÊNCIA A INSERIR:** os passos abaixo ainda não têm captura. O teste deve ser feito do **computador do aluno, no Windows**, conectado à VPN.

1. Conectar a VPN da turma.
2. Abrir o **Explorador de Arquivos** (`Win + E`) e digitar na barra de endereços:
   - `\\arquivos.grupo2.bsi-26-2.maceio.lab\publico` → deve abrir **sem pedir senha** (convidado) e só permitir leitura.
   - `\\arquivos.grupo2.bsi-26-2.maceio.lab\grupo2` → o Windows pede usuário e senha; informar **`matheus.nascimento`** e a **senha do LDAP** (a mesma cadastrada no `smbpasswd`).
3. Dentro de `grupo2`, **criar um arquivo** (botão direito → Novo → Documento de Texto). A criação funcionando prova a gravação.
4. Tentar abrir `\\arquivos...\grupo2` com `novato`: o Windows deve **recusar** (acesso negado).
5. Para repetir o teste com outro usuário, limpar as credenciais guardadas pelo Windows: `net use * /delete` no Prompt de Comando.

> **Nome ou IP?** Se o DNS da VPN não resolver o nome do grupo, o teste pode ser feito pelo IP (`\\192.168.26.38\publico` ou, atrás do `gw`, pelo IP externo do `gw`; ver [módulo 8](08-gateway-nat-encaminhamento.md)). O Windows só fala SMB na porta **445**, que é a porta encaminhada no `gw`.

**Capturas esperadas:** (a) a janela do Explorador mostrando o conteúdo de `publico`; (b) a janela pedindo credenciais para `grupo2`; (c) o arquivo criado dentro de `grupo2`; (d) o acesso negado para `novato`.

---

## 5.6 Problemas comuns

| Sintoma | Causa provável | O que fazer |
|:--|:--|:--|
| `testparm` acusa erro | Nome de parâmetro digitado errado | Corrigir a linha indicada e rodar de novo |
| `smbpasswd -a <login>`: *Failed to add entry* | O `arquivos` ainda não enxerga o LDAP | `getent passwd <login>` e rever o [módulo 4](04-login-unificado-sssd.md) |
| `NT_STATUS_LOGON_FAILURE` | Conta sem `smbpasswd -a`, ou senha diferente | Cadastrar de novo com `smbpasswd -a` |
| `NT_STATUS_ACCESS_DENIED` para um integrante | Integrante fora do `lsor-g2` no LDAP | `id <login>` no `arquivos` |
| Arquivo gravado sem o grupo `lsor-g2` | Pasta sem o bit setgid | `sudo chmod 2770 /srv/arquivos/grupo2` |
| As senhas do Samba são separadas | O Samba guarda um *hash* próprio (NT hash) | Cadastrar cada integrante com `smbpasswd -a` e manter a mesma senha do LDAP |

---

[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 4. Login unificado](04-login-unificado-sssd.md) · [Próximo: 6. Banco de dados e web ➡](06-banco-de-dados-e-web.md)
