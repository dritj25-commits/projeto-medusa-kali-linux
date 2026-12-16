# Reconhecimento de Serviços – Metasploitable 2

## 1. Objetivo

Identificar portas abertas e serviços disponíveis na máquina Metasploitable 2, utilizando a ferramenta Nmap a partir do Kali Linux.

## 2. Ferramentas utilizadas

- Nmap 7.99.
- Kali Linux.
- Metasploitable 2.

## 3. Comando utilizado

Foi executado o seguinte comando:

```bash
nmap -sV 192.168.56.102
```

O parâmetro `-sV` permite identificar as versões dos serviços encontrados nas portas abertas.

## 4. Resultado obtido

O reconhecimento identificou que o host 192.168.56.102 estava ativo.

Foram identificadas 977 portas TCP fechadas e as seguintes portas abertas:

| Porta | Serviço identificado |
|---|---|
| 21 | FTP – vsFTPd 2.3.4 |
| 22 | SSH – OpenSSH |
| 23 | Telnet |
| 25 | SMTP – Postfix |
| 53 | DNS – ISC BIND |
| 80 | HTTP – Apache |
| 111 | RPCBind |
| 139 | SMB – Samba |
| 445 | SMB – Samba |
| 512 | exec |
| 513 | login |
| 514 | shell |
| 1099 | Java RMI |
| 1524 | Bind Shell |
| 2049 | NFS |
| 2121 | FTP – ProFTPD |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 5900 | VNC |
| 6000 | X11 |
| 6667 | IRC |
| 8009 | AJP13 |
| 8180 | HTTP – Apache Tomcat |

## 5. Análise técnica

O reconhecimento demonstrou que a máquina Metasploitable 2 possui diversos serviços de rede ativos.

Foram identificados serviços FTP, SMB e HTTP, que serão utilizados como referência para as próximas atividades práticas do projeto.

A identificação de uma porta aberta não significa, por si só, que exista uma vulnerabilidade. É necessário analisar o serviço e suas configurações.

## 6. Evidências

A captura de tela do resultado do Nmap será armazenada na pasta `imagens/`.

Arquivo: `02-reconhecimento-nmap.png`.

## 7. Conclusão

A etapa de reconhecimento foi concluída com sucesso. O levantamento permitiu identificar os serviços disponíveis na máquina de testes e preparar o ambiente para as próximas atividades de auditoria de segurança.
