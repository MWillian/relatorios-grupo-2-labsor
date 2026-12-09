# Pendências antes da entrega

O que ainda falta, e onde cada item entra. Procure no repositório por **[PREENCHER]** e **EVIDÊNCIA A INSERIR**.

## Dados da VM `ldap` (rodar `coletar-vm.sh` nela)

- `projeto-final.md`, seção 4.1: RAM, vCPU e disco da linha `ldap`.
- `projeto-final.md`, seção 4.2: versão do `slapd`.
- `anexos/anexo-d-netplan.md`: arquivo Netplan real do `ldap`.

## Evidências de terminal a produzir

- `tutorial/03-ldap.md`, seção 3.5.2: remoção do usuário `cicrano.souza` (`ldapmodify`, `ldapdelete` e consultas antes/depois).
- `tutorial/04-login-unificado-sssd.md`, seção 4.5.3: como `matheus.nascimento`, `cat /etc/shadow` negado, `sudo ls /root` e `sudo -l`.
- `tutorial/08-gateway-nat-encaminhamento.md`, seção 8.2: persistência do `ip_forward` e das regras do `iptables` após reinício (`/etc/sysctl.d`, `netfilter-persistent`).

## Evidências do computador do aluno (VPN ligada)

- `tutorial/05-samba.md`, seção 5.5.1: Explorador de Arquivos do Windows (publico, credenciais de grupo2, arquivo criado, acesso negado ao `novato`).
- `tutorial/06-banco-de-dados-e-web.md`, seção 6.5.2: navegador (página inicial, login do `/admin`, área administrativa).
- `tutorial/06-banco-de-dados-e-web.md`, seção 6.5.3: cadastro pelo `/admin` e `SELECT` no `bd`.
- `tutorial/08-gateway-nat-encaminhamento.md`, seção 8.5: testes das portas 80, 2222, 445, 53 e do bloqueio de 389 e 3306 pelo IP externo do `gw`.

## Dados da capa

- Nome do professor, data e hora da apresentação e URL do repositório (`projeto-final.md`, seção 1, e `README.md`).
