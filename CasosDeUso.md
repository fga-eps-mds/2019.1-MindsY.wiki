|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|26/04/2019|0.0.1|Criação do documento|Daniel de Sousa|
|26/04/2019|0.1.0|Adicionando tópico 1|Daniel de Sousa|
|26/04/2019|0.2.0|Adicionando tópico 3|Daniel de Sousa|
|26/04/2019|0.3.0|Adicionando tópico 2|Lude Ribeiro|
|27/04/2019|0.4.0|Adicionando tópicos 6 e 7|Débora Vilela|
|27/04/2019|0.5.0|Adicionando tópicos 4 e 5|Débora Vilela, Nathália Lorena, Pedro Miranda e Lude Ribeiro|
|29/04/2019|0.6.0|Adicionando tópico 3.1, 4.1, 5.1|Daniel de Sousa, Lude Ribeiro, Pedro Henrique|
|29/04/2019|0.6.0|Adicionando tópico 6.1, 7.1|Daniel de Sousa, Lude Ribeiro, Pedro Henrique|
---

## 1.Introdução
<p align="justify">
Este documento apresenta uma visão geral dos casos de uso do software Mindsy, relatando as interações dos atores com as funcionalidades e vice-versa.
</p>

## 2. Cadastrando psicólogo

Nome do caso de uso|Efetuando Login|
|---|---|
|Caso de uso geral||
|Ator Principal|Psicólogo|
|Atores Secundários|-|
|Resumo|Este caso de uso descreve as etapas necessárias para realizar cadastro no sistema|
|Pré-condição|O usuário deve ser um psicólogo|
|Pós-condição|-|
|Ações do ator|Ações do Sistema|
|1. Solicitar cadastro|-|
|-|2. Consultar cliente por seu CRP*|
|-|3. Gravar informações do psicólogo|
|-|4. Enviar email para confirmação de cadastro|
|5. Confirmar o cadastro pelo link enviado ao email do psicólogo|-|
---

<p align="justify">
Não colocou-se o diagrama deste caso de uso devido a  sua simplicidade, mais abaixo, veremos o mesmo juntamento com o caso de uso "efetuando login".
</p>

## 3. Efetuando o login

Nome do caso de uso|Efetuando Login|
|---|---|
|Caso de Uso Geral|-|
|Ator Principal|Psicólogo|
|Atores Secundários|-|
|Resumo|Este caso de uso descreve as etapas percorridas por um psicólogo para fazer o login|
|Pré-condição|O psicólogo deve estár cadastrado|
|Pós-condição|-|
|Ações do ator|Ações do Sistema|
|1. Preencher campos com CRP e senha do psicólogo|-|
|-|2. Verificar o crp e a senha cadastrada|
|3. Solicitar redefinição de senha|-|
|-|4. Mandar um e-mail para redefinição e atualizar senha|
|5. Criar uma conta caso não for registrado|-|
|-|6. Redirecionar o psicólogo para a aba de cadastro|
---

### 3.1. Diagrama de caso de uso
<p align="center">
  <img width="460" height="300" src="./images/caso_login.png">
</p>

## 4. Caminhos da side-bar

|Nome do caso de uso|Caminhos da side-bar|
|---|---|
|Caso de uso geral|-|
|Ator principal|Psicólogo|
|Atores Secundários|-|
|Resumo|Este caso de uso descreve as etapas percorridas por um psicólogo para utilizar a side-bar|
|Pré-condição|Estar logado|
|Pós-condição|-|
|Ações do ator|Ações do sistema|
|1. Home|-|
|-|2. Redirecionar o usuário para a página principal|
|3. Pacientes|-|
|-|4. Abre as opções Geral e Novo|
|5. Geral|-|
|-|6. DIsponibiliza a lista de pacientes ou |
|7. Novo|-|
|-|8. Disponibiliza opções de criar novo teste e novo paciente|
|9. Estatísticas|-|
|-|10. Redireciona para a aba de estatíticas|

---
### 4.1. Diagrama de caso de uso
<p align="center">
  <img width="460" height="300" src="./images/d_sidebar.png">
</p>

## 5. Caminhos da nav-bar

|Nome do caso de uso|Caminhos da side-bar|
|---|---|
|Caso de uso geral|-|
|Ator principal|Psicólogo|
|Atores Secundários|-|
|Resumo|Este caso de uso descreve as etapas percorridas por um psicólogo para utilizar a nav-bar|
|Pré-condição|Estar logado|
|Pós-condição|-|
|Ações do ator|Ações do sistema|
|1. Logo|-|
|-|2. Redireciona para o repositório no Github|
|3. Ícone de perfil|-|
|-|4. Disponibiliza opções de ver perfil, editar perfil e log out|
|5. Ver perfil|-|
|-|6. Redireciona para a aba de visualização de perfil|
|7. Editar perfil|-|
|-|8. Redireciona para a aba de editar perfil|
|9. Log out|-|
|-|10. Redireciona para a tela de login|

### 5.1. Diagrama de caso de uso
<p align="center">
  <img width="460" height="300" src="./images/d_navbar.png">
</p>

## 6. Visualizar perfil de usuário

|Nome do caso de uso|Visualizar perfil do usuário|
|---|---|
|Caso de uso geral|-|
|Ator Principal|Psicólogo|
|Atores Secundários|-|
|Resumo|Este caso de uso descreve as etapas percorridas por um psicólogo para visualização de perfil|
|Pré-condição|O psicólogo deve estar cadastrado e logado|
|Pós condição|-|
|Ações do ator|Ações do sistema|
|1. Acessar o perfil na nav-bar|-|
|2. Clicar em Perfil|-|
|-|3. Redirecionar o usuário para a aba de perfil|
---

### 6.1. Diagrama de caso de uso

<p align="center">
  <img width="460" height="300" src="./images/d_VerPerfil.png">
</p>

## 7. Editar perfil do usuário

|Nome do caso de uso|Editar perfil do usuário|
|---|---|
|Caso de uso geral|-|
|Ator Principal|Psicólogo|
|Atores Secundários|-|
|Resumo|Este caso de uso descreve as etapas percorridas por um psicólogo para edição de perfil|
|Pré-condição|O psicólogo deve estar cadastrado|
|Pós-condição|Guardar as alterações|
|Ações do ator|Ações do sistema|
|1. Acessar perfil na navar|-|
|2. Clicar em Perfil|-|
|-|3. Redirecionar o usuário para a tela de perfil|
|4. Clicar em Editar Perfil|-|
|-|5. Redirecionar o usuário para aba de editar perfil|
|6. Modificar dados desejados|-|
|7. Salvar alterações|3. Salvar as alterações feitas pelo usuário|
|-|8. Redirecionar para a aba de perfil do usuário|
---

### 7.1. Diagrama de caso de uso

<p align="center">
  <img width="460" height="300" src="./images/d_Editar.png">
</p>