# Relatório Final — Serviços de Rede e Login Unificado

## 1. Identificação

* **Título da prática:** Implantação integrada de DNS, OpenLDAP, SSSD, Samba, MariaDB, Apache, PHP e SFTP
* **Turma:** `bsi-26-2` (2026.2)
* **Grupo:** Grupo 2
* **Período das práticas:** 26/11/2026 a 30/11/2026
* **Integrantes:**
  * Matheus Nascimento (`matheus.nascimento`) — Matrícula: 2023002369
  * José Duda (`jose.duda`) — Matrícula: 2023002289
  * Daniel Costa (`daniel.costa`) — Matrícula: 2023002055
  * Mateus Santos (`mateus.santos`) — Matrícula: 2023000622
  * `administrador` — Conta local de manutenção

---

## 2. Objetivo

Construir e validar os serviços de rede do Grupo 2 em máquinas virtuais interligadas. A infraestrutura usa BIND9 para resolução DNS direta e reversa; OpenLDAP e SSSD para centralizar contas, autenticação e grupos; Samba para compartilhamento de arquivos; MariaDB e Apache/PHP para uma aplicação web em duas camadas; e SFTP para a publicação do site e para o acesso restrito do usuário `novato`.

Este relatório reúne o resultado das práticas das Aulas 09, 10 e 11. Para os registros detalhados de cada etapa, consulte [Aula_9.md](Aula_9.md), [Aula_10.md](Aula_10.md) e [Aula_11.md](Aula_11.md).

---

## 3. Ambiente

* **Infraestrutura:** VMs do Grupo 2 no ambiente virtualizado vSphere/VMware, acessadas por VPN.
* **Sistema operacional:** Ubuntu Server. O relatório da Aula 09 registra 22.04 LTS; as capturas das Aulas 10 e 11 identificam Ubuntu 26.04.1 LTS. A versão exata em cada VM deve ser confirmada na apresentação.
* **Domínio:** `grupo2.bsi-26-2.maceio.lab`
* **Sub-rede privada:** `192.168.26.32/28` (máscara `255.255.255.240`, broadcast `192.168.26.47`)
* **Interfaces observadas na Aula 09:** `ens160` para gerenciamento/WAN e `ens192` para a LAN do grupo.
* **Conta local de contingência:** `administrador`, mantida nas VMs.

| VM | IP LAN | Função |
|:--|:--|:--|
| `gw` | `192.168.26.33` | Gateway, NAT e roteamento |
| `ns1` | `192.168.26.34` | DNS primário BIND9 |
| `ns2` | `192.168.26.35` | DNS secundário BIND9 |
| `www` | `192.168.26.36` | Apache, PHP, aplicação e SFTP |
| `bd` | `192.168.26.37` | MariaDB |
| `arquivos` | `192.168.26.38` | Samba e arquivos do grupo |
| `ldap` | `192.168.26.39` | OpenLDAP |
| `cliente` | `192.168.26.40` | Cliente de testes |

O diretório LDAP usa a base `dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab`. O grupo POSIX dos integrantes é `lsor-g2` (GID `10000`); `novato` pertence a `sftpusers` (GID `10001`).

### Topologia lógica

```mermaid
flowchart LR
    C["cliente<br/>192.168.26.40"] --> DNS["ns1 / ns2<br/>DNS"]
    C --> WEB["www<br/>192.168.26.36<br/>Apache + PHP + SFTP"]
    WEB --> DB["bd<br/>192.168.26.37<br/>MariaDB"]
    WEB --> LDAP["ldap<br/>192.168.26.39<br/>OpenLDAP"]
    ARQ["arquivos<br/>192.168.26.38<br/>Samba"] --> LDAP
    WEB --> LDAP
    GW["gw<br/>192.168.26.33<br/>Gateway/NAT"] --- C
```

---

## 4. Procedimento

### 4.1. Preparação da rede e DNS

Foram definidos os hostnames FQDN das VMs, limpos os mapeamentos estáticos entre máquinas em `/etc/hosts` e configurados os endereços e resolvedores no Netplan. O `gw` manteve o encaminhamento e NAT da rede do grupo.

No `ns1`, foi instalado o BIND9 e configuradas as opções de consulta, recursão e encaminhamento. Foram declaradas as zonas direta `grupo2.bsi-26-2.maceio.lab` e reversa `26.168.192.in-addr.arpa`, com registros A e PTR para as VMs. O `ns2` foi configurado como secundário; a transferência de zona e as notificações foram autorizadas no primário. As zonas foram validadas e o serviço iniciado.

### 4.2. Diretório LDAP e login unificado

Na VM `ldap`, o OpenLDAP foi configurado com a base do domínio do grupo. Foram criadas as unidades organizacionais de usuários e grupos, as contas POSIX dos integrantes e de `novato`, e os grupos `lsor-g2` e `sftpusers`. As senhas foram armazenadas como hashes no diretório; nenhuma credencial é incluída neste relatório.

Nas VMs clientes, o SSSD foi configurado para consultar o LDAP por DNS, e PAM foi ajustado para criar o diretório pessoal no primeiro login. As contas locais dos integrantes foram removidas para evitar conflito com as identidades centralizadas. A conta `administrador` foi mantida como contingência, e o grupo `lsor-g2` recebeu permissão de `sudo`.

### 4.3. Compartilhamento Samba

Na VM `arquivos`, foram preparados dois compartilhamentos:

| Compartilhamento | Caminho | Acesso |
|:--|:--|:--|
| `publico` | `/srv/arquivos/publico` | Leitura pública; escrita permitida ao grupo `lsor-g2` |
| `grupo2` | `/srv/arquivos/grupo2` | Integrantes do grupo `lsor-g2` |

Os diretórios do grupo receberam permissões compatíveis com o bit setgid para preservar o grupo nos arquivos criados. As contas dos integrantes foram adicionadas ao banco de senhas do Samba. A conta local temporária `visitante`, usada para comparar o acesso sem LDAP, foi removida ao final da prática.

### 4.4. Banco de dados e aplicação web

Na VM `bd`, a execução de `mariadb-secure-installation` removeu usuários anônimos, o banco de teste e o acesso remoto de `root`. O arquivo `criar-banco.sql` criou o banco `projeto`, as tabelas `grupo`, `aluno` e `host` e o usuário `siteapp`, com acesso somente a partir do servidor web (`192.168.26.36`) e apenas às operações necessárias. A senha de exemplo do arquivo deve ser substituída antes da execução. O MariaDB foi configurado para escutar em `192.168.26.37`. Na VM `www`, foram instalados Apache, PHP e o driver MariaDB para PHP. As saídas e o conteúdo do script estão documentados na [seção 4.1 do relatório da Aula 11](Aula_11.md#41-configuração-do-mariadb-na-vm-bd).

O site foi enviado da VM `bd` para o `www` por SFTP com a conta LDAP `matheus.nascimento`. O *virtual host* `www.grupo2.bsi-26-2.maceio.lab` publica somente a pasta `public/`; a configuração da aplicação fica em `app/config.php`, fora da área pública. O caminho `/admin` usa autenticação LDAP e exige associação ao grupo `lsor-g2`.

### 4.5. SFTP restrito

No `www`, foi aplicada ao grupo `sftpusers` uma regra `Match Group` no SSH, com `ChrootDirectory` em `/srv/sftp/%u` e `ForceCommand internal-sftp`. Para `novato`, a raiz do *chroot* pertence a `root` e a subpasta `arquivos` permite o envio de arquivos. A configuração do SSH foi validada antes da reinicialização do serviço.

---

## 5. Testes e evidências

As capturas abaixo foram reaproveitadas das práticas das Aulas 09, 10 e 11 e agrupadas por serviço. Os testes que ainda precisam de comprovação integrada estão listados na seção 6.

### 5.1. Preparação das VMs e endereçamento — Aula 09

#### Hostnames e `/etc/hosts`

![Hostname do gateway](imagens/aula9/hostname-gw.png)  
*Figura 5.1.1: Hostname do `gw`.*

![/etc/hosts do gateway](imagens/aula9/etc_hosts_gw.png)  
*Figura 5.1.2: `/etc/hosts` do `gw`.*

![Hostname do ns1](imagens/aula9/hostname-ns1.png)  
*Figura 5.1.3: Hostname do `ns1`.*

![/etc/hosts do ns1](imagens/aula9/etc_hosts_ns1.png)  
*Figura 5.1.4: `/etc/hosts` do `ns1`.*

![Hostname do ns2](imagens/aula9/hostname-ns2.png)  
*Figura 5.1.5: Hostname do `ns2`.*

![/etc/hosts do ns2](imagens/aula9/etc_hosts_ns2.png)  
*Figura 5.1.6: `/etc/hosts` do `ns2`.*

![Hostname do www](imagens/aula9/hostname-www.png)  
*Figura 5.1.7: Hostname do `www`.*

![/etc/hosts do www](imagens/aula9/etc_hosts_www.png)  
*Figura 5.1.8: `/etc/hosts` do `www`.*

![Hostname do bd](imagens/aula9/hostname-db.png)  
*Figura 5.1.9: Hostname do `bd`.*

![/etc/hosts do bd](imagens/aula9/etc_hosts_bd.png)  
*Figura 5.1.10: `/etc/hosts` do `bd`.*

![Hostname do servidor de arquivos](imagens/aula9/hostname-arquivos.png)  
*Figura 5.1.11: Hostname do servidor `arquivos`.*

![/etc/hosts do servidor de arquivos](imagens/aula9/etc_hosts_arquivos.png)  
*Figura 5.1.12: `/etc/hosts` do servidor `arquivos`.*

![Hostname do ldap](imagens/aula9/hostname-ldap.png)  
*Figura 5.1.13: Hostname do `ldap`.*

![/etc/hosts do ldap](imagens/aula9/etc_hosts_ldap.png)  
*Figura 5.1.14: `/etc/hosts` do `ldap`.*

#### Netplan

![Netplan do gateway](imagens/aula9/netplan_gw.png)  
*Figura 5.1.15: Configuração de rede do `gw`.*

![Netplan do ns1](imagens/aula9/netplan_ns1.png)  
*Figura 5.1.16: Configuração de rede do `ns1`.*

![Netplan do ns2](imagens/aula9/netplan_ns2.png)  
*Figura 5.1.17: Configuração de rede do `ns2`.*

![Netplan do www](imagens/aula9/netplan_www.png)  
*Figura 5.1.18: Configuração de rede do `www`.*

![Netplan do bd](imagens/aula9/netplan_bd.png)  
*Figura 5.1.19: Configuração de rede do `bd`.*

![Netplan do servidor de arquivos](imagens/aula9/netplan_arquivos.png)  
*Figura 5.1.20: Configuração de rede do servidor `arquivos`.*

![Netplan do ldap](imagens/aula9/netplan_ldap.png)  
*Figura 5.1.21: Configuração de rede do `ldap`.*

### 5.2. DNS BIND9 — configuração e validação

![Opções globais do BIND9](imagens/aula9/arquivo_named.conf.options_ns1.png)  
*Figura 5.2.1: Opções globais do BIND9 no primário.*

![Zonas do BIND9](imagens/aula9/arquivo_named.conf.local_ns1.png)  
*Figura 5.2.2: Declarações das zonas no `ns1`.*

![Zona direta](imagens/aula9/arquivo_db.grupo2.png)  
*Figura 5.2.3: Arquivo da zona direta do Grupo 2.*

![Zona reversa](imagens/aula9/arquivo_db.192.168.26.png)  
*Figura 5.2.4: Arquivo da zona reversa.*

![Validação e inicialização do BIND9](imagens/aula9/validacao_inicializacao_named.png)  
*Figura 5.2.5: Validação da configuração e inicialização do serviço `named`.*

### 5.3. DNS — resolução, redundância e atualização das zonas

![Consulta direta no ns1](imagens/aula9/comando_dig_para_www_no_ns1.png)  
*Figura 5.3.1: Consulta direta do nome `www` no servidor primário.*

![Consulta direta no ns2](imagens/aula9/comando_dig_short_www_no_ns2.png)  
*Figura 5.3.2: Consulta ao servidor secundário.*

![Resposta autoritativa consultada do ldap](imagens/aula9/comando_dig_do_ldap_para_www_aparecendo_flags.png)  
*Figura 5.3.3: Consulta com a flag autoritativa `aa`.*

![Resolução por nome curto](imagens/aula9/comando_dig_short_ldap.png)  
*Figura 5.3.4: Resolução do nome curto `ldap`.*

![Consulta reversa de ldap](imagens/aula9/coamndo_dig_pesquisa_reversa_ldap.png)  
*Figura 5.3.5: Resolução reversa do endereço do `ldap`.*

![Sincronismo SOA](imagens/aula9/comando_dig_soa_resposta_identica_ns1_ns2.png)  
*Figura 5.3.6: Serial SOA correspondente entre `ns1` e `ns2`.*

![Failover do DNS](imagens/aula9/comando_dig_com_named_do_ns1_desativado.png)  
*Figura 5.3.7: Consulta DNS durante a parada do `named` no primário.*

![Consulta externa via encaminhadores](imagens/aula9/comando_dig_para_google_retornando_ip_externo.png)  
*Figura 5.3.8: Resolução de domínio externo por encaminhamento.*

![Inclusão do registro de teste](imagens/aula9/adicionando_linha_teste_db.grupo2.png)  
*Figura 5.3.9: Alteração da zona direta e do serial SOA.*

![Recarga da zona](imagens/aula9/teste_db_grupo_2_reiniciando_rndc.png)  
*Figura 5.3.10: Validação e recarga da zona com `rndc`.*

![Transferência da zona para ns2](imagens/aula9/teste_db_grupo_2_journal_ctl.png)  
*Figura 5.3.11: Log de notificação e transferência de zona no servidor secundário.*

![Consulta do registro de teste](imagens/aula9/teste_db_grupo_2_dig_ldap_retornando_40.png)  
*Figura 5.3.12: Consulta do registro temporário diretamente no `ns2`.*

![Remoção do registro de teste](imagens/aula9/finalizacao_teste_db_novo_serial.png)  
*Figura 5.3.13: Remoção do registro temporário e incremento final do serial.*

#### Conectividade e consultas entre VMs

![Ping do bd para o gateway](imagens/aula9/ping_c_db_gw.png)  
*Figura 5.3.14: Conectividade por nome curto de `bd` para `gw`.*

![Ping do www para ns1](imagens/aula9/ping_c_www_ns1.png)  
*Figura 5.3.15: Conectividade de `www` para `ns1`.*

![Ping do ldap para ns2](imagens/aula9/ping_c_ldap_ns2.png)  
*Figura 5.3.16: Conectividade de `ldap` para `ns2`.*

![Ping do servidor de arquivos para ldap](imagens/aula9/ping_c_arquivos_ldap.png)  
*Figura 5.3.17: Conectividade do servidor `arquivos` para `ldap`.*

![Consulta de bd para gateway](imagens/aula9/dig_db_gw.png)  
*Figura 5.3.18: Consulta DNS de `bd` para `gw`.*

![Consulta de arquivos para ns1](imagens/aula9/dig_arquivos_ns1.png)  
*Figura 5.3.19: Consulta DNS de `arquivos` para `ns1`.*

![Consulta de ldap para ns2](imagens/aula9/dig_ldap_ns2.png)  
*Figura 5.3.20: Consulta DNS de `ldap` para `ns2`.*

![Consulta de ns2 para www](imagens/aula9/dig_ns2_www.png)  
*Figura 5.3.21: Consulta DNS de `ns2` para `www`.*

![Consulta de arquivos para bd](imagens/aula9/dig_arquivos_bd.png)  
*Figura 5.3.22: Consulta DNS de `arquivos` para `bd`.*

![Consulta de ns1 para arquivos](imagens/aula9/dig_ns1_arquivos.png)  
*Figura 5.3.23: Consulta DNS de `ns1` para `arquivos`.*

![Consulta de ns1 para ldap](imagens/aula9/dig_ns1_ldap.png)  
*Figura 5.3.24: Consulta DNS de `ns1` para `ldap`.*

![Reversa de www para gateway](imagens/aula9/dig_reverso_www_gw.png)  
*Figura 5.3.25: Consulta reversa do endereço do gateway.*

![Reversa de bd para ns1](imagens/aula9/dig_reverso_bd_ns1.png)  
*Figura 5.3.26: Consulta reversa do endereço do `ns1`.*

![Reversa de ldap para ns2](imagens/aula9/dig_short_ldap_ns2.png)  
*Figura 5.3.27: Consulta reversa do endereço do `ns2`.*

![Reversa de ns1 para ldap](imagens/aula9/dig_short_ns1_ldap.png)  
*Figura 5.3.28: Consulta reversa do endereço do `ldap`.*

### 5.4. OpenLDAP e login unificado — Aula 10

![Configuração inicial do OpenLDAP](imagens/aula10/pergunta1_reconfiguracao_ldap.png)  
*Figura 5.4.1: Opção para configurar o serviço OpenLDAP.*

![Domínio da base LDAP](imagens/aula10/pergunta2_reconfiguracao_ldap.png)  
*Figura 5.4.2: Domínio DNS usado para a base do diretório.*

![Organização LDAP](imagens/aula10/pergunta3_reconfiguracao_ldap.png)  
*Figura 5.4.3: Nome da organização do diretório.*

![Definição da senha LDAP](imagens/aula10/pergunta4_reconfiguracao_ldap.png)  
*Figura 5.4.4: Definição da senha administrativa; o valor não é exposto.*

![Confirmação da senha LDAP](imagens/aula10/pergunta5_reconfiguracao_ldap.png)  
*Figura 5.4.5: Confirmação da senha administrativa.*

![Migração da base LDAP](imagens/aula10/pergunta6_reconfiguracao_ldap.png)  
*Figura 5.4.6: Migração da base anterior do diretório.*

![Resultado da configuração LDAP](imagens/aula10/saída_reconfiguracao_ldap.png)  
*Figura 5.4.7: Saída da configuração do diretório.*

![Inclusão de entradas no LDAP](imagens/aula10/comando_ldapadd.png)  
*Figura 5.4.8: Inclusão de usuários e grupos no diretório.*

![Consulta geral ao LDAP](imagens/aula10/consulta_ldapsearch_geral.png)  
*Figura 5.4.9: Consulta geral às entradas LDAP.*

![Consulta da conta Matheus](imagens/aula10/consulta_teste_conta_matheus.nascimento.png)  
*Figura 5.4.10: Consulta dos atributos da conta `matheus.nascimento`.*

![Consulta de contas POSIX](imagens/aula10/consulta1_ldapsearch_contas_posix.png)  
*Figura 5.4.11: Consulta dos usuários POSIX.*

![Consulta de membros do grupo LDAP](imagens/aula10/consulta2_ldapsearch_membros_grupo.png)  
*Figura 5.4.12: Membros do grupo `lsor-g2`.*

![Autenticação e listagem LDAP](imagens/aula10/saida_lista_ldap_e_ldapwhoami.png)   
*Figura 5.4.13: Listagem de contas e autenticação LDAP.*

![Autenticação LDAP de José Duda](imagens/aula10/consulta_usuario_jose_duda_ldapwhoami.png)  
*Figura 5.4.14: Autenticação de `jose.duda` por `ldapwhoami`.*

![Cadastro de usuário adicional](imagens/aula10/saida_cadastro_novo_usuario.png)  
*Figura 5.4.15: Saída do cadastro de uma conta adicional.*

![LDIF de alteração do grupo](imagens/aula10/conteudo_arquivo_adicionar_membro_cicrano.png)  
*Figura 5.4.16: LDIF para adicionar um membro ao grupo.*

![Resultado de ldapmodify](imagens/aula10/saida_ldapmodify_usuario_cicrano.png)  
*Figura 5.4.17: Alteração de membro do grupo por `ldapmodify`.*

![Consulta da conta adicional](imagens/aula10/consulta_ldapsearch_exibindo_usuario_cicrano.png)  
*Figura 5.4.18: Consulta que confirma a conta adicional.*

![Remoção de conta local](imagens/aula10/remocao_usuario_local.png)  
*Figura 5.4.19: Remoção de contas locais dos integrantes.*

![Verificação de contas no gateway](imagens/aula10/saida_remocao_usuarios_locais_gw.png)  
*Figura 5.4.20: Verificação das contas remanescentes no `gw`.*

#### SSSD, SSH e permissões

![Configuração do SSSD no www](imagens/aula10/conteudo_arquivo_sssd.conf_vm_www.png)  
*Figura 5.4.19: Configuração `sssd.conf` no servidor web.*

![Reinicialização do SSSD](imagens/aula10/comandos_reinicializacao_sssd.png)  
*Figura 5.4.20: Reinicialização do SSSD após configuração.*

![Regra sudo do grupo LDAP](imagens/aula10/comando_mudanca_permissao_lsor-g2.png)  
*Figura 5.4.21: Regra de `sudo` para `lsor-g2`.*

![Autenticação por senha no SSH](imagens/aula10/comando_ativacao_autenticacao_por_senha.png)  
*Figura 5.4.22: Habilitação e validação da autenticação por senha no SSH.*

![Verificações SSSD no ns1](imagens/aula10/prints_exigencias_vm_ns1.png)  
*Figura 5.4.23: Verificações de identidade no `ns1`.*

![Verificações SSSD no www](imagens/aula10/prints_exigencias_vm_www.png)  
*Figura 5.4.24: Verificações de identidade no `www`.*

![Verificações SSSD no servidor de arquivos](imagens/aula10/prints_exigencias_vm_arquivos.png)  
*Figura 5.4.25: SSSD, regra de `sudo` e consultas no servidor `arquivos`.*

![Login SSH no www](imagens/aula10/acesso_ssh_vm_www_usuario_matheus.png)  
*Figura 5.4.26: Login LDAP de `matheus.nascimento` no `www`.*

![Login SSH no bd](imagens/aula10/acesso_vm_bd_usuario_jose_duda.png)  
*Figura 5.4.27: Login LDAP de `jose.duda` no `bd`.*

![Restrição de shell para novato](imagens/aula10/tentativa_login_usuario_novato_negado.png)  
*Figura 5.4.28: A conta `novato` não recebe uma sessão interativa.*

![Alteração de senha LDAP](imagens/aula10/print_exigencia_troca_de_senha_ldap.png)  
*Figura 5.4.29: Alteração de senha com `ldappasswd`; a senha não é exibida.*

![Login no www após troca de senha](imagens/aula10/acesso_ssh_apos_mudanca_de_senha.png)  
*Figura 5.4.30: Teste de autenticação no `www` após a troca de senha.*

![Login no arquivos após troca de senha](imagens/aula10/acesso_ssh_apos_mudanca_de_senha_2.png)  
*Figura 5.4.31: Teste de autenticação no `arquivos` com a senha atualizada.*

![Verificação de sessão e sudo](imagens/aula10/deslogando_da_vm.png)  
*Figura 5.4.32: Verificação de identidade e permissões de `sudo`.*

### 5.5. Samba — configuração e testes

![Criação da conta local visitante](imagens/aula10/criacao_de_usuario_visitante_para_samba_sem_login_unificado.png)  
*Figura 5.5.1: Conta local `visitante` e diretório inicial.*

![Cadastro de visitante no Samba](imagens/aula10/adicao_de_usuario_visitante_no_samba_sem_login_unificado.png)  
*Figura 5.5.2: Inclusão da conta no banco de senhas do Samba.*

![smb.conf sem login unificado](imagens/aula10/conteudo_arquivo_smb.conf_sem_login_unificado.png)  
*Figura 5.5.3: Configuração inicial do compartilhamento local.*

![Validação inicial do Samba](imagens/aula10/comando_testparm_sem_erros_sem_login_unificado.png)  
*Figura 5.5.4: Validação de sintaxe com `testparm`.* 

![Teste do Samba com visitante](imagens/aula10/teste_samba_vm_bd_sem_login_unificado.png)  
*Figura 5.5.5: Acesso ao compartilhamento local e teste da conta `visitante`.*

![Criação das pastas Samba do projeto](imagens/aula10/criacao_pastas_login_unificado.png)  
*Figura 5.5.6: Criação e permissões das pastas de compartilhamento.*

![smb.conf com login unificado](imagens/aula10/arquivo_smb.conf_login_unificado.png)  
*Figura 5.5.7: Compartilhamentos finais `publico` e `grupo2`.*

![Cadastro de contas no Samba e testparm](imagens/aula10/cadastro_integrantes_smb_e_testparm.png)  
*Figura 5.5.8: Cadastro das contas dos integrantes e validação da configuração.*

![Testes Samba com login unificado](imagens/aula10/testes_vm_bd_samba_login_unificado.png)  
*Figura 5.5.9: Evidência dos testes do Samba com as contas do projeto.*

### 5.6. MariaDB, aplicação web, LDAP e SFTP — Aula 11

![bind-address do MariaDB](imagens/aula11/conteudo_arquivo_50-cnf.png)  
*Figura 5.6.1: Endereço de escuta do MariaDB no `bd`.*

![Conexão do www ao MariaDB](imagens/aula11/teste_de_rede_ate_o_banco.png)  
*Figura 5.6.2: Consulta ao banco a partir do servidor web.*

![Usuário siteapp e porta MariaDB](imagens/aula11/saida_consulta_mysqluser.png)  
*Figura 5.6.3: MariaDB escutando na rede e usuário `siteapp` associado ao IP do `www`.*

![Envio do site por SFTP](imagens/aula11/movendo_arquivos_via_sftp.png)  
*Figura 5.6.4: Envio do site e do arquivo do *virtual host* ao `www`.*

![Configuração da aplicação](imagens/aula11/arquivos_config.php.png)  
*Figura 5.6.5: `config.php`; o valor da senha está oculto.*

![Permissões da aplicação](imagens/aula11/configuracao_do_config.php_e_mudanca_de_permissao.png)  
*Figura 5.6.6: Configuração da aplicação e permissões dos arquivos.*

![Configuração do virtual host](imagens/aula11/saida_virtual_host.png)  
*Figura 5.6.7: *Virtual host* e autenticação LDAP da área `/admin`.*

![Virtual host ativo](imagens/aula11/saida_comando_apache2ctl-s.png)  
*Figura 5.6.8: Saída de `apache2ctl -S`.*

![Testes HTTP da aplicação](imagens/aula11/testes_da_aplicacao.png)  
*Figura 5.6.9: Resposta da aplicação, autenticação LDAP em `/admin` e tentativa não autorizada.*

![Dados cadastrados no MariaDB](imagens/aula11/consulta_banco_mariadb_aluno.png)  
*Figura 5.6.10: Consulta às tabelas de integrantes e máquinas no banco.*

![Configuração do SFTP restrito](imagens/aula11/conteudo_arquivo_sshd_config.png)  
*Figura 5.6.11: Regra `Match Group sftpusers` no SSH.*

![Permissões do chroot de novato](imagens/aula11/comandos_alteracao_permissao_novato_sshd.png)  
*Figura 5.6.12: Criação da pasta restrita e validação/reinicialização do SSH.*

![Teste SFTP de novato](imagens/aula11/teste_vm_notavo_sftp.png)  
*Figura 5.6.13: Conexão SFTP e bloqueio de sessão SSH interativa para `novato`.*

![Teste SFTP e confinamento de novato](imagens/aula11/teste-sftp-novato.png)

*Figura 5.6.14: A partir do `bd`, sessão SFTP iniciada na raiz confinada, listagem de `arquivos`, envio de arquivo e tentativa de acesso a `/etc`.*

![Arquivo enviado por novato no www](imagens/aula11/arquivo_novato_em_www.png)

*Figura 5.6.15: Confirmação no `www` do arquivo recebido em `/srv/sftp/novato/arquivos`, com proprietário `novato` e grupo `sftpusers`.*

---

## 6. Problemas e soluções

1. **Conflito de rota padrão ao configurar o Netplan.**  
   Na etapa de desenvolvimento, a interface de gerenciamento usava DHCP e já fornecia uma rota padrão. Foi mantida a configuração de endereço e DNS na interface LAN, sem adicionar uma segunda rota padrão, para preservar a conexão SSH.

2. **Resolução de nome curto com `dig`.**  
   `dig +short ldap` não aplicava o sufixo de busca do sistema. Foi usada a forma `dig +search +short ldap` ou uma consulta pelo FQDN.

3. **Contas locais com o mesmo login das contas LDAP.**  
   Contas locais podiam prevalecer sobre a identidade fornecida pelo SSSD. Foram removidas as contas locais dos integrantes, mantendo `administrador` como conta de contingência.

4. **Comando SFTP agrupado como uma única instrução na captura inicial.**
   Na captura inicial, `ls; cd /etc` foi interpretado como comando inválido pelo cliente SFTP. A verificação posterior executou os comandos separadamente, mostrou a raiz confinada, permitiu o envio para `arquivos` e confirmou no `www` o arquivo dentro de `/srv/sftp/novato`. A tentativa de acessar `/etc` retornou que o caminho não existe no ambiente restrito.

5. **Conexão MariaDB de uma origem diferente do `www` não comprovada.**  
   A aplicação consultou o banco a partir do `www`, mas a tentativa a partir de `bd` terminou com `Can't connect to server on 'bd' (115)`, e não com uma resposta de autorização negada. É necessário verificar a rede/firewall e repetir o teste de outra origem antes de concluir que o controle por IP foi validado.

6. **Ambiente com versões do Ubuntu divergentes nos registros.**  
   O relatório DNS indica Ubuntu 22.04 LTS, enquanto capturas posteriores mostram Ubuntu 26.04.1 LTS. A versão efetiva de cada VM deve ser confirmada e registrada na apresentação.

> **Segurança:** as capturas e arquivos publicados não devem expor senhas, hashes LDAP, credenciais MariaDB ou o conteúdo secreto de `config.php`. A autenticação LDAP sem TLS usada no laboratório deve ser substituída por TLS em ambiente de produção.

---

## 7. Conclusão

As práticas integraram os serviços principais da rede do Grupo 2: o BIND9 forneceu resolução direta e reversa com redundância; o OpenLDAP e o SSSD centralizaram identidades e login; o Samba ofereceu compartilhamentos associados ao grupo LDAP; e a aplicação web em duas camadas conectou Apache/PHP ao MariaDB, com a área administrativa protegida pelo LDAP. Também foram configurados o envio do site por SFTP e o confinamento de `novato` ao SFTP.

As evidências existentes confirmam várias etapas de configuração e testes por serviço. Antes da apresentação, ainda é importante registrar os testes integrados pendentes indicados abaixo, em especial os executados a partir da VM `cliente`, a gravação no Samba e o confinamento efetivo de `novato`.

### Capturas adicionais recomendadas

1. **Gateway e DNS a partir de `cliente`:** uma captura de `ping -c 2 1.1.1.1`, consultas `dig` direta e reversa, comparação do SOA entre `ns1` e `ns2` e resposta do `ns2` com o serviço do `ns1` parado.
2. **LDAP e login a partir de `cliente`:** `ldapsearch` e acesso do mesmo integrante a `www`, `bd` e `arquivos`, mostrando `id` e `sudo -l`; incluir a repetição do login após `ldappasswd`, se essa evidência integrada não estiver disponível.
3. **Samba final:** no mesmo registro, mostrar convidado lendo `publico`, integrante gravando em `grupo2`, `novato` recebendo acesso negado e `ls -l` confirmando dono e grupo do arquivo gravado.
4. **Cadastro pela aplicação:** mostrar o envio do formulário em `/admin` e, em seguida, a consulta SQL que confirma o novo registro no MariaDB.
5. **SFTP restrito:** entrar em SFTP como `novato`, listar a pasta permitida, tentar navegar para `/etc` e mostrar que o terminal SSH não é disponibilizado.
6. **Restrição de origem do MariaDB:** repetir de uma VM que não seja `www` o teste de conexão de `siteapp`. Primeiro diagnosticar o erro de transporte atual; registrar uma recusa de autorização do servidor para comprovar o limite por IP.

---

## Referências

* [Relatório da Aula 09 — DNS BIND9](Aula_9.md)
* [Relatório da Aula 10 — OpenLDAP, SSSD e Samba](Aula_10.md)
* [Relatório da Aula 11 — Aplicação web, MariaDB e SFTP](Aula_11.md)
