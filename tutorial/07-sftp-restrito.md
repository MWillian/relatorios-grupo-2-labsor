[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 6. Banco de dados e web](06-banco-de-dados-e-web.md) · **7. SFTP restrito** · [Próximo: 8. Gateway e encaminhamento de portas ➡](08-gateway-nat-encaminhamento.md)

---

# 7. SFTP restrito para o usuário `novato` (`www`)

## 7.1 Objetivo e conceitos

O `novato` (grupo `sftpusers`, shell `/usr/sbin/nologin`, [módulo 3](03-ldap.md#critérios-de-cada-usuário)) só deve **enviar arquivos** para uma pasta própria do `www`, **sem terminal** e **sem enxergar o resto do sistema**.

| Termo | Definição |
|:--|:--|
| **SFTP** | *SSH File Transfer Protocol*: transferência de arquivos **dentro do SSH** (porta 22), cifrada. Não é o mesmo que FTP. |
| `internal-sftp` | Servidor SFTP embutido no `sshd`; dispensa shell e arquivos extras dentro do *chroot*. |
| ***chroot*** (*change root*) | Faz o usuário enxergar uma pasta como se fosse a raiz `/` do sistema. Para o `novato`, `/srv/sftp/novato` vira `/`; `/etc` e `/home` simplesmente **não existem** para ele. |

Três opções do servidor SSH fazem o trabalho:

| Opção | Função |
|:--|:--|
| `Match Group sftpusers` | Aplica as linhas seguintes **só a quem é do grupo `sftpusers`** (que vem do LDAP, via SSSD) |
| `ChrootDirectory /srv/sftp/%u` | Prende o usuário à pasta; `%u` vira o login (`/srv/sftp/novato`) |
| `ForceCommand internal-sftp` | Qualquer conexão vira sessão SFTP; **pedir um terminal não funciona** |

---

## 7.2 Configuração no `www`

### Passo 1 — regra no SSH

**Arquivo:** `/etc/ssh/sshd_config` (no **final** do arquivo, porque o `Match` vale até o fim). **Trecho completo:** [Anexo E](../anexos/anexo-e-clientes-e-servicos.md#e4-regra-de-sftp-restrito-no-sshd_config).

```text
Match Group sftpusers
    ChrootDirectory /srv/sftp/%u
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
```

| Linha | Função |
|:--|:--|
| `AllowTcpForwarding no` | Impede usar o SSH como túnel de rede |
| `X11Forwarding no` | Impede encaminhar janelas gráficas |

<p align="center"><img src="../imagens/aula11/conteudo_arquivo_sshd_config.png" alt="Regra `Match Group sftpusers` no `sshd_config`" width="720"></p>

<p align="center"><em>Figura 7.1: Regra `Match Group sftpusers` no `sshd_config`</em></p>

> 🔎 **O que observar na figura:** O bloco `Match Group sftpusers` com `ChrootDirectory` e `ForceCommand internal-sftp` no fim do arquivo.


Conteúdo real no final do `/etc/ssh/sshd_config` do `www` (verificado em 09/12/2026):

```text
Match Group sftpusers
    ChrootDirectory /srv/sftp/%u
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
```

### Passo 2 — criar a pasta e ajustar as permissões

```bash
sudo mkdir -p /srv/sftp/novato/arquivos
sudo chown root:root /srv/sftp/novato && sudo chmod 755 /srv/sftp/novato
sudo chown novato:sftpusers /srv/sftp/novato/arquivos
sudo sshd -t && sudo systemctl restart ssh
```

| Comando | Por quê |
|:--|:--|
| `mkdir -p /srv/sftp/novato/arquivos` | Cria a raiz do *chroot* e, dentro dela, a subpasta onde o usuário pode gravar |
| `chown root:root` + `chmod 755` em `/srv/sftp/novato` | **Exigência do OpenSSH**: a raiz do *chroot* deve pertencer ao `root` e **não ter escrita para mais ninguém**; por isso o `novato` não grava na raiz |
| `chown novato:sftpusers .../arquivos` | A subpasta `arquivos` é a única onde o `novato` escreve |
| `sshd -t` | Valida a configuração **antes** de reiniciar; evita perder o acesso por erro de sintaxe |
| `systemctl restart ssh` | Aplica a regra |

Estrutura real em 09/12/2026 (`ls -lR /srv/sftp`):

```text
/srv/sftp:
total 4
drwxr-xr-x 3 root root 4096 Dec  1 01:30 novato

/srv/sftp/novato:
total 4
drwxr-xr-x 2 novato sftpusers 4096 Dec  2 19:42 arquivos

/srv/sftp/novato/arquivos:
total 4
-rw-r--r-- 1 novato sftpusers 11 Dec  2 19:42 novato-sftp.txt
```

```mermaid
flowchart TB
    R["/srv/sftp/novato  (root:root, 755)<br/>= a raiz / do novato"] --> A["arquivos  (novato:sftpusers)<br/>única pasta com escrita"]
```

<p align="center"><img src="../imagens/aula11/comandos_alteracao_permissao_novato_sshd.png" alt="Criação da pasta de SFTP, permissões e reinício do SSH" width="720"></p>

<p align="center"><em>Figura 7.2: Criação da pasta de SFTP, permissões e reinício do SSH</em></p>

> 🔎 **O que observar na figura:** Os comandos `mkdir`, `chown` e `chmod`, e `sshd -t` sem erro antes do `restart ssh`.


---

## 7.3 Testes

```bash
sftp novato@www.grupo2.bsi-26-2.maceio.lab
sftp> ls
sftp> put teste.txt arquivos/
sftp> cd /etc
ssh novato@www.grupo2.bsi-26-2.maceio.lab
```

| Teste | Resultado esperado | O que prova |
|:--|:--|:--|
| `sftp novato@www` | Conecta e inicia na raiz `/` | A conta autentica pelo LDAP |
| `ls` | Lista **somente** `arquivos` | O *chroot* esconde o resto do sistema |
| `put` para `arquivos` | Envio concluído | A subpasta permite gravação |
| `cd /etc` | `No such file or directory` | `/etc` **não existe** dentro do *chroot* |
| `ssh novato@www` | Mensagem de que o serviço permite **somente SFTP** e a conexão encerra | `ForceCommand` bloqueia o terminal |
| No `www`: `ls -l /srv/sftp/novato/arquivos` | Arquivo com dono `novato` e grupo `sftpusers` | O arquivo chegou ao lugar certo |

> **Observação sobre o cliente SFTP.** Os comandos devem ser digitados **um por vez** no prompt `sftp>`. Digitar `ls; cd /etc` numa linha só gera `Invalid command`, porque o cliente SFTP não interpreta `;` como separador. Na primeira captura isso aconteceu; a verificação seguinte foi refeita comando a comando.

<p align="center"><img src="../imagens/aula11/teste_vm_notavo_sftp.png" alt="Conexão SFTP do `novato` e recusa de SSH interativo" width="720"></p>

<p align="center"><em>Figura 7.3: Conexão SFTP do `novato` e recusa de SSH interativo</em></p>

> 🔎 **O que observar na figura:** A sessão SFTP aberta e, no `ssh`, a mensagem de que só SFTP é permitido.


<p align="center"><img src="../imagens/aula11/teste-sftp-novato.png" alt="Sessão SFTP do `novato` iniciada a partir do `bd`" width="720"></p>

<p align="center"><em>Figura 7.4: Sessão SFTP do `novato` iniciada a partir do `bd`</em></p>

> 🔎 **O que observar na figura:** A raiz `/` listando só `arquivos`, o envio de arquivo e `/etc` retornando `No such file or directory`.


<p align="center"><img src="../imagens/aula11/arquivo_novato_em_www.png" alt="Arquivo do `novato` no `www`" width="720"></p>

<p align="center"><em>Figura 7.5: Arquivo do `novato` no `www`</em></p>

> 🔎 **O que observar na figura:** O `ls -l` em `/srv/sftp/novato/arquivos` com proprietário `novato` e grupo `sftpusers`.


---

[⬅ Índice](../projeto-final.md#5-implementação-tutorial-por-serviço) · [⬅ 6. Banco de dados e web](06-banco-de-dados-e-web.md) · [Próximo: 8. Gateway e encaminhamento de portas ➡](08-gateway-nat-encaminhamento.md)
