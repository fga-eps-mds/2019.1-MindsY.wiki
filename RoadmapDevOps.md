|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|05/04/2019|1.0.0|Primeira versão do documento|Filipe Dias|

## Roadmap DevOps

### Release 1 - 30/04

#### Definição do Docker 
* Os desenvolvedores poderão buildar o projeto através do comando ```docker-compose up ```

#### Definição de Stages da IC
* Os desenvolvedores poderão verificar se o código atende os critérios de aceitação através dos Stages definidos no Travis-CI

- [ ] Build sendo executada com o Travis CI
- [ ] [Stages definidos](https://github.com/fga-eps-mds/2019.1-MindsY/tree/feature/definir-stages-travis-ci) na integração contínua. 

### Release 2 - 27/06

#### CI/CD
* Armazenar builds em nuvem
* Realizar o deploy contínuo toda vez que uma versão estável é gerada

#### Definição de testes
* Definir os testes que serão prioritários ao sistema. Dentre eles, destacam-se:

- [ ] Teste de integração
- [ ] Teste unitário
- [ ] Teste de estresse

#### Cobertura de Testes
- [ ] Cobertura de Testes superior à 90% e validada pelo Travis CI / Sonar