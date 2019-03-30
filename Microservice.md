|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|29/03/2019|1.0.0|Documento inicial|Amanda Pires|
|30/03/2019|1.0.1|Corrigindo pequenos erros|Filipe Dias e Amanda Pires|

---

## Arquitetura de Microsserviços

Microsserviços são uma abordagem de arquitetura para a criação de aplicações. Ela surgiu como forma de resolver muitos problemas de uma aplicação que utiliza arquitetura monolítica. Mas afinal, como funciona uma aplicação monolítica?

A arquitetura monolítica é um padrão comumente usado para o desenvolvimento de aplicações corporativas. Esse padrão funciona razoavelmente bem para pequenas aplicações, pois o desenvolvimento, testes e implantação de pequenas aplicações monolíticas é relativamente simples. No entanto, para aplicações grandes e complexas, a arquitetura monolítica torna-se um obstáculo ao desenvolvimento e implantação, dificulta a utilização de uma entrega contínua, além de limitar a adoção de novas tecnologias. Isso se deve porque em uma aplicação monolítica, a divisão se dá em **front-side**, **server-side** e **database**, e toda a regra de negócio e funcionalidade da aplicação estão em um único lugar centralizado, em uma única aplicação.

Dessa forma, caso haja um problema em uma única funcionalidade em produção, toda a aplicação pode fica comprometida. E, também, quando se deseja adicionar uma funcionalidade na aplicação, todo o pacote deve ser compilado. Consequentemente, o tempo de desenvolvimento e entregas aumenta proporcionalmente ao risco da aplicação.

O que diferencia a arquitetura de microsserviços das abordagens monolíticas tradicionais é como ela decompõe a aplicação por funções básicas. Cada função é denominada um serviço e pode ser criada e implantada de maneira independente. Isso significa que cada serviço individual pode funcionar ou falhar sem comprometer os demais.

<p align="center">
<img src="images/tipos-arquitetura.png" width="500px">
</p>

### Quais os benefícios de uma arquitetura de microsserviços?

**1. Lançamento no mercado com mais rapidez:** ciclos de desenvolvimento mais reduzidos.

**2. Altamente escalável:** à medida que a demanda por determinado serviço aumenta, pode-se fazer mais implantações ou escalar horizontalmente para atender as necessidades.

**3. Resilintes:** os serviços independentes, se construídos corretamente, não afetam uns aos outros. 

**4. Fácil de implementar:** a aplicações são modulares e menores.

**5. Acessível:** mais fácil de entender.

**6. Mais open source:** podem ser utilizadas diferentes linguagens de programação.

O maior desafio é saber o que deve ser agrupado em um microsserviço. 

Um dos princípios-chave por trás dessas decisões é o de deploy e escala independentes entre os serviços. Se dois serviços sempre tem de ser colocados em produção em conjunto, eles deveriam ser um serviço só. Agora se eu tenho um serviço cujas publicações acontecem sempre por causa de alterações pequenas em um dos seus módulos internos, esse módulo interno deveria ser transformado em um serviço.

Existem vários tipos de decomposição de microsserviços, entre elas:

**1. Decomposição por um contexto de negócio.**

<p align="center">
<img src="images/decomposicao-negocio.png" width="500px">
</p>

**2. Decomposição por subdomínio.**

<p align="center">
<img src="images/decomposicao-subdominio.png" width="500px">
</p>

**3. Decomposição por entidades/recursos.**

---

### Referências

1. https://www.redhat.com/pt-br/topics/microservices

2. https://microservices.io/patterns/microservices.html

3. https://microservices.io/patterns/decomposition/decompose-by-business-capability.html

4. https://microservices.io/patterns/decomposition/decompose-by-subdomain.html

5. https://www.redhat.com/pt-br/topics/microservices/what-are-microservices

6. https://www.luiztools.com.br/post/introducao-arquitetura-de-micro-servicos/

7. https://www.infoq.com/br/articles/microservices-intro






