# Projeto Medusa – Auditoria de Segurança com Kali Linux

**Projeto prático de estudos em Engenharia de Cibersegurança e Segurança da Informação.**

## 1. Apresentação

Este projeto foi desenvolvido com o objetivo de adquirir conhecimentos práticos sobre reconhecimento de serviços, análise de mecanismos de autenticação, identificação de configurações inseguras e medidas de mitigação.

O laboratório utiliza Kali Linux, Metasploitable 2 e DVWA (Damn Vulnerable Web Application), em um ambiente virtual isolado.

As atividades foram realizadas para fins educacionais, utilizando ferramentas de segurança e documentação dos resultados obtidos.

## 2. Objetivos

- Configurar um laboratório virtual de segurança.
- Identificar portas abertas e serviços de rede.
- Conhecer o funcionamento das ferramentas de auditoria.
- Analisar serviços FTP e SMB.
- Examinar mecanismos de autenticação em aplicações Web.
- Identificar possíveis riscos de segurança.
- Documentar evidências e propor medidas de mitigação.

## 3. Ferramentas e tecnologias

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema operacional para testes de segurança |
| Medusa 2.3 | Ferramenta de auditoria de autenticação |
| Nmap | Reconhecimento de portas e serviços |
| FTP Client | Verificação de conexão FTP |
| SMBClient | Análise de compartilhamentos SMB |
| VirtualBox | Virtualização do laboratório |
| Metasploitable 2 | Máquina virtual vulnerável para estudos |
| DVWA | Aplicação Web vulnerável para estudos |

## 4. Ambiente de laboratório

O ambiente foi configurado no Oracle VM VirtualBox, utilizando uma rede Host-Only, que permite a comunicação entre as máquinas virtuais em uma rede isolada do ambiente externo.

- **Máquina de auditoria:** Kali Linux.
- **Máquina de testes:** Metasploitable 2.
- **Aplicação Web:** DVWA.
- **Tipo de rede:** Host-Only.

## 5. Etapas do projeto

A documentação foi organizada em seis etapas:

1. [Configuração do ambiente](01-Configuracao-Ambiente/)
2. [Reconhecimento de portas e serviços](02-Reconhecimento/)
3. [Testes e análise FTP](03-Testes-FTP/)
4. [Análise da aplicação DVWA](04-Testes-DVWA/)
5. [Reconhecimento e análise SMB](05-Testes-SMB/)
6. [Medidas de mitigação](06-Mitigacoes/)

## 6. Medusa – Instalação e verificação

A ferramenta Medusa foi instalada no Kali Linux.

Durante a atividade, foram realizadas:

- Verificação da versão instalada.
- Identificação dos módulos disponíveis.
- Verificação dos módulos FTP, HTTP e SMB.
- Preparação de uma lista de senhas para estudo.

**Observação:** nesta etapa, não foi realizada uma execução de força bruta com o Medusa. O trabalho concentrou-se na instalação, configuração e verificação dos recursos disponíveis.

## 7. Evidências do laboratório

As capturas de tela das atividades foram organizadas na pasta:

[📁 Acessar imagens e evidências](imagens/)

As imagens registram etapas da configuração do ambiente, reconhecimento de serviços, testes FTP, análise DVWA e verificações SMB.

## 8. Aprendizados desenvolvidos

O projeto permitiu desenvolver conhecimentos iniciais sobre:

- Reconhecimento de redes e serviços.
- Identificação de portas abertas.
- Protocolos FTP e SMB.
- Análise de mecanismos de autenticação.
- Identificação de configurações inseguras.
- Utilização de ferramentas do Kali Linux.
- Documentação técnica e medidas de segurança.

## 9. Conclusão

O desenvolvimento deste laboratório proporcionou uma experiência prática inicial em Segurança da Informação, permitindo relacionar conceitos teóricos com atividades realizadas em um ambiente virtual controlado.

A experiência reforçou a importância de identificar riscos, compreender possíveis vulnerabilidades e propor medidas de proteção para sistemas e aplicações.

[📄 Consultar a conclusão completa](Conclus%C3%A3o.md)

## 10. Aviso de segurança

Todas as atividades foram realizadas em ambiente virtual controlado, com finalidade exclusivamente educacional.

Os testes foram direcionados às máquinas e aplicações preparadas para o laboratório.

---

**Projeto desenvolvido para fins de estudo em Engenharia de Cibersegurança.**
