# auditoria-seguranca-kali-linux
Projeto prático de auditoria de segurança em ambiente controlado utilizando Kali Linux, Metasploitable 2, Medusa e DVWA.

# Auditoria de Segurança com Kali Linux e Metasploitable 2

## Sobre o projeto

Este projeto foi desenvolvido como parte do curso de Cibersegurança da DIO, patrocinado pelo Santander.

O objetivo foi colocar em prática os conhecimentos adquiridos durante as aulas, utilizando máquinas virtuais para estudar conceitos de redes, identificação de serviços, autenticação e análise de vulnerabilidades em um ambiente controlado.

Durante o desenvolvimento, utilizei o Kali Linux como máquina de auditoria e o Metasploitable 2 como ambiente de testes.

## Objetivos

- Compreender o funcionamento de uma rede entre máquinas virtuais.
- Identificar endereços IP e verificar a comunicação entre as máquinas.
- Reconhecer serviços e portas disponíveis.
- Estudar o funcionamento do FTP, HTTP e SMB.
- Conhecer ferramentas de auditoria, como Nmap e Medusa.
- Documentar os procedimentos e resultados obtidos.

## Ambiente utilizado

| Componente | Descrição |
|---|---|
| Máquina de auditoria | Kali Linux |
| Máquina de testes | Metasploitable 2 |
| Virtualização | VirtualBox |
| Rede | Host-only |
| Ferramentas | Nmap, Medusa e cliente FTP |
| Aplicação web | DVWA |

## Etapas do projeto

### 1. Configuração de rede e reconhecimento

Nesta etapa, configurei a comunicação entre as duas máquinas virtuais, identifiquei seus endereços IP e realizei testes de conectividade.

Também utilizei o Nmap para identificar portas abertas e serviços disponíveis no ambiente.

### 2. Auditoria FTP

Nesta etapa, estudei o funcionamento do protocolo FTP e sua comunicação entre cliente e servidor.

Foi realizada a identificação do serviço, análise de sua versão e verificação da autenticação e da listagem de diretórios disponibilizada pelo servidor.

Também estudei os riscos relacionados à utilização de credenciais fracas e à ausência de criptografia no FTP tradicional.

### 3. Auditoria web com DVWA

Nesta etapa, utilizei a aplicação DVWA para estudar conceitos de segurança em aplicações web e compreender os riscos relacionados aos mecanismos de autenticação.

Também explorei o funcionamento da ferramenta Medusa no contexto de auditoria controlada.

### 4. Auditoria SMB

Nesta etapa, estudei o serviço SMB, sua identificação na rede e os aspectos relacionados ao compartilhamento de arquivos e à autenticação.

Foram documentadas as informações coletadas durante a análise do serviço.

## Ferramentas e tecnologias

- Kali Linux
- Metasploitable 2
- VirtualBox
- Nmap
- Medusa
- FTP
- DVWA
- SMB
- GitHub

## Aprendizados

O desenvolvimento deste projeto permitiu colocar em prática conceitos de redes de computadores e segurança da informação.

Também pude compreender melhor o funcionamento de serviços como FTP e SMB, além de conhecer ferramentas utilizadas em processos de reconhecimento e auditoria de segurança.

Outro aprendizado importante foi a documentação das atividades, organização das evidências e utilização do GitHub como portfólio técnico.

## Observações

Todas as atividades foram realizadas em ambiente virtual de laboratório, com máquinas configuradas para fins educacionais.

As evidências apresentadas neste repositório representam as etapas desenvolvidas durante o projeto.

---

**Curso DIO:** Santander - Cibersegurança do Zero a prática

**Autor:** Kaua Borges

![Configuração da rede](./images/01-rede-e-ftp/1-configuracao-rede.png)
