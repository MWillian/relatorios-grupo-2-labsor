# Pendências antes da entrega

Lista gerada a partir das marcações no texto. Procure no repositório por **[PREENCHER]**, **CONFERIR** e **EVIDÊNCIA A INSERIR**.


## Itens a conferir ou preencher

- `projeto-final.md` (seção 4.1): **[PREENCHER]** SO, RAM, vCPU e disco de cada VM (comandos na própria seção).
- `anexos/anexo-d-netplan.md` (linha 7): ⚠️ CONFERIR: os arquivos abaixo foram montados a partir do modelo do relatório da Aula 9 com o IP de cada VM. Compare com as capturas de cada VM; se alguma diferir (por exemplo, o gw sem nameservers), ajuste aqui.
- `anexos/anexo-e-clientes-e-servicos.md` (linha 7): ⚠️ CONFERIR: estes arquivos seguem o roteiro da disciplina com os valores do Grupo 2 (grupo2, lsor-g2). Confira com as capturas das VMs e corrija qualquer diferença.
- `projeto-final.md` (linha 85): | 1 | cliente (192.168.26.40) | Cliente de testes. ⚠️ CONFERIR: o enunciado de migração diz que o cliente de testes é o computador do aluno na VPN, mas o IP .40 aparece na zona DNS de teste e no banco; confirmar se existe uma VM c
- `projeto-final.md` (linha 142): ⚠️ CONFERIR: rodar lsb_release -a em cada VM e registrar a versão real na tabela abaixo.
- `projeto-final.md` (linha 186): ⚠️ CONFERIR: preencher as versões (apt policy <pacote ou <programa -V) se a professora pedir.
- `tutorial/01-preparacao-e-rede.md` (linha 32): ⚠️ CONFERIR: rodar os dois comandos acima em cada uma das 7 VMs e anexar uma captura (basta uma por VM, ou uma única captura de um for com ssh).
- `tutorial/02-dns-bind9.md` (linha 412): ⚠️ PENDENTE: diagnosticar o ns1 (conectividade do ns1 até 172.20.0.10/.11 — ping, dig @172.20.0.10 ifal.edu.br — e sudo journalctl -u named), corrigir e repetir o dig @192.168.26.34 ifal.edu.br. Registrar a captura ao final. O mes
- `tutorial/04-login-unificado-sssd.md` (linha 224): | gw, ns2, bd, ldap | ⚠️ CONFERIR: acrescentar a captura do getent/id |
- `tutorial/06-banco-de-dados-e-web.md` (linha 292): ⚠️ CONFERIR: os modos exatos de permissão acima seguem o roteiro da disciplina. Confirmar com ls -l /var/www/www.grupo2.bsi-26-2.maceio.lab /var/www/www.grupo2.bsi-26-2.maceio.lab/app e, se diferirem, ajustar o texto à captura.
- `tutorial/08-gateway-nat-encaminhamento.md` (linha 7): ⚠️ STATUS — CONFERIR ANTES DE ENTREGAR. Este módulo descreve a fase em que a rede do grupo passa a ficar atrás do gw (documento projeto-final/migracao-vpn.md, seção 6). Os relatórios das Aulas 9, 10 e 11 não trazem capturas dessa 
- `tutorial/08-gateway-nat-encaminhamento.md` (linha 196): ⚠️ CONFERIR: confirmar se o grupo implementou as views e, em caso afirmativo, copiar o named.conf.local e as duas zonas para o [Anexo C](../anexos/anexo-c-bind9.md).

## Evidências novas a produzir

- `tutorial/03-ldap.md` (linha 411): 📸 EVIDÊNCIA A INSERIR: esta seção descreve o procedimento de remoção, que ainda não está registrado nas capturas do grupo. Executar com a conta de teste cicrano.souza e anexar as saídas.
- `tutorial/04-login-unificado-sssd.md` (linha 285): 📸 EVIDÊNCIA A INSERIR: uma captura, como matheus.nascimento, de cat /etc/shadow (negado) seguido de sudo cat /etc/shadow | head -1 (permitido), e de sudo -l.
- `tutorial/05-samba.md` (linha 329): 📸 EVIDÊNCIA A INSERIR: a saída de ssh ... 'ls -l /srv/arquivos/grupo2' mostrando o dono e o grupo do arquivo enviado (teste 10 da apresentação).
- `tutorial/05-samba.md` (linha 347): 📸 EVIDÊNCIA A INSERIR: os passos abaixo ainda não têm captura. O teste deve ser feito do computador do aluno, no Windows, conectado à VPN.
- `tutorial/06-banco-de-dados-e-web.md` (linha 150): 📸 EVIDÊNCIA A INSERIR: captura de SHOW TABLES + DESCRIBE das três tabelas (e, opcionalmente, o SHOW CREATE TABLE). Esta é a evidência da estrutura do banco que ainda falta nos relatórios.
- `tutorial/06-banco-de-dados-e-web.md` (linha 428): 📸 EVIDÊNCIA A INSERIR: capturas do navegador no computador do aluno (host), com a VPN conectada.
- `tutorial/06-banco-de-dados-e-web.md` (linha 441): 📸 EVIDÊNCIA A INSERIR: o formulário em /admin (via lynx no cliente ou navegador) e, em seguida, o SELECT no bd com o novo registro (teste 13 da apresentação).
- `tutorial/08-gateway-nat-encaminhamento.md` (linha 119): 📸 EVIDÊNCIA A INSERIR: sysctl net.ipv4.ip_forward, iptables -t nat -L -n -v (mostrando o MASQUERADE e as cinco regras de DNAT) e iptables -L FORWARD -n -v (mostrando a política DROP).
- `tutorial/08-gateway-nat-encaminhamento.md` (linha 179): 📸 EVIDÊNCIA A INSERIR: o arquivo do Netplan depois da modificação (de ao menos uma VM, de preferência de todas), ip -c route com a rota padrão pelo gw e o ping -c 2 1.1.1.1 de uma VM interna.
- `tutorial/08-gateway-nat-encaminhamento.md` (linha 216): 📸 EVIDÊNCIA A INSERIR: uma captura para cada teste acima. O 6 prova que o firewall só expõe o necessário.
