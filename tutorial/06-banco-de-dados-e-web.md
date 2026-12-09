[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 5. Samba](05-samba.md) · **6. Banco de dados e servidor web** · [Próximo: 7. SFTP restrito ➡](07-sftp-restrito.md)

---

# 6. Aplicação web em duas camadas: MariaDB (`bd`) e Apache + PHP (`www`)

## 6.1 Conceitos

| Termo | Definição |
|:--|:--|
| **HTTP** | Protocolo de pedido e resposta usado pela web; porta **80/TCP** (HTTPS usa a 443). O navegador pede uma página e o servidor responde com um código (`200` = OK, `401` = exige autenticação, `403` = proibido, `404` = não encontrado). |
| **Apache** | Servidor web. Os sites ficam em *virtual hosts* (um site por nome). |
| **PHP** | Linguagem executada **no servidor**: o Apache a roda e devolve ao navegador só o HTML resultante. |
| **MariaDB** | Banco de dados **relacional** (tabelas, linhas, chaves). Escuta na porta **3306/TCP**. |
| **Duas camadas** | A **aplicação** (Apache + PHP) fica em uma VM (`www`) e o **banco** (MariaDB) em outra (`bd`). Cada página atravessa a rede interna até o banco. |

```mermaid
flowchart LR
    N["Navegador / curl<br/>(computador do aluno)"] -->|"HTTP :80"| W["www — 192.168.26.36<br/>Apache + PHP"]
    W -->|"SQL :3306<br/>usuário siteapp"| B["bd — 192.168.26.37<br/>MariaDB (banco projeto)"]
    N -.->|"/admin: usuário e senha"| W
    W -->|"verifica no LDAP<br/>(bind + grupo lsor-g2)"| L["ldap — 192.168.26.39"]
```

---

## 6.2 Banco de dados (`bd` — `192.168.26.37`)

### 6.2.1 Instalar e proteger o MariaDB

```bash
sudo apt install mariadb-server
sudo mariadb-secure-installation
```

O `mariadb-secure-installation` faz perguntas. As respostas do grupo e o motivo de cada uma:

| Pergunta | Resposta | Por quê |
|:--|:--|:--|
| *Enter current password for root* | Enter (vazio) | No Debian/Ubuntu o `root` do MariaDB não usa senha de rede |
| *Switch to unix_socket authentication?* | **n** | Já está assim por padrão: o `root` só entra pelo socket local, como `root` do sistema |
| *Change the root password?* | **n** | Idem: já protegido |
| *Remove anonymous users?* | **y** | Usuários anônimos permitiriam entrar sem conta |
| *Disallow root login remotely?* | **y** | O `root` do banco só deve acessar localmente |
| *Remove test database?* | **y** | O banco `test` é aberto a todos |
| *Reload privilege tables?* | **y** | Aplica as mudanças agora |

O script avisa que, no Debian, o MariaDB já nasce protegido; por isso algumas perguntas foram respondidas com `n`. A saída completa da sessão está no [Anexo B](../anexos/anexo-b-banco-de-dados.md#b1-sessão-do-mariadb-secure-installation).

### 6.2.2 Fazer o MariaDB escutar na rede interna

**Arquivo:** `/etc/mysql/mariadb.conf.d/50-server.cnf`.

Por padrão o MariaDB só escuta em `127.0.0.1` (a própria máquina), e o `www` não o alcançaria. Alterou-se a linha:

```ini
bind-address = 192.168.26.37
```

`bind-address` define **em qual IP** o MariaDB aceita conexões: aqui, o IP da LAN do `bd`. Depois da alteração:

```bash
sudo systemctl restart mariadb
sudo ss -tlnp | grep 3306        # deve mostrar 192.168.26.37:3306
```

Resultado verificado em 09/12/2026 no `bd`:

```text
$ grep -E '^bind-address' /etc/mysql/mariadb.conf.d/50-server.cnf
bind-address            = 192.168.26.37

$ ss -tlnp | grep 3306
LISTEN 0      80     192.168.26.37:3306      0.0.0.0:*    users:(("mariadbd",pid=66245,fd=31))
```

<p align="center"><img src="../imagens/aula11/conteudo_arquivo_50-cnf.png" alt="`bind-address` no `50-server.cnf`" width="720"></p>

<p align="center"><em>Figura 6.1: `bind-address` no `50-server.cnf`</em></p>

> 🔎 **O que observar na figura:** A linha `bind-address = 192.168.26.37`.


### 6.2.3 Criar o banco, as tabelas e o usuário da aplicação

**Arquivo:** `criar-banco.sql`. **Conteúdo completo:** [Anexo B](../anexos/anexo-b-banco-de-dados.md#b2-script-criar-bancosql). Executado na VM `bd` com:

```bash
sudo mariadb < criar-banco.sql
```

`sudo mariadb` abre o cliente como superusuário do banco; o `< arquivo` entrega o conteúdo do script como se fosse digitado.

**O que o script faz**

| Trecho do script | Efeito |
|:--|:--|
| `SET NAMES utf8mb4;` | Garante que os acentos sejam gravados corretamente |
| `CREATE DATABASE projeto ...` | Cria o banco `projeto` |
| `CREATE TABLE grupo / aluno / host` | Cria as três tabelas (estrutura na próxima seção) |
| `INSERT ... grupo / aluno / host` | Carrega os dados do Grupo 2: o grupo, os 4 integrantes e as VMs |
| `CREATE USER 'siteapp'@'192.168.26.36' IDENTIFIED BY '...'` | Cria o usuário da aplicação, **que só pode se conectar a partir do IP do `www`** |
| `GRANT SELECT, INSERT, UPDATE, DELETE ON projeto.* ...` | Dá a ele **só as quatro operações de que o site precisa**, e só no banco `projeto` (sem `ALL PRIVILEGES`) |

> O valor de exemplo da senha de `siteapp` (`TROQUE-ESTA-SENHA`) deve ser substituído por uma senha forte **antes** de executar o script, e essa senha **não é publicada** neste relatório. A mesma senha vai no `app/config.php` (seção 6.3.2).

### 6.2.4 Estrutura do banco de dados

O banco `projeto` tem **três tabelas** ligadas por **chaves estrangeiras**:

```mermaid
erDiagram
    GRUPO ||--o{ ALUNO : "tem"
    GRUPO ||--o{ HOST : "possui"
    GRUPO {
        int gid PK
        varchar nome
        varchar dominio UK
    }
    ALUNO {
        int uid PK
        varchar nome
        varchar email UK
        varchar login UK
        int gid FK
    }
    HOST {
        int hid PK
        varchar nome
        varchar fqdn UK
        varchar ip
        varchar servico
        int gid FK
    }
```

| Tabela | Chave primária | Chave estrangeira | Campos únicos | Conteúdo |
|:--|:--|:--|:--|:--|
| `grupo` | `gid` | — | `dominio` | O grupo do projeto (`2`, `Grupo 2`, `grupo2.bsi-26-2.maceio.lab`) |
| `aluno` | `uid` (auto incremento) | `gid` → `grupo.gid` | `email`, `login` | Os integrantes |
| `host` | `hid` (auto incremento) | `gid` → `grupo.gid` | `fqdn` | As VMs do grupo (nome, FQDN, IP, serviço) |

- **`ON UPDATE CASCADE ON DELETE CASCADE`**: remover um grupo remove seus integrantes e VMs; mudar o número do grupo atualiza as duas tabelas.
- **`UNIQUE`**: impede dois integrantes com o mesmo login ou e-mail, e duas VMs com o mesmo FQDN.

**Para mostrar a estrutura no terminal** (executar na VM `bd`):

```bash
sudo mariadb projeto -e 'SHOW TABLES; DESCRIBE grupo; DESCRIBE aluno; DESCRIBE host;'
sudo mariadb projeto -e 'SHOW CREATE TABLE aluno\G'
```

| Comando | Mostra |
|:--|:--|
| `SHOW TABLES` | As tabelas do banco |
| `DESCRIBE <tabela>` | Colunas, tipos, se aceitam `NULL`, chaves (`PRI`, `UNI`, `MUL`) e valor padrão |
| `SHOW CREATE TABLE aluno\G` | O comando `CREATE TABLE` completo, inclusive as chaves estrangeiras (`\G` imprime na vertical) |
| `-e '...'` | Executa o comando e sai |

**Resultado verificado em 09/12/2026 no `bd`** (MariaDB 11.8.6):

```text
$ sudo mariadb projeto -e 'SHOW TABLES; DESCRIBE grupo; DESCRIBE aluno; DESCRIBE host;'
Tables_in_projeto
aluno
grupo
host
Field	Type	Null	Key	Default	Extra
gid	int(10) unsigned	NO	PRI	NULL	
nome	varchar(100)	NO		NULL	
dominio	varchar(255)	NO	UNI	NULL	
Field	Type	Null	Key	Default	Extra
uid	int(10) unsigned	NO	PRI	NULL	auto_increment
nome	varchar(255)	NO		NULL	
email	varchar(255)	NO	UNI	NULL	
login	varchar(64)	NO	UNI	NULL	
gid	int(10) unsigned	NO	MUL	NULL	
Field	Type	Null	Key	Default	Extra
hid	int(10) unsigned	NO	PRI	NULL	auto_increment
nome	varchar(64)	NO		NULL	
fqdn	varchar(255)	NO	UNI	NULL	
ip	varchar(45)	NO		NULL	
servico	varchar(100)	NO			
gid	int(10) unsigned	NO	MUL	NULL
```

Como ler o `DESCRIBE`: a coluna **Key** mostra `PRI` (chave primária), `UNI` (valor único) e `MUL` (índice que aceita repetição, aqui usado pela chave estrangeira `gid`); a coluna **Extra** mostra `auto_increment` nos identificadores que o próprio banco numera (`uid` e `hid`).

```text
$ sudo mariadb projeto -e 'SHOW CREATE TABLE aluno\G'
*************************** 1. row ***************************
       Table: aluno
Create Table: CREATE TABLE `aluno` (
  `uid` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `nome` varchar(255) NOT NULL,
  `email` varchar(255) NOT NULL,
  `login` varchar(64) NOT NULL,
  `gid` int(10) unsigned NOT NULL,
  PRIMARY KEY (`uid`),
  UNIQUE KEY `uk_aluno_email` (`email`),
  UNIQUE KEY `uk_aluno_login` (`login`),
  KEY `fk_aluno_grupo` (`gid`),
  CONSTRAINT `fk_aluno_grupo` FOREIGN KEY (`gid`) REFERENCES `grupo` (`gid`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
```

A linha `CONSTRAINT fk_aluno_grupo FOREIGN KEY (gid) REFERENCES grupo (gid) ON DELETE CASCADE ON UPDATE CASCADE` é a **chave estrangeira** que liga cada integrante ao seu grupo; as linhas `UNIQUE KEY` garantem login e e-mail únicos.

**Conferência dos dados já gravados** (verificado em 09/12/2026):

```text
$ sudo mariadb projeto -e 'SELECT * FROM grupo; SELECT uid,nome,email,login,gid FROM aluno; SELECT * FROM host;'
gid	nome	dominio
2	Grupo 2	grupo2.bsi-26-2.maceio.lab
uid	nome	email	login	gid
1	Matheus Nascimento	matheus.nascimento@grupo2.bsi-26-2.maceio.lab	matheus.nascimento	2
2	Daniel Costa	daniel.costa@grupo2.bsi-26-2.maceio.lab	daniel.costa	2
3	Jose Duda	jose.duda@grupo2.bsi-26-2.maceio.lab	jose.duda	2
4	Mateus Santos	mateus.santos@grupo2.bsi-26-2.maceio.lab	mateus.santos	2
hid	nome	fqdn	ip	servico	gid
1	gw	gw.grupo2.bsi-26-2.maceio.lab	192.168.26.33	Gateway e NAT	2
2	ns1	ns1.grupo2.bsi-26-2.maceio.lab	192.168.26.34	DNS primário (BIND9)	2
3	ns2	ns2.grupo2.bsi-26-2.maceio.lab	192.168.26.35	DNS secundário (BIND9)	2
4	www	www.grupo2.bsi-26-2.maceio.lab	192.168.26.36	Apache + PHP e SFTP	2
5	bd	bd.grupo2.bsi-26-2.maceio.lab	192.168.26.37	MariaDB	2
6	arquivos	arquivos.grupo2.bsi-26-2.maceio.lab	192.168.26.38	Samba e SFTP	2
7	ldap	ldap.grupo2.bsi-26-2.maceio.lab	192.168.26.39	OpenLDAP (login unificado)	2
8	cliente	cliente.grupo2.bsi-26-2.maceio.lab	192.168.26.40	Cliente de testes	2
```

As capturas da Aula 11 registram a mesma consulta:

<p align="center"><img src="../imagens/aula11/consulta_banco_mariadb_aluno.png" alt="Registros das tabelas `aluno` e `host`" width="720"></p>

<p align="center"><em>Figura 6.2: Registros das tabelas `aluno` e `host`</em></p>

> 🔎 **O que observar na figura:** Os 4 integrantes na tabela `aluno` e as VMs do grupo na tabela `host`.


### 6.2.5 Conferir o usuário e a origem permitida

```sql
SELECT User, Host FROM mysql.user WHERE User = 'siteapp';
```

Mostra o usuário `siteapp` associado ao host `192.168.26.36`. A consulta **não** exibe a senha.

```text
User	Host
siteapp	192.168.26.36
```

<p align="center"><img src="../imagens/aula11/saida_consulta_mysqluser.png" alt="MariaDB escutando na rede e usuário `siteapp`" width="720"></p>

<p align="center"><em>Figura 6.3: MariaDB escutando na rede e usuário `siteapp`</em></p>

> 🔎 **O que observar na figura:** A porta `3306` em `192.168.26.37` e a linha `siteapp


<p align="center"><img src="../imagens/aula11/consulta_arquivo_50-server_e_usuario_siteapp_no_sql.png" alt="`bind-address` e origem autorizada do `siteapp`" width="720"></p>

<p align="center"><em>Figura 6.4: `bind-address` e origem autorizada do `siteapp`</em></p>

> 🔎 **O que observar na figura:** O `bind-address` do arquivo e o par `User`/`Host` do `mysql.user`, sem dados de autenticação.


### 6.2.6 Teste de restrição por origem

O usuário `siteapp` só pode entrar a partir do `www`. Para provar a restrição, tenta-se conectar de **outra VM**:

```bash
mariadb -h bd.grupo2.bsi-26-2.maceio.lab -u siteapp -p projeto -e 'SELECT 1'    # de uma VM que NÃO é o www
```

| Resultado | Interpretação |
|:--|:--|
| `ERROR 1130: Host '...' is not allowed to connect` | **A restrição funciona**: o MariaDB recebeu a conexão e a recusou por origem |
| `ERROR 2002 / Can't connect ... (115)` | Erro de **transporte** (rede/escuta): a conexão nem chegou ao MariaDB; **não prova nada** sobre a restrição |

A primeira tentativa, feita no próprio `bd`, deu `(115)`, que não valida a regra. Depois de confirmar que o MariaDB escuta em `192.168.26.37:3306` e que a porta é alcançável a partir do `ldap`, a tentativa a partir do `arquivos` retornou o erro **`1130`**, comprovando a restrição.

<p align="center"><img src="../imagens/aula10/registro_bd_rodando.png" alt="MariaDB escutando na interface LAN" width="720"></p>

<p align="center"><em>Figura 6.5: MariaDB escutando na interface LAN</em></p>

> 🔎 **O que observar na figura:** A linha de `ss` com `192.168.26.37:3306`.


<p align="center"><img src="../imagens/aula10/conexão_com_banco_maria_db.png" alt="Conectividade TCP até a porta do MariaDB a partir do `ldap`" width="720"></p>

<p align="center"><em>Figura 6.6: Conectividade TCP até a porta do MariaDB a partir do `ldap`</em></p>

> 🔎 **O que observar na figura:** A porta `3306` do `bd` alcançada.


<p align="center"><img src="../imagens/aula10/recusa_conexao_maria_db.png" alt="Recusa de origem não autorizada" width="720"></p>

<p align="center"><em>Figura 6.7: Recusa de origem não autorizada</em></p>

> 🔎 **O que observar na figura:** O erro `1130` ao tentar conectar `siteapp` a partir do `arquivos`.


---

## 6.3 Servidor web (`www` — `192.168.26.36`)

### 6.3.1 Instalar Apache e PHP e testar o banco

```bash
sudo apt install apache2 php libapache2-mod-php php-mysql mariadb-client
mariadb -h bd.grupo2.bsi-26-2.maceio.lab -u siteapp -p projeto -e 'SELECT COUNT(*) FROM host'
```

| Pacote | Função |
|:--|:--|
| `apache2` | O servidor web |
| `php`, `libapache2-mod-php` | O PHP e o módulo que o integra ao Apache |
| `php-mysql` | Driver para o PHP falar com o MariaDB |
| `mariadb-client` | O cliente `mariadb`, usado aqui só para **testar a rede até o banco** antes de publicar o site |

O teste faz uma consulta simples ao banco **a partir do `www`**; se retornar a contagem de máquinas, a rede, o usuário e a senha estão certos.

<p align="center"><img src="../imagens/aula11/teste_de_rede_ate_o_banco.png" alt="Teste do `www` até o banco" width="720"></p>

<p align="center"><em>Figura 6.8: Teste do `www` até o banco</em></p>

> 🔎 **O que observar na figura:** A contagem de registros da tabela `host` devolvida pelo MariaDB.


### 6.3.2 Enviar o site por SFTP e instalá-lo

**Como o site chegou ao servidor.** A pasta do site e o arquivo do *virtual host* foram enviados da VM `arquivos` ao home de `matheus.nascimento` no `www`, por **SFTP** (transferência de arquivos sobre SSH), usando a conta **do LDAP**:

```bash
sftp matheus.nascimento@www.grupo2.bsi-26-2.maceio.lab
sftp> put -r www.grupo2.bsi-26-2.maceio.lab
sftp> put www.grupo2.bsi-26-2.maceio.lab.conf
```

| Comando | Significado |
|:--|:--|
| `sftp usuário@host` | Abre a sessão de transferência (usa a porta 22 do SSH e a **senha do LDAP**) |
| `put -r <pasta>` | Envia a pasta inteira (`-r` = recursivo) |
| `put <arquivo>` | Envia um arquivo |

<p align="center"><img src="../imagens/aula11/movendo_arquivos_via_sftp.png" alt="Envio do site e do *virtual host* por SFTP" width="720"></p>

<p align="center"><em>Figura 6.9: Envio do site e do *virtual host* por SFTP</em></p>

> 🔎 **O que observar na figura:** Os comandos `put` e as linhas `Uploading ...` dos arquivos transferidos.


**Instalação no `www`**

```bash
sudo cp -r ~/www.grupo2.bsi-26-2.maceio.lab /var/www/
cd /var/www/www.grupo2.bsi-26-2.maceio.lab
sudo cp app/config.exemplo.php app/config.php
sudo nano app/config.php
sudo chown -R root:lsor-g2 .
sudo find . -type d -exec chmod 2775 {} +
sudo find . -type f -exec chmod 664 {} +
sudo chgrp www-data app/config.php && sudo chmod 640 app/config.php
```

| Comando | Significado |
|:--|:--|
| `cp -r ... /var/www/` | Copia o site para a pasta padrão de sites do Apache |
| `cp app/config.exemplo.php app/config.php` | Cria o arquivo de configuração a partir do modelo |
| `nano app/config.php` | Edição: servidor do banco (`bd.grupo2...`), usuário `siteapp` e a senha (**não publicada**) |
| `chown -R root:lsor-g2 .` | Dono `root`, grupo `lsor-g2`: **qualquer integrante** pode atualizar o site por SFTP |
| `find . -type d -exec chmod 2775 {} +` | **Pastas** com permissão `2775` (com setgid, mantendo o grupo `lsor-g2`) |
| `find . -type f -exec chmod 664 {} +` | **Arquivos** com `664` |
| `chgrp www-data` + `chmod 640` no `config.php` | **Só o Apache** (`www-data`) lê a senha do banco; os integrantes não |

**Resultado verificado em 09/12/2026 no `www`:**

```text
$ ls -ld /var/www/www.grupo2.bsi-26-2.maceio.lab
drwxrwsr-x 4 root lsor-g2 4096 Nov 30 19:16 /var/www/www.grupo2.bsi-26-2.maceio.lab

$ ls -l /var/www/www.grupo2.bsi-26-2.maceio.lab /var/www/www.grupo2.bsi-26-2.maceio.lab/app
/var/www/www.grupo2.bsi-26-2.maceio.lab:
total 8
drwxrwsr-x 2 root lsor-g2 4096 Nov 30 19:18 app
drwxrwsr-x 4 root lsor-g2 4096 Nov 30 19:16 public

/var/www/www.grupo2.bsi-26-2.maceio.lab/app:
total 16
-rw-rw-r-- 1 root lsor-g2   550 Nov 30 19:16 config.exemplo.php
-rw-r----- 1 root www-data  542 Nov 30 19:18 config.php
-rw-rw-r-- 1 root lsor-g2  2425 Nov 30 19:16 db.php
-rw-rw-r-- 1 root lsor-g2  3273 Nov 30 19:16 layout.php
```

| O que se vê | Significado |
|:--|:--|
| `drwxrwsr-x root lsor-g2` nas pastas | Permissão `2775`: **grupo `lsor-g2` escreve** e o `s` (setgid) mantém o grupo nos arquivos novos |
| `-rw-rw-r-- root lsor-g2` nos arquivos do site | Permissão `664` |
| `-rw-r----- root www-data config.php` | Permissão `640`: **só o Apache (`www-data`) lê** a senha do banco; os integrantes não |

**Estrutura do site**

| Pasta/arquivo | Função |
|:--|:--|
| `public/` | **Única pasta publicada** (DocumentRoot): `index.php`, `consulta.php`, `admin/`, `css/` |
| `app/config.php` | Dados de conexão ao banco; **fora** de `public/`, para o Apache nunca entregá-lo ao navegador |
| `app/db.php`, `app/layout.php` | Conexão PDO e funções; cabeçalho/rodapé |

<p align="center"><img src="../imagens/aula11/arquivos_config.php.png" alt="`config.php`" width="720"></p>

<p align="center"><em>Figura 6.10: `config.php`</em></p>

> 🔎 **O que observar na figura:** Servidor, usuário e banco; o valor da senha está oculto na captura.


<p align="center"><img src="../imagens/aula11/configuracao_do_config.php_e_mudanca_de_permissao.png" alt="Edição do `config.php` e permissões do site" width="720"></p>

<p align="center"><em>Figura 6.11: Edição do `config.php` e permissões do site</em></p>

> 🔎 **O que observar na figura:** Os comandos `chown`, `chmod` e `chgrp` executados.


---

## 6.4 Virtual host e autenticação LDAP em `/admin`

**Arquivo:** `/etc/apache2/sites-available/www.grupo2.bsi-26-2.maceio.lab.conf`. **Versão completa:** [Anexo E](../anexos/anexo-e-clientes-e-servicos.md#e3-virtual-host-do-apache).

```apache
<VirtualHost *:80>
    ServerName  www.grupo2.bsi-26-2.maceio.lab
    DocumentRoot /var/www/www.grupo2.bsi-26-2.maceio.lab/public

    <Directory /var/www/www.grupo2.bsi-26-2.maceio.lab/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
        DirectoryIndex index.php
    </Directory>

    <Location /admin>
        AuthType Basic
        AuthName "Administração do site - Grupo 2 (login do LDAP)"
        AuthBasicProvider ldap
        AuthLDAPURL "ldap://ldap.grupo2.bsi-26-2.maceio.lab/ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab?uid?one"
        AuthLDAPGroupAttribute memberUid
        AuthLDAPGroupAttributeIsDN off
        Require ldap-group cn=lsor-g2,ou=grupos,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
    </Location>
</VirtualHost>
```

| Diretiva | Função |
|:--|:--|
| `<VirtualHost *:80>` | Site que atende conexões na porta 80 |
| `ServerName` | O nome pelo qual este site é chamado |
| `DocumentRoot .../public` | Só a pasta `public/` é publicada; `app/` (com a senha do banco) **fica de fora** |
| `Options -Indexes` | Se não houver `index`, **não lista** o conteúdo da pasta |
| `Require all granted` | A área pública é aberta a todos |
| `<Location /admin>` | Regras só para o caminho `/admin` |
| `AuthType Basic` | O navegador abre a janela de usuário e senha |
| `AuthBasicProvider ldap` | A conferência é feita **no LDAP** (e não em um arquivo de senhas do Apache) |
| `AuthLDAPURL "...?uid?one"` | Onde procurar o usuário: em `ou=usuarios`, pelo atributo `uid` (o login), em um nível (`one`) |
| `AuthLDAPGroupAttribute memberUid` + `...IsDN off` | Os grupos POSIX guardam o **login** do membro em `memberUid` (não o DN) — critério explicado no [módulo 3](03-ldap.md#33-o-arquivo-ldif-do-projeto) |
| `Require ldap-group cn=lsor-g2,...` | Só **membros do grupo `lsor-g2`** passam: quem tem senha correta, mas está fora do grupo (como o `novato`), recebe `401` |

**Ativar o site**

```bash
sudo a2enmod ldap authnz_ldap
sudo a2ensite www.grupo2.bsi-26-2.maceio.lab
sudo a2dissite 000-default
sudo apache2ctl configtest && sudo systemctl reload apache2
```

| Comando | Função |
|:--|:--|
| `a2enmod ldap authnz_ldap` | Liga os módulos de autenticação via LDAP |
| `a2ensite <site>` | Ativa o site do grupo |
| `a2dissite 000-default` | Desativa o site padrão do Apache (para o do grupo responder) |
| `apache2ctl configtest` | **Testa a sintaxe** antes de aplicar |
| `systemctl reload apache2` | Aplica sem derrubar conexões |

<p align="center"><img src="../imagens/aula11/saida_virtual_host.png" alt="*Virtual host* do Grupo 2" width="720"></p>

<p align="center"><em>Figura 6.12: *Virtual host* do Grupo 2</em></p>

> 🔎 **O que observar na figura:** O `DocumentRoot` em `public/` e o bloco `<Location /admin>` com a autenticação LDAP.


<p align="center"><img src="../imagens/aula11/saida_comando_apache2ctl-s.png" alt="Saída de `apache2ctl -S`" width="720"></p>

<p align="center"><em>Figura 6.13: Saída de `apache2ctl -S`</em></p>

> 🔎 **O que observar na figura:** O *virtual host* `www.grupo2...` na porta 80 listado.


---

## 6.5 Testes da aplicação

### 6.5.1 Pelo terminal (`curl`)

```bash
curl -s http://www.grupo2.bsi-26-2.maceio.lab/ | grep -o 'Conectado[^<]*'
curl -s -o /dev/null -w '%{http_code}\n' http://www.grupo2.bsi-26-2.maceio.lab/admin/
curl -s -o /dev/null -w '%{http_code}\n' -u matheus.nascimento http://www.grupo2.bsi-26-2.maceio.lab/admin/
curl -s -o /dev/null -w '%{http_code}\n' -u novato http://www.grupo2.bsi-26-2.maceio.lab/admin/
```

| Opção do `curl` | Significado |
|:--|:--|
| `-s` | Modo silencioso (sem barra de progresso) |
| `-o /dev/null` | Descarta o conteúdo da resposta |
| `-w '%{http_code}\n'` | Imprime **só o código HTTP** |
| `-u <usuário>` | Envia usuário e senha (pede a senha) |
| `grep -o 'Conectado[^<]*'` | Extrai só o trecho "Conectado ao MariaDB …" da página |

| Teste | Resultado | O que prova |
|:--|:--|:--|
| Página inicial | `Conectado ao MariaDB ... em bd...` | As duas camadas conversam |
| `/admin/` sem usuário | **401** | A área exige autenticação |
| `/admin/` com `matheus.nascimento` | **200** | Integrante do `lsor-g2` entra, pela mesma conta do LDAP |
| `/admin/` com `novato` | **401** | Senha certa, mas **fora do grupo** `lsor-g2` |

<p align="center"><img src="../imagens/aula11/testes_da_aplicacao.png" alt="Testes HTTP da aplicação" width="720"></p>

<p align="center"><em>Figura 6.14: Testes HTTP da aplicação</em></p>

> 🔎 **O que observar na figura:** A mensagem de conexão ao MariaDB e os códigos 401, 200 e 401 dos três testes em `/admin/`.


### 6.5.2 Pelo navegador, no computador do aluno (host)

> 📸 **EVIDÊNCIA A INSERIR:** capturas do navegador no **computador do aluno** (host), com a VPN conectada.

1. Abrir `http://www.grupo2.bsi-26-2.maceio.lab/` → deve exibir a página inicial com o aviso de conexão ao MariaDB e os totais.
2. Abrir `http://www.grupo2.bsi-26-2.maceio.lab/consulta.php` → lista de grupos, integrantes e VMs, com filtros.
3. Abrir `http://www.grupo2.bsi-26-2.maceio.lab/admin/` → o navegador abre a **janela de usuário e senha**; entrar com `matheus.nascimento` (senha do LDAP) → área de administração.
4. Em `admin/alunos.php`, **cadastrar um registro** e confirmar no banco (`sudo mariadb projeto -e 'SELECT * FROM aluno'`), fechando o ciclo navegador → Apache/PHP → MariaDB.

**Capturas esperadas:** (a) a barra de endereços com o nome do site e a página inicial; (b) o prompt de login do `/admin`; (c) a área administrativa aberta; (d) o `SELECT` no `bd` mostrando o registro cadastrado.

> Se o nome não resolver no navegador, usar o IP do servidor (`http://10.26.2.111/`, na rede externa da VPN, ou o IP externo do `gw` com o encaminhamento de portas — [módulo 8](08-gateway-nat-encaminhamento.md)).

### 6.5.3 Cadastro pela aplicação

> 📸 **EVIDÊNCIA A INSERIR:** o formulário em `/admin` (via `lynx` no cliente ou navegador) e, em seguida, o `SELECT` no `bd` com o novo registro (teste 13 da apresentação).

---

[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 5. Samba](05-samba.md) · [Próximo: 7. SFTP restrito ➡](07-sftp-restrito.md)
