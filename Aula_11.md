# Relatório Técnico — Aula 11: Aplicação Web em Duas Camadas com SFTP e LDAP

## 1. Identificação

* **Título da Prática:** Implantação de aplicação web com Apache, PHP e MariaDB, envio por SFTP e autenticação LDAP
* **Disciplina:** Laboratório de Sistemas Operacionais e Redes (LSOR) — BSI, IFAL Campus Maceió
* **Professor:** Me. Alaelson de Castro Jatobá Neto
* **Turma:** `bsi-26-2` (2026.2)
* **Grupo:** Grupo 2
* **Data:** 25/11/2026
* **Integrantes (Nome completo / Usuário / Matrícula):**  
  * Matheus Nascimento (`matheus.nascimento`). Matrícula: 2023002369;
  * José Duda (`jose.duda`). Matrícula: 2023002289;
  * Daniel Costa (`daniel.costa`). Matrícula: 2023000622;
  * Mateus Santos (`mateus.santos`). Matrícula: 2023002055.
  * Administrador (`administrador` — Conta de manutenção)

---

## 2. Objetivo

Implantar a aplicação web do Grupo 2 em duas camadas: MariaDB na VM `bd` e Apache com PHP na VM `www`. Enviar os arquivos do site ao servidor web por SFTP usando uma conta LDAP, configurar o *virtual host* para publicar a aplicação e proteger a área administrativa com autenticação LDAP. Por fim, preparar um acesso SFTP restrito para a conta `novato`.

---

## 3. Ambiente

* **Infraestrutura:** VMs do Grupo 2 no ambiente virtualizado usado nas aulas anteriores.
* **Sistema operacional observado nas capturas:** Ubuntu Server 26.04.1 LTS.
* **Domínio DNS:** `grupo2.bsi-26-2.maceio.lab`
* **Rede privada:** `192.168.26.32/28`
* **Servidores e endereços relevantes:**

| VM | Endereço LAN | Função na prática |
|:--|:--|:--|
| `www` | `192.168.26.36` | Apache, PHP, aplicação web e SFTP |
| `bd` | `192.168.26.37` | MariaDB e banco da aplicação |
| `arquivos` | `192.168.26.38` | Origem do envio dos arquivos do site por SFTP |
| `ldap` | `192.168.26.39` | Diretório de usuários e grupos usado pela autenticação |
| `cliente` | `192.168.26.40` | VM cliente para consultas e testes dos serviços |

O nome completo do site é `www.grupo2.bsi-26-2.maceio.lab`. O banco da aplicação chama-se `projeto`; o usuário de aplicação `siteapp` está autorizado a conectar a partir do IP do servidor web (`192.168.26.36`).

---

## 4. Procedimento

### 4.1. Configuração do MariaDB na VM `bd`

O serviço MariaDB foi configurado para escutar no endereço LAN da VM `bd`, `192.168.26.37`, em vez de aceitar conexões somente por `127.0.0.1`. O banco e a conta `siteapp` foram preparados para que a aplicação hospedada no `www` possa consultar e atualizar os dados necessários.

#### Instalação segura do MariaDB

Foi executado `mariadb-secure-installation` na VM `bd`. Na instalação Debian observada, o MariaDB já protege a conta `root` por padrão; por isso, a autenticação por *unix_socket* e a troca da senha de `root` foram mantidas como estavam. Usuários anônimos, acesso remoto de `root` e o banco de teste foram removidos:

```text
administrador@bd:~$ sudo mariadb-secure-installation

NOTE: MariaDB is secure by default in Debian. Running this script is
      useless at best, and misleading at worst. This script will be
      removed in a future MariaDB release in Debian. Please read
      /usr/share/doc/mariadb-server/README.Debian.gz for details.

Enter root user password or leave blank:

Enter current password for root (enter for none):
OK, successfully used password, moving on...

Setting the root password or using the unix_socket ensures that nobody
can log into the MariaDB root user without the proper authorisation.

You already have your root account protected, so you can safely answer 'n'.

Switch to unix_socket authentication [Y/n] n
 ... skipping.

You already have your root account protected, so you can safely answer 'n'.

Change the root password? [Y/n] n
 ... skipping.

By default, a MariaDB installation has an anonymous user, allowing anyone
to log into MariaDB without having to have a user account created for
them.  This is intended only for testing, and to make the installation
go a bit smoother.  You should remove them before moving into a
production environment.

Remove anonymous users? [Y/n] y
SQL executed without errors!
The operation might have been successful, or it might have not done anything.

Normally, root should only be allowed to connect from 'localhost'.  This
ensures that someone cannot guess at the root password from the network.

Disallow root login remotely? [Y/n] y
SQL executed without errors!
The operation might have been successful, or it might have not done anything.

By default, MariaDB comes with a database named 'test' that anyone can
access.  This is also intended only for testing, and should be removed
before moving into a production environment.

Remove test database and access to it? [Y/n] y
 - Dropping test database...
SQL executed without errors!
The operation might have been successful, or it might have not done anything.
 - Removing privileges on test database...
SQL executed without errors!
The operation might have been successful, or it might have not done anything.

Reloading the privilege tables will ensure that all changes made so far
will take effect immediately.

Reload privilege tables now? [Y/n] y
 ... Success!

Cleaning up...

All done!  If you've completed all of the above steps, your MariaDB
installation should now be secure.

Thanks for using MariaDB!
```

#### Criação do banco e do usuário da aplicação

O arquivo `criar-banco.sql` cria o banco `projeto`, as tabelas `grupo`, `aluno` e `host`, insere os dados do Grupo 2 e limita o usuário `siteapp` ao banco da aplicação e à origem do servidor web (`192.168.26.36`). Antes da execução, deve-se substituir o valor de exemplo da senha por uma senha forte, igual à configurada em `app/config.php`. O arquivo foi executado com `sudo mariadb < criar-banco.sql`:

```sql
-- =====================================================================
-- Banco de dados do site demo do Projeto Final (LSOR - BSI 2026.2)
-- Executar na VM bd do grupo:   sudo mariadb < criar-banco.sql
--
-- Antes de executar, troque:
--   192.168.26.4  -> IP do servidor www do seu grupo (Grupo X: 192.168.26.(16·X + 4))
--   192.168.26.x na tabela host -> IPs das VMs do seu grupo
--   TROQUE-ESTA-SENHA -> uma senha forte (a mesma do app/config.php no www)
-- =====================================================================

-- O arquivo está em UTF-8: sem esta linha, os acentos ficam corrompidos no banco.
SET NAMES utf8mb4;

CREATE DATABASE IF NOT EXISTS projeto
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE projeto;

-- Grupos do projeto. O GID é o número do grupo (0, 1, 2, ...).
CREATE TABLE IF NOT EXISTS grupo (
  gid     INT UNSIGNED  NOT NULL,
  nome    VARCHAR(100)  NOT NULL,
  dominio VARCHAR(255)  NOT NULL,
  PRIMARY KEY (gid),
  UNIQUE KEY uk_grupo_dominio (dominio)
) ENGINE=InnoDB;

-- Integrantes. Remover ou renumerar um grupo propaga para cá (chave estrangeira).
CREATE TABLE IF NOT EXISTS aluno (
  uid   INT UNSIGNED NOT NULL AUTO_INCREMENT,
  nome  VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL,
  login VARCHAR(64)  NOT NULL,
  gid   INT UNSIGNED NOT NULL,
  PRIMARY KEY (uid),
  UNIQUE KEY uk_aluno_email (email),
  UNIQUE KEY uk_aluno_login (login),
  CONSTRAINT fk_aluno_grupo FOREIGN KEY (gid) REFERENCES grupo (gid)
    ON UPDATE CASCADE ON DELETE CASCADE
) ENGINE=InnoDB;

-- Máquinas virtuais do grupo.
CREATE TABLE IF NOT EXISTS host (
  hid     INT UNSIGNED NOT NULL AUTO_INCREMENT,
  nome    VARCHAR(64)  NOT NULL,
  fqdn    VARCHAR(255) NOT NULL,
  ip      VARCHAR(45)  NOT NULL,
  servico VARCHAR(100) NOT NULL DEFAULT '',
  gid     INT UNSIGNED NOT NULL,
  PRIMARY KEY (hid),
  UNIQUE KEY uk_host_fqdn (fqdn),
  CONSTRAINT fk_host_grupo FOREIGN KEY (gid) REFERENCES grupo (gid)
    ON UPDATE CASCADE ON DELETE CASCADE
) ENGINE=InnoDB;

-- Dados de exemplo do Grupo 0 (modelo). Substitua pelos dados do seu grupo.
INSERT IGNORE INTO grupo (gid, nome, dominio) VALUES
  (2, 'Grupo 2', 'grupo2.bsi-26-2.maceio.lab');

INSERT IGNORE INTO aluno (nome, email, login, gid) VALUES
  ('Matheus Nascimento',      'matheus.nascimento@grupo2.bsi-26-2.maceio.lab',       'matheus.nascimento',       2),
  ('Daniel Costa', 'daniel.costa@grupo2.bsi-26-2.maceio.lab', 'daniel.costa', 2),
  ('Jose Duda',  'jose.duda@grupo2.bsi-26-2.maceio.lab',   'jose.duda',   2),
  ('Mateus Santos',   'mateus.santos@grupo2.bsi-26-2.maceio.lab',    'mateus.santos',    2);

INSERT IGNORE INTO host (nome, fqdn, ip, servico, gid) VALUES
  ('gw',       'gw.grupo2.bsi-26-2.maceio.lab',       '192.168.26.33', 'Gateway e NAT',              2),
  ('ns1',      'ns1.grupo2.bsi-26-2.maceio.lab',      '192.168.26.34', 'DNS primário (BIND9)',       2),
  ('ns2',      'ns2.grupo2.bsi-26-2.maceio.lab',      '192.168.26.35', 'DNS secundário (BIND9)',     2),
  ('www',      'www.grupo2.bsi-26-2.maceio.lab',      '192.168.26.36', 'Apache + PHP e SFTP',        2),
  ('bd',       'bd.grupo2.bsi-26-2.maceio.lab',       '192.168.26.37', 'MariaDB',                    2),
  ('arquivos', 'arquivos.grupo2.bsi-26-2.maceio.lab', '192.168.26.38', 'Samba e SFTP',               2),
  ('ldap',     'ldap.grupo2.bsi-26-2.maceio.lab',     '192.168.26.39', 'OpenLDAP (login unificado)', 2),
  ('cliente',  'cliente.grupo2.bsi-26-2.maceio.lab',  '192.168.26.40', 'Cliente de testes',          2);

-- Usuário da aplicação: só entra a partir do servidor www e só no banco "projeto",
-- com as quatro operações de que o site precisa (nada de ALL PRIVILEGES).
CREATE USER IF NOT EXISTS 'siteapp'@'192.168.26.36' IDENTIFIED BY 'TROQUE-ESTA-SENHA';
GRANT SELECT, INSERT, UPDATE, DELETE ON projeto.* TO 'siteapp'@'192.168.26.36';

-- Conferência
SHOW TABLES;
SELECT g.gid, g.nome, COUNT(DISTINCT a.uid) AS alunos, COUNT(DISTINCT h.hid) AS hosts
  FROM grupo g LEFT JOIN aluno a ON a.gid = g.gid LEFT JOIN host h ON h.gid = g.gid
 GROUP BY g.gid, g.nome;
```

![Endereço de escuta do MariaDB](imagens/aula11/conteudo_arquivo_50-cnf.png)

*Figura 4.1.1: Configuração de `bind-address = 192.168.26.37` em `50-server.cnf`.*

### 4.2. Instalação do Apache e PHP na VM `www`

Na VM `www`, foram instalados Apache, PHP e o driver PHP para MariaDB. Antes de publicar o site, foi testada a conexão do servidor web ao banco `bd` com o usuário `siteapp`.

![Teste de conexão do www ao banco](imagens/aula11/teste_de_rede_ate_o_banco.png)

*Figura 4.2.1: Consulta executada a partir do `www` ao banco MariaDB em `bd`, retornando a contagem de registros da tabela `host`.*

### 4.3. Envio e instalação do site por SFTP

A pasta do site e o arquivo de configuração do *virtual host* foram enviados da VM `arquivos` para o home de `matheus.nascimento` na VM `www`, usando SFTP sobre SSH. No `www`, o site foi instalado em `/var/www/www.grupo2.bsi-26-2.maceio.lab`.

![Envio do site por SFTP](imagens/aula11/movendo_arquivos_via_sftp.png)

*Figura 4.3.1: Transferência da pasta do site e da configuração do *virtual host* para o `www`.*

O arquivo `app/config.php` foi criado a partir do exemplo, com os dados do Grupo 2 e o endereço DNS do banco. As permissões do site foram ajustadas para permitir manutenção pelos integrantes do grupo. O arquivo de configuração foi mantido fora de `public/`, com acesso de leitura para o Apache, para evitar que a senha do banco seja publicada como conteúdo web. Credenciais não são reproduzidas neste relatório.

![Arquivo de configuração da aplicação](imagens/aula11/arquivos_config.php.png)

*Figura 4.3.2: Conteúdo de `config.php`, com o valor da senha ocultado na captura.*

![Configuração e permissões do site](imagens/aula11/configuracao_do_config.php_e_mudanca_de_permissao.png)

*Figura 4.3.3: Edição de `config.php` e aplicação das permissões e propriedade do grupo na pasta do site.*

### 4.4. *Virtual host* e autenticação LDAP em `/admin`

O Apache foi configurado com um *virtual host* para `www.grupo2.bsi-26-2.maceio.lab`, usando a pasta `public/` como `DocumentRoot`. A área `/admin` utiliza autenticação LDAP e exige que a conta pertença ao grupo POSIX `lsor-g2`. Foram habilitados os módulos `ldap` e `authnz_ldap`, ativado o site do grupo e desativado o site padrão do Apache.

![Configuração do virtual host](imagens/aula11/saida_virtual_host.png)

*Figura 4.4.1: Configuração do *virtual host*, da pasta pública e da autenticação LDAP no caminho `/admin`.*

![Virtual host carregado pelo Apache](imagens/aula11/saida_comando_apache2ctl-s.png)

*Figura 4.4.2: Saída de `apache2ctl -S`, mostrando o *virtual host* do Grupo 2 na porta 80.*

### 4.5. Configuração do SFTP restrito para `novato`

No servidor `www`, foi aplicada uma regra `Match Group sftpusers` no SSH para prender `novato` ao diretório `/srv/sftp/novato` e forçar o uso de `internal-sftp`. A raiz do *chroot* pertence a `root` e não permite escrita pelo usuário; a subpasta `arquivos` pertence a `novato:sftpusers`.

![Regra SFTP no sshd_config](imagens/aula11/conteudo_arquivo_sshd_config.png)

*Figura 4.5.1: Regra `Match Group sftpusers` e parâmetros de confinamento e SFTP interno no SSH.*

![Permissões e reinicialização do SSH](imagens/aula11/comandos_alteracao_permissao_novato_sshd.png)

*Figura 4.5.2: Criação da pasta de SFTP, definição de permissões e reinicialização do serviço SSH.*

---

## 5. Testes e evidências de funcionamento

### 5.1. Serviço de banco de dados e restrição de origem

No `bd`, o MariaDB foi observado escutando em `192.168.26.37:3306`. A consulta à tabela de usuários mostrou `siteapp` autorizado para a origem `192.168.26.36`, correspondente ao `www`.

![MariaDB escutando e usuário siteapp](imagens/aula11/saida_consulta_mysqluser.png)

*Figura 5.1: Serviço escutando no endereço LAN do `bd` e usuário `siteapp` associado ao IP do `www`.*

![bind-address e origem autorizada do siteapp](imagens/aula11/consulta_arquivo_50-server_e_usuario_siteapp_no_sql.png)

*Figura 5.1.1: Consulta de `bind-address` em `50-server.cnf` e de `User`/`Host` em `mysql.user`, sem exibir dados de autenticação.*

### 5.2. Resposta da aplicação e autenticação da área administrativa

Os testes HTTP mostraram a aplicação conectada ao MariaDB. A rota `/admin/` respondeu `401` sem credenciais, `200` para `matheus.nascimento` e `401` para `novato`, que não pertence ao grupo administrativo.

![Testes HTTP e acesso ao banco](imagens/aula11/testes_da_aplicacao.png)

*Figura 5.2: Página confirmando a conexão ao MariaDB e códigos HTTP dos testes de autenticação em `/admin/`.*

### 5.3. Dados registrados pela aplicação

Foi feita uma consulta direta ao banco `projeto` para verificar os registros de integrantes e máquinas mantidos pela aplicação.

![Consulta das tabelas aluno e host](imagens/aula11/consulta_banco_mariadb_aluno.png)

*Figura 5.3: Registros das tabelas `aluno` e `host` no banco de dados do Grupo 2.*

### 5.4. Tentativa de conexão ao banco a partir de outra origem

A primeira tentativa, feita a partir da própria VM `bd`, terminou com `Can't connect to server on 'bd' (115)` e não comprovou uma recusa de autorização. Em verificações posteriores, o MariaDB apareceu escutando em `192.168.26.37:3306`, e uma verificação TCP a partir da VM `ldap` alcançou essa porta. A tentativa de autenticação de `siteapp` a partir da VM `arquivos` chegou ao MariaDB e recebeu o erro `1130`: o host `arquivos.grupo2.bsi-26-2.maceio.lab` não está autorizado a conectar. Essa resposta confirma a restrição para essa origem, enquanto a conta `siteapp` permanece associada ao IP do `www` (`192.168.26.36`).

![MariaDB escutando na interface LAN](imagens/aula10/registro_bd_rodando.png)

*Figura 5.4: MariaDB escutando em `192.168.26.37:3306`.*

![Conectividade TCP até a porta MariaDB](imagens/aula10/conexão_com_banco_maria_db.png)

*Figura 5.5: Conexão TCP à porta `3306` do `bd` verificada a partir da VM `ldap`.*

![Recusa de origem não autorizada pelo MariaDB](imagens/aula10/recusa_conexao_maria_db.png)

*Figura 5.6: Erro `1130` retornado pelo MariaDB ao tentar conectar `siteapp` a partir da VM `arquivos`.*

### 5.5. Acesso SFTP restrito do `novato`

O teste conectou `novato` ao serviço SFTP do `www`. A tentativa de SSH interativo foi encerrada com a mensagem de que o serviço permite somente conexões SFTP.

![Teste de SFTP e bloqueio de shell para novato](imagens/aula11/teste_vm_notavo_sftp.png)

*Figura 5.7: Conexão SFTP de `novato` e recusa de sessão SSH interativa.*

Em uma nova verificação, iniciada a partir do `bd`, os comandos foram executados separadamente no cliente SFTP. A sessão começou na raiz remota `/`, listou apenas `arquivos` e permitiu enviar um arquivo para esse diretório. A tentativa de acessar `/etc` retornou `No such file or directory`, pois esse caminho não está disponível dentro do ambiente restrito.

![Teste de confinamento e envio por SFTP](imagens/aula11/teste-sftp-novato.png)

*Figura 5.7.1: Sessão SFTP de `novato`, navegação na raiz confinada, envio de arquivo e tentativa de acesso a `/etc`.*

No `www`, foi confirmado que o arquivo enviado ficou em `/srv/sftp/novato/arquivos` e pertence a `novato:sftpusers`.

![Arquivo enviado por novato no www](imagens/aula11/arquivo_novato_em_www.png)

*Figura 5.7.2: Arquivo recebido no diretório permitido do `chroot`, com proprietário e grupo esperados.*

---

## 6. Problemas e soluções

1. **Diagnóstico da restrição de origem do MariaDB.**
   A primeira tentativa a partir do próprio `bd` falhou com erro de transporte `115`, que não permitia concluir se a autorização funcionava. A repetição a partir de `arquivos` retornou o erro MariaDB `1130`, indicando que o host não está autorizado; o `www` continua sendo a origem permitida para `siteapp`.

2. **Comandos SFTP agrupados como uma única instrução na captura inicial.**
   A captura inicial mostrava `Invalid command` após `ls; cd /etc` ser enviado como uma única linha. A verificação posterior executou os comandos separadamente, mostrou a raiz confinada, permitiu o envio para `arquivos` e confirmou no `www` a localização do arquivo dentro de `/srv/sftp/novato`. A tentativa de acessar `/etc` não encontrou esse caminho no ambiente restrito.

> **Segurança:** a senha real do banco não deve ser publicada nem incluída no controle de versão. O arquivo `config.php` precisa permanecer fora de `public/` e com permissões que permitam sua leitura pelo Apache, sem disponibilizá-lo diretamente aos clientes HTTP.

---

## 7. Conclusão

A prática configurou os componentes de uma aplicação LAMP em duas VMs, publicou o site no Apache por meio de um *virtual host* e validou o acesso ao MariaDB a partir do `www`. A área administrativa foi protegida pelo LDAP: o integrante autorizado recebeu resposta de sucesso, enquanto o usuário `novato` foi recusado. O envio de arquivo por SFTP, a visualização restrita ao diretório permitido e a recusa de sessão SSH interativa para `novato` também foram demonstrados. A tentativa de conexão ao banco a partir de outra origem terminou com erro de transporte e deve ser investigada antes de considerar validada a restrição de acesso por IP.
