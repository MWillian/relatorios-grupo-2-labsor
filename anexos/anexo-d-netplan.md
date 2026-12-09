[⬅ Índice](../projeto-final.md#anexos) · **Anexo D — Netplan**

# Anexo D — Arquivos Netplan de cada VM (estado final)

Complementam o [módulo 1](../tutorial/01-preparacao-e-rede.md) e o [módulo 8](../tutorial/08-gateway-nat-encaminhamento.md). **Arquivo em todas as VMs:** `/etc/netplan/00-installer-config.yaml`. Os conteúdos abaixo são os arquivos reais das VMs, coletados em 09/12/2026. Aplicar com `sudo netplan try` (confirmar com Enter) ou `sudo netplan apply`.

## D1. Estado final (rede atrás do `gw`)

Em todas as VMs internas, a `ens160` mantém só o IP fixo (sem rota e sem DNS) e a `ens192` leva a **rota padrão pelo `gw`** (`192.168.26.33`) e os DNS do grupo. No `gw`, a `ens160` leva a rota padrão da rede da turma (`10.26.2.1`).

### D1.gw — `gw` (`192.168.26.33/28`)

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:            # WAN - rede da turma
      dhcp4: false
      addresses:
        - 10.26.2.108/24
      routes: 
        - to: default
          via: 10.26.2.1
      nameservers:
        addresses: [172.20.0.10, 172.20.0.11] 
    ens192:            # LAN - rede privada do grupo (Local Network)
      dhcp4: false
      addresses:
        - 192.168.26.33/28
      nameservers:
        search: [grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

### D1.ns1 — `ns1` (`192.168.26.34/28`)

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:            # WAN - rede da turma
      dhcp4: false
      addresses:
        - 10.26.2.109/24
    ens192:            # LAN - rede privada do grupo (Local Network)
      dhcp4: false
      addresses:
        - 192.168.26.34/28
      routes:
        - to: default
          via: 192.168.26.33
      nameservers:
        search: [grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

### D1.ns2 — `ns2` (`192.168.26.35/28`)

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:            # WAN - rede da turma
      dhcp4: false
      addresses:
        - 10.26.2.110/24
    ens192:            # LAN - rede privada do grupo (Local Network)
      dhcp4: false
      addresses:
        - 192.168.26.35/28
      routes:
        - to: default
          via: 192.168.26.33
      nameservers:
        search: [grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

### D1.www — `www` (`192.168.26.36/28`)

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:            # WAN - rede da turma
      dhcp4: false
      addresses:
        - 10.26.2.111/24
    ens192:            # LAN - rede privada do grupo (Local Network)
      dhcp4: false
      addresses:
        - 192.168.26.36/28
      routes:
        - to: default
          via: 192.168.26.33
      nameservers:
        search: [grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

### D1.bd — `bd` (`192.168.26.37/28`)

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:            # WAN - rede da turma
      dhcp4: false
      addresses:
        - 10.26.2.112/24
    ens192:            # LAN - rede privada do grupo (Local Network)
      dhcp4: false
      addresses:
        - 192.168.26.37/28
      routes:
        - to: default
          via: 192.168.26.33
      nameservers:
        search: [grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

### D1.arquivos — `arquivos` (`192.168.26.38/28`)

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:            # WAN - rede da turma
      dhcp4: false
      addresses:
        - 10.26.2.113/24
    ens192:            # LAN - rede privada do grupo (Local Network)
      addresses:
        - 192.168.26.38/28
      routes:
        - to: default
          via: 192.168.26.33
      nameservers:
        search: [grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
      dhcp4: false
```

### D1.ldap — `ldap` (`192.168.26.39/28`)

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:            # WAN - rede da turma
      dhcp4: false
      addresses:
        - 10.26.2.114/24
    ens192:            # LAN - rede privada do grupo (Local Network)
      dhcp4: false
      addresses:
        - 192.168.26.39/28
      routes:
        - to: default
          via: 192.168.26.33
      nameservers:
        search: [grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

---

[⬅ Índice](../projeto-final.md#anexos)
