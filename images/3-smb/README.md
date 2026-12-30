# Etapa 3 — Auditoria do serviço SMB

Esta pasta reúne as evidências da terceira etapa do projeto, voltada ao reconhecimento e à avaliação do serviço SMB (*Server Message Block*) disponibilizado pela máquina Metasploitable 2. Os registros documentam a preparação do ambiente, a coleta de informações sobre o serviço e a avaliação controlada de autenticação.

## Evidências

### 01 — Preparação do laboratório

Registro da restauração da máquina Metasploitable 2 para iniciar a etapa SMB em um ambiente preparado.

![Preparação do laboratório SMB](./1-configuracao-laboratorio.png)

### 02 — Identificação do IP e conectividade

Identificação do endereço IP da máquina de testes e verificação de sua disponibilidade na rede.

![Endereços e conectividade](./2-enderecos.png)

### 03 — Coleta de informações

Registro da coleta de informações sobre os serviços relacionados ao SMB, contribuindo para o reconhecimento do ambiente.

![Coleta de informações SMB](./3-coleta-informacoes.png)

### 04 — Análise dos serviços e grupo de trabalho

Evidência da análise das informações disponibilizadas pelo serviço SMB, incluindo a identificação do grupo de trabalho associado à máquina.

![Análise dos serviços SMB](./4-analise-servicos.png)

### 05 — Preparação da auditoria

Preparação das wordlists utilizadas como apoio à avaliação controlada do mecanismo de autenticação SMB.

![Preparação da auditoria SMB](./5-preparacao-auditoria.png)

### 06 — Auditoria de autenticação SMB

Registro da avaliação de autenticação no serviço SMB, realizada no laboratório com as listas preparadas anteriormente.

![Auditoria de autenticação SMB](./6-auditoria-smb.png)

### 07 — Resultado da auditoria

Evidência da autenticação realizada após a identificação de credenciais aceitas pelo serviço no ambiente de testes.

![Resultado da auditoria SMB](./7-resultado-auditoria.png)

## Aprendizados da etapa

A atividade permitiu conhecer melhor o serviço SMB, observar informações de compartilhamento e estudar os riscos relacionados ao uso de credenciais fracas. Também reforçou a importância de restringir acessos, utilizar senhas fortes e manter os serviços de rede configurados de forma segura.

> Todas as atividades foram realizadas em ambiente virtual de laboratório, com finalidade exclusivamente educacional.
