[⬅ Índice](../projeto-final.md#anexos) · **Anexo A — LDIF**

# Anexo A — Arquivos LDIF do diretório

Este anexo reúne os arquivos LDIF usados no [módulo 3 (LDAP)](../tutorial/03-ldap.md). As linhas `userPassword` (hash gerado com `slappasswd`) **foram omitidas** de propósito: nenhum *hash* ou senha é publicado.

## A1. `grupo2.ldif` — estrutura, grupos e usuários

**Onde fica:** na VM `ldap`, em qualquer pasta (por exemplo, o home do `administrador`). **Como carregar:** `ldapadd -x -D cn=admin,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab -W -f grupo2.ldif`.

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

> Em cada usuário, a linha `userPassword: {SSHA}...` (omitida aqui) fica logo abaixo de `loginShell`.

## A2. Acrescentar um membro ao grupo — `adicionar-membro-cicrano.ldif`

```ldif
dn: cn=lsor-g2,ou=grupos,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
changetype: modify
add: memberUid
memberUid: cicrano.souza
```

Aplicar: `ldapmodify -x -D cn=admin,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab -W -f adicionar-membro-cicrano.ldif`

## A3. Remover um membro do grupo — `remover-membro-cicrano.ldif`

```ldif
dn: cn=lsor-g2,ou=grupos,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
changetype: modify
delete: memberUid
memberUid: cicrano.souza
```

Aplicar com o mesmo `ldapmodify`. Depois, apagar a entrada do usuário:

```bash
ldapdelete -x -D cn=admin,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab -W \
  "uid=cicrano.souza,ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab"
```

## A4. Alterar um atributo de um usuário (modelo)

Exemplo: trocar o shell de um usuário.

```ldif
dn: uid=jose.duda,ou=usuarios,dc=grupo2,dc=bsi-26-2,dc=maceio,dc=lab
changetype: modify
replace: loginShell
loginShell: /bin/sh
```

`replace` **troca** o valor existente; `add` acrescenta; `delete` remove.

---

[⬅ Índice](../projeto-final.md#anexos)
