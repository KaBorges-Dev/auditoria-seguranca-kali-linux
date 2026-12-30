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

Identificação dos endereços IP utilizados pelas máquinas do laboratório para reconhecer os dispositivos na rede.

![Identificação dos endereços IP](./2-endereços-ip.png)

### 03 — Teste de conectividade

Verificação da comunicação entre as máquinas virtuais por meio de um teste de conectividade.

![Teste de conectividade](./3-teste-conectividade.png)

### 04 — Reconhecimento de portas e serviços

Uso do Nmap para observar portas disponíveis e identificar serviços em execução na máquina de testes.

![Reconhecimento de portas](./4-reconhecimento-portas.png)

### 05 — Preparação de wordlists

Preparação de listas de usuários e senhas para a atividade educacional de avaliação de autenticação no serviço FTP.

![Preparação de wordlists](./5-wordlist-auditoria.png)

### 06 — Resultado da auditoria FTP

Registro do resultado da avaliação controlada de autenticação, que demonstrou a aceitação de credenciais previsíveis pelo serviço do laboratório.

![Resultado da auditoria FTP](./6-resultado-auditoria.png)

### 07 — Conexão FTP

Evidência da conexão ao serviço FTP após a validação das credenciais no ambiente de testes.

![Conexão FTP](./7-conexao.png)

## Aprendizados da etapa

A atividade permitiu praticar a configuração de uma rede virtual, o reconhecimento de hosts, portas e serviços e a análise dos riscos associados à autenticação FTP. Também reforçou a importância de credenciais fortes e de protocolos que protejam as informações transmitidas.

> Todas as atividades foram realizadas exclusivamente no laboratório virtual preparado para fins educacionais.
