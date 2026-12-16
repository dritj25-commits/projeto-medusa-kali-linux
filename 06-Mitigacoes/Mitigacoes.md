# Medidas de Mitigação e Segurança

## 1. Objetivo

Apresentar medidas de segurança para reduzir os riscos identificados durante as atividades de reconhecimento e análise dos serviços FTP, DVWA e SMB no ambiente de laboratório.

## 2. Segurança no serviço FTP

Durante os testes, foi identificada a utilização do serviço vsFTPd 2.3.4, com possibilidade de conexão utilizando credenciais conhecidas do ambiente Metasploitable 2.

### Riscos identificados

- Utilização de credenciais padrão ou facilmente descobertas.
- Possibilidade de acesso indevido ao serviço.
- Exposição de informações durante a transferência de arquivos, caso seja utilizado FTP sem criptografia.

### Medidas recomendadas

- Substituir credenciais padrão por senhas fortes e exclusivas.
- Desabilitar contas e acessos desnecessários.
- Restringir o acesso ao serviço por endereço IP e regras de firewall.
- Preferir SFTP ou FTPS para transferências protegidas.
- Manter o serviço atualizado e monitorar tentativas de autenticação.

## 3. Segurança na aplicação DVWA

Durante a análise do DVWA, foi utilizada a configuração de segurança Low para observar o funcionamento da aplicação e seu código-fonte.

### Riscos identificados

- Recebimento de credenciais por parâmetros GET.
- Utilização de MD5 para processamento de senha.
- Construção de consulta SQL por concatenação de valores recebidos do usuário.

### Medidas recomendadas

- Utilizar consultas SQL parametrizadas para evitar injeção de SQL.
- Armazenar senhas com algoritmos apropriados, como Argon2id.
- Evitar transmitir credenciais em parâmetros GET.
- Utilizar HTTPS para proteger a comunicação.
- Implementar limitação de tentativas de login e mecanismos de bloqueio.
- Validar e tratar corretamente os dados recebidos.
- Manter a aplicação e suas dependências atualizadas.

## 4. Segurança no serviço SMB

Durante os testes, foi identificada a disponibilidade dos serviços SMB nas portas 139 e 445, além da possibilidade de listar compartilhamentos e acessar anonimamente o compartilhamento tmp.

### Riscos identificados

- Permissão de acesso anônimo aos compartilhamentos.
- Exposição de arquivos e diretórios a usuários não autenticados.
- Possibilidade de configurações inadequadas de permissões.

### Medidas recomendadas

- Desabilitar o acesso anônimo ou guest quando não for necessário.
- Exigir autenticação para acessar compartilhamentos.
- Aplicar o princípio do menor privilégio.
- Revisar as permissões de leitura e escrita.
- Desabilitar compartilhamentos desnecessários.
- Manter o Samba atualizado.
- Monitorar acessos e atividades suspeitas.

## 5. Recomendações gerais

Além das medidas específicas para cada serviço, algumas práticas contribuem para a segurança de todo o ambiente:

- Manter sistemas operacionais e aplicações atualizados.
- Utilizar senhas fortes e exclusivas.
- Configurar corretamente firewalls e permissões.
- Monitorar registros de acesso e eventos de segurança.
- Realizar avaliações periódicas de vulnerabilidades.
- Documentar os testes e as medidas corretivas adotadas.

## 6. Considerações finais

As atividades realizadas demonstraram como configurações inadequadas, serviços expostos e permissões excessivas podem aumentar os riscos de segurança.

A aplicação das medidas de mitigação apresentadas contribui para reduzir a superfície de ataque, proteger informações e melhorar a segurança dos sistemas.

Este laboratório reforçou a importância de identificar possíveis vulnerabilidades, compreender seus impactos e propor medidas de correção em um ambiente controlado.
