[⬅ Índice](../projeto-final.md#anexos) · **Anexo B — Banco de dados**

# Anexo B — Banco de dados (MariaDB)

Complementa o [módulo 6](../tutorial/06-banco-de-dados-e-web.md).

## B1. Sessão do `mariadb-secure-installation`

Executado na VM `bd`. As respostas e seus motivos estão na [seção 6.2.1](../tutorial/06-banco-de-dados-e-web.md#621-instalar-e-proteger-o-mariadb).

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

## B2. Script `criar-banco.sql`

**Onde executar:** na VM `bd`, com `sudo mariadb < criar-banco.sql`. A senha de exemplo (`TROQUE-ESTA-SENHA`) deve ser substituída por uma senha forte antes da execução e **não é publicada**.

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

> O script insere 8 hosts: as 7 VMs e o registro `cliente` (`192.168.26.40`), que representa o cliente de testes previsto no modelo da disciplina (na prática, o computador do aluno acessa o ambiente pela VPN).

## B3. Comandos para mostrar a estrutura do banco

```bash
sudo mariadb projeto -e 'SHOW TABLES; DESCRIBE grupo; DESCRIBE aluno; DESCRIBE host;'
sudo mariadb projeto -e 'SHOW CREATE TABLE aluno\G'
sudo mariadb projeto -e 'SELECT * FROM grupo; SELECT * FROM aluno; SELECT * FROM host;'
```

---

[⬅ Índice](../projeto-final.md#anexos)
