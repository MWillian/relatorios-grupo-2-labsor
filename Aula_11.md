# Relatório Técnico — Aula 11: Aplicação Web em Duas Camadas com SFTP e LDAP

## 1. Identificação

* **Título da Prática:** Implantação de aplicação web com Apache, PHP e MariaDB, envio por SFTP e autenticação LDAP
* **Turma:** `bsi-26-2` (2026.2)
* **Grupo:** Grupo 2
* **Data:** 30/11/2026
* **Integrantes (Nome completo / Usuário / Matrícula):**
  * Matheus Nascimento (`matheus.nascimento`) — Matrícula: 2023002369
  * José Duda (`jose.duda`) — Matrícula: 2023002289
  * Daniel Costa (`daniel.costa`) — Matrícula: 2023002055
  * Mateus Santos (`mateus.santos`) — Matrícula: 2023000622
  * Administrador (`administrador`) — Conta de manutenção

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

### 5.2. Resposta da aplicação e autenticação da área administrativa

Os testes HTTP mostraram a aplicação conectada ao MariaDB. A rota `/admin/` respondeu `401` sem credenciais, `200` para `matheus.nascimento` e `401` para `novato`, que não pertence ao grupo administrativo.

![Testes HTTP e acesso ao banco](imagens/aula11/testes_da_aplicacao.png)

*Figura 5.2: Página confirmando a conexão ao MariaDB e códigos HTTP dos testes de autenticação em `/admin/`.*

### 5.3. Dados registrados pela aplicação

Foi feita uma consulta direta ao banco `projeto` para verificar os registros de integrantes e máquinas mantidos pela aplicação.

![Consulta das tabelas aluno e host](imagens/aula11/consulta_banco_mariadb_aluno.png)

*Figura 5.3: Registros das tabelas `aluno` e `host` no banco de dados do Grupo 2.*

### 5.4. Tentativa de conexão ao banco a partir de outra origem

Além do teste positivo a partir do `www`, foi executada uma conexão a partir da VM `bd`. A captura mostra `Can't connect to server on 'bd' (115)`. Essa saída não é uma resposta de autenticação negada do MariaDB; portanto, isoladamente, não confirma se a restrição de origem está funcionando corretamente. O ponto está registrado como pendência de diagnóstico na seção 6.

### 5.5. Acesso SFTP restrito do `novato`

O teste conectou `novato` ao serviço SFTP do `www`. A tentativa de SSH interativo foi encerrada com a mensagem de que o serviço permite somente conexões SFTP.

![Teste de SFTP e bloqueio de shell para novato](imagens/aula11/teste_vm_notavo_sftp.png)

*Figura 5.4: Conexão SFTP de `novato` e recusa de sessão SSH interativa.*

---

## 6. Problemas e soluções

1. **Acesso ao MariaDB a partir de uma origem diferente do `www`.**
   A captura do comando executado na VM `bd` mostra `Can't connect to server on 'bd' (115)`, e não o erro `Access denied` esperado caso a conexão chegasse ao servidor e fosse recusada pela autorização do usuário. Como o MariaDB aparece escutando em `192.168.26.37:3306` e a conta `siteapp` está associada a `192.168.26.36`, a aplicação conseguiu consultar o banco pelo `www`; Para confirmar o isolamento de origem, é necessário verificar conectividade e firewall e repetir o teste a partir de uma VM que não seja `www`, distinguindo falha de rede de recusa de credenciais.

2. **Comando SFTP em lote interpretado como inválido.**
   A captura mostra `Invalid command` após o envio de `ls; cd /etc` como uma única linha ao cliente SFTP. Os comandos SFTP devem ser informados separadamente no prompt do cliente. A mesma evidência confirma a conexão SFTP e, em seguida, a recusa de terminal SSH para `novato`.

> **Segurança:** a senha real do banco não deve ser publicada nem incluída no controle de versão. O arquivo `config.php` precisa permanecer fora de `public/` e com permissões que permitam sua leitura pelo Apache, sem disponibilizá-lo diretamente aos clientes HTTP.

---

## 7. Conclusão

A prática configurou os componentes de uma aplicação LAMP em duas VMs, publicou o site no Apache por meio de um *virtual host* e validou o acesso ao MariaDB a partir do `www`. A área administrativa foi protegida pelo LDAP: o integrante autorizado recebeu resposta de sucesso, enquanto o usuário `novato` foi recusado. O envio dos arquivos por SFTP e o confinamento de `novato` ao serviço SFTP também foram demonstrados. A tentativa de conexão ao banco a partir de outra origem terminou com erro de transporte e deve ser investigada antes de considerar validada a restrição de acesso por IP.