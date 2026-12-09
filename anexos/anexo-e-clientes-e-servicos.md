[⬅ Índice](../projeto-final.md#anexos) · **Anexo E — Clientes e serviços**

# Anexo E — Configurações de SSSD, `sudo`, SSH, Samba e Apache

Complementam os módulos [4](../tutorial/04-login-unificado-sssd.md), [5](../tutorial/05-samba.md), [6](../tutorial/06-banco-de-dados-e-web.md) e [7](../tutorial/07-sftp-restrito.md).

> ⚠️ **CONFERIR:** estes arquivos seguem o roteiro da disciplina com os valores do Grupo 2 (`grupo2`, `lsor-g2`). Confira com as capturas das VMs e corrija qualquer diferença. ✅

## E1. `/etc/sssd/sssd.conf`

**Onde:** em todas as VMs clientes do LDAP. **Permissão obrigatória:** `chmod 600`.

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
# Projeto sem TLS: libera o bind com senha em texto puro na rede interna
ldap_auth_disable_tls_never_use_in_production = true
ldap_id_use_start_tls = false
```

## E1.1. `/etc/sudoers.d/lsor-g2` e SSH por senha

```text
echo '%lsor-g2 ALL=(ALL:ALL) ALL' | sudo tee /etc/sudoers.d/lsor-g2
sudo chmod 440 /etc/sudoers.d/lsor-g2
sudo visudo -c
```

`/etc/ssh/sshd_config.d/50-senha.conf`:

```text
echo 'PasswordAuthentication yes' | sudo tee /etc/ssh/sshd_config.d/50-senha.conf
sudo sshd -t && sudo systemctl restart ssh
```

## E2. `/etc/samba/smb.conf`

**Onde:** VM `arquivos`.

### Etapa 1 (sem login unificado)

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

### Etapa 2 (configuração final, com login unificado)

```ini
[global]
   log file = /var/log/samba/log.%m
   map to guest = Bad User
   max log size = 1000
   server role = standalone server
   server string = Arquivos do Grupo 2
   workgroup = LSOR
   idmap config * : backend = tdb   

[publico]
   guest ok = yes
   path = /srv/arquivos/publico
   write list = @lsor-g2

[grupo2]
   create mask = 0660
   directory mask = 2770
   force group = lsor-g2
   path = /srv/arquivos/grupo2
   read only = no
   valid users = @lsor-g2 
```

## E3. Virtual host do Apache

**Arquivo:** `/etc/apache2/sites-available/www.grupo2.bsi-26-2.maceio.lab.conf` (VM `www`).

```apache
<VirtualHost *:80>
    ServerName  www.grupo2.bsi-26-2.maceio.lab
    ServerAdmin webmaster@grupo2.bsi-26-2.maceio.lab

    # Só a pasta public/ é publicada; app/ (com o config.php) fica de fora.
    DocumentRoot /var/www/www.grupo2.bsi-26-2.maceio.lab/public

    <Directory /var/www/www.grupo2.bsi-26-2.maceio.lab/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
        DirectoryIndex index.php
    </Directory>

    # Área de administração: login do LDAP e só membros do grupo lsor-g2.
    <Location /admin>
        AuthType Basic
        AuthName "Administração do site - Grupo 2 (login do LDAP)"
        AuthBasicProvider ldap
        AuthLDAPURL "ldap://ldap.grupo2.bsi-26-2.maceio.lab/ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab?uid?one"
        AuthLDAPGroupAttribute memberUid
        AuthLDAPGroupAttributeIsDN off
        Require ldap-group cn=lsor-g2,ou=grupos,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
    </Location>

    ErrorLog  ${APACHE_LOG_DIR}/www.grupo2-error.log
    CustomLog ${APACHE_LOG_DIR}/www.grupo2-access.log combined
</VirtualHost>
```

## E4. Regra de SFTP restrito no `sshd_config`

**Arquivo:** `/etc/ssh/sshd_config` (VM `www`), no **final**.

```text
Match Group sftpusers
    ChrootDirectory /srv/sftp/%u
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
```

## E5. Regras do `gw` (`iptables`)

```bash
sudo iptables -t nat -A POSTROUTING -s 192.168.26.32/28 -o ens160 -j MASQUERADE
sudo iptables -t nat -A PREROUTING -i ens160 -p udp --dport 53   -j DNAT --to-destination 192.168.26.34
sudo iptables -t nat -A PREROUTING -i ens160 -p tcp --dport 53   -j DNAT --to-destination 192.168.26.34
sudo iptables -t nat -A PREROUTING -i ens160 -p tcp --dport 80   -j DNAT --to-destination 192.168.26.36
sudo iptables -t nat -A PREROUTING -i ens160 -p tcp --dport 2222 -j DNAT --to-destination 192.168.26.36:22
sudo iptables -t nat -A PREROUTING -i ens160 -p tcp --dport 445  -j DNAT --to-destination 192.168.26.38
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A FORWARD -i ens192 -o ens160 -s 192.168.26.32/28 -j ACCEPT
sudo iptables -A FORWARD -i ens160 -o ens192 -m conntrack --ctstate DNAT -j ACCEPT
sudo iptables -P FORWARD DROP
sudo netfilter-persistent save
```

---

[⬅ Índice](../projeto-final.md#anexos)
