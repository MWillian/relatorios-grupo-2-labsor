[⬅ Índice](../projeto-final.md#anexos) · **Anexo C — BIND9**

# Anexo C — Arquivos de configuração do BIND9

Complementam o [módulo 2 (DNS)](../tutorial/02-dns-bind9.md). Os arquivos são os reais do `ns1` e do `ns2`, coletados em 09/12/2026 (serial da zona direta `2026112604`, depois das alterações de teste). Todos os arquivos ficam em `/etc/bind/` (as cópias do secundário ficam em `/var/cache/bind/`).

## C0. `named.conf.options` — `ns1` e `ns2`

```bind
acl grupo { 192.168.26.32/28; localhost; }; 

options { 
    directory "/var/cache/bind"; 
    listen-on-v6 { none; }; 


    allow-query { grupo; }; 
    allow-recursion { grupo; }; 
    allow-transfer { none; }; 

    forwarders { 172.20.0.10; 172.20.0.11; }; 
    dnssec-validation no; 
};
```

## C0.1. `named.conf.local` — `ns1` (primário)

```bind
zone "grupo2.bsi-26-2.maceio.lab" { 
    type primary; 
    file "/etc/bind/db.grupo2"; 
    allow-transfer { 192.168.26.35; }; 
    also-notify { 192.168.26.35; }; 
}; 

zone "26.168.192.in-addr.arpa" { 
    type primary; 
    file "/etc/bind/db.192.168.26"; 
    allow-transfer { 192.168.26.35; }; 
    also-notify { 192.168.26.35; }; 
};
```

## C0.2. `named.conf.local` — `ns2` (secundário)

```bind
zone "grupo2.bsi-26-2.maceio.lab" { 
    type secondary; 
    primaries { 192.168.26.34; }; 
    file "/var/cache/bind/db.grupo2"; 
}; 


zone "26.168.192.in-addr.arpa" { 
    type secondary; 
    primaries { 192.168.26.34; }; 
    file "/var/cache/bind/db.192.168.26"; 
};
```

## C1. Zona direta — `/etc/bind/db.grupo2`

```bind
$TTL 3600 
@ 	IN SOA ns1.grupo2.bsi-26-2.maceio.lab. administrador.grupo2.bsi-26-2.maceio.lab. ( 
               2026112604 ; serial (AAAAMMDDnn) 
               3600 ; refresh 
               900 ; retry 
               604800 ; expire 
               300 ) ; TTL negativo 
        IN NS ns1.grupo2.bsi-26-2.maceio.lab. 
        IN NS ns2.grupo2.bsi-26-2.maceio.lab. 

gw IN A 192.168.26.33 
ns1 IN A 192.168.26.34 
ns2 IN A 192.168.26.35 
www IN A 192.168.26.36 
bd IN A 192.168.26.37 
arquivos IN A 192.168.26.38 
ldap IN A 192.168.26.39
cliente IN A 192.168.26.40
```

## C2. Zona reversa — `/etc/bind/db.192.168.26`

```bind
$TTL 3600 
@ 	IN SOA ns1.grupo2.bsi-26-2.maceio.lab. administrador.grupo2.bsi-26-2.maceio.lab. ( 
               2026112602 3600 900 604800 300 ) 

	IN NS      ns1.grupo2.bsi-26-2.maceio.lab. 
        IN NS 	   ns2.grupo2.bsi-26-2.maceio.lab. 


33 IN PTR gw.grupo2.bsi-26-2.maceio.lab. 
34 IN PTR ns1.grupo2.bsi-26-2.maceio.lab. 
35 IN PTR ns2.grupo2.bsi-26-2.maceio.lab. 
36 IN PTR www.grupo2.bsi-26-2.maceio.lab. 
37 IN PTR bd.grupo2.bsi-26-2.maceio.lab. 
38 IN PTR arquivos.grupo2.bsi-26-2.maceio.lab. 
39 IN PTR ldap.grupo2.bsi-26-2.maceio.lab.
40 in PTR cliente.grupo2.bsi-26-2.maceio.lab.
```

## C3. Registro temporário usado no teste de transferência

Acrescentado a `db.grupo2` com o serial aumentado, e depois removido com novo aumento de serial. O aumento do serial é o que faz o `ns2` transferir a zona de novo:

```bind
teste    IN  A   192.168.26.40
```

## C4. Validação

```bash
sudo named-checkconf
sudo named-checkzone grupo2.bsi-26-2.maceio.lab /etc/bind/db.grupo2
sudo named-checkzone 26.168.192.in-addr.arpa /etc/bind/db.192.168.26
sudo systemctl restart named
sudo rndc reload grupo2.bsi-26-2.maceio.lab      # recarrega só a zona, depois de aumentar o serial
```

---

[⬅ Índice](../projeto-final.md#anexos)
