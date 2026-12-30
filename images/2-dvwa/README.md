# Etapa 2 — Auditoria web com DVWA

Esta pasta reúne os registros da segunda etapa do projeto, dedicada ao estudo de autenticação em aplicações web por meio do DVWA (*Damn Vulnerable Web Application*), em ambiente virtual controlado. As evidências mostram a preparação do laboratório, o acesso à aplicação e a observação do processo de autenticação.

## Evidências

### 01 — Preparação do laboratório

Registro da restauração da máquina Metasploitable 2 para iniciar a etapa web em um ambiente preparado, sem interferências das atividades anteriores.

![Preparação do laboratório DVWA](./1-configuracao-laboratorio.png)

### 02 — Identificação do IP e conectividade

Identificação do endereço IP da máquina de testes e verificação de sua disponibilidade na rede.

![Endereços e conectividade](./2-enderecos.png)

### 03 — Acesso à página de autenticação

Abertura da página de login do DVWA no navegador e observação das requisições relacionadas à autenticação por meio das ferramentas de desenvolvedor.

![Autenticação DVWA](./3-autenticacao-dvwa.png)

### 04 — Preparação da auditoria de autenticação

Registro da preparação das wordlists utilizadas como material de apoio na avaliação controlada do mecanismo de autenticação.

![Preparação da auditoria](./4-auditoria-autenticacao.png)

### 05 — Análise dos resultados

Evidência dos resultados observados durante a avaliação com a ferramenta Medusa. A atividade identificou uma combinação de credenciais aceita pela aplicação no laboratório.

![Análise dos resultados](./5-analise-resultados.png)

### 06 — Acesso ao DVWA

Registro do acesso à aplicação após a autenticação e da observação da comunicação entre o navegador e o DVWA.

![Acesso ao DVWA](./6-acesso-dvwa.png)

### 07 — Avaliação HTTP com Medusa

Registro da utilização da Medusa no contexto da avaliação controlada do mecanismo de autenticação HTTP da aplicação.

![Auditoria HTTP com Medusa](./7-medusa-http.png)

## Aprendizados da etapa

A etapa ajudou a compreender o fluxo de autenticação de uma aplicação web, a observação de requisições HTTP e os riscos relacionados a credenciais previsíveis e tentativas automatizadas. Também reforçou a importância de senhas robustas e de controles que limitem tentativas indevidas de acesso.

> O DVWA foi utilizado como aplicação intencionalmente vulnerável em um laboratório isolado, exclusivamente para fins educacionais.
