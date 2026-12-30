# Etapa 2 — Auditoria web com DVWA

Esta pasta reúne os registros da segunda etapa do projeto, dedicada ao estudo de autenticação em aplicações web por meio do DVWA (*Damn Vulnerable Web Application*), em ambiente virtual controlado. As evidências mostram a preparação do laboratório, o acesso à aplicação e a observação do processo de autenticação.

## Evidências

### 01 — Preparação do laboratório

O que foi realizado:

Foi realizado um reset na máquina Metasploitable 2, restaurando o ambiente para iniciar uma nova etapa do laboratório. Esse procedimento foi solicitado pelo curso para garantir que os testes da etapa web começassem a partir de um ambiente limpo.

Objetivo:

Preparar a máquina vulnerável para as atividades de auditoria de segurança web utilizando o DVWA (Damn Vulnerable Web Application), evitando interferências de atividades anteriores.

Resultado:

A máquina foi restaurada e preparada para o início da segunda etapa do projeto, permitindo prosseguir com os estudos de segurança em aplicações web.

Captura de tela

![Preparação do laboratório DVWA](./1-configuracao-laboratorio.png)

### 02 — Identificação do IP e conectividade

O que foi realizado:

Foi realizada uma análise para identificar o endereço IP da máquina Metasploitable 2. Em seguida, foi utilizado o comando ping para verificar se a máquina estava ativa e respondendo na rede.

Objetivo:

Identificar o endereço IP da máquina vulnerável e confirmar a comunicação entre o Kali Linux e a Metasploitable 2 antes de iniciar os testes de segurança web.

Resultado:

O endereço IP da máquina foi identificado e o teste de conectividade confirmou que ela estava online, permitindo dar continuidade à preparação do ambiente DVWA.

Captura de tela

![Endereços e conectividade](./2-enderecos.png)

### 03 — Acesso à página de autenticação

O que foi realizado:

Foi acessada a aplicação DVWA pelo navegador, utilizando o endereço IP da máquina Metasploitable 2 seguido do caminho /dvwa/login.php. Em seguida, foram abertas as ferramentas de desenvolvedor do navegador (F12) para observar as requisições e respostas relacionadas ao processo de autenticação.

Objetivo:

Analisar o comportamento da página de login e compreender como a aplicação web realiza a comunicação durante o processo de autenticação, observando os elementos envolvidos nas requisições HTTP.

Resultado:

Foi possível visualizar informações sobre a comunicação entre o navegador e a aplicação durante o processo de login, permitindo iniciar a análise do funcionamento da autenticação no DVWA.

Captura de tela

![Autenticação DVWA](./3-autenticacao-dvwa.png)

### 04 — Preparação da auditoria de autenticação

O que foi realizado:

Foram criadas wordlists contendo possíveis nomes de usuários e senhas, utilizando o Kali Linux como preparação para a atividade de auditoria de autenticação da aplicação DVWA.

Objetivo:

Compreender a utilização de listas de palavras em avaliações controladas de segurança e analisar os riscos relacionados ao uso de credenciais previsíveis.

Resultado:

As wordlists foram preparadas para a etapa de análise da autenticação, servindo como material de apoio para estudar a resistência da aplicação a tentativas automatizadas de acesso.

Captura de tela

![Preparação da auditoria](./4-auditoria-autenticacao.png)

### 05 — Análise dos resultados

O que foi realizado:

Foi realizada uma avaliação controlada da autenticação do DVWA utilizando a ferramenta Medusa e as wordlists criadas anteriormente. Durante a atividade, foi identificada uma combinação de usuário e senha aceita pela aplicação logo na primeira tentativa bem-sucedida.

Objetivo:

Avaliar a resistência do mecanismo de autenticação da aplicação web diante de tentativas automatizadas e compreender os riscos relacionados ao uso de credenciais previsíveis.

Resultado:

A atividade identificou credenciais válidas para autenticação no DVWA. O resultado demonstrou a importância de utilizar senhas fortes e implementar mecanismos de proteção contra tentativas automatizadas de acesso.

Captura de tela

![Análise dos resultados](./5-analise-resultados.png)

### 06 — Acesso ao DVWA

O que foi realizado:

Após a identificação das credenciais durante a auditoria, elas foram utilizadas para realizar a autenticação na aplicação DVWA. Em seguida, foram abertas as ferramentas de desenvolvedor do navegador (F12) para observar as requisições e respostas geradas durante o acesso.

Objetivo:

Validar o acesso à aplicação utilizando as credenciais identificadas e analisar como o DVWA se comporta durante o processo de autenticação, incluindo sua comunicação com o navegador.

Resultado:

O acesso à aplicação foi realizado com sucesso. A inspeção pelas ferramentas de desenvolvedor permitiu observar informações relacionadas à comunicação entre o navegador e o DVWA, contribuindo para a compreensão do funcionamento da autenticação web.

Captura de tela
![Acesso ao DVWA](./6-acesso-dvwa.png)

### 07 — Avaliação HTTP com Medusa

O que foi realizado:

Foi utilizada a ferramenta Medusa, por meio do terminal do Kali Linux, para realizar uma avaliação controlada do mecanismo de autenticação HTTP da aplicação DVWA.

Objetivo:

Compreender como ferramentas de auditoria podem avaliar mecanismos de autenticação web e identificar possíveis fragilidades relacionadas à proteção de credenciais.

Resultado:

A atividade permitiu observar o funcionamento da ferramenta Medusa durante a avaliação da autenticação HTTP, complementando os resultados obtidos nas etapas anteriores do laboratório.

Captura de tela

![Auditoria HTTP com Medusa](./7-medusa-http.png)

## Aprendizados da etapa

A etapa ajudou a compreender o fluxo de autenticação de uma aplicação web, a observação de requisições HTTP e os riscos relacionados a credenciais previsíveis e tentativas automatizadas. Também reforçou a importância de senhas robustas e de controles que limitem tentativas indevidas de acesso.

> O DVWA foi utilizado como aplicação intencionalmente vulnerável em um laboratório isolado, exclusivamente para fins educacionais.
