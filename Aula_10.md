# Relatório Técnico — Aula 10: OpenLDAP, Login Unificado com SSSD e Samba

## 1. Identificação

* **Título da Prática:** Implantação de diretório OpenLDAP, autenticação unificada com SSSD e integração com Samba
* **Disciplina:** Laboratório de Sistemas Operacionais e Redes (LSOR) — BSI, IFAL Campus Maceió
* **Professor:** Me. Alaelson de Castro Jatobá Neto
* **Turma:** `bsi-26-2` (2026.2)
* **Grupo:** Grupo 2
* **Data:** 18/11/2026
* **Integrantes (Nome completo / Usuário / Matrícula):**  
  * Matheus Nascimento (`matheus.nascimento`). Matrícula: 2023002369;
  * José Duda (`jose.duda`). Matrícula: 2023002289;
  * Daniel Costa (`daniel.costa`). Matrícula: 2023000622;
  * Mateus Santos (`mateus.santos`). Matrícula: 2023002055.
  * Administrador (`administrador` — Conta de manutenção)

---

## 2. Objetivo

Implantar um diretório central de usuários e grupos com OpenLDAP na VM `ldap`, configurar autenticação e consulta de identidades nas máquinas do grupo por meio do SSSD e validar o acesso remoto via SSH. Em seguida, configurar o Samba na VM `arquivos`, comparando um compartilhamento com usuário local com os compartilhamentos que utilizam as contas e grupos do LDAP.

---

## 3. Ambiente

* **Infraestrutura:** VMs do Grupo 2 no ambiente virtualizado usado nas aulas anteriores.
* **Sistema operacional observado nas capturas:** Ubuntu Server 26.04.1 LTS.
* **Domínio DNS:** `grupo2.bsi-26-2.maceio.lab`
* **Base LDAP:** `dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab`
* **Rede privada:** `192.168.26.32/28`
* **Servidores e endereços relevantes:**

| VM | Endereço LAN | Função na prática |
|:--|:--|:--|
| `ns1` | `192.168.26.34` | DNS primário e host usado nas verificações de identidade |
| `www` | `192.168.26.36` | Cliente SSSD e destino de testes SSH |
| `bd` | `192.168.26.37` | Cliente usado nos testes de acesso ao Samba |
| `arquivos` | `192.168.26.38` | Cliente SSSD e servidor Samba |
| `ldap` | `192.168.26.39` | Servidor OpenLDAP |

O grupo LDAP de integrantes é `lsor-g2` (GID `10000`). O servidor Samba publica os compartilhamentos `publico` e `grupo2`; o usuário de teste `novato` usa shell sem acesso interativo.

---

## 4. Procedimento

### 4.1. Instalação e configuração inicial do OpenLDAP

Na VM `ldap`, foram instalados `slapd` e `ldap-utils` e executado o assistente de configuração. As respostas aplicadas foram: não omitir a configuração do OpenLDAP, usar o domínio DNS `grupo2.bsi-26-2.maceio.lab`, informar a organização `LSOR Grupo 2`, definir uma senha administrativa e mover a base de dados anterior. A senha não é registrada neste relatório.

![Omitir configuração inicial do OpenLDAP](imagens/aula10/pergunta1_reconfiguracao_ldap.png)

*Figura 4.1.1: Seleção para não omitir a configuração do servidor OpenLDAP.*

![Domínio DNS do diretório](imagens/aula10/pergunta2_reconfiguracao_ldap.png)

*Figura 4.1.2: Domínio do Grupo 2 informado no assistente do `slapd`.*

![Nome da organização LDAP](imagens/aula10/pergunta3_reconfiguracao_ldap.png)

*Figura 4.1.3: Organização `LSOR Grupo 2` definida para o diretório.*

![Definição da senha administrativa](imagens/aula10/pergunta4_reconfiguracao_ldap.png)

*Figura 4.1.4: Definição da senha administrativa do diretório; o valor não é exposto.*

![Confirmação da senha administrativa](imagens/aula10/pergunta5_reconfiguracao_ldap.png)

*Figura 4.1.5: Confirmação da senha administrativa.*

![Migração da base anterior](imagens/aula10/pergunta6_reconfiguracao_ldap.png)

*Figura 4.1.6: Seleção para mover a base de dados anterior.*

Após a configuração, foi conferida a árvore do diretório e a autenticação administrativa local.

![Base LDAP configurada](imagens/aula10/saída_reconfiguracao_ldap.png)

*Figura 4.1.7: Saída de consulta que confirma a base LDAP do Grupo 2.*

### 4.2. Criação e consulta de grupos e usuários

Foram criadas as unidades organizacionais `ou=usuarios` e `ou=grupos`, o grupo `lsor-g2` para os integrantes e as contas POSIX usadas no projeto. Também foi criado o grupo `sftpusers` e a conta de teste `novato`. As senhas foram armazenadas no LDAP como hashes; os valores secretos não são incluídos no relatório.

Conteúdo de `grupo2.ldif` com todas as linhas `userPassword` omitidas:

```ldif
dn: ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
objectClass: organizationalUnit
ou: usuarios

dn: ou=grupos,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
objectClass: organizationalUnit
ou: grupos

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

dn: uid=jose.duda,ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
uid: jose.duda
cn: Jose Duda
sn: Duda
mail: jose.duda@grupo2.bsi-26-2.maceio.lab
uidNumber: 10002
gidNumber: 10000
homeDirectory: /home/jose.duda
loginShell: /bin/bash

dn: uid=mateus.santos,ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
uid: mateus.santos
cn: Mateus Santos
sn: Santos
mail: mateus.santos@grupo2.bsi-26-2.maceio.lab
uidNumber: 10003
gidNumber: 10000
homeDirectory: /home/mateus.santos
loginShell: /bin/bash

dn: uid=daniel.costa,ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
uid: daniel.costa
cn: Daniel Costa
sn: Costa
mail: daniel.costa@grupo2.bsi-26-2.maceio.lab
uidNumber: 10004
gidNumber: 10000
homeDirectory: /home/daniel.costa
loginShell: /bin/bash

dn: uid=novato,ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
uid: novato
cn: Usuario Novato
sn: Novato
uidNumber: 10100
gidNumber: 10001
homeDirectory: /home/novato
loginShell: /usr/sbin/nologin
```

![Inclusão inicial das entradas LDAP](imagens/aula10/comando_ldapadd.png)

*Figura 4.2.1: Inclusão das entradas do grupo e dos usuários no diretório.*

![Consulta geral da árvore LDAP](imagens/aula10/consulta_ldapsearch_geral.png)

*Figura 4.2.2: Consulta geral das unidades organizacionais, grupos e contas cadastrados.*

![Consulta de contas POSIX](imagens/aula10/consulta1_ldapsearch_contas_posix.png)

*Figura 4.2.3: Consulta LDAP dos usuários POSIX e seus atributos de identificação.*

![Consulta dos membros do grupo](imagens/aula10/consulta2_ldapsearch_membros_grupo.png)

*Figura 4.2.4: Consulta dos membros cadastrados no grupo `lsor-g2`.*

![Listagem de usuários e autenticação LDAP](imagens/aula10/saida_lista_ldap_e_ldapwhoami.png)

*Figura 4.2.5: Listagem de contas e verificação de autenticação com `ldapwhoami`.*

Também foi demonstrada a inclusão posterior de uma conta e a alteração de membros do grupo por meio de um arquivo LDIF de modificação.

![Cadastro de usuário adicional](imagens/aula10/saida_cadastro_novo_usuario.png)

*Figura 4.2.6: Saída do cadastro de um usuário adicional no diretório.*

![Arquivo LDIF para adicionar membro](imagens/aula10/conteudo_arquivo_adicionar_membro_cicrano.png)

*Figura 4.2.7: Arquivo LDIF usado para adicionar `cicrano.souza` ao grupo.*

![Alteração de membro do grupo](imagens/aula10/saida_ldapmodify_usuario_cicrano.png)

*Figura 4.2.8: Resultado da operação `ldapmodify` para incluir o novo membro.*

![Verificação da conta adicional](imagens/aula10/consulta_ldapsearch_exibindo_usuario_cicrano.png)

*Figura 4.2.9: Consulta que confirma a presença da conta adicional no diretório.*

### 4.3. Remoção das contas locais dos integrantes

Para evitar que as contas locais ocultassem as identidades LDAP no NSS, foram removidas das VMs as contas locais dos integrantes, mantendo a conta `administrador` para manutenção e contingência.

![Remoção de conta local](imagens/aula10/remocao_usuario_local.png)

*Figura 4.3.1: Comando de remoção das contas locais dos integrantes.*

![Verificação de contas no gateway](imagens/aula10/saida_remocao_usuarios_locais_gw.png)

*Figura 4.3.2: Consulta no `gw` após a remoção; a conta local `administrador` permanece.*

### 4.4. Configuração do SSSD e do acesso SSH

Nas VMs clientes, o SSSD foi configurado para consultar o servidor LDAP pelo nome DNS do host `ldap` e usar a base do Grupo 2. A configuração também habilita o cache de credenciais e desativa o uso de StartTLS conforme a topologia isolada do laboratório. O arquivo `/etc/sssd/sssd.conf` recebeu permissão restrita, o serviço foi reiniciado e o `pam-auth-update` foi usado para habilitar a criação automática do diretório pessoal no primeiro login.

![Arquivo sssd.conf no www](imagens/aula10/conteudo_arquivo_sssd.conf_vm_www.png)

*Figura 4.4.1: Configuração do SSSD na VM `www`, apontando para o diretório do Grupo 2.*

![Reinicialização do SSSD](imagens/aula10/comandos_reinicializacao_sssd.png)

*Figura 4.4.2: Comandos de reinicialização do serviço após a configuração.*

Foi configurada a regra de `sudo` para o grupo LDAP `lsor-g2`, validada com `visudo -c`, e habilitada a autenticação por senha no SSH para permitir os testes de login remoto.

![Regra sudo para lsor-g2](imagens/aula10/comando_mudanca_permissao_lsor-g2.png)

*Figura 4.4.3: Criação e validação da regra de `sudo` para o grupo `lsor-g2`.*

![Autenticação por senha no SSH](imagens/aula10/comando_ativacao_autenticacao_por_senha.png)

*Figura 4.4.4: Habilitação da autenticação por senha e validação da configuração do SSH.*

As capturas seguintes registram a configuração e a consulta de identidades em três máquinas do grupo.

![Verificações SSSD no ns1](imagens/aula10/prints_exigencias_vm_ns1.png)

*Figura 4.4.5: Evidências do SSSD e das identidades LDAP na VM `ns1`.*

![Verificações SSSD no www](imagens/aula10/prints_exigencias_vm_www.png)

*Figura 4.4.6: Evidências do SSSD e das identidades LDAP na VM `www`.*

![Verificações SSSD no arquivos](imagens/aula10/prints_exigencias_vm_arquivos.png)

*Figura 4.4.7: Configuração do SSSD, regra de `sudo` e consultas de usuários na VM `arquivos`.*

### 4.5. Preparação do Samba no servidor de arquivos

Na primeira etapa, foi criada no `arquivos` a conta local `visitante`, sem shell interativo, e o compartilhamento local `/srv/arquivos/local`. A conta foi adicionada ao banco de senhas do Samba. A configuração foi validada com `testparm` antes da reinicialização do serviço.

![Criação do usuário visitante](imagens/aula10/criacao_de_usuario_visitante_para_samba_sem_login_unificado.png)

*Figura 4.5.1: Criação da conta local `visitante` e preparação do diretório do compartilhamento.*

![Cadastro de visitante no Samba](imagens/aula10/adicao_de_usuario_visitante_no_samba_sem_login_unificado.png)

*Figura 4.5.2: Inclusão da conta `visitante` no banco de usuários do Samba.*

![Configuração Samba sem login unificado](imagens/aula10/conteudo_arquivo_smb.conf_sem_login_unificado.png)

*Figura 4.5.3: Arquivo `smb.conf` da etapa inicial, com o compartilhamento local.*

![Validação da configuração sem login unificado](imagens/aula10/comando_testparm_sem_erros_sem_login_unificado.png)

*Figura 4.5.4: Saída de `testparm`, sem erros na configuração inicial.*

Na segunda etapa, foram criados os diretórios `publico` e `grupo2`, com permissões e grupo proprietário `lsor-g2`. O Samba foi configurado para permitir acesso de leitura pública ao compartilhamento `publico` e restringir o compartilhamento `grupo2` aos integrantes do grupo LDAP.

![Criação das pastas do projeto](imagens/aula10/criacao_pastas_login_unificado.png)

*Figura 4.5.5: Criação e definição das permissões dos diretórios do projeto.*

![Configuração Samba com login unificado](imagens/aula10/arquivo_smb.conf_login_unificado.png)

*Figura 4.5.6: Configuração dos compartilhamentos `publico` e `grupo2`.*

As contas dos integrantes e a conta de teste foram cadastradas no banco de senhas do Samba, e a configuração final foi verificada antes de reiniciar o serviço.

![Cadastro das contas e teste do Samba](imagens/aula10/cadastro_integrantes_smb_e_testparm.png)

*Figura 4.5.7: Cadastro das contas dos integrantes e validação da configuração final com `testparm`.*

![Saída de testparm e listagem de usuários Samba](imagens/aula10/testparm_e_pdbedit.png)

*Figura 4.5.8: Configuração efetiva verificada com `testparm -s` e contas cadastradas exibidas por `pdbedit -L`.*

---

## 5. Testes e evidências de funcionamento

### 5.1. Consulta e autenticação de contas no LDAP

As consultas com `ldapsearch` e `ldapwhoami` confirmaram a leitura das contas e a autenticação de usuários por meio do diretório.

![Consulta da conta Matheus](imagens/aula10/consulta_teste_conta_matheus.nascimento.png)

*Figura 5.1: Consulta da conta `matheus.nascimento` e de seus atributos no diretório.*

![Autenticação LDAP de José Duda](imagens/aula10/consulta_usuario_jose_duda_ldapwhoami.png)

*Figura 5.2: Autenticação de `jose.duda` com `ldapwhoami`.*

### 5.2. Login unificado por SSH

Os testes confirmaram que usuários do LDAP conseguem acessar diferentes máquinas com a mesma identidade, com criação do diretório pessoal no primeiro login. As verificações também demonstraram que o `sudo` é disponibilizado pelo grupo `lsor-g2`.

![Login de Matheus no www](imagens/aula10/acesso_ssh_vm_www_usuario_matheus.png)

*Figura 5.3: Login SSH de `matheus.nascimento` na VM `www`.*

![Login de José Duda no bd](imagens/aula10/acesso_vm_bd_usuario_jose_duda.png)

*Figura 5.4: Acesso SSH de `jose.duda` à VM `bd`, com criação do diretório pessoal.*

![Verificação de identidade e sudo](imagens/aula10/deslogando_da_vm.png)

*Figura 5.5: Verificação de UID, grupo LDAP e permissões de `sudo` durante a sessão SSH.*

### 5.3. Restrição da conta novato

A conta `novato` foi configurada com shell `/usr/sbin/nologin`. O teste confirma que a autenticação pode ocorrer, mas não é disponibilizada uma sessão interativa.

![Sessão interativa bloqueada para novato](imagens/aula10/tentativa_login_usuario_novato_negado.png)

*Figura 5.6: O acesso de `novato` é encerrado pelo shell sem login interativo, conforme esperado.*

### 5.4. Troca de senha centralizada

A senha da conta foi alterada no LDAP com `ldappasswd`; em seguida, o login com a nova senha foi testado nas VMs clientes.

![Alteração de senha LDAP](imagens/aula10/print_exigencia_troca_de_senha_ldap.png)

*Figura 5.7: Alteração da senha de `matheus.nascimento` no diretório LDAP.*

![Login no www após a troca de senha](imagens/aula10/acesso_ssh_apos_mudanca_de_senha.png)

*Figura 5.8: Teste de autenticação SSH no `www` após a alteração da senha.*

![Login no arquivos após a troca de senha](imagens/aula10/acesso_ssh_apos_mudanca_de_senha_2.png)

*Figura 5.9: Teste de autenticação SSH no `arquivos` com a senha do diretório.*

### 5.5. Teste dos compartilhamentos Samba

Na etapa sem login unificado, a conta `visitante` acessou o compartilhamento local e gravou um arquivo. A tentativa de consultar essa conta em outra VM confirmou que ela não existe fora do servidor `arquivos`.

![Teste Samba sem login unificado](imagens/aula10/teste_samba_vm_bd_sem_login_unificado.png)

*Figura 5.10: Acesso de `visitante` ao compartilhamento local e ausência dessa conta em outra VM.*

Na etapa integrada ao LDAP, os testes verificaram o acesso de leitura ao compartilhamento público, a gravação no compartilhamento do grupo e a restrição de acesso para uma conta fora do grupo autorizado.

![Validação final dos compartilhamentos Samba](imagens/aula10/testes_vm_bd_samba_login_unificado.png)

*Figura 5.11: Verificação dos compartilhamentos Samba com as permissões baseadas no grupo `lsor-g2`.*

Os testes também foram executados diretamente no servidor `arquivos`: o compartilhamento `publico` foi listado sem autenticação, o integrante `matheus.nascimento` acessou `grupo2` e a conta `novato`, que não pertence ao grupo autorizado, recebeu `NT_STATUS_ACCESS_DENIED`. Isso contrasta com a etapa inicial, em que `visitante` era uma conta local do servidor de arquivos e não uma identidade unificada disponível nas demais VMs.

![Testes smbclient no servidor de arquivos](imagens/aula10/testes_dmbclient_vm_arquivos.png)

*Figura 5.12: Listagem dos compartilhamentos e testes de acesso ao `publico` e ao `grupo2` com usuário autorizado e não autorizado.*

---

## 6. Problemas e soluções

1. **A conta local pode prevalecer sobre a identidade LDAP.**
   Contas locais com o mesmo nome são encontradas antes da fonte SSSD. Foram removidas as contas locais dos integrantes, mantendo `administrador` como conta de manutenção.

2. **O SSSD exige configuração e permissões corretas.**
   O arquivo `/etc/sssd/sssd.conf` deve ficar acessível apenas ao administrador (`chmod 600`). Depois de alterar a configuração, o serviço precisa ser reiniciado. Para este ambiente de laboratório sem TLS, também foi desativado o uso de StartTLS.

3. **A autenticação por senha no SSH pode estar desabilitada.**
   Foi habilitada por meio de um arquivo em `/etc/ssh/sshd_config.d/`, validando a sintaxe com `sshd -t` antes de reiniciar o serviço.

4. **A conta `novato` não abre um terminal interativo.**
   A mensagem de indisponibilidade da conta decorre do shell `/usr/sbin/nologin` e corresponde à restrição pretendida para esse usuário.

5. **As senhas do Samba são gerenciadas separadamente.**
   Mesmo com as contas do sistema vindas do LDAP, cada integrante precisa ser cadastrado no banco do Samba. A configuração foi validada com `testparm` e as contas pertinentes foram adicionadas antes dos testes.

> **Nota de segurança:** a configuração de laboratório permite autenticação LDAP sem TLS na rede interna. Essa opção não deve ser usada em produção; nesse cenário, deve-se configurar TLS.

---

## 7. Conclusão

A prática estabeleceu o OpenLDAP como fonte central de identidades para o Grupo 2, integrou a consulta de usuários e grupos às VMs por meio do SSSD e validou o login unificado e o uso de `sudo` via SSH. A comparação entre a conta local `visitante` e os compartilhamentos associados ao grupo `lsor-g2` demonstrou a diferença entre usuários locais e identidades centralizadas. Também foram testadas a troca de senha no LDAP e as permissões de acesso do Samba, incluindo a restrição prevista para `novato`.
