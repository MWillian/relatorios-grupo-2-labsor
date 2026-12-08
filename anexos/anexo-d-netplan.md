[⬅ Índice](../projeto-final.md#anexos) · **Anexo D — Netplan**

# Anexo D — Arquivos Netplan de cada VM

Complementam o [módulo 1](../tutorial/01-preparacao-e-rede.md) e o [módulo 8](../tutorial/08-gateway-nat-encaminhamento.md). **Arquivo em todas as VMs:** `/etc/netplan/00-installer-config.yaml`. Aplicar com `sudo netplan try` (confirmar com Enter) ou `sudo netplan apply`.

> ⚠️ **CONFERIR:** os arquivos abaixo foram montados a partir do modelo do relatório da Aula 9 com o IP de cada VM. Compare com as capturas de cada VM; se alguma diferir (por exemplo, o `gw` sem `nameservers`), ajuste aqui.

## D1. Primeira fase (rede externa com DHCP, `ens192` com IP fixo)

### D1.gw

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: true
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.33/28
      nameservers:
        search: [gw.grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

### D1.ns1

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: true
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.34/28
      nameservers:
        search: [ns1.grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

### D1.ns2

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: true
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.35/28
      nameservers:
        search: [ns2.grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

### D1.www

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: true
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.36/28
      nameservers:
        search: [www.grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

### D1.bd

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: true
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.37/28
      nameservers:
        search: [bd.grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

### D1.arquivos

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: true
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.38/28
      nameservers:
        search: [arquivos.grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

### D1.ldap

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: true
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.39/28
      nameservers:
        search: [ldap.grupo2.bsi-26-2.maceio.lab]
        addresses: [192.168.26.34, 192.168.26.35]
```

## D2. Fase com a rede atrás do `gw`

> Procedimento e justificativas: [módulo 8, seção 8.3](../tutorial/08-gateway-nat-encaminhamento.md#83-modificações-no-netplan-das-vms). O `gw` **não** recebe rota pelo `gw` (ele é o gateway) e a `ens160` dele não deve ser alterada.

### D2.gw (sem alteração da `ens160`)

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: true            # não alterar: é o acesso pela VPN e a saída (via 10.26.2.1)
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.33/28
```

### D2.ns1

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 10.26.2.109/24
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.34/28
      routes:
        - to: default
          via: 192.168.26.33
      nameservers:
        addresses: [192.168.26.34, 192.168.26.35]
        search: [ns1.grupo2.bsi-26-2.maceio.lab]
```

### D2.ns2

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 10.26.2.110/24
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.35/28
      routes:
        - to: default
          via: 192.168.26.33
      nameservers:
        addresses: [192.168.26.34, 192.168.26.35]
        search: [ns2.grupo2.bsi-26-2.maceio.lab]
```

### D2.www

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 10.26.2.111/24
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.36/28
      routes:
        - to: default
          via: 192.168.26.33
      nameservers:
        addresses: [192.168.26.34, 192.168.26.35]
        search: [www.grupo2.bsi-26-2.maceio.lab]
```

### D2.bd

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 10.26.2.112/24
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.37/28
      routes:
        - to: default
          via: 192.168.26.33
      nameservers:
        addresses: [192.168.26.34, 192.168.26.35]
        search: [bd.grupo2.bsi-26-2.maceio.lab]
```

### D2.arquivos

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 10.26.2.113/24
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.38/28
      routes:
        - to: default
          via: 192.168.26.33
      nameservers:
        addresses: [192.168.26.34, 192.168.26.35]
        search: [arquivos.grupo2.bsi-26-2.maceio.lab]
```

### D2.ldap

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 10.26.2.114/24
    ens192:
      dhcp4: false
      addresses:
        - 192.168.26.39/28
      routes:
        - to: default
          via: 192.168.26.33
      nameservers:
        addresses: [192.168.26.34, 192.168.26.35]
        search: [ldap.grupo2.bsi-26-2.maceio.lab]
```

---

[⬅ Índice](../projeto-final.md#anexos)
