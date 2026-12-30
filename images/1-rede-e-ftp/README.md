# Etapa 1 — Configuração de rede e auditoria FTP

Esta pasta reúne as evidências da primeira etapa do projeto, realizada em um laboratório virtual com Kali Linux e Metasploitable 2. O trabalho começou pela preparação da rede e pelo reconhecimento do ambiente, avançando para o estudo do serviço FTP e de seu mecanismo de autenticação.

## Evidências

### 01 — Configuração da rede

O que foi realizado:

Configuração dos adaptadores de rede das máquinas virtuais Kali Linux e Metasploitable 2 utilizando o modo Host-only no VirtualBox.

Objetivo:

Permitir a comunicação entre as máquinas em um ambiente isolado.

Resultado:

As duas máquinas ficaram preparadas para os testes de conectividade e auditoria.

Captura de tela

![Configuração da rede](./1-configuração-rede.png)

### 02 — Identificação dos endereços IP

O que foi realizado:

Foi realizada uma análise para identificar o endereço IP da máquina Metasploitable 2, simulando uma etapa inicial de reconhecimento de rede.

Objetivo:

Identificar o endereço IP da máquina vulnerável para estabelecer comunicação e direcionar as próximas atividades de auditoria.

Resultado:

O endereço IP da máquina Metasploitable 2 foi identificado, permitindo seu reconhecimento dentro do ambiente de laboratório.

Captura de tela

![Identificação dos endereços IP](./2-endereços-ip.png)

### 03 — Teste de conectividade

O que foi realizado:

Foi utilizado o comando ping -c 3, direcionado ao endereço IP da máquina Metasploitable 2, para verificar sua disponibilidade na rede.

Objetivo:

Confirmar se a máquina alvo estava ativa e respondendo às solicitações de comunicação enviadas pelo Kali Linux.

Resultado:

A máquina respondeu às solicitações de ping, confirmando a conectividade entre as duas máquinas virtuais.

Captura de tela

![Teste de conectividade](./3-teste-conectividade.png)

### 04 — Reconhecimento de portas e serviços

O que foi realizado:

Foi utilizada a ferramenta Nmap, com a opção -sV, para analisar portas específicas da máquina Metasploitable 2 e identificar os serviços associados a elas.

Objetivo:

Verificar quais portas estavam abertas na máquina alvo e obter informações sobre os serviços disponíveis, contribuindo para o reconhecimento inicial do ambiente.

Resultado:

A análise permitiu identificar portas abertas e obter informações sobre os serviços em execução, fornecendo dados importantes para as próximas etapas da auditoria de segurança.

Captura de tela

![Reconhecimento de portas](./4-reconhecimento-portas.png)

### 05 — Preparação de wordlists

O que foi realizado:

Foram utilizados comandos no Kali Linux para criar listas de possíveis nomes de usuários e senhas (wordlists), destinadas ao estudo de mecanismos de autenticação no ambiente de laboratório.

Objetivo:

Compreender como as wordlists são organizadas e utilizadas em atividades controladas de auditoria, permitindo estudar a importância de políticas de senhas seguras.

Resultado:

Foram criadas listas de possíveis usuários e senhas para fins educacionais, servindo como material de apoio para a análise da segurança dos mecanismos de autenticação.

Captura de tela

![Preparação de wordlists](./5-wordlist-auditoria.png)

### 06 — Resultado da auditoria FTP

O que foi realizado:

Foi realizada uma atividade de auditoria de autenticação utilizando a ferramenta Medusa e as wordlists preparadas anteriormente. Durante a análise, foi identificada uma combinação de usuário e senha que permitiu o acesso ao serviço FTP da máquina Metasploitable 2.

Objetivo:

Avaliar a segurança do mecanismo de autenticação FTP e demonstrar os riscos associados ao uso de credenciais vulneráveis ou previsíveis.

Resultado:

A auditoria identificou credenciais válidas para o acesso FTP no ambiente de laboratório. Esse resultado demonstrou a importância de utilizar senhas fortes, evitar credenciais previsíveis e aplicar medidas de proteção contra tentativas automatizadas de autenticação.

Captura de tela

![Resultado da auditoria FTP](./6-resultado-auditoria.png)

### 07 — Conexão FTP

O que foi realizado:

Após a identificação das credenciais durante a auditoria, foi utilizado o cliente FTP do Kali Linux para estabelecer uma conexão com o serviço FTP da máquina Metasploitable 2.

Objetivo:

Verificar se as credenciais identificadas eram válidas e avaliar o acesso disponibilizado pelo serviço FTP no ambiente de laboratório.

Resultado:

A conexão foi estabelecida com sucesso, confirmando que as credenciais identificadas anteriormente permitiam a autenticação no serviço FTP. Com isso, foi possível acessar o diretório disponibilizado pelo servidor.

Captura de tela

![Conexão FTP](./7-conexao.png)

## Aprendizados da etapa

A atividade permitiu praticar a configuração de uma rede virtual, o reconhecimento de hosts, portas e serviços e a análise dos riscos associados à autenticação FTP. Também reforçou a importância de credenciais fortes e de protocolos que protejam as informações transmitidas.

> Todas as atividades foram realizadas exclusivamente no laboratório virtual preparado para fins educacionais.
