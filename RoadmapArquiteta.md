|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|06/04/2019|1.0.0|Primeira versão do documento|Amanda Pires|
|21/04/2019|1.1.0|Ajustes no documento|Amanda Pires|

## Roadmap Arquiteta

### Release 1 - 30/04

#### Definição das [tecnologias](./Tecnologias) a serem utilizadas no projeto 
* Flask para back-end.
* Angular 7 para front-end.
* Mysql para banco de dados relacional.
* Google Cloud Platform para deploy do banco de dados e das imagens docker.

#### Definição arquitetural do projeto
* O desenvolvimento do projeto utilizará [microsserviços](./Microservice).

#### Definição de políticas a serem seguidas no desenvolvimento do projeto
* Política de ***branch***: [Gitflow](./Gitflow)
* [Versionamento semântico](./Versionamento)

#### Criação do sistema de banco de dados
* O diagrama entidade-relacinal(DER) e o [modelagem entidade-relacional(MER)](./DocumentoArquitetura#6-visão-de-dados) foram feitos com o brModelo.
* O modelo físico (scripts) foram criados no mysql workbench: https://github.com/mindsy/mindsy-database-ddl/blob/master/mindsy.sql
* Criação do banco de dados na Google Cloud Platform.

### Auxílio ao time de MDS no desenvolvimento do [Documento de Arquitetura](./DocumentoArquitetura)
* Criação da [Visão Lógica](./DocumentoArquitetura#5-visão-lógica).
* Criação da [Visão de Dados](./DocumentoArquitetura#6-visão-de-dados).
* Criação da [Visão de deploy](./DocumentoArquitetura#7-visão-de-deploy) junto ao [DevOps](./RoadmapDevOps).

#### Estudo sobre computação em nuvem
* Estudo da Google Cloud Platform que será utilizada para deploy das imagens docker e do banco de dados.

### Release 2 - 27/06

#### Deploy em nuvem
* Armazenar os dados em nuvem e possibilitar, junto com [DevOps](./RoadmapDevOps), o deploy automatizado.
* Ajudar time de MDS no desenvolvimento do projeto.