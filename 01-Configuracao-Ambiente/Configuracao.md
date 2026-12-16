# Configuração do Ambiente de Laboratório

## 1. Objetivo

Preparar um ambiente virtual isolado para realizar testes de segurança utilizando Kali Linux, Metasploitable 2 e a ferramenta Medusa.

## 2. Máquina hospedeira

Computador utilizado para executar as máquinas virtuais:

- Sistema operacional: Windows 11.
- Processador: Intel Core i7-1165G7 (11ª geração).
- Memória RAM: 16 GB.
- Virtualização: habilitada.
- Unidade SSD (C:): 46,3 GB livres de 237 GB.
- Unidade D: 184 GB livres de 222 GB.

## 3. Ferramenta de virtualização

- Software: Oracle VM VirtualBox.
- Finalidade: criação e gerenciamento das máquinas virtuais utilizadas no laboratório.

## 4. Máquina virtual Kali Linux

Configurações:

- Sistema operacional: Kali Linux.
- Memória RAM: 4096 MB (4 GB).
- Processadores: 2.
- Adaptador de rede: Host-Only Adapter.

Verificações realizadas:

- Inicialização do sistema: concluída.
- Conexão com a internet: testada com sucesso.
- Atualização dos pacotes: concluída sem erros.
- Comunicação de rede: testada com sucesso.

## 5. Máquina virtual Metasploitable 2

Configurações:

- Sistema operacional: Metasploitable 2.
- Software de virtualização: Oracle VM VirtualBox.
- Adaptador de rede: Host-Only Adapter.
- Finalidade: ambiente vulnerável destinado aos testes de segurança.

## 6. Configuração de rede

Foi utilizada a modalidade Host-Only para permitir a comunicação entre as máquinas virtuais em um ambiente isolado.

Endereços IP confirmados:

- Kali Linux: 192.168.56.103.
- Metasploitable 2: 192.168.56.102.
- Máscara de rede: 255.255.255.0.

## 7. Testes de conectividade

Foi realizado um teste de comunicação entre as máquinas virtuais utilizando o comando:

```bash
ping -c 4 192.168.56.102
```

Resultado obtido:

- Pacotes transmitidos: 4.
- Pacotes recebidos: 4.
- Perda de pacotes: 0%.
- Tempo médio de resposta: 1,720 ms.

O teste confirmou a comunicação entre o Kali Linux e o Metasploitable 2.

## 8. Conclusão

A configuração inicial do ambiente virtual foi realizada com sucesso, permitindo iniciar as atividades práticas de reconhecimento e auditoria de segurança.

As evidências da configuração serão armazenadas na pasta `imagens/` do projeto.
