|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|28/03/2019|0.0.1|Criação do documento|Amanda Pires|
|29/03/2019|0.1.0|Tópicos: 1, 1.1, 1.2 |Nathalia Lorena Cardoso|
|29/03/2019|0.2.0|Tópicos: 3, 3.1, 3.1.1, 3.2.1, 3.3, 4, 4.1, 4.2 |Daniel de Sousa|
|29/03/2019|0.3.0|Tópicos: 1.3, 1.4, 1.5, 3, 3.2.2|Débora Vilela|
|03/04/2019|0.4.0|Correção de indentação e ajuste de pequenos erros|Débora Vilela|
|05/04/2019|0.5.0|Criação da visão de deploy|Amanda Pires e Filipe Dias|
|06/04/2019|0.6.0|Criação da visão dos dados|Amanda Pires|
|11/04/2019|0.6.1|Correção/Revisão|João Carlos|
|13/04/2019|0.7.0|Adiconando versão 2 do MER|Amanda Pires|
|13/04/2019|0.8.0|Criando a visão lógica do sistema|Amanda Pires|
|16/04/2019|0.9.0|Adicionando a versão 3 do MER|Amanda Pires|
|21/04/2019|1.0.0|Pequenos ajustes e finalizando o documento|Amanda Pires|
---

## Documento de Arquitetura

### 1. Introdução

<p align="justify">
Este projeto tem como propósito automatizar a realização de testes neuropsicológicos e gerar um diagnóstico mais conclusivo aos pacientes.  Encontra-se neste documento os padrões arquiteturais adotados para demonstrar e especificar o funcionamento da arquitetura para que o sistema MindsY seja desenvolvido.
</p>


#### 1.1. Finalidade

<p align="justify">
Este documento fornece uma visão geral arquitetural abrangente do sistema, utilizando diversas visões arquiteturais e diagramas para representar as funcionalidades e processos que compõem o sistema. O objetivo deste documento é capturar e comunicar as decisões arquiteturais significativas que foram tomadas em relação ao projeto.
</p>


#### 1.2. Escopo

<p align="justify">
MindsY é um sistema em desenvolvimento que proporcionará a automatização de processos repetitivos para psicólogos e neuropsicólogos. Este documento aborda os padrões arquiteturais escolhidos para o desenvolvimento do projeto, com o objetivo de fornecer um método ágil e conclusivo para o acompanhamento de diagnósticos neuropsicológicos. Será exposto nesse documento toda a lógica de construção do sistema, como também, tecnologias utilizadas, implementação, ambientes de trabalho e frameworks.
</p>


#### 1.3. Definições, acrônimos e abreviações

|Sigla|Significado|
|----|------|
|HTML|Hypertext Markup Language (Linguagem de Marcação de Hipertexto)|
|HTTP|Hypertext Transfer Protocol (Protocolo de Transferência de Hipertexto)|
|SQL|Structured Query Language (Linguagem de Consulta Estruturada)|
|WSGI|Web Server Gateway Interface (Porta de Entrada do Servidor Web)|
|API|Application Programming Interface (Interface de Programação de Aplicações)|

#### 1.4. Referências

Alto desempenho, confiável e fácil de usar. Oracle MySQL.Disponível em: (https://www.oracle.com/br/mysql/). Acesso em: 29 de março de 2019.

Microsserviços em poucas palavras. ThoughtWorks. Disponível em: (https://goo.gl/AQNy6p). Acesso em: 28 de março de 2018.

MySQL Workbench. MySQL. Disponível em: (https://www.mysql.com/products/workbench/). Acesso em: 29 de março de 2019.

Rocha, B. C. What the Flask? Pt-1 Introdução ao desenvolvimento web com Python. PythonClub. Disponível em: (https://goo.gl/SfqDYX). Acesso em: 28 de março de 2018.

Architecture overview. Disponível em: (https://angular.io/guide/architecture). Acesso em: 29 de março de 2018.

Google Cloud Platform. Disponível em: (https://cloud.google.com/). Acesso em: 05 de abril de 2019.


#### 1.5. Visão geral

<p align="justify">
O documento tem como intuito abordar de forma detalhada e clara sobre os requisitos do software MindsY, bem como as tecnologias utilizadas para o desenvolvimento do mesmo. Para isso, o documento se estrutura na apresentação do escopo, a definição de arquitetura das tecnologias utilizadas, as metas e restrições que o projeto possui, a visão de dados e lógica utilizada para a elaboração da arquitetura do projeto. Para melhor visibilidade, diagrama de dados e representações gráficas do caso de uso estão representados em seus respectivos tópicos.
</p>


### 2. Representação da arquitetura 

### 3. Metas e restrições da arquitetura

<p align="justify">
Por ser uma aplicação web, a MindsY precisa de conexão com a internet e deve estar apta para uso em diversos navegadores (Google Chrome, Explorer, Firefox, outros).</p>
<p>O software deve ser de fácil entendimento para o cliente, uma vez que o seu uso deverá proporcionar uma redução de tempo para a geração de relatórios neuropsicológicos. Para isso, o uso do Angular 7 no desenvolvimento da interface permite a criação de ambientes amistosos para uma boa interação com o usuário.
</p> 


#### 3.1. Definição arquitetural das tecnologias utilizadas
<p align="justify">
Descreve cada visão que esse documento tem, como a visão de caso de uso, lógica, de dados e de deploy.
<p>

##### 3.1.1. Angular
A implementação do front-end da MindsY será em Angular, que possui uma arquitetura orientada a componentes. Alguns dos principais pilares do Angular são: 

* Component: 
<p align="justify"> 
Uma parte fundamental na elaboração do software, tendo em vista que o Angular é “orientado a componentes”. Os componentes originam uma comunicação entre os serviços e templates de determinada funcionalidade. O Componente Raíz (Root Component) possui tudo o que a aplicação contiver. Uma vantagem nessa divisão da aplicação em pequenas partes, é observada na execução de testes, pois fica mais simples efetuar testes para um pequeno agrupamento do que um maior e mais complexo.</p>

* Module:
<p align="justify">
No Angular, o módulo é um meio para juntar componentes, pipes, que são uma maneira de escrever transformações de valor de exibição que você pode declarar em seu HTML, diretivas, que são marcadores em um elemento DOM (como um atributo) que informam ao Angular para anexar um comportamento especificado a um elemento existente, e serviços que são relacionados de tal forma que podem ser combinados para criar uma aplicação.</p>

* Services:
<p align="justify">
Services são classes que encapsulam alguma funcionalidade e as deixam visíveis para um ou mais componentes por meio de injeção de dependência, ou seja uma dependência de classes, não deveríamos instanciar outra classe manualmente. Essa maneira de estocar as funcionalidades resulta no reuso de código na aplicação.</p>

* Template:
<p align="justify">
São definidos para originar uma view para que o usuário seja capaz de visualizar dados dos componentes. O template possui HTML e diretivas, que dialogam com o Angular e dizem como renderizar os dados.</p>

* Metadata:
<p align="justify">	
Metadata diz ao Angular 2 como processar uma classe, é uma anotação responsável por fazer o mapeamento entre componente e template.</p>

* Data Binding:
<p align="justify">
Data Binding é como o Angular 2 faz para manter sincronizado os dados da tela com os dados do componente. Existem três tipos de Data Binding:
O primeiro é o chamado de interpolação (interpolation), e apenas exibe na tela os dados do atributo contido entre chaves duplas ‘{{ }}’.
O segundo chamamos de bind por propriedade (property binding), que associa um valor para uma variável visível no escopo do Angular 2.
O terceiro é chamado de bind de evento (event binding), que é usado para adicionar uma ação a um elemento. No caso acima ao clicar no botão o método ‘listar’ e’ chamado.</p>

* Routing:
<p align="justify">
Angular Routing é um poderoso sistema de rotas do JavaScript, construído e mantido pela equipe de desenvolvedores Angular, pode ser instalada a partir do pacote @angular/router. Fornece uma biblioteca de routing completa com a possibilidade de ter múltiplas rotas de saída, combinando estratégias e caminhos diferentes, possui fácil acesso aos parâmetros de rota e também, uma rota de segurança para proteger componentes de algum acesso não autorizado.</p>
    
Para ilustrar melhor a arquitetura do angular temos a seguinte imagem:
<p align="center">
  <img width="460" height="300" src="./images/andular_architecture.png">
</p>

##### 3.1.2. Flask
Flask é uma micro-framework desenvolvida em Python baseada em 3 colunas principais:
* Jinja2: <p align="justify">É um template engine escrito em Python que possui a tarefa de renderizar templates. Possui a implementação da maioria das coisas necessárias na construção de templates html e além disso é muito fácil de ser customizado com template filters, macros, por exemplo.</p>

* WerkZeug:<p align="justify"> Biblioteca para desenvolvimento de apps WSGI que é a especificação universal de como a interface deve ser entre um app Python e um web server. Ela possui a implementação básica deste padrão para interceptar requests e lidar com response, controle de cache, cookies, status HTTP, roteamento de urls e também conta com uma poderosa ferramenta de debug.</p>

* Good Intentions:<p align="justify"> Explora bem o mundo pythonico, nos quesitos de legibilidade ele também tenta seguir as premissas do Zen do Python e dentro dessas boas intenções nós temos o fato dele ser um micro-framework deixando que você tenha liberdade de estruturar seu app da maneira que desejar.</p>

##### 3.1.3. MySQL

<p align="justify">
É um dos bancos de dados mais utilizados do mundo em aplicações web, uma vez que é fácil de usar, possui alta confiabilidade e com alto desempenho. O MySQL Workbench é uma das ferramentas visuais utilizadas para manipulação de dados SQL. Com ela, os desenvolvedores possuem maior facilidade para visualização, modelagem, desenvolvimento e administração de dados, tornando possível também a conversão de dados para mais de um tipo de plataforma, como Windows, Linux e outros.</p>
<p>No projeto em questão, o MySQL será utilizado para a criação do banco de dados da MindsY, onde os dados dos pacientes e dos testes ficarão armazenados de forma a serem melhor administrados pelo cliente. Além disso, permitirá o uso do software na plataforma escolhida pelo cliente, sem que haja perda de informações.
</p>


#### 3.3. Arquitetura de Microservice
<p align="justify">A arquitetura de microsserviços se difere do sistema monolítico devido sua abordagem, que separa uma aplicação única em pequenos serviços independentes. Os serviços se comunicam entre si diretamente, possuindo assim, vantagens como a capacidade de se trabalhar em diferentes linguagens, deixar a manutenção do código mais fácil de ser executada, entre outros.
</p>

Veja mais em: [Microservice](https://github.com/fga-eps-mds/2019.1-MindsY/wiki/Microservice)

### 4. Visão de caso de uso

#### 4.1. Atores
<p align="justify">
Os atores do projeto em geral são: paciente e psicólogo. O psicólogo irá conduzir toda a operação do software. O usuário interage com todas as interfaces disponíveis para iniciar e monitorar todas as operações do aplicativo.
</p>

#### 4.2. Realização de caso de uso
<p align="justify">
Uma ideia inicial que representa o interação dos  atores com o projeto está representado a seguir na figura 1.1.
</p>

<p align="center">
  <img width="460" height="300" src="./images/caso-de-uso.jpg">
</p>

### 5. Visão lógica

A visão lógica engloba todos os componentes presentes no sistema assim como suas comunicações.

<p align="center">
  <img src="./images/desenho-microservices.png">
</p>

### 6. Visão de dados

Diagrama Lógico (DL):

[DL-V1](./images/logico.png)

[DL-V2](./images/logico-v2.png)

DL-V3

<p align="center">
  <img src="./images/logico-v3.png">
</p>

### 7. Visão de deploy

O deploy das imagens docker dos microsserviços será feito na Google Cloud Platform por meio do Travis CI.

<p align="center">
  <img src="./images/ci-cloud.png">
</p>

O travis criará a imagem docker e enviará ao **Container Registry** da Google Cloud. O **Kubernetes Engine** será responsável por fazer a implantação dos aplicativos e gerenciar os **pods**. 

<p align="center">
  <img src="./images/deploy-viewer.png">
</p>