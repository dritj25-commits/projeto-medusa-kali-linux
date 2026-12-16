# Teste FTP – Metasploitable 2

## 1. Objetivo

Verificar a disponibilidade do serviço FTP e validar a autenticação em ambiente de laboratório controlado.

## 2. Ferramentas utilizadas

- Kali Linux.
- Nmap.
- Cliente FTP.
- Medusa versão 2.3.
- Metasploitable 2.

## 3. Identificação do serviço

Foi identificada a porta 21 aberta no endereço 192.168.56.102.

- Serviço: FTP.
- Versão identificada: vsFTPd 2.3.4.

## 4. Procedimento realizado

Foi utilizado o comando:

```bash
ftp 192.168.56.102
```

Em seguida, foi realizada uma tentativa de autenticação utilizando as credenciais padrão do laboratório.

## 5. Resultado obtido

A conexão com o servidor FTP foi estabelecida com sucesso.

O servidor confirmou a autenticação e apresentou a mensagem:

`230 Login successful.`

A conexão foi encerrada utilizando o comando `bye`.

## 6. Análise técnica

O teste demonstrou que o serviço FTP estava acessível e aceitou as credenciais utilizadas.

Esse resultado evidencia a importância de controlar contas, senhas e permissões de acesso aos serviços de transferência de arquivos.

## 7. Evidências

Captura de tela da conexão FTP e da autenticação realizada com sucesso, armazenada na pasta `imagens/`.

Arquivo: `03-teste-ftp-conexao.png`.

## 8. Preparação da Wordlist

Foi criada uma lista de senhas para fins educacionais, contendo três entradas fictícias e uma credencial padrão do ambiente Metasploitable 2.

Arquivo utilizado: `wordlist-ftp.txt`.

A lista foi conferida com o comando:

```bash
cat wordlist-ftp.txt
```

Finalidade: compreender o funcionamento de listas de senhas em auditorias controladas de autenticação.

## 9. Ferramenta de auditoria

A ferramenta Medusa, versão 2.3, foi identificada e verificada no Kali Linux por meio do comando:

```bash
medusa -V
```

A execução confirmou que a ferramenta está disponível e funcionando no ambiente de laboratório.

Sua utilização será destinada às atividades educacionais de auditoria de autenticação previstas neste projeto.

## 10. Verificação dos módulos do Medusa

Foi executado o comando:

```bash
medusa -d
```

A ferramenta apresentou a relação dos módulos disponíveis na instalação.

Foi confirmada a presença dos seguintes módulos:

- `ftp.mod`: destinado a sessões FTP/FTPS.
- `http.mod`: relacionado a serviços HTTP.
- `smbnt.mod`: relacionado à autenticação SMB/NTLM.

Resultado: módulo FTP disponível na instalação do Medusa 2.3.

## 11. Conclusão

A verificação inicial do serviço FTP foi concluída com sucesso. Foram documentados o acesso ao serviço, a preparação da Wordlist e a disponibilidade da ferramenta Medusa.

Essas atividades servem de base para o estudo de auditoria de autenticação em ambiente controlado.
