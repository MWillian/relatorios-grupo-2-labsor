[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 8. Gateway](08-gateway-nat-encaminhamento.md) · **9. Testes integrados**

---

# 9. Testes integrados e situação das evidências

O enunciado do projeto exige que os **14 testes** abaixo sejam executados **ao vivo na apresentação** e registrados com **comando e saída**. Este módulo reúne os 14 testes num só lugar, indica **onde está a explicação** de cada um e a **situação da evidência**.

**Legenda:** ✅ evidência existente nas capturas do grupo · 🟡 existe, mas foi feita em outra VM (conferir se precisa repetir a partir do cliente de testes) · 📸 evidência ainda a produzir.

| # | Serviço | Comando | Resultado esperado | Explicação | Situação |
|:--:|:--|:--|:--|:--|:--:|
| 1 | Gateway | `ping -c 2 1.1.1.1` | Saída para a internet pelo NAT do `gw` | [8.3](08-gateway-nat-encaminhamento.md#prova-de-que-a-saída-para-a-internet-funciona-pelo-gw) | ✅ (feito em todas as VMs internas e no `gw`) |
| 2 | DNS | `dig www.grupo2.bsi-26-2.maceio.lab` | IP `192.168.26.36`, com a flag `aa` | [2.5.2](02-dns-bind9.md#252-flag-aa-consultando-de-outra-vm) | 🟡 (feito do `ldap`) |
| 3 | DNS | `dig -x 192.168.26.39 +short` | `ldap.grupo2.bsi-26-2.maceio.lab.` | [2.5.4](02-dns-bind9.md#254-consulta-reversa) | ✅ |
| 4 | DNS | `dig @192.168.26.34 ... SOA +short` e o mesmo com `@192.168.26.35` | Mesmo serial nos dois servidores | [2.5.5](02-dns-bind9.md#255-serial-do-soa-igual-nos-dois-servidores) | ✅ |
| 5 | DNS | Parar o `named` do `ns1` e repetir o teste 2 | O `ns2` responde sozinho | [2.5.6](02-dns-bind9.md#256-falha-do-primário-failover) | ✅ |
| 6 | LDAP | `ldapsearch -x -LLL -H ldap://ldap -b dc=grupo2,... uid` | Integrantes e `novato` listados | [3.4](03-ldap.md#34-carregar-o-ldif-e-consultar) | ✅ |
| 7 | Login | `ssh <integrante>@www`, `@bd`, `@arquivos`, com `id` e `sudo -l` | Mesma senha nas três; grupo `lsor-g2`; `sudo` liberado | [4.5](04-login-unificado-sssd.md#45-testes-do-login-unificado) | 🟡 (`www` e `bd` com integrantes diferentes; falta `sudo -l`) |
| 8 | Login | Trocar a senha com `ldappasswd` e repetir o teste 7 | A senha nova vale em todas as VMs | [4.5.5](04-login-unificado-sssd.md#455-troca-de-senha-centralizada) | ✅ |
| 9 | Samba | `smbclient //arquivos/publico -N -c ls` e `smbclient //arquivos/grupo2 -U <integrante> -c 'put ...'` | Convidado lê o `publico`; integrante grava no `grupo2`; `novato` negado | [5.5](05-samba.md#55-testes-da-etapa-2--o-que-cada-conta-pode-e-não-pode) | ✅ / 📸 Explorador do Windows |
| 10 | Samba | `ssh <integrante>@arquivos 'ls -l /srv/arquivos/grupo2'` | Arquivo do teste 9 do integrante e do grupo `lsor-g2` | [5.5](05-samba.md#55-testes-da-etapa-2--o-que-cada-conta-pode-e-não-pode) | ✅ |
| 11 | Web | `curl -s http://www.grupo2.../` | "Conectado ao MariaDB … em bd…" | [6.5.1](06-banco-de-dados-e-web.md#651-pelo-terminal-curl) | ✅ |
| 12 | Web | `curl ... /admin/` sem e com `-u` | `401` sem senha; `200` com integrante; `401` com `novato` | [6.5.1](06-banco-de-dados-e-web.md#651-pelo-terminal-curl) | ✅ |
| 13 | Web | `lynx`/navegador em `/admin/` para cadastrar um registro, e `SELECT` no `bd` | Registro gravado no banco | [6.5.3](06-banco-de-dados-e-web.md#653-cadastro-pela-aplicação) | 📸 |
| 14 | SFTP | `sftp novato@www` e depois `ssh novato@www` | SFTP só na pasta `arquivos`; SSH recusado | [7.3](07-sftp-restrito.md#73-testes) | ✅ |

### Evidências adicionais pedidas pelo professor

| Item | Onde fica no tutorial | Situação |
|:--|:--|:--:|
| Acesso ao site pelo **navegador no host** | [6.5.2](06-banco-de-dados-e-web.md#652-pelo-navegador-no-computador-do-aluno-host) | 📸 |
| Acesso ao Samba pelo **Explorador de Arquivos do Windows** | [5.5.1](05-samba.md#551-teste-pelo-explorador-de-arquivos-do-windows) | 📸 |
| **Estrutura do banco de dados** (`DESCRIBE`) | [6.2.4](06-banco-de-dados-e-web.md#624-estrutura-do-banco-de-dados) | ✅ |
| **Remoção de usuário** no LDAP | [3.5.2](03-ldap.md#352-remover-um-usuário) | 📸 |
| **Encaminhamento de portas**: regras do `iptables` | [8.2](08-gateway-nat-encaminhamento.md#82-configuração-no-gw) | ✅ |
| **Encaminhamento de portas**: testes pelo computador do aluno | [8.5](08-gateway-nat-encaminhamento.md#85-testes-de-encaminhamento-de-portas-do-computador-do-aluno-pela-vpn) | 📸 |
| **Netplan após a modificação** (rota pelo `gw`) | [8.3](08-gateway-nat-encaminhamento.md#83-modificações-no-netplan-das-vms) | ✅ |
| Consulta externa direta ao `ns1` (`ifal.edu.br`) | [2.5.7](02-dns-bind9.md#257-resolução-de-nomes-externos-encaminhamento-para-o-laboratório) | ✅ |

> **Como registrar cada teste.** Para cada captura, anexar: (1) o **comando** completo, (2) a **saída**, e (3) uma frase dizendo **o que a saída prova**. Quando um comando devolver muita informação, rodar com filtro (`grep`, `+short`, `-o`) para a captura mostrar só o que importa.

---

[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 8. Gateway](08-gateway-nat-encaminhamento.md)
