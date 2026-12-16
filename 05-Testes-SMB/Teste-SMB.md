# Testes SMB – Metasploitable 2

## 1. Objetivo

Identificar os serviços SMB disponíveis no ambiente de laboratório e compreender os riscos relacionados ao compartilhamento de arquivos e à autenticação em rede.

## 2. Ambiente utilizado

- Kali Linux.
- Metasploitable 2.
- Nmap.
- Cliente SMB (smbclient).
- Rede interna Host-Only.

## 3. Reconhecimento do serviço

Foi executado o comando:

```bash
nmap -p 139,445 -sV 192.168.56.102
```

O objetivo foi identificar os serviços disponíveis nas portas utilizadas pelo protocolo SMB.

## 4. Resultados obtidos

O reconhecimento identificou as seguintes portas abertas:

- Porta 139/TCP: NetBIOS-SSN / Samba.
- Porta 445/TCP: NetBIOS-SSN / Samba.

O Nmap identificou a versão do serviço como Samba 3.X–4.X e o grupo de trabalho como WORKGROUP.

## 5. Análise inicial

A identificação das portas abertas confirmou que o serviço SMB está disponível no ambiente de laboratório.

A exposição desses serviços exige atenção às permissões de compartilhamento, à autenticação e à atualização do sistema.

## 6. Teste de acesso aos compartilhamentos

Foi executado o comando:

```bash
smbclient -L //192.168.56.102 -N
```

O resultado apresentou os compartilhamentos disponíveis no servidor, incluindo:

- print$
- tmp
- opt
- IPC$
- ADMIN$

A autenticação anônima foi aceita pelo servidor.

## 7. Teste de acesso ao compartilhamento

Foi realizado o acesso ao compartilhamento tmp utilizando:

```bash
smbclient //192.168.56.102/tmp -N
```

Após a conexão, foi executado o comando `ls`, permitindo visualizar os diretórios e arquivos disponíveis.

O acesso ao compartilhamento foi realizado com sucesso, sem solicitação de credenciais.

## 8. Análise dos resultados

O teste demonstrou que o compartilhamento tmp permite acesso sem autenticação.

Essa configuração representa um risco potencial, pois pode permitir que usuários não autenticados visualizem informações disponibilizadas no compartilhamento.

O resultado evidencia a importância de restringir acessos anônimos e revisar as permissões dos recursos compartilhados.

## 9. Verificação final dos compartilhamentos

Foi realizada uma nova consulta utilizando o comando:

```bash
smbclient -L //192.168.56.102 -N
```

O resultado confirmou novamente a disponibilidade dos compartilhamentos print$, tmp, opt, IPC$ e ADMIN$.

A autenticação anônima foi aceita pelo servidor, demonstrando a necessidade de revisar as permissões de acesso aos recursos compartilhados.

## 10. Evidências

Foram registradas as seguintes capturas de tela:

- `13-reconhecimento-smb.png` – reconhecimento das portas SMB com Nmap.
- `14-listagem-compartilhamentos-smb.png` – listagem dos compartilhamentos disponíveis.
- `15-acesso-anonimo-smb.png` – acesso anônimo ao compartilhamento tmp.
- `16-verificacao-final-compartilhamentos-smb.png` – verificação final dos compartilhamentos.

As evidências foram armazenadas na pasta `imagens/` do projeto.

## 11. Conclusão

Os testes SMB permitiram identificar serviços de compartilhamento ativos, listar os recursos disponíveis e confirmar a possibilidade de acesso anônimo ao compartilhamento tmp.

Os resultados demonstram a importância de restringir acessos não autenticados, revisar permissões e aplicar configurações seguras aos serviços de compartilhamento de arquivos.

A atividade foi realizada em ambiente virtual controlado, utilizando o Metasploitable 2 como alvo de laboratório.
