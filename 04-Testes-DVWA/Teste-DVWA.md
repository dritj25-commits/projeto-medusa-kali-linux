# Testes DVWA – Damn Vulnerable Web Application

## 1. Objetivo

Realizar testes controlados na aplicação DVWA para compreender vulnerabilidades relacionadas à autenticação e identificar a importância das configurações de segurança em aplicações Web.

## 2. Ambiente utilizado

- Kali Linux.
- Metasploitable 2.
- Damn Vulnerable Web Application (DVWA).
- Navegador Web.
- Ambiente virtual isolado (Host-Only).

## 3. Acesso à aplicação

Foi realizado o acesso à aplicação DVWA por meio do navegador Web, utilizando o endereço IP da máquina de laboratório.

A página inicial foi carregada com sucesso, confirmando a disponibilidade da aplicação.

**Evidência:** `07-acesso-dvwa.png`.

## 4. Configuração de segurança

Foi acessada a área de configurações de segurança da aplicação.

O nível de segurança foi definido como Low (baixo), permitindo observar o comportamento de uma aplicação com proteções reduzidas.

**Evidência:** `08-configuracao-seguranca-dvwa.png`.

## 5. Identificação da funcionalidade

Foi acessada a funcionalidade Security e, posteriormente, a opção Brute Force.

Essa funcionalidade permite estudar os mecanismos de autenticação e as respostas da aplicação diante de tentativas de login.

**Evidência:** `09-dvwa-security-low.png`.

## 6. Análise do formulário Brute Force

Foi identificado o formulário de autenticação, contendo campos para usuário e senha.

A funcionalidade foi utilizada para compreender como aplicações Web processam tentativas de autenticação.

**Evidência:** `10-dvwa-formulario-bruteforce.png`.

## 7. Verificação de autenticação incorreta

Foi realizada uma tentativa de autenticação com dados incorretos.

A aplicação apresentou uma mensagem indicando falha no login.

Esse comportamento permitiu observar a resposta do sistema diante de credenciais inválidas.

**Evidência:** `11-dvwa-login-incorreto.png`.

## 8. Análise do código-fonte

Foi realizada a consulta ao código-fonte da funcionalidade Brute Force para observar como a aplicação processa os dados enviados pelo formulário.

A análise permitiu compreender a importância da validação de entradas, do tratamento de autenticação e da utilização de consultas seguras ao banco de dados.

**Evidência:** `12-dvwa-codigo-fonte.png`.

## 9. Análise técnica

Os testes demonstraram a importância de implementar mecanismos de proteção nos processos de autenticação de aplicações Web.

Entre os principais controles recomendados estão:

- Limitação de tentativas de login.
- Utilização de senhas fortes.
- Armazenamento seguro de senhas com algoritmos modernos de hash.
- Validação adequada dos dados recebidos.
- Utilização de consultas SQL parametrizadas.
- Monitoramento de tentativas suspeitas.
- Uso de HTTPS.

A configuração Low foi utilizada exclusivamente para fins educacionais, em ambiente controlado.

## 10. Conclusão

A atividade permitiu conhecer a funcionalidade Brute Force do DVWA, observar respostas de autenticação e realizar uma análise inicial do código-fonte.

Os conhecimentos adquiridos contribuem para compreender riscos relacionados à autenticação Web e a importância da implementação de mecanismos de proteção.

Todos os testes foram realizados em ambiente virtual isolado e autorizado.
