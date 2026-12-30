# Etapa 3 — Auditoria do serviço SMB

Esta pasta reúne as evidências da terceira etapa do projeto, voltada ao reconhecimento e à avaliação do serviço SMB (*Server Message Block*) disponibilizado pela máquina Metasploitable 2. Os registros documentam a preparação do ambiente, a coleta de informações sobre o serviço e a avaliação controlada de autenticação.

## Evidências

### 01 — Preparação do laboratório

O que foi realizado:

Foi realizado um reset na máquina Metasploitable 2, restaurando seu estado inicial para iniciar uma nova etapa do laboratório. O procedimento permitiu deixar o ambiente preparado, sem alterações decorrentes das atividades anteriores.

Objetivo:

Preparar a máquina vulnerável para as atividades de auditoria de segurança relacionadas ao protocolo SMB (Server Message Block), garantindo um ambiente inicial para os novos testes.

Resultado:

A máquina foi restaurada e preparada para o início da terceira etapa do projeto, permitindo dar continuidade aos estudos sobre segurança e compartilhamento de arquivos em redes.

Captura de tela

![Preparação do laboratório SMB](./1-configuracao-laboratorio.png)

### 02 — Identificação do IP e conectividade

O que foi realizado:

Foi realizada uma análise para identificar o endereço IP da máquina Metasploitable 2. Após a identificação, foi utilizado o comando ping para verificar se a máquina estava ativa e respondendo na rede.

Objetivo:

Identificar o endereço IP da máquina vulnerável e confirmar a comunicação entre o Kali Linux e a Metasploitable 2 antes de iniciar as atividades de auditoria SMB.

Resultado:

O endereço IP da máquina foi identificado e o teste de conectividade confirmou que ela estava online, permitindo dar continuidade à preparação dos testes relacionados ao protocolo SMB.

Captura de tela

![Endereços e conectividade](./2-enderecos.png)

### 03 — Coleta de informações

O que foi realizado:

Foi utilizado um comando de análise para coletar informações sobre os serviços disponíveis na máquina Metasploitable 2, com foco no protocolo SMB. A atividade teve como finalidade identificar possíveis falhas de segurança e obter informações que auxiliassem na escolha das ferramentas de análise.

Objetivo:

Investigar os serviços relacionados ao SMB, reconhecer possíveis vulnerabilidades e compreender quais pontos da máquina poderiam apresentar riscos à segurança.

Resultado:

A coleta de informações permitiu identificar características do serviço SMB e possíveis fragilidades presentes no ambiente, fornecendo uma base para as próximas etapas da auditoria.

Captura de tela

![Coleta de informações SMB](./3-coleta-informacoes.png)

### 04 — Análise dos serviços e grupo de trabalho

O que foi realizado:

Foi realizada uma análise dos serviços de rede da máquina Metasploitable 2, com foco nas informações disponibilizadas pelo protocolo SMB. Durante essa análise, também foi identificado o grupo de trabalho ao qual a máquina pertencia.

Objetivo:

Compreender a organização da máquina dentro da rede e identificar informações sobre seu ambiente de compartilhamento, contribuindo para o reconhecimento da estrutura SMB.

Resultado:

Foi possível identificar o grupo de trabalho associado à máquina, complementando as informações coletadas anteriormente e ampliando o conhecimento sobre a configuração do serviço SMB.

Captura de tela

![Análise dos serviços SMB](./4-analise-servicos.png)

### 05 — Preparação da auditoria

O que foi realizado:

Foram criadas wordlists contendo possíveis nomes de usuários e senhas, utilizando o Kali Linux como preparação para a atividade de auditoria do serviço SMB.

Objetivo:

Compreender como as listas de palavras são organizadas e utilizadas em avaliações controladas de segurança, além de estudar os riscos relacionados ao uso de credenciais previsíveis.

Resultado:

As wordlists foram preparadas para a etapa de análise de autenticação SMB, servindo como material de apoio para avaliar a segurança das credenciais no ambiente de laboratório.

Captura de tela

![Preparação da auditoria SMB](./5-preparacao-auditoria.png)

### 06 — Auditoria de autenticação SMB

O que foi realizado:

Foi realizada uma auditoria de autenticação no serviço SMB da máquina Metasploitable 2, utilizando as wordlists preparadas na etapa anterior. Durante a atividade, foram avaliadas possíveis combinações de usuários e senhas para verificar a segurança do processo de autenticação.

Objetivo:

Analisar a resistência do serviço SMB ao uso de credenciais previsíveis e compreender os riscos relacionados a senhas fracas ou combinações de acesso inadequadas.

Resultado:

A atividade permitiu identificar uma combinação de usuário e senha aceita pelo serviço SMB, demonstrando a importância de utilizar credenciais fortes e adotar medidas de proteção contra tentativas repetidas de autenticação.

Captura de tela
![Auditoria de autenticação SMB](./6-auditoria-smb.png)

### 07 — Resultado da auditoria

O que foi realizado:

Após a identificação das credenciais aceitas pelo serviço SMB, foi realizada a autenticação na máquina Metasploitable 2, utilizando o usuário e a senha identificados durante a auditoria.

Objetivo:

Verificar se as credenciais encontradas permitiam o acesso ao serviço SMB e compreender os riscos relacionados ao uso de senhas vulneráveis.

Resultado:

A autenticação foi realizada com sucesso, permitindo o acesso à máquina por meio do serviço SMB. O resultado demonstrou a importância de utilizar senhas fortes e implementar mecanismos de proteção contra tentativas indevidas de acesso.

Captura de tela

![Resultado da auditoria SMB](./7-resultado-auditoria.png)

## Aprendizados da etapa

A atividade permitiu conhecer melhor o serviço SMB, observar informações de compartilhamento e estudar os riscos relacionados ao uso de credenciais fracas. Também reforçou a importância de restringir acessos, utilizar senhas fortes e manter os serviços de rede configurados de forma segura.

> Todas as atividades foram realizadas em ambiente virtual de laboratório, com finalidade exclusivamente educacional.
